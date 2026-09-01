<html>
<body>
<!--StartFragment--><p>Lithe 是一个<strong>面向 AI 协作设计</strong>的仓库：不仅产品服务于 AI 写码场景，仓库本身也把「代理该怎么工作」写成了可加载的规则。</p>
<h2>入口：<code>AGENTS.md</code></h2>
<p>仓库根目录的 <code>AGENTS.md</code> 是所有 AI 代理的统一入口。它本身很短，作用是<strong>把代理路由到对应的 Skill</strong>，而不是把所有规则堆在一个文件里。</p>

🔑<strong>开始任何 Lithe 开发工作前，必须先加载 <code>.agents/skills/develop-lithe/SKILL.md</code></strong>。这是强制性的第一步，不是建议。</p>

<h2>四个 Skill 及其触发条件</h2>

Skill | 何时加载
-- | --
develop-lithe | 所有开发任务，无条件首先加载
write-stable-tests | 涉及编写、修改或修复测试时
release-lithe | 执行发布相关工作时
debug-windows-on-parallels | 在 Parallels 里调试 Windows 版本时


<p>它们位于 <code>.agents/skills/&lt;skill-name&gt;/SKILL.md</code>。</p>
<h2>测试进程生命周期与清理</h2>
<p><code>AGENTS.md</code> 单独强调了测试进程的生命周期与清理规则。原因很具体：Lithe 的测试会真实拉起语言服务器、Maven、调试器、终端与数据库 sidecar 等子进程。</p>

⚠️<strong>残留进程是真实故障，不是小问题。</strong> 它会污染后续测试、占住端口与文件锁，并让「下次启动隔离」这类机制的测试结果不可信。跑完测试必须确认进程已退出。
<p>这一点与架构层面的要求是一致的：模块休眠的第 6 步就是「校验活跃资源计数为 0」，而语言包的停止需要<strong>等待操作系统进程真正退出</strong>，并带有有界的强制终止。</p>
<h2>给人类贡献者的含义</h2>
<p>即使你不用 AI 工具，这套规范也值得遵守：</p>
<ol>
<li><strong>先读 <code>develop-lithe</code>。</strong> 它是开发约定的实际入口，比任何一篇架构文档都更接近「真正要你怎么做」。</li>
<li><strong>写测试前读 <code>write-stable-tests</code>。</strong> 这个仓库对测试稳定性的要求高于一般项目。</li>
<li><strong>发布前读 <code>release-lithe</code>。</strong> 发布涉及 Homebrew Cask、多架构包与应用内更新，不是一个可以凭直觉做的动作。</li>
<li><strong>改动后写清楚验证方式与已知限制。</strong></li>
</ol>
<h2>为什么这么做</h2>
<p>把规范拆成按需加载的 Skill，而不是一份巨大的 CONTRIBUTING，其实和产品的<strong>按需启动</strong>思路同构：只在真正需要时才把对应上下文拉进来。</p>
<!-- notionvc: cfed6a31-620c-4b1a-829b-d55c76ab0f50 --><!--EndFragment-->
</body>
</html>