<html>
<body>
<!--StartFragment--><p>这份文档记录了 <code>feat/LSP</code> 运行时迁移前的<strong>所有权审计</strong>：每个阶段明确点名状态拥有者、必须消失的兼容代码，以及阶段完成所需的证据。Windows 应用不在本轮范围内（Rust 公共契约仍是跨平台的）。</p>
<h2>基线所有权审计</h2>
<p>在 commit <code>7fae1da</code>，Rust 已拥有协议 reducer，但 Swift 仍拥有实时运行时：</p>
<pre><code>Swift LanguageToolingSessionManager
  -&gt; Swift StdioLanguageServerSession
       - child process and stdio
       - Content-Length read buffer
       - initialized / stopping state
       - opened-document set and pending documents
       - request completion handlers and timeout tasks
       - shutdown fallback
  -&gt; Rust LspHost handle
       - JSON-RPC construction and parsing
       - request IDs
       - document versions
       - negotiated capabilities
       - diagnostics
</code></pre>
<h3>重复或竞争的状态</h3>

关注点 | Swift 基线 | Rust 基线
-- | -- | --
文档生命周期 | openedDocumentURIs、pendingDocuments | open_documents
初始化 | isInitialized 与进程回调 | initialized
请求生命周期 | responseHandlers、超时任务 | pending_requests
传输 | readBuffer、原始进程收发 | 无状态 frame / parser 函数
诊断 | provider 投影 + 旧 Java 存储 | 按 URI 索引的诊断
关闭 | 定时器与强制终止 | shutdown JSON-RPC reducer


<p>旧的公共命令面也泄露了实现细节：<code>lsp.clientOpenDocument</code>、<code>lsp.clientChangeDocument</code>、<code>lsp.clientApplyServerMessage</code>、<code>lsp.sessionExecute</code>、<code>lsp.frameMessage</code>、<code>lsp.parseServerMessages</code>。</p>
<h2>目标所有权</h2>
<pre><code>SwiftUI / application facade
  -&gt; semantic Rust commands
       startServer / stopServer
       syncDocument / closeDocument
       completion / hover / navigation / rename / format / code actions
       resolve / execute / cancel
       pollEvents
  -&gt; Rust LSP engine
       provider adapter and launch configuration
       process + stdin/stdout/stderr
       lifecycle state machine
       framing + JSON-RPC
       document and version store
       pending request deadlines and terminal outcomes
       negotiated capabilities
       diagnostics by session/document/version
       graceful shutdown, crash handling, and restart isolation
</code></pre>

🚧Swift 可以保留 UI 投影和按<strong>不透明操作 ID</strong> 索引的应用层完成回调。它<strong>不得</strong>持有 LSP request ID、原始 JSON、framing buffer、子进程句柄、document-open 真值或协议超时。</p>

<h2>迁移四阶段</h2>
<h3>1. 状态收敛</h3>
<ul>
<li>在 Rust 里用<strong>一个</strong>生命周期枚举覆盖从进程启动到终态。</li>
<li>用 <code>syncDocument</code> 替掉分裂的 open / change；由 Rust 决定发 <code>didOpen</code> v1 还是 <code>didChange</code> 下一版本。</li>
<li>请求元数据与 deadline 全部在 Rust 跟踪。</li>
<li>诊断版本元数据在 close / stop / crash / restart / provider 重配 / 工作区替换时清除。</li>
</ul>
<p>主要文件：<code>rust/lithe-core/src/lsp/interface/{engine,host,client,types}.rs</code>、<code>rust/lithe-core/src/lsp/tests.rs</code></p>
<h3>2. 运行时与传输</h3>
<ul>
<li>在 Rust 中用跨平台进程抽象 spawn 并拥有语言服务器子进程。</li>
<li>stdin/stdout/stderr、部分帧缓冲、畸形帧失败处理全部下沉。</li>
<li>增加事件队列，通过 <code>lsp.pollEvents</code> 排空或 <code>lsp.waitEvents</code> 等待。</li>
<li>实现 initialize / request / shutdown deadline；超时、取消、崩溃、停止、重启时，每个 pending 请求<strong>恰好失败一次</strong>。</li>
</ul>
<p>主要文件：<code>rust/lithe-core/src/lsp/interface/{engine,transport}.rs</code>、<code>protocol/command.rs</code>、<code>runtime/dispatcher.rs</code></p>
<h3>3. 应用门面</h3>
<ul>
<li>把 <code>StdioLanguageServerSession.swift</code> 瘦身为语义命令、事件轮询、模型转换与不透明操作完成投递。</li>
<li>LSP 不再构造 <code>RawProcessSession</code>；DAP 保持独立传输边界。</li>
<li>从 <code>RustCoreBridge.swift</code> 移除传状态与原始消息 API。</li>
<li><code>LanguageToolingSessionManager</code> 保留为面向 UI 的 provider 路由与只读投影。</li>
</ul>
<h3>4. Provider 收敛与旧代码删除</h3>
<ul>
<li>Maven、Run、Debug、JDK 发现与本地轻量解析<strong>留在 LSP 运行时之外</strong>。</li>
<li>JDTLS 启动参数、Java 配置响应、虚拟源码语义放到 Rust provider 适配器后面。</li>
<li><strong>删掉</strong>空的 Java 诊断与 implementation-marker 兼容路径，而不是保留第二个可能的真值来源。</li>
<li>生产门面迁移完成后，删除旧的 client / session / frame / parse 命令面。</li>
</ul>
<h2>完成证据（15 条测试）</h2>
<ul>
<li>[ ]  从未 initialize 的进程不能变成 ready</li>
<li>[ ]  initialize 错误不能变成 ready</li>
<li>[ ]  两次 sync 分别发出 open v1 与 change v2</li>
<li>[ ]  崩溃使 pending 操作以 <code>serverExited</code> 失败</li>
<li>[ ]  请求 deadline 会移除 pending 请求</li>
<li>[ ]  超时后的迟到响应被忽略</li>
<li>[ ]  旧会话的响应不能影响重启后的会话</li>
<li>[ ]  旧会话与旧文档版本的诊断被忽略</li>
<li>[ ]  关闭文档会清理 Rust 侧文档与诊断状态</li>
<li>[ ]  shutdown 在收到响应后发 exit，超时则强制终止</li>
<li>[ ]  畸形 <code>Content-Length</code> 产生传输失败</li>
<li>[ ]  部分 stdout 帧在 Rust 侧被保留并补全</li>
<li>[ ]  连续帧按顺序解析</li>
<li>[ ]  动态能力注册与反注册能更新可用性</li>
<li>[ ]  工作区替换会停掉旧根并清理其状态</li>
</ul>

🔍除测试外，架构搜查还必须证明：生产 Swift 代码中<strong>不再拥有</strong> LSP <code>Content-Length</code>、原始 JSON-RPC request ID、frame buffer、open-document 集合、pending LSP 请求或语言服务器子进程。</p>

<!-- notionvc: 7971c66b-6d45-44f3-aa3d-f60523d3dbba --><!--EndFragment-->
</body>
</html>