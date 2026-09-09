# Windows ARM64 一键编译脚本

这是 [Windows ARM64 从零安装到编译指南](https://github.com/1lck/Lithe-IDEA/wiki/Windows-ARM64-虚拟机从零安装到编译) 使用的完整脚本。2026-09-09 已在 Windows 11 ARM64 普通用户会话中完成 Release 构建，退出码 0。

[下载 build-windows-local.ps1](https://raw.githubusercontent.com/wiki/1lck/Lithe-IDEA/scripts/build-windows-local.ps1)

SHA-256：`80EDC2E9D98559DE4D07F1C902DBBAA780237C49AA36C6044FE5AC8ED9DF04C3`

建议将文件保存到源码目录之外，调用时传入 `-RepositoryRoot`，这样切换源码分支不会丢失 helper。环境安装、变量设置和桌面入口生成命令见主指南第 2–8 节。

| 参数 | 含义与默认值 |
| --- | --- |
| `-RepositoryRoot` | 要构建的 Windows checkout。脚本放在 checkout 外时必须填写；默认按脚本所在目录推断仓库。 |
| `-PythonExecutable` | native npm 依赖使用的 Python 完整路径；已通过环境变量正确配置时可省略。 |
| `-ToolchainUserProfile` | Bun/Rust 所在的 Windows 用户 profile，默认当前用户；SYSTEM 调用时必须指向交互用户。 |
| `-DesktopDirectory` | 默认当前用户实际桌面；SYSTEM 调用时应传入交互用户的实际桌面。 |
| `-RustTarget` | 默认根据 Windows 架构选 ARM64 或 x64；本指南使用 `aarch64-pc-windows-msvc`。 |
| `-Jobs` | Cargo 编译并发，默认 1。 |
| `-TimeoutMinutes` | 构建进程的整体等待上限，默认 60，允许 1–240 分钟。 |

脚本复用 checkout 中原有的 `scripts/build-windows.ps1`，执行 Release 构建并检查相邻运行资源。成功后写入 `BUILD-INFO.txt`，更新桌面的 `Run Lithe Local.cmd`。它不会自动拉取代码、切分支、运行完整测试或启动 Lithe；一次只启动一个编译入口，避免两个构建争用同一目录。

日志保存在 checkout 的 `.artifacts/windows-local/logs`。失败时查看脚本输出的完整日志路径；原有桌面入口可能仍对应上一次产物，只有新的成功记录才能确认此次更新完成。

## 完整源码

```powershell
# One-click local build. Builds the current checkout without fetching or switching branches.
# Example: powershell -NoProfile -ExecutionPolicy Bypass -File scripts/build-windows-local.ps1
[CmdletBinding()]
param(
    [string]$RepositoryRoot,
    [string]$ToolchainUserProfile = $env:USERPROFILE,
    [string]$PythonExecutable,
    [string]$DesktopDirectory = [Environment]::GetFolderPath('Desktop'),
    [ValidateSet('aarch64-pc-windows-msvc', 'x86_64-pc-windows-msvc')]
    [string]$RustTarget,
    [ValidateRange(1, 64)]
    [int]$Jobs = 1,
    [ValidateRange(1, 240)]
    [int]$TimeoutMinutes = 60
)

$ErrorActionPreference = 'Stop'
if (-not $RepositoryRoot) { $RepositoryRoot = Split-Path -Parent $PSScriptRoot }
$RepositoryRoot = (Resolve-Path -LiteralPath $RepositoryRoot).Path
$buildScript = Join-Path $RepositoryRoot 'scripts/build-windows.ps1'
if (-not (Test-Path -LiteralPath $buildScript -PathType Leaf)) {
    throw "Lithe build script was not found: $buildScript"
}
if (-not $RustTarget) {
    $architecture = $env:PROCESSOR_ARCHITEW6432
    if (-not $architecture) { $architecture = $env:PROCESSOR_ARCHITECTURE }
    $RustTarget = switch ($architecture) {
        'ARM64' { 'aarch64-pc-windows-msvc' }
        'AMD64' { 'x86_64-pc-windows-msvc' }
        default { throw "Unsupported Windows architecture: $architecture" }
    }
}
if (-not (Test-Path -LiteralPath $DesktopDirectory -PathType Container)) {
    throw "Desktop is unavailable. Pass -DesktopDirectory with the Windows desktop path."
}

$extraPaths = @(
    (Join-Path $ToolchainUserProfile '.cargo/bin'),
    (Join-Path $ToolchainUserProfile '.bun/bin'),
    (Join-Path $env:ProgramFiles 'LLVM/bin'),
    (Join-Path $env:ProgramFiles 'nodejs'),
    (Join-Path $env:ProgramFiles 'Git/cmd')
) | Where-Object { Test-Path -LiteralPath $_ -PathType Container }
$savedEnvironment = @{}
foreach ($name in @('PATH', 'CARGO_HOME', 'RUSTUP_HOME', 'CARGO_BUILD_JOBS', 'NODE_OPTIONS', 'PYTHON', 'npm_config_python')) {
    $savedEnvironment[$name] = [Environment]::GetEnvironmentVariable($name, 'Process')
}
$process = $null
$logPath = $null
try {
    $env:PATH = ($extraPaths -join ';') + ';' + $env:PATH
    $env:CARGO_HOME = Join-Path $ToolchainUserProfile '.cargo'
    $env:RUSTUP_HOME = Join-Path $ToolchainUserProfile '.rustup'
    $env:CARGO_BUILD_JOBS = [string]$Jobs
    $env:NODE_OPTIONS = '--max-old-space-size=2048'
    if ($PythonExecutable) {
        $PythonExecutable = (Resolve-Path -LiteralPath $PythonExecutable).Path
        $env:PYTHON = $PythonExecutable
        $env:npm_config_python = $PythonExecutable
    }
    foreach ($tool in @('git', 'bun', 'node', 'cargo', 'rustup')) {
        if (-not (Get-Command $tool -CommandType Application -ErrorAction SilentlyContinue)) {
            throw "Missing $tool. Install the Windows build prerequisites or pass -ToolchainUserProfile."
        }
    }
    $revision = & git -c "safe.directory=$RepositoryRoot" -C $RepositoryRoot rev-parse HEAD
    if ($LASTEXITCODE -ne 0) { throw 'Could not read the source revision.' }
    $changes = @(& git -c "safe.directory=$RepositoryRoot" -C $RepositoryRoot status --porcelain)
    if ($LASTEXITCODE -ne 0) { throw 'Could not read the working tree status.' }

    $logDirectory = Join-Path $RepositoryRoot '.artifacts/windows-local/logs'
    New-Item -ItemType Directory -Path $logDirectory -Force | Out-Null
    $runId = (Get-Date -Format 'yyyyMMdd-HHmmss') + '-' + [Guid]::NewGuid().ToString('N').Substring(0, 6)
    $logPath = Join-Path $logDirectory "$runId.log"
    $profileRoot = [IO.Path]::GetFullPath((Join-Path $RepositoryRoot "windows/tauri/src-tauri/target/$RustTarget/release"))
    $executable = Join-Path $profileRoot 'lithe-windows.exe'
    $running = @(Get-Process -Name 'lithe-windows' -ErrorAction SilentlyContinue | Where-Object { $_.Path -eq $executable })
    if ($running.Count -gt 0) { throw 'Close the Lithe instance from this checkout before rebuilding.' }

    Write-Host "Building $revision ($RustTarget), jobs=$Jobs"
    Write-Host "Log: $logPath"
    Write-Host 'The first build can take a while. Progress is printed every 10 seconds.'
    # CMD owns stderr redirection: PowerShell 5 can turn native progress on stderr into terminating errors.
    $escapedScript = $buildScript.Replace("'", "''")
    $childCommand = "`$ErrorActionPreference='Stop'; `$ProgressPreference='SilentlyContinue'; try { & '$escapedScript' -Configuration Release -RustTarget '$RustTarget'; exit 0 } catch { Write-Host (`$_ | Out-String); exit 1 }"
    $encodedCommand = [Convert]::ToBase64String([Text.Encoding]::Unicode.GetBytes($childCommand))
    $startInfo = New-Object Diagnostics.ProcessStartInfo
    $startInfo.FileName = $env:ComSpec
    $startInfo.Arguments = '/d /s /c "powershell.exe -NoProfile -ExecutionPolicy Bypass -OutputFormat Text -EncodedCommand ' + $encodedCommand + ' > "%LITHE_BUILD_LOG%" 2>&1"'
    $startInfo.WorkingDirectory = $RepositoryRoot
    $startInfo.UseShellExecute = $false
    $startInfo.CreateNoWindow = $true
    $startInfo.EnvironmentVariables['LITHE_BUILD_LOG'] = $logPath
    $process = [Diagnostics.Process]::Start($startInfo)
    $elapsed = [Diagnostics.Stopwatch]::StartNew()
    while (-not $process.WaitForExit(10000)) {
        if ($elapsed.Elapsed.TotalMinutes -ge $TimeoutMinutes) {
            throw "Build exceeded $TimeoutMinutes minutes. See $logPath"
        }
        Write-Host ("Building... {0:mm\:ss}" -f $elapsed.Elapsed)
        if (Test-Path -LiteralPath $logPath) { Get-Content -LiteralPath $logPath -Tail 3 | Write-Host }
    }
    if ($process.ExitCode -ne 0) {
        Get-Content -LiteralPath $logPath -Tail 40 | Write-Host
        throw "Build failed (exit $($process.ExitCode)). See $logPath"
    }
    foreach ($relative in @('lithe-windows.exe', 'extensions/bundled/icon-themes/idea/extension.json', 'LanguageServers/jdk/bin/java.exe', 'LanguageServers/jdtls/bin/jdtls.bat')) {
        if (-not (Test-Path -LiteralPath (Join-Path $profileRoot $relative) -PathType Leaf)) {
            throw "Build is missing a runtime file: $relative"
        }
    }
    $metadata = @(
        "Commit: $revision", "Working tree modified: $($changes.Count -gt 0)",
        "Target: $RustTarget", "Finished: $([DateTime]::UtcNow.ToString('o'))",
        "SHA256: $((Get-FileHash -LiteralPath $executable -Algorithm SHA256).Hash)", "Log: $logPath"
    )
    $metadata | Set-Content -LiteralPath (Join-Path $profileRoot 'BUILD-INFO.txt') -Encoding UTF8
    # Text launchers also work on Parallels shared desktops where COM shortcuts can be rewritten.
    $launcher = Join-Path $DesktopDirectory 'Run Lithe Local.cmd'
    $cmdDirectory = $profileRoot.Replace('%', '%%')
    $cmdExecutable = $executable.Replace('%', '%%')
    $launchCommand = 'start "" /D "' + $cmdDirectory + '" "' + $cmdExecutable + '"'
    $launcherLines = @('@echo off', 'chcp 65001 >nul', 'setlocal DisableDelayedExpansion', $launchCommand)
    [IO.File]::WriteAllLines($launcher, $launcherLines, [Text.UTF8Encoding]::new($false))
    Write-Host "Build succeeded. Desktop launcher: $launcher" -ForegroundColor Green
    Write-Host "Executable: $executable"
    Write-Host "Log: $logPath"
} catch {
    Write-Host "Build failed: $($_.Exception.Message)" -ForegroundColor Red
    if ($logPath) { Write-Host "Log: $logPath" }
    throw
} finally {
    if ($null -ne $process) {
        if (-not $process.HasExited) {
            & taskkill.exe /PID $process.Id /T /F | Out-Host
            if (-not $process.WaitForExit(10000)) { Write-Warning 'Build process did not stop; inspect Task Manager.' }
        }
        $process.Dispose()
    }
    foreach ($name in $savedEnvironment.Keys) {
        [Environment]::SetEnvironmentVariable($name, $savedEnvironment[$name], 'Process')
    }
}
```
