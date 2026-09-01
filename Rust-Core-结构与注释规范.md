<html>
<body>
<!--StartFragment--><p><code>rust/lithe-core/src/lib.rs</code> <strong>只是</strong> crate 的组合根与公共 API。实现文件按<strong>稳定的归属边界</strong>分组，而不是直接堆在 <code>lib.rs</code> 旁边。</p>
<h2>包结构</h2>
<pre><code>rust/lithe-core/src/
├── protocol/    # 命令名、线上契约、响应、错误、事件、取消
├── runtime/     # JSON dispatcher 与 C ABI 导出
├── project/     # 文件/搜索、本地历史、Markdown、Maven 项目检查
├── execution/   # 运行配置、启动/工具链模型、项目检测器
├── languages/   # 语言特定的源码检查（如 Java）
├── git/         # Git 校验、解析、状态与变更
├── lsp/         # 通用 LSP、轻量回退、provider / Swift 适配器
└── tests/       # 按相同领域分组的命令级测试
</code></pre>
<h2>依赖方向</h2>
<pre><code>protocol  &lt;-  domain packages  &lt;-  runtime / FFI
</code></pre>
<ul>
<li>领域包可以使用 protocol 契约，但<strong>不得依赖 runtime dispatcher</strong>。</li>
<li><code>execution/types.rs</code> 是配置与检测器的<strong>共享类型层</strong>，因此这些模块不需要通过包门面互相 import。</li>
<li><code>lsp/mod.rs</code> 与其他包的 <code>mod.rs</code> 是<strong>兼容门面</strong>；新的实现逻辑属于自有子模块，不得写在门面里。</li>
</ul>
<h2>重构时的硬约束</h2>

⛔</p><p>移动 Rust 文件<strong>不得</strong>改变 JSON 命令字符串、Serde 字段名、错误码或导出的 C 符号。</p>

<p>对目录敏感的 fixtures 与内嵌资源必须使用 <code>CARGO_MANIFEST_DIR</code>，<strong>不得</strong>依赖由模块当前层级推导出的路径。</p>
<h2>注释标准</h2>

对象 | 要求
-- | --
一方生产模块 | 以英文 //! 开头，描述其职责或边界
导出 API、共享请求/响应结构、核心领域类型、C ABI 函数 | 使用 ///
unsafe 入口 | 必须记录指针归属与 # Safety 要求
语义不自明的 enum / struct / variant / field | 即使是内部的也要注释（允许值、单位、归属、协议角色）
实现注释 | 只解释不显而易见的兼容性、确定性、顺序、安全、性能或跨平台约束
测试 | 只在名字与断言不足以说明时，才补场景或回归风险说明



💡</p><p>核心原则：注释要解释<strong>代码为什么长成这个样子</strong>，而不是逐句复述它在做什么。</p>

<h2>修改 Rust Core 后必跑</h2>
<pre><code class="language-bash">./scripts/verify-rust-core.sh
./scripts/verify-core.sh
./scripts/verify-shared-contracts.sh
</code></pre>
<!-- notionvc: a88d8a27-811c-4276-b355-9a4c75900e29 --><!--EndFragment-->
</body>
</html>