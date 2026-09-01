<html>
<body>
<!--StartFragment--><p>macOS 应用使用一个稳定的 Rust Core 边界加一层原生适配器。SwiftUI / AppKit 负责渲染，application feature model 拥有 UI 状态转换，macOS 适配器提供无法与 Windows 共享的能力。</p>
<h2>运行时图</h2>
<pre><code>SwiftUI / AppKit Views
          ↓
AppModel: UI state, navigation, feature composition
          ↓
Application Feature Models
          ↓
AppServices + Swift Services
     ┌────┴───────────────┐
     ↓                    ↓
Rust operations       macOS ports/adapters
     ↓                    ↓
Rust Core + JSON C ABI  FileSystem / FSEvents / Process / PTY / UI
</code></pre>
<p><code>MacServiceContainer</code> 是 macOS 的<strong>组合根</strong>：它创建 Rust Core 桥、Rust 支撑的 workspace / Git / history / Java operations、Swift 服务与 macOS 适配器，然后注入 <code>AppServices</code>。未来的 Windows 组合根必须用 Windows 实现构造<strong>同一组面向应用的 port</strong>。</p>
<h2>源码目录职责</h2>

目录 | 职责
-- | --
Views/ | SwiftUI/AppKit 展现、输入、导航目标与视图局部渲染
Models/ | 面向 UI 的模型与值类型。AppModel 是可观测聚合，不是平台组合根
Application/ | Workspace / Document / Git / Search / Java / Terminal / Project History / UI Feature Model，协调状态与用户动作
Services/ | 产品工作流编排。语言特性路由加 Maven/Run/Debug 生命周期仍是 Swift 工作流；LSP 服务只是 Rust 运行时的语义门面
Core/Ports/ | 进程、终端、存储、运行时发现、文件操作、watcher、原生 UI 能力的平台中立接口
Core/Rust/ | 共享 Rust JSON 契约的强类型 operations 与模型转换
Platform/MacOS/ | FSEvents、文件操作、持久化、进程会话、PTY、运行时发现、原生 UI、快捷键与更新
rust/lithe-core/ | 共享命令、校验、解析、排序、Git 操作、历史与 JSON / C ABI


<h2>硬性规则</h2>
<p>&lt;aside&gt;<br>
🚫</p>
<p>Core ports 与应用代码<strong>不得 import</strong> SwiftUI、AppKit、CoreServices 或具体的 <code>Mac*</code> 类型，也<strong>不得直接构造</strong> <code>Process</code>、<code>Pipe</code>、<code>FileManager</code>、<code>UserDefaults</code>、<code>FileHandle</code>。</p>
<p>&lt;/aside&gt;</p>
<ul>
<li><strong>Services 必须通过 port 拿到这些能力。</strong> Service 可以拥有工作流状态机（如语言 provider 路由、Maven/Debug 生命周期），但<strong>不得决定操作系统如何启动、监听、存储或终止底层资源</strong>。</li>
<li><strong>Rust LSP 运行时是其子进程、stdio、JSON-RPC 状态、文档版本、请求 deadline、诊断与消息归一化的唯一拥有者。</strong></li>
<li><strong>Views 只接收</strong> <code>AppModel</code> 或专用 UI Feature Model，不接收具体工作流服务、不直接调 Rust C ABI、不构造平台适配器。</li>
</ul>
<h2>能力划分</h2>
<h3>Rust Core 拥有的确定性跨平台行为</h3>
<ul>
<li>工作区快照、UTF-8 文件读写、搜索与替换预览</li>
<li>Git status、Diff、History、Blame、Stash、分支操作、远程同步、Clone、Commit 与 patch 应用</li>
<li>Local History 元数据与快照操作</li>
<li>Maven 描述符与诊断解析</li>
<li>Java 源码结构、code vision、类名与运行配置解析</li>
<li>轻量语言特性与<strong>完整 LSP 运行时</strong>：进程、stdio/framing、生命周期、文档、deadline、能力、诊断、provider 适配器、归一化结果</li>
<li>请求 envelope、取消、deadline、错误码、校验与稳定 JSON 排序</li>
</ul>
<h3>macOS 拥有的平台侧</h3>
<ul>
<li>工作区选择、FSEvents、原子/原生文件操作、权限、持久化位置、Finder 集成</li>
<li>语言服务器 / JDK / Maven 发现与平台环境解析</li>
<li>Java / Maven / Debug 进程传输、终端 PTY、shell、信号与原生句柄（<strong>LSP 进程传输归 Rust</strong>）</li>
<li>原生窗口、菜单、剪贴板、快捷键、安装器与更新行为</li>
</ul>
<h2>验证</h2>
<p>改动应用边界后跑：</p>
<pre><code class="language-bash">scripts/verify-service-boundaries.sh
</code></pre>
<p>它会拒绝：Core / Services 里的平台 import 与具体适配器引用、Views 里的直接工作流服务依赖、<code>AppModel</code> 里的平台组合，以及过大的 UI 聚合。共享 JSON 行为另用 <code>scripts/verify-shared-contracts.sh</code> 与 <code>scripts/verify-rust-core.sh</code> 检查。</p>
<h2>尚未完成的迁移</h2>

<p>当前边界可用且已被强制执行，但<strong>并不声称每个工作流都已进入 Rust</strong>。</p>

<ul>
<li>语言 provider 路由仍是应用层工作流（而 LSP 进程生命周期与协议状态已是共享 Rust 契约）。</li>
<li>Maven 执行、Java Run/Debug 会话、终端会话状态<strong>仍使用 Swift 平台 port</strong>。</li>
<li>语言工具链的完整拆分见 <code>docs/architecture/language-tooling.md</code>。</li>
</ul>
<!-- notionvc: b0121dab-181c-4c65-9311-928106b50d15 --><!--EndFragment-->
</body>
</html>