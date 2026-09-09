# Windows ARM64 虚拟机：从环境安装到一键编译

适用于 Apple Silicon Mac 上的 Parallels Windows 11 ARM64，也可作为 Windows ARM64 实机的本地构建指南。整个流程使用 PowerShell、Git 和命令行 Build Tools，不需要启动 Visual Studio IDE。

**执行顺序：系统工具 → 普通用户获取源码/切换分支 → Python/Rust/Bun → 环境检查 → 下载编译脚本 → 编译与运行。** 已配置过的机器直接从第 4 节检查分支，再按第 6、7、9 节更新 Bun、检查环境并编译。

## 1. 先确认环境与验证范围

以下命令除专门标注“Mac 终端”的部分外，均在 **Windows PowerShell** 中运行。系统安装阶段使用同一个 Windows 账号的管理员 PowerShell；克隆代码、安装用户工具和日常编译使用普通 PowerShell。

2026-09-09 实测基线：

| 项目 | 已验证环境 |
| --- | --- |
| 虚拟机 | Windows 11 ARM64；4 核、6 GB 内存 |
| Visual Studio Build Tools | 2022，17.14.37628.2；MSVC v143 ARM64 |
| Node.js | 24.19.0 ARM64；项目要求 Node >= 22 |
| Bun | 1.3.12；以所选分支的 `windows/tauri/package.json` 为准 |
| Python | 3.13.13 ARM64 |
| LLVM / Clang | 22.1.8，`aarch64-pc-windows-msvc` |
| Rust | stable，实测 rustc 1.98.1；原生 ARM64 MSVC host |
| 产品构建 | `aarch64-pc-windows-msvc`、Release |
| 验证记录 | PR #584、提交 `c6b3c8b40f007a2d4b9ea9f725f41a2f877d8250`；普通用户构建退出码 0；终端前端测试 11 项通过 |

版本表是已验证基线，不代表所有工具的最新版本。下文的固定下载版本用于复现；更新工具后应重新完成环境检查和构建。安装命令依据官方资料核对，未为写本文而清空虚拟机重装系统。构建成功与 11 项前端测试不等于全部 UI、原生终端或完整 Rust 测试均已验证。

环境补查发现：这台已完成构建的虚拟机没有注册 ARM64 ATL 组件，当前依赖仍能成功编译。本文从零安装步骤按 node-gyp 官方列出的完整配置包含该组件；第 7 节会单独提示它是否缺失，避免把已有缓存环境当成完整的新机配置。

为 Visual Studio、Rust、依赖缓存和 `target` 目录预留数十 GB 空间；不要把构建目录放在 Parallels 的 `\\psf\...` 共享盘上。共享盘用于传文件，实际编译放在 Windows 本地磁盘。4 核、6 GB 是本次配置，不是最低硬件保证。

先在 Windows 检查：

```powershell
$PSVersionTable.PSVersion
$architecture = (Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\Environment').PROCESSOR_ARCHITECTURE
if ($architecture -ne 'ARM64') { throw "Expected Windows ARM64, got $architecture" }
```

如果要从 Mac 用 `prlctl` 控制虚拟机，安装 Parallels Tools，并使用支持该命令行工具的 Parallels Pro/Business 版本。只在 Windows 内操作时，不需要 `prlctl`。参见 [Parallels 命令行说明](https://kb.parallels.com/en/128842)。

## 2. 安装系统工具：管理员 PowerShell

下面各小节按顺序在**同一个管理员 PowerShell 窗口**运行。Windows 自带 PowerShell 5.1 即可。先建立下载目录和安装结果检查函数：

```powershell
$ErrorActionPreference = 'Stop'
$ProgressPreference = 'SilentlyContinue'
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
$Downloads = Join-Path $env:TEMP 'LitheArm64Setup'
New-Item -ItemType Directory -Path $Downloads -Force | Out-Null

function Assert-DownloadHash([string]$Path, [string]$Expected) {
    if ((Get-FileHash -LiteralPath $Path -Algorithm SHA256).Hash -ne $Expected) {
        throw "Download checksum mismatch: $Path"
    }
}
function Invoke-Setup([string]$FilePath, [string]$Arguments) {
    $installer = Start-Process -FilePath $FilePath -ArgumentList $Arguments -Wait -PassThru
    if ($installer.ExitCode -eq 3010) {
        Write-Warning 'Installation succeeded; restart Windows before building.'
    } elseif ($installer.ExitCode -ne 0) {
        throw "Installer failed: $FilePath, exit=$($installer.ExitCode)"
    }
}
```

### 2.1 Git

```powershell
winget install --id Git.Git --exact --source winget --accept-source-agreements --accept-package-agreements
if ($LASTEXITCODE -ne 0) { throw 'Git installation did not succeed. Check the winget output.' }
```

已安装 Git 时可跳过这一条。`winget` 不存在时，先通过 Microsoft Store 安装/更新 **App Installer（应用安装程序）**，重新打开终端；也可从 [Git for Windows 官方下载页](https://gitforwindows.org/) 安装。不要在 `prlctl exec` 的 SYSTEM 会话里执行这一步。

### 2.2 Node.js ARM64

```powershell
$NodeInstaller = Join-Path $Downloads 'node-v24.19.0-arm64.msi'
Invoke-WebRequest -UseBasicParsing 'https://nodejs.org/dist/v24.19.0/node-v24.19.0-arm64.msi' -OutFile $NodeInstaller
Assert-DownloadHash $NodeInstaller '47b16e1b1012b1b9ad62169b3a466adb6bc758b2cb8bd8224683c086836484f8'
Invoke-Setup 'msiexec.exe' ('/i "' + $NodeInstaller + '" /passive /norestart')
```

安装包及哈希来自 [Node.js 官方发布目录](https://nodejs.org/dist/v24.19.0/)。不要用 x64 Node 代替这里的 ARM64 Node，否则 native npm 依赖可能混入另一套架构。

### 2.3 LLVM / Clang ARM64

```powershell
$LlvmInstaller = Join-Path $Downloads 'LLVM-22.1.8-woa64.exe'
Invoke-WebRequest -UseBasicParsing 'https://github.com/llvm/llvm-project/releases/download/llvmorg-22.1.8/LLVM-22.1.8-woa64.exe' -OutFile $LlvmInstaller
Assert-DownloadHash $LlvmInstaller '76f44ef1ba6eeb5a65904e9500f042f588fade49952778ce48f0374daa934396'
Invoke-Setup $LlvmInstaller '/S'
```

这里使用 [LLVM 官方 Windows on ARM 安装包](https://github.com/llvm/llvm-project/releases/tag/llvmorg-22.1.8)，通常安装到 `C:\Program Files\LLVM`。后面的脚本会补上其 `bin` 路径。

### 2.4 Visual Studio 2022 Build Tools、ARM64 编译器、ATL、Windows SDK

```powershell
$VsInstaller = Join-Path $Downloads 'vs_buildtools.exe'
Invoke-WebRequest -UseBasicParsing 'https://aka.ms/vs/17/release/vs_buildtools.exe' -OutFile $VsInstaller
$VsArgs = @(
    '--passive', '--wait', '--norestart',
    '--add Microsoft.VisualStudio.Workload.VCTools',
    '--add Microsoft.VisualStudio.Component.VC.Tools.ARM64',
    '--add Microsoft.VisualStudio.Component.VC.ATL.ARM64',
    '--add Microsoft.VisualStudio.Component.Windows11SDK.26100',
    '--includeRecommended'
) -join ' '
$VsWhere = Join-Path ${env:ProgramFiles(x86)} 'Microsoft Visual Studio\Installer\vswhere.exe'
if (Test-Path -LiteralPath $VsWhere) {
    $ExistingBuildTools = & $VsWhere -latest -products Microsoft.VisualStudio.Product.BuildTools -property installationPath
    if ($ExistingBuildTools) { $VsArgs = 'modify --installPath "' + $ExistingBuildTools + '" ' + $VsArgs }
}
Invoke-Setup $VsInstaller $VsArgs
```

该命令安装命令行工具，不要求打开 IDE。从零安装时一并安装 ARM64 编译器与 ARM64 ATL；只装默认 x64/x86 工具不完整。组件 ID 参见 [Microsoft Build Tools 组件列表](https://learn.microsoft.com/en-us/visualstudio/install/workload-component-id-vs-build-tools?view=vs-2022)，ARM64 Node 原生依赖要求参见 [node-gyp Windows 指南](https://github.com/nodejs/node-gyp#on-windows)。

已有 Build Tools 时，上面的命令会通过 `modify` 补齐组件。也可打开 **Visual Studio Installer → 对应的 2022 安装 → 修改**，补齐“使用 C++ 的桌面开发”、MSVC v143 ARM64/ARM64EC、C++ ATL ARM64 和 Windows 11 SDK。已有 Community/Professional 安装也可以使用，后面通过 `vswhere` 查找，不要求换成 Build Tools。

### 2.5 WebView2 Runtime

Windows 11 通常已有 WebView2 Runtime；如果未安装，执行：

```powershell
$WebViewInstaller = Join-Path $Downloads 'MicrosoftEdgeWebview2Setup.exe'
Invoke-WebRequest -UseBasicParsing 'https://go.microsoft.com/fwlink/p/?LinkId=2124703' -OutFile $WebViewInstaller
Invoke-Setup $WebViewInstaller '/silent /install'
```

Evergreen Bootstrapper 会选择与设备架构匹配的运行时。若提示已经安装最新版本，可继续；其他错误需要先解决。见 [Microsoft WebView2 部署说明](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/distribution)。

安装阶段如出现需要重启的提示，**重启 Windows**。之后关闭管理员窗口，打开普通 PowerShell，继续下面的步骤。

## 3. 获取 Windows 本地源码：普通 PowerShell

下面用用户目录下的 `source\Lithe-IDEA` 演示。已有 Windows checkout 时，把 `$RepoRoot` 改为它的真实位置，例如 `C:\Dev\Lithe-PR584`，下面会复用已有 Git checkout。后文一直使用同一个 `$RepoRoot`；新开窗口要重新设置它。

```powershell
$ErrorActionPreference = 'Stop'
$ProgressPreference = 'SilentlyContinue'
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
$RepoRoot = Join-Path $env:USERPROFILE 'source\Lithe-IDEA'
$LitheToolsRoot = Join-Path $env:LOCALAPPDATA 'LitheBuildTools'
New-Item -ItemType Directory -Path (Split-Path -Parent $RepoRoot), $LitheToolsRoot -Force | Out-Null
$env:PATH = [Environment]::GetEnvironmentVariable('Path', 'Machine') + ';' + [Environment]::GetEnvironmentVariable('Path', 'User')
git --version
if ($LASTEXITCODE -ne 0) { throw 'Git is not available. Reopen PowerShell after installing Git.' }
if (-not (Test-Path -LiteralPath $RepoRoot)) {
    git clone --branch main https://github.com/1lck/Lithe-IDEA.git $RepoRoot
    if ($LASTEXITCODE -ne 0) { throw 'Clone failed.' }
} elseif (-not (Test-Path -LiteralPath (Join-Path $RepoRoot '.git'))) {
    throw 'The selected directory already exists and is not a Git checkout.'
}
Set-Location $RepoRoot
git status --short
git log -1 --oneline
```

这里不使用 `--single-branch` 或浅克隆，以便后续切换远程分支。本文涉及的构建路径没有 Git submodule/LFS 初始化步骤；如果未来选中的分支引入它们，应按该分支文档初始化。

## 4. 先选对分支或 PR，再安装 Bun、编译

### 4.1 切换到普通远程分支

这一步会切换工作树。先检查并保护未提交改动；命令会在工作树不干净时停下。

```powershell
Set-Location $RepoRoot
$changes = @(git status --porcelain)
if ($LASTEXITCODE -ne 0) { throw 'Cannot read checkout status.' }
if ($changes.Count -gt 0) { throw 'Commit or stash local changes before switching branches.' }
$Branch = Read-Host 'Enter the remote branch to build (for example: preview)'
git check-ref-format --branch $Branch
if ($LASTEXITCODE -ne 0) { throw 'Invalid branch name.' }
git fetch origin --prune
if ($LASTEXITCODE -ne 0) { throw 'Fetch failed.' }
git show-ref --verify --quiet "refs/remotes/origin/$Branch"
if ($LASTEXITCODE -ne 0) { throw "Remote branch not found: origin/$Branch" }
git show-ref --verify --quiet "refs/heads/$Branch"
if ($LASTEXITCODE -eq 0) {
    git switch $Branch
} else {
    git switch --track -c $Branch "origin/$Branch"
}
if ($LASTEXITCODE -ne 0) { throw 'Switch failed.' }
git merge --ff-only "origin/$Branch"
if ($LASTEXITCODE -ne 0) { throw 'Branch has diverged. Resolve local commits before building.' }
git branch --show-current
git log -1 --oneline
git status --short
```

例如测试终端修复时，2026-09-09 使用的分支为 `codex/fix-582-terminal-new-button`。这是历史例子，实际应填写目标 PR 的分支；分支已删除或来自 fork 时，使用下一节的 PR ref。

### 4.2 按 PR 编号构建，包括 fork PR

不需要安装 GitHub CLI。下面拿的是 PR 的 **head**，不是 GitHub 生成的临时 merge commit。先确认该 PR 的代码是你准备运行和构建的内容。

```powershell
Set-Location $RepoRoot
$changes = @(git status --porcelain)
if ($LASTEXITCODE -ne 0) { throw 'Cannot read checkout status.' }
if ($changes.Count -gt 0) { throw 'Commit or stash local changes first.' }
$PrNumber = [int](Read-Host 'Enter PR number (for example: 584)')
if ($PrNumber -le 0) { throw 'PR number must be positive.' }
git fetch origin "pull/$PrNumber/head"
if ($LASTEXITCODE -ne 0) { throw 'Cannot fetch PR head.' }
$PrCommit = git rev-parse FETCH_HEAD
if ($LASTEXITCODE -ne 0) { throw 'Cannot resolve PR commit.' }
git switch --detach $PrCommit
if ($LASTEXITCODE -ne 0) { throw 'Cannot check out PR commit.' }
git log -1 --oneline
git status --short
```

此时 detached HEAD 是有意为之：用于复现一个明确的 PR 提交。PR 更新后，重新执行这一小节；不要在 detached HEAD 下直接 `git pull`。如需在此基础上开发，先 `git switch -c codex/my-local-fix`，分支名按实际任务修改。

### 4.3 已有改动、分支分叉或浅克隆怎么办

先用 `git diff`、`git diff --cached`、`git status --short` 检查改动。可以提交需要保留的源码，或明确选择暂存：

```powershell
git stash push --include-untracked -m 'Before switching Windows build branch'
if ($LASTEXITCODE -ne 0) { throw 'Stash failed; do not switch branches.' }
git stash list
```

切回原来的分支后，再用 `git stash apply 'stash@{0}'` 恢复，并检查冲突与文件内容。确认恢复成功前保留 stash。不要用 `reset --hard` 或 `clean -fd` 代替保护本地改动。

若旧 checkout 只抓取了单个分支，可按需要显式获取目标分支：

```powershell
# $Branch 是已经确认过的目标远程分支名。
git fetch origin "refs/heads/${Branch}:refs/remotes/origin/${Branch}"
if ($LASTEXITCODE -ne 0) { throw 'Fetching target branch failed.' }
```

只有确实需要完整历史时，才执行 `git fetch --unshallow origin`；完整 clone 不需要这条命令。

## 5. Python 与原生 ARM64 Rust：普通用户安装

以下仍使用第 3 节的 `$LitheToolsRoot`。Python 安装到当前用户的工具目录，避免依赖 PATH 中的 Microsoft Store 占位程序。

```powershell
$PythonRoot = Join-Path $LitheToolsRoot 'Python313'
$PythonExe = Join-Path $PythonRoot 'python.exe'
if (-not (Test-Path -LiteralPath $PythonExe)) {
    $PythonInstaller = Join-Path $LitheToolsRoot 'python-3.13.13-arm64.exe'
    Invoke-WebRequest -UseBasicParsing 'https://www.python.org/ftp/python/3.13.13/python-3.13.13-arm64.exe' -OutFile $PythonInstaller
    $expected = '7925fc1d40dc75379ae70ede7a6217faf5549bb93ca89a3ea519185d8bc657bf'
    if ((Get-FileHash $PythonInstaller -Algorithm SHA256).Hash -ne $expected) { throw 'Python checksum mismatch.' }
    $PythonArguments = '/quiet InstallAllUsers=0 Include_launcher=0 Include_test=0 Include_doc=0 Include_tcltk=0 PrependPath=0 TargetDir="' + $PythonRoot + '"'
    $setup = Start-Process -FilePath $PythonInstaller -ArgumentList $PythonArguments -Wait -PassThru
    if ($setup.ExitCode -notin @(0, 3010)) { throw "Python installation failed: $($setup.ExitCode)" }
    if ($setup.ExitCode -eq 3010) { throw 'Python installed; restart Windows before continuing.' }
}
& $PythonExe --version
if ($LASTEXITCODE -ne 0) { throw 'Python does not run.' }
$env:PYTHON = $PythonExe
$env:npm_config_python = $PythonExe
```

如果已有可用的 ARM64 Python，只需把 `$PythonExe` 设为真实的 `python.exe` 完整路径，然后执行上面的版本检查和两个环境变量赋值。3.13.13 是本次验证版本，已有更新维护版；参见 [Python 官方发布页与校验值](https://www.python.org/downloads/release/python-31313/)。

安装原生 ARM64 Rust；已有该工具链的机器跳过下载安装器部分，直接检查 host 并更新目标。

```powershell
$RustInstaller = Join-Path $LitheToolsRoot 'rustup-init-arm64.exe'
Invoke-WebRequest -UseBasicParsing 'https://static.rust-lang.org/rustup/dist/aarch64-pc-windows-msvc/rustup-init.exe' -OutFile $RustInstaller
& $RustInstaller -y --default-host aarch64-pc-windows-msvc --default-toolchain stable --profile minimal
if ($LASTEXITCODE -ne 0) { throw 'Rust installation failed.' }
$env:PATH = (Join-Path $env:USERPROFILE '.cargo\bin') + ';' + $env:PATH
rustup set default-host aarch64-pc-windows-msvc
if ($LASTEXITCODE -ne 0) { throw 'Cannot select ARM64 Rust host.' }
rustup default stable-aarch64-pc-windows-msvc
if ($LASTEXITCODE -ne 0) { throw 'Cannot select native ARM64 toolchain.' }
rustup target add aarch64-pc-windows-msvc
if ($LASTEXITCODE -ne 0) { throw 'Cannot install ARM64 target.' }
rustc -Vv
```

确认 `host: aarch64-pc-windows-msvc`。仅执行 `rustup target add` 不会把已有 x64 host 自动换成 ARM64 host。不要选择 `*-gnu` 工具链。见 [Rust 官方 Windows 安装入口](https://rust-lang.github.io/rustup/installation/other.html)。仓库目前使用 `stable`，未来若目标分支指定了别的 toolchain，以该分支配置为准。

## 6. 按所选分支安装指定版本的 Bun

**首次克隆后、每次切换分支或更新 PR 后，都执行这一节。** 不要先随便装最新版 Bun，再忽略仓库要求。

```powershell
$package = Get-Content -Raw -Encoding UTF8 -LiteralPath (Join-Path $RepoRoot 'windows\tauri\package.json') | ConvertFrom-Json
if ($package.packageManager -notmatch '^bun@(.+)$') { throw 'Expected an explicit Bun version in package.json.' }
$BunVersion = $Matches[1]
$BunExe = Join-Path $env:USERPROFILE '.bun\bin\bun.exe'
$installedVersion = if (Test-Path -LiteralPath $BunExe) { [string](& $BunExe --version) } else { '' }
if ($installedVersion.Trim() -ne $BunVersion) {
    $BunInstaller = Join-Path $LitheToolsRoot 'install-bun.ps1'
    Invoke-WebRequest -UseBasicParsing 'https://bun.sh/install.ps1' -OutFile $BunInstaller
    powershell.exe -NoProfile -ExecutionPolicy Bypass -File $BunInstaller -Version $BunVersion
    if ($LASTEXITCODE -ne 0) { throw 'Bun installation failed.' }
}
$env:PATH = (Join-Path $env:USERPROFILE '.bun\bin') + ';' + $env:PATH
$actual = [string](& $BunExe --version)
if ($LASTEXITCODE -ne 0 -or $actual.Trim() -ne $BunVersion) { throw "Expected Bun $BunVersion, got $actual" }
Write-Host "Bun matches this branch: $BunVersion"
```

使用 [Bun 官方安装脚本](https://bun.com/docs/installation)，它会检测 Windows 架构。前端依赖由项目构建脚本执行 `bun install --frozen-lockfile` 安装；不要改用 npm/yarn，也不要为让安装通过而随意改 lockfile。

## 7. 编译前检查环境

在普通 PowerShell 中执行。自定义安装目录时，调整对应路径；`$PythonExe` 沿用第 5 节。

```powershell
$env:PATH = @(
    (Join-Path $env:USERPROFILE '.cargo\bin'),
    (Join-Path $env:USERPROFILE '.bun\bin'),
    (Join-Path $env:ProgramFiles 'LLVM\bin'),
    (Join-Path $env:ProgramFiles 'nodejs'),
    (Join-Path $env:ProgramFiles 'Git\cmd'),
    $env:PATH
) -join ';'
$env:CARGO_HOME = Join-Path $env:USERPROFILE '.cargo'
$env:RUSTUP_HOME = Join-Path $env:USERPROFILE '.rustup'
$env:PYTHON = $PythonExe
$env:npm_config_python = $PythonExe
foreach ($tool in @('git', 'node', 'bun', 'cargo', 'rustup', 'clang')) {
    Get-Command $tool -CommandType Application -ErrorAction Stop | Select-Object Name,Source
}
node --version
node -p 'process.arch'
bun --version
& $PythonExe --version
rustc -Vv
clang --version

$vswhere = Join-Path ${env:ProgramFiles(x86)} 'Microsoft Visual Studio\Installer\vswhere.exe'
$VsRoot = & $vswhere -latest -products '*' -requires Microsoft.VisualStudio.Component.VC.Tools.ARM64 -property installationPath
if ($LASTEXITCODE -ne 0 -or -not $VsRoot) { throw 'MSVC ARM64 components are missing.' }
$AtlRoot = & $vswhere -latest -products '*' -requires Microsoft.VisualStudio.Component.VC.Tools.ARM64 Microsoft.VisualStudio.Component.VC.ATL.ARM64 -property installationPath
if (-not $AtlRoot) { Write-Warning 'ARM64 ATL is not registered. Add it using section 2.4 for the complete node-gyp prerequisites.' }
$Compiler = Get-ChildItem -Path (Join-Path $VsRoot 'VC\Tools\MSVC\*\bin\Hostarm64\arm64\cl.exe') | Select-Object -First 1
if (-not $Compiler) { throw 'Native ARM64 MSVC compiler was not found.' }
$Compiler.FullName
$SdkRoot = (Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows Kits\Installed Roots').KitsRoot10
$KernelLib = Get-ChildItem -Path (Join-Path $SdkRoot 'Lib\*\um\arm64\kernel32.lib') | Select-Object -First 1
if (-not $KernelLib) { throw 'Windows SDK ARM64 libraries were not found.' }
$KernelLib.FullName
```

期望看到 Node `arm64`、Rust host `aarch64-pc-windows-msvc`、Clang ARM64 target，以及 MSVC 和 SDK 的实际路径。`cl.exe` 在普通 PowerShell 的 PATH 中找不到，不一定代表未安装；上面的检测直接检查编译器文件。

## 8. 下载独立编译脚本并生成桌面入口

编译脚本保存在 Wiki 中，放到源码目录之外。这样即使切换到没有 `build-windows-local.ps1` 的旧分支，入口依然存在。它最终调用**目标 checkout 自己的** `scripts/build-windows.ps1`；目标分支必须包含 Windows 产品与这个原有构建入口。

- [下载完整 PowerShell 编译脚本](https://raw.githubusercontent.com/wiki/1lck/Lithe-IDEA/scripts/build-windows-local.ps1)
- [在线阅读脚本全文与参数](https://github.com/1lck/Lithe-IDEA/wiki/Windows-ARM64-一键编译脚本)

```powershell
$BuildHelper = Join-Path $LitheToolsRoot 'build-windows-local.ps1'
Invoke-WebRequest -UseBasicParsing 'https://raw.githubusercontent.com/wiki/1lck/Lithe-IDEA/scripts/build-windows-local.ps1' -OutFile $BuildHelper
$ExpectedHelperHash = '80EDC2E9D98559DE4D07F1C902DBBAA780237C49AA36C6044FE5AC8ED9DF04C3'
if ((Get-FileHash $BuildHelper -Algorithm SHA256).Hash -ne $ExpectedHelperHash) { throw 'Build helper changed; refresh this Wiki page before using the new revision.' }
Unblock-File -LiteralPath $BuildHelper
$Desktop = [Environment]::GetFolderPath('Desktop')
if (-not (Test-Path -LiteralPath $Desktop -PathType Container)) { throw 'Windows desktop is unavailable.' }
$BuildEntry = Join-Path $Desktop 'Build Lithe.cmd'
$command = 'powershell.exe -NoProfile -ExecutionPolicy Bypass -File "' + $BuildHelper + '" -RepositoryRoot "' + $RepoRoot + '" -PythonExecutable "' + $PythonExe + '"'
$command = $command.Replace('%', '%%')
$lines = @('@echo off', 'chcp 65001 >nul', 'setlocal DisableDelayedExpansion', $command, 'set "LITHE_BUILD_EXIT=%ERRORLEVEL%"', 'echo.', 'pause', 'exit /b %LITHE_BUILD_EXIT%')
[IO.File]::WriteAllLines($BuildEntry, $lines, [Text.UTF8Encoding]::new($false))
Write-Host "Desktop build entry: $BuildEntry"
```

`Desktop` 从 Windows 获取，兼容 Parallels 重定向桌面和 OneDrive 桌面，不要假设一定是 `C:\Users\用户名\Desktop`。双击 `.ps1` 可能打开编辑器，因此桌面用 `.cmd` 调用 PowerShell。`ExecutionPolicy Bypass` 只作用于这一次进程，不要求修改全局执行策略。

更换源码目录、Python 路径或 Windows 用户后，重新生成入口。只在同一目录内切换 Git 分支时，不需要重新生成。

## 9. 编译、确认版本、运行

先退出从这个 checkout 启动的旧 Lithe，然后双击 **Build Lithe.cmd**。也可在 PowerShell 直接运行：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File $BuildHelper -RepositoryRoot $RepoRoot -PythonExecutable $PythonExe -RustTarget aarch64-pc-windows-msvc
if ($LASTEXITCODE -ne 0) { throw 'Build failed. Read the log printed above before running a previous binary.' }
```

脚本默认 Release、Cargo 单任务、Node 堆上限 2 GB，最长等待 60 分钟；每 10 秒显示进度与最近日志。首次构建会下载 Rust target、前端依赖、JDK/JDTLS 等资源。构建成功后生成 **Run Lithe Local.cmd**；双击它运行刚构建的程序。脚本本身不启动应用。

本次完整首次构建约 20 分钟，后续整条构建流程约 9 分钟，仅供该虚拟机上的观测参考。Bun 缓存校验涉及约 5.7 万文件，可能几分钟没有新的阶段输出；Release 主程序也可能重新编译，不能保证每次“增量”只需几秒。

输出与日志：

```powershell
$OutputRoot = Join-Path $RepoRoot 'windows\tauri\src-tauri\target\aarch64-pc-windows-msvc\release'
Get-Content -LiteralPath (Join-Path $OutputRoot 'BUILD-INFO.txt')
git -C $RepoRoot log -1 --oneline
$latestLog = Get-ChildItem (Join-Path $RepoRoot '.artifacts\windows-local\logs') -Filter '*.log' | Sort-Object LastWriteTime -Descending | Select-Object -First 1
Get-Content -LiteralPath $latestLog.FullName -Tail 60
```

`BUILD-INFO.txt` 包含提交号、工作树是否有修改、目标架构、完成时间、exe SHA-256 和日志路径。对比提交号才能确认测的是正确版本；有未提交修改时，提交号本身不能完整描述这些修改。

输出目录包含 `lithe-windows.exe`、`extensions`、`LanguageServers` 和构建生成的 DLL。**复制测试版时保留这些相邻资源，不能只复制 exe。** Release 构建会按仓库 manifest 准备 JDK/JDTLS，无须先为编译产品手动安装 Maven 或配置系统 JAVA_HOME。若测试的项目本身需要其他工具链，另按该项目配置。

原始构建入口也可直接使用（先执行第 7 节建立环境）：

```powershell
$env:CARGO_BUILD_JOBS = '1'
$env:NODE_OPTIONS = '--max-old-space-size=2048'
powershell.exe -NoProfile -ExecutionPolicy Bypass -File (Join-Path $RepoRoot 'scripts\build-windows.ps1') -Configuration Release -RustTarget aarch64-pc-windows-msvc
if ($LASTEXITCODE -ne 0) { throw 'Build failed.' }
```

原始入口不会创建本文的桌面入口和 BUILD-INFO；因此日常建议使用 Wiki 中的 helper。它没有自动执行完整测试套件。

## 10. 日常更新分支后的最短流程

1. 退出旧测试程序，设置 `$RepoRoot` 并 `Set-Location $RepoRoot`。
2. `git status --short`，先提交或 stash 需要保留的改动。
3. 普通分支按第 4.1 节 fetch、switch、fast-forward；PR detached checkout 按第 4.2 节重新获取 PR head。
4. 执行第 6 节，确保 Bun 版本匹配新分支。若该分支改变了 Node/Rust 要求，一并按它的配置更新。
5. 双击 **Build Lithe.cmd**，看到 `Build succeeded` 后核对 BUILD-INFO，再双击 **Run Lithe Local.cmd**。

编译脚本不会自动拉取远程代码、切换分支或同步 Mac 未提交改动。这样可以明确控制要验证的源码。

## 11. 在 Mac 修改代码，如何让 Windows 真正编译到修改

### 11.1 通过 Git 分支同步

在 Mac 提交需要测试的修改并推送该分支，再在 Windows 执行第 4.1 节或第 4.2 节。这是跨机器复现明确提交的方式。先确认两边 `git rev-parse HEAD` 一致，再编译。

### 11.2 暂时不提交：通过共享目录传 patch

先让两边 checkout 使用相同的基础提交，并保证 Windows 工作树干净。Mac 终端，在源码仓库根目录执行：

```bash
mkdir -p .artifacts/vm-transfer
git rev-parse HEAD
git diff --binary HEAD --output=.artifacts/vm-transfer/local.patch
git ls-files --others --exclude-standard
```

patch 包含已跟踪文件相对于 HEAD 的 staged 和 unstaged 修改；**不包含未跟踪的新文件**。最后一条命令列出的新源码也要按原相对路径复制到 Windows；不要把 `node_modules`、`target`、`dist`、`.git` 或缓存整包同步过去。

Windows PowerShell：

```powershell
$SharedRepo = Read-Host 'Enter the actual Parallels shared repository path'
# 例如 \\psf\Dev\YourProject；以 Parallels 已配置的共享目录为准。
$Patch = Join-Path $SharedRepo '.artifacts\vm-transfer\local.patch'
if (-not (Test-Path -LiteralPath $Patch)) { throw 'Shared patch is not available.' }
git -C $RepoRoot rev-parse HEAD
# 确认与刚才 Mac 输出的基础提交一致，再继续。
git -C $RepoRoot apply --check $Patch
if ($LASTEXITCODE -ne 0) { throw 'Patch does not apply cleanly. Check base commit and existing modifications.' }
git -C $RepoRoot apply $Patch
if ($LASTEXITCODE -ne 0) { throw 'Patch application failed.' }
git -C $RepoRoot diff --stat
git -C $RepoRoot status --short
```

复制新文件时保留相对路径。检查完成后按第 6、9 节编译。若直接通过共享盘复制已有 Rust 文件，时间戳可能保留旧值；对实际改动的目标文件设置 `LastWriteTime = Get-Date`，并在日志中确认对应 crate 重新编译。

## 12. 可选：从 Mac 使用 Parallels 命令行触发

安装工具仍建议在 Windows 交互用户里做。`prlctl exec` 默认以 SYSTEM 执行，拿不到用户的 Bun/Rust PATH，也不能直接使用用户的 winget。

Mac 终端先确认连接（把虚拟机名称替换为 `prlctl list -a` 的结果）：

```bash
prlctl list -a
prlctl start 'Windows 11'  # 仅在虚拟机尚未运行时执行
prlctl exec 'Windows 11' cmd /c whoami
```

在 Windows 创建一个本地 `Build-Lithe-From-Mac.cmd`，根据实际安装位置填写参数，尤其是普通用户 profile、Python 和真实桌面路径：

```bat
@echo off
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\path\to\build-windows-local.ps1" -RepositoryRoot "C:\path\to\Lithe-IDEA" -ToolchainUserProfile "C:\Users\YOUR_USER" -PythonExecutable "C:\path\to\python.exe" -DesktopDirectory "C:\path\to\actual-desktop"
exit /b %ERRORLEVEL%
```

然后在 Mac 执行该文件：

```bash
prlctl exec 'Windows 11' cmd /c 'C:\path\to\Build-Lithe-From-Mac.cmd'
```

这里 `C:\path\to` 和 `YOUR_USER` 是必须替换的占位符。多行 PowerShell 和带空格的复杂命令优先写成 `.ps1`/`.cmd` 文件，一次通过共享目录复制；避免多层引号或逐块 base64 传文件。共享路径可能是 `\\psf\Home`，也可能是单独配置的 `\\psf\Dev`，先在 Windows 用 `Test-Path` 确认。

helper 已处理工具路径、Cargo/Rustup home 和 CMD 层日志重定向。不要在旧版 PowerShell 中给内部原生构建命令再随意加 `2>&1`：正常 stderr 进度可能变成终止性的 `NativeCommandError`。

## 13. 测试与常见故障

需要跑终端前端回归时，先执行第 7 节，在仓库根目录运行：

```powershell
Set-Location $RepoRoot
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .agents\skills\write-stable-tests\scripts\test-stability-windows.ps1 -Scope Frontend -FrontendTestPath src/features/terminal -SuiteTimeoutSeconds 180
if ($LASTEXITCODE -ne 0) { throw 'Terminal frontend tests failed; open the timing report.' }
Invoke-Item .artifacts\test-stability\index.html
```

其他改动按仓库 `AGENTS.md` 和 `.agents/skills/write-stable-tests` 选择验证范围。测试结束关闭为本次验证启动的 Lithe 及其子进程；再次验证前不要叠加启动多个实例。

| 现象 | 检查与处理 |
| --- | --- |
| `python not found` / node-gyp 失败 | 设置 `$env:PYTHON`、`$env:npm_config_python` 为真实 `python.exe`；不要使用 Store 占位程序。 |
| node-gyp 找不到 Visual Studio | 补齐 MSVC ARM64 与 ATL ARM64，检查第 7 节；必要时按 node-gyp 官方建议在普通用户执行 `Install-Module VSSetup -Scope CurrentUser`。 |
| 缺少 `clang`、`libclang` 或 `llvm-rc` | 检查 ARM64 LLVM 安装及 `C:\Program Files\LLVM\bin`；自定义安装位置需补 PATH，必要时把 `LIBCLANG_PATH` 指向含 `libclang.dll` 的目录。 |
| `link.exe`、Windows SDK 或 ARM64 lib 缺失 | 重新检查 Visual Studio 组件和 SDK ARM64 库；不要只装 x64 工具。 |
| `rustup could not choose a version` | 在 SYSTEM 会话指定普通用户的 CARGO_HOME/RUSTUP_HOME；确认用户已安装默认 ARM64 stable。 |
| `detected dubious ownership` | 检查 checkout 来源和所有者。确认是自己的代码后，只信任这一个路径：`git config --global --add safe.directory "$RepoRoot"`；不要使用 `safe.directory '*'`。 |
| 分支不存在 | 执行 fetch；检查分支是否已删除或来自 fork，改用 PR head ref。 |
| 切换分支后 Bun 版本不匹配 | 重新执行第 6 节；不要删除 lockfile。 |
| 删除/覆盖 exe 时 `Access is denied` | 关闭该输出目录启动的 Lithe，再编译；不要直接结束所有不相关进程。 |
| 无新输出，像卡住 | 查看最新日志和任务管理器；缓存校验与 Rust 编译可能较慢。helper 超过 60 分钟会终止自己的构建进程树并报错。 |
| 改动没生效 | 核对 Windows HEAD、工作树差异、BUILD-INFO 和桌面入口路径；Mac 改动必须先同步。 |
| 能启动但缺图标/语言服务 | 确保 exe 旁的 `extensions`、`LanguageServers`、DLL 完整；不要只拷 exe。Debug 构建的资源准备与本文 Release 流程不同。 |
| 提示缺少 WebView2 | 安装 Evergreen WebView2 Runtime；浏览器 Edge 本身的存在不能代替检查 Runtime。 |
| `prlctl exec` 不能使用 | 检查虚拟机是否启动、Parallels Tools 和版本授权；可先直接在 Windows 运行脚本。 |

构建日志位于 checkout 的 `.artifacts\windows-local\logs`。应用运行日志与构建日志不同；应用出错时参见 [日志获取的方法](https://github.com/1lck/Lithe-IDEA/wiki/日志获取的方法)，Windows 应用标识为 `app.lithe.windows`，日志通常位于其 `%LOCALAPPDATA%` 数据目录下。需要 Debug 记录时先在应用设置中开启诊断日志，再复现问题。

## 14. 官方资料与源码入口

- [Tauri Windows 环境前置条件](https://v2.tauri.app/start/prerequisites/)
- [Microsoft Visual Studio 安装命令行参数](https://learn.microsoft.com/en-us/visualstudio/install/use-command-line-parameters-to-install-visual-studio?view=vs-2022)
- [Microsoft Build Tools 组件 ID](https://learn.microsoft.com/en-us/visualstudio/install/workload-component-id-vs-build-tools?view=vs-2022)
- [node-gyp 的 Windows ARM64 要求](https://github.com/nodejs/node-gyp#on-windows)
- [Bun 安装说明](https://bun.com/docs/installation)
- [Rust Windows ARM64 安装入口](https://rust-lang.github.io/rustup/installation/other.html)
- [本次验证提交的项目构建脚本](https://github.com/1lck/Lithe-IDEA/blob/c6b3c8b40f007a2d4b9ea9f725f41a2f877d8250/scripts/build-windows.ps1)
- [本次验证提交的前端版本要求](https://github.com/1lck/Lithe-IDEA/blob/c6b3c8b40f007a2d4b9ea9f725f41a2f877d8250/windows/tauri/package.json)
