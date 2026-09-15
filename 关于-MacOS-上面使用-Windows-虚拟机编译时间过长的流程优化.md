# 关于 MacOS 上面使用 Windows 虚拟机编译时间过长的流程优化

在 Mac 上开发 Lithe，需要验证 Windows 端功能时，经常会走一遍“同步源码到虚拟机 → 编译 Windows 版本 → 启动应用 → 复现问题”的流程。对于只想确认一个修复是否生效的场景，每轮都在虚拟机里完成产品构建，会拉长反馈周期。

[PR #644：加速 macOS 打包并提供 CI 安装包下载](https://github.com/1lck/Lithe-IDEA/pull/644) 为此提供了一条更直接的路径：**由 GitHub Actions 构建完整测试包，开发者下载后在 Windows 虚拟机中安装、复现和验收。** 虚拟机仍然承担真实 Windows 环境的验证，本地编译留给需要反复修改代码、调试原生能力或验证 ARM64 的场景。
<img width="1118" height="895" alt="image" src="https://github.com/user-attachments/assets/c0349f7a-412c-43bd-a7cc-00db4a2dc86f" />


这次 PR 于 **2026 年 9 月 12 日合入 `preview`**，合并提交为 [`a92d3b4`](https://github.com/1lck/Lithe-IDEA/commit/a92d3b47102ff8c9e1eacea17144a7a071cbac9e)。下文按该提交的工作流说明；使用其他分支时，先确认其中已经包含这些改动。

| 验证场景 | 建议流程 |
| --- | --- |
| 验收某个 PR 的 Windows 功能或修复 | 找到该 PR 对应的 Windows CI，下载测试安装包，在虚拟机中验证 |
| 体验最新已发布的 Preview | 从 Preview Release 下载；它对应发布时的版本，需要核对是否包含目标修复 |
| 修改尚未推送的 Windows 代码，连续调试 | 在 Windows 本地 checkout 中增量构建，保留依赖与编译缓存 |
| 验证 Windows ARM64 原生产物、架构相关问题或原生性能 | 在 ARM64 Windows 环境构建和测试 `aarch64-pc-windows-msvc` |

这套选择方式减少了“为了拿到一个可运行版本而重复本地构建”的次数。PR 同时优化了 macOS CI 的打包耗时，但没有给出本地 Windows 虚拟机编译前后的对照数据，因此不应把 CI 的提速数字套用到虚拟机上。

**先从目标 PR 找到测试包。** 打开 PR 的 Checks，进入对应的 **Windows CI** 运行详情，也可以从仓库的 [Windows CI 页面](https://github.com/1lck/Lithe-IDEA/actions/workflows/ci-windows.yml) 查找。选择时核对分支、提交和运行次数，避免拿到前一轮修改的产物。

1. 在运行详情的 **Summary** 中找到 **Windows x64 test download**，点击安装包下载链接。
2. 或在同一运行的 **Artifacts** 列表中选择 `Lithe-windows-x64-<运行编号>-<重跑次数>`。
3. 浏览器下载得到一个 ZIP，解压后包含 `Lithe-<版本>-windows-x64.exe` 和同名 `.sha256` 文件。安装包包含随附的 Java 工具，无需为了使用这个测试包而搭建整套 Lithe 编译环境。
4. 记录 Summary 中的 **Source** 提交。PR 的产物通常来自 GitHub 实际检出的测试合并提交，其 SHA 可能与 PR 分支的 HEAD 不同。
5. 查看 **Windows CI gate** 的最终结果。安装包上传位于后续测试之前，能下载包时可以开始人工验证，但“已有安装包”不等于“所有必需检查都已通过”。

这些行为由合入后的 [Windows CI 工作流](https://github.com/1lck/Lithe-IDEA/blob/a92d3b47102ff8c9e1eacea17144a7a071cbac9e/.github/workflows/ci-windows.yml) 定义。下载 Artifact 需要登录 GitHub 并具备仓库读取权限，本项目测试包设置为 **保留 14 天**；过期后需要寻找或生成新的运行产物。GitHub 的下载入口说明见 [Downloading workflow artifacts](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/download-workflow-artifacts)。

如果当前运行没有安装包，先查看 Summary 的任务选择结果和打包步骤。纯文档等改动可能跳过产品构建；打包失败、运行取消或产物过期，也会导致没有可用下载。有工作流运行权限时，可以在 **Run workflow** 中选择包含这次改动的目标分支，手动请求完整验证和打包。本文发布时，这次 PR 的落点是 `preview`。

已安装并登录 GitHub CLI 的开发者，也可以在 **Mac 终端**下载。先把 `RUN_ID` 改成目标运行地址中 `/actions/runs/` 后面的数字；下面使用 PR 开发期间的历史运行作示例，产物过期后应换用新的运行编号：

```bash
RUN_ID=34680357064
gh run download "$RUN_ID" \
  --repo 1lck/Lithe-IDEA \
  --pattern 'Lithe-windows-x64-*' \
  --dir "$HOME/Downloads/Lithe-CI-$RUN_ID"
```

CLI 会下载并解压产物。进入包含 `.exe` 与 `.sha256` 的目录后，可在 Mac 上检查文件完整性：

```bash
shasum -a 256 -c Lithe-*-windows-x64.exe.sha256
```

确认输出为 `OK` 后，将安装包复制到 Windows 虚拟机本地目录，再在 Windows 中安装。也可以直接在虚拟机的浏览器里下载，并用 PowerShell 的 `Get-FileHash -Algorithm SHA256` 计算安装包哈希，与同名 `.sha256` 文件中的值比较。CI 安装包是**未签名的测试包**，哈希用于检查文件完整性；下载时仍需核对仓库、运行和提交来源。

**在虚拟机里验证时，要同时记录系统架构和安装包架构。** 当前 Windows CI 生成的是 **x64** 安装包。Apple Silicon Mac 上常用的 Windows 11 ARM64 虚拟机，可以借助系统的 x64 仿真能力运行这类应用，机制见 [Microsoft：How emulation works on Arm](https://learn.microsoft.com/en-us/windows/arm/apps-on-arm-x86-emulation)。实际兼容情况仍应以目标虚拟机中的安装和运行结果为准。

在 ARM64 虚拟机中运行 x64 包，适合进行一般功能回归，但不能据此确认 ARM64 原生产物的构建、依赖或性能。涉及 ARM64 原生代码、终端、进程或架构相关依赖的问题，仍需构建对应目标并在 Windows 中验证。

一次验收可以按以下顺序完成：

1. 保存当前工作，退出上一份 Lithe，确认启动的是本轮安装的版本。
2. 在 Windows 本地磁盘上准备测试项目，按问题的原始步骤复现，并检查相关日志。
3. 在反馈中记录 PR、Actions 运行链接、Source SHA、Windows 系统架构、安装包架构，以及复现步骤和结果。包内显示的版本号可能没有随每次 PR 改变，不能单靠版本号区分测试提交。
4. 验证结束后退出测试应用，清理本次启动的辅助进程，避免旧实例影响下一轮安装和测试。

日志入口见 [日志获取的方法](https://github.com/1lck/Lithe-IDEA/wiki/日志获取的方法)。如果原问题只在共享目录中出现，复测时再使用相同目录条件，并在反馈中注明。

**需要继续本地编译时，复用已经配置好的 Windows 环境。** 源码和编译输出放在 Windows 本地磁盘，Parallels 共享目录用于传文件。保留同一 checkout 的依赖缓存和 Cargo 编译输出；只有在定位到缓存问题时才针对性清理，避免每轮都重新付出冷构建成本。

通过 Mac 控制虚拟机时，构建命令应使用 `prlctl exec --current-user`，让 Rust、Bun 和 Git 使用当前 Windows 用户的环境。默认 SYSTEM 会话与交互用户的 PATH、工具安装和配置不同，容易出现“工具不存在”或 Git 目录归属错误。详细环境检查与执行方式见 [Parallels 调试规范](https://github.com/1lck/Lithe-IDEA/blob/a92d3b47102ff8c9e1eacea17144a7a071cbac9e/.agents/skills/debug-windows-on-parallels/SKILL.md)。

环境已配置完成后，在 **Windows 普通用户 PowerShell、目标仓库根目录**中构建 ARM64 Release：

```powershell
.\scripts\build-windows.ps1 `
  -Configuration Release `
  -RustTarget aarch64-pc-windows-msvc
```

仓库构建脚本默认目标为 x64，因此这里显式指定 ARM64。Release 更适合验证完整运行资源；需要 Debug 调试时，先按构建规范检查语言服务资源是否已就位。环境安装和带超时、日志的构建入口，继续使用现有的 [Windows ARM64 虚拟机从零安装到编译](https://github.com/1lck/Lithe-IDEA/wiki/Windows-ARM64-虚拟机从零安装到编译) 与 [Windows ARM64 一键编译脚本](https://github.com/1lck/Lithe-IDEA/wiki/Windows-ARM64-一键编译脚本)。同一构建目录保持一个编译入口，调整并发前先观察虚拟机资源占用。

**PR #644 还缩短了 CI 产出测试包的路径。** 以下是已经合入的具体变化：

| 改动 | 对开发流程的作用 |
| --- | --- |
| macOS PR 按 `arm64`、`x86_64` 拆成两个打包任务 | 有可用 runner 时并行构建，缩短串行等待；`main` 推送和手动运行仍走 universal 验证路径 |
| macOS CI 与 Preview 增加 Cargo 编译产物缓存 | 按架构、Rust 编译器、Xcode/SDK、系统版本、构建参数及依赖等区分缓存，复用 Rust Core 与数据库辅助程序的依赖编译结果 |
| Windows CI 直接执行 NSIS 打包 | 在打包过程中完成 Release 构建与前端类型检查，避免为了提供安装包再额外执行一轮 `--no-bundle` 构建 |
| 上传完整安装包、SHA-256 和源码提交信息 | 开发者可从同一轮 CI 获取有明确来源的测试版本；macOS 包使用真实 Java 工具，临时测试资源不会作为下载包上传 |
| 保留 CI gate 对必需任务的检查 | 打包产物和测试结果分别可见，仍需以最终 gate 判断整轮验证是否通过 |

实现依据见 [CI 构建说明](https://github.com/1lck/Lithe-IDEA/blob/a92d3b47102ff8c9e1eacea17144a7a071cbac9e/docs/ci-builds.md)、[macOS CI](https://github.com/1lck/Lithe-IDEA/blob/a92d3b47102ff8c9e1eacea17144a7a071cbac9e/.github/workflows/ci-macos.yml) 和 [macOS 缓存配置](https://github.com/1lck/Lithe-IDEA/blob/a92d3b47102ff8c9e1eacea17144a7a071cbac9e/.github/actions/prepare-macos-dependency-cache/action.yml)。Swift 编译产物未加入这次缓存；冷构建、工具链或依赖变化仍然需要编译，runner 排队也仍会影响总等待时间。

PR 开发期间记录了下面几组 CI 耗时。“可下载”指产物上传完成，“完整 CI”指该工作流整体结束：

| 历史运行 | 安装包可下载时间 | 完整 CI 耗时 |
| --- | --- | --- |
| [macOS 首轮，新 Cargo 编译缓存未命中](https://github.com/1lck/Lithe-IDEA/actions/runs/34680357059/attempts/1) | Apple Silicon 21 分 18 秒；Intel 21 分 17 秒 | 21 分 49 秒 |
| [macOS 同提交复测，两个 Cargo 编译缓存命中](https://github.com/1lck/Lithe-IDEA/actions/runs/34680357059/attempts/2) | Apple Silicon 12 分 31 秒；Intel 12 分 33 秒 | 12 分 42 秒 |
| [Windows 安装包及该轮选中的测试](https://github.com/1lck/Lithe-IDEA/actions/runs/34680357064) | 19 分 27 秒 | 29 分 41 秒 |

数据来自 [PR #644 的实测记录](https://github.com/1lck/Lithe-IDEA/pull/644)，对应当时的 PR 提交 `a3fc9606` 和测试合并提交 `afd6c2b07994`，属于最终合入前的历史验证。两轮 macOS 的下载依赖缓存均已命中，“首轮未命中”仅指新增的 Cargo 编译缓存。Swift 编译耗时也发生了变化，因此不能把整体耗时差异全部归因于 Cargo 缓存。这些记录没有覆盖本地虚拟机编译前后对照，也没有证明 Windows x64 包在 ARM64 虚拟机中的全部功能均已通过验收。

以后遇到“只想测一个 Windows 修复，却先等了很久编译”的情况，可以先检查目标提交是否已经有 CI 安装包。可用时直接下载并在虚拟机中验证；需要调试未提交代码或确认 ARM64 原生行为时，再进入已有的本地构建流程。每轮保留运行链接和提交信息，下一位参与者就能用同一份产物复现问题。
