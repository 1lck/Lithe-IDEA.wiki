<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Lithe Wiki</h1><p>Lithe 是一款面向 <strong>Java 开发与 AI 协作</strong> 的轻量级跨平台 IDE。</p><p>项目目前以 <strong>macOS 版本作为参考实现</strong>，Windows 端采用独立的 React / Tauri 架构；跨平台可复用的确定性能力逐步下沉到 <strong>Rust Core</strong>，并通过共享 Contract 与 Fixture 保证两端行为一致。</p><blockquote><p>第一次接触项目？从下面的「新人阅读路线」开始即可。</p></blockquote><hr><h2>🚀 新人阅读路线</h2><h3>1. 先了解项目</h3><ul><li><p>[[5 分钟了解 Lithe|项目速览]]</p></li><li><p>[[产品定位与设计目标|项目总览与定位]]</p></li></ul><p>了解 Lithe 要解决什么问题，以及当前项目的大致能力范围。</p><h3>2. 把项目跑起来</h3><ul><li><p>[[下载与安装]]</p></li><li><p>[[本地开发与验证指南]]</p></li></ul><p>如果准备参与开发，建议优先完成本地构建和验证流程。</p><h3>3. 理解代码结构</h3><ul><li><p>[[仓库目录与共享规则]]</p></li><li><p>[[模块运行时与插件体系]]</p></li></ul><p>重点理解：</p><pre><code class="language-text">Lithe
├── macOS        SwiftUI / AppKit
├── Windows      React / Tauri
├── Rust Core    跨平台核心能力
├── Plugins      平台插件
└── Shared       Contract / Fixtures
</code></pre><h3>4. 再深入具体架构</h3><p>根据自己准备修改的部分选择阅读：</p><ul><li><p>[[macOS 服务边界]]</p></li><li><p>[[Rust Core 结构与注释规范]]</p></li><li><p>[[LSP 运行时归属与迁移]]</p></li><li><p>[[AI 协作规范与 Skills 体系]]</p></li></ul><hr>
<h2>🧭 按开发内容找文档</h2>

我想做什么 | 推荐阅读
-- | --
第一次了解 Lithe | [[项目速览]]
理解项目为什么这样设计 | [[项目总览与定位]]
本地运行项目 | [[本地开发与验证指南]]
找某个功能代码在哪里 | [[仓库目录与共享规则]]
开发或拆分功能模块 | [[模块运行时与插件体系]]
修改 macOS Service | [[macOS 服务边界]]
修改 Rust Core | [[Rust Core 结构与注释规范]]
修改 LSP / Language Intelligence | [[LSP 运行时归属与迁移]]
使用 AI Agent 参与开发 | [[AI 协作规范与 Skills 体系]]
遇到常见问题 | [[FAQ]]

<hr><h2>🏗️ 项目架构速览</h2><pre><code class="language-text">                     Lithe
                       │
          ┌────────────┴────────────┐
          │                         │
        macOS                    Windows
   SwiftUI / AppKit            React / Tauri
          │                         │
          └────────────┬────────────┘
                       │
                Shared Contracts
                       │
                       ▼
                  Rust Core
             ┌─────────┼─────────┐
             │         │         │
            Git     Project     LSP
             │         │         │
         Execution   Search    Debug
</code></pre><p>基本原则：</p><blockquote><p><strong>平台负责 UI 与系统能力，共享 Core 负责可以跨平台复用的确定性行为。</strong></p></blockquote><p>更完整的目录和依赖边界见 [[仓库目录与共享规则]]。</p><hr><h2>📚 常用入口</h2><ul><li><p><a href="https://github.com/1lck/Lithe-IDEA">Lithe GitHub 仓库</a></p></li><li><p><a href="https://github.com/1lck/Lithe-IDEA/blob/main/README.zh-CN.md">README 中文版</a></p></li><li><p><a href="https://github.com/1lck/Lithe-IDEA/issues">Issues</a></p></li><li><p><a href="https://github.com/1lck/Lithe-IDEA/pulls">Pull Requests</a></p></li></ul><hr><h2>🤝 参与开发</h2><p>准备提交代码前，建议至少阅读：</p><ol><li><p>[[本地开发与验证指南]]</p></li><li><p>[[仓库目录与共享规则]]</p></li><li><p>与本次修改相关的架构文档</p></li><li><p>[[AI 协作规范与 Skills 体系]]（如果使用 Agent 辅助开发）</p></li></ol><p>如果文档与当前实现存在差异，请以最新源码为准，并欢迎通过 Issue 或 PR 补充 Wiki。</p></body></html><!--EndFragment-->
</body>
</html># Lithe Wiki

Lithe 是一款面向 **Java 开发与 AI 协作** 的轻量级跨平台 IDE。

项目目前以 **macOS 版本作为参考实现**，Windows 端采用独立的 React / Tauri 架构；跨平台可复用的确定性能力逐步下沉到 **Rust Core**，并通过共享 Contract 与 Fixture 保证两端行为一致。

> 第一次接触项目？从下面的「新人阅读路线」开始即可。

---

## 🚀 新人阅读路线

### 1. 先了解项目

* [[5 分钟了解 Lithe|项目速览]]
* [[产品定位与设计目标|项目总览与定位]]

了解 Lithe 要解决什么问题，以及当前项目的大致能力范围。

### 2. 把项目跑起来

* [[下载与安装]]
* [[本地开发与验证指南]]

如果准备参与开发，建议优先完成本地构建和验证流程。

### 3. 理解代码结构

* [[仓库目录与共享规则]]
* [[模块运行时与插件体系]]

重点理解：

```text
Lithe
├── macOS        SwiftUI / AppKit
├── Windows      React / Tauri
├── Rust Core    跨平台核心能力
├── Plugins      平台插件
└── Shared       Contract / Fixtures
```

### 4. 再深入具体架构

根据自己准备修改的部分选择阅读：

* [[macOS 服务边界]]
* [[Rust Core 结构与注释规范]]
* [[LSP 运行时归属与迁移]]
* [[AI 协作规范与 Skills 体系]]

---

## 🧭 按开发内容找文档


| 我想做什么 | 推荐阅读 |
| --- | --- |
| 第一次了解 Lithe | [[项目速览]] |
| 理解项目为什么这样设计 | [[项目总览与定位]] |
| 本地运行项目 | [[本地开发与验证指南]] |
| 找某个功能代码在哪里 | [[仓库目录与共享规则]] |
| 开发或拆分功能模块 | [[模块运行时与插件体系]] |
| 修改 macOS Service | [[macOS 服务边界]] |
| 修改 Rust Core | [[Rust Core 结构与注释规范]] |
| 修改 LSP / Language Intelligence | [[LSP 运行时归属与迁移]] |
| 使用 AI Agent 参与开发 | [[AI 协作规范与 Skills 体系]] |
| 遇到常见问题 | [[FAQ]] |
---

## 🏗️ 项目架构速览

```text
                     Lithe
                       │
          ┌────────────┴────────────┐
          │                         │
        macOS                    Windows
   SwiftUI / AppKit            React / Tauri
          │                         │
          └────────────┬────────────┘
                       │
                Shared Contracts
                       │
                       ▼
                  Rust Core
             ┌─────────┼─────────┐
             │         │         │
            Git     Project     LSP
             │         │         │
         Execution   Search    Debug
```

基本原则：

> **平台负责 UI 与系统能力，共享 Core 负责可以跨平台复用的确定性行为。**

更完整的目录和依赖边界见 [[仓库目录与共享规则]]。

---

## 📚 常用入口

* [[Lithe GitHub 仓库](https://github.com/1lck/Lithe-IDEA)](https://github.com/1lck/Lithe-IDEA)
* [[README 中文版](https://github.com/1lck/Lithe-IDEA/blob/main/README.zh-CN.md)](https://github.com/1lck/Lithe-IDEA/blob/main/README.zh-CN.md)
* [[Issues](https://github.com/1lck/Lithe-IDEA/issues)](https://github.com/1lck/Lithe-IDEA/issues)
* [[Pull Requests](https://github.com/1lck/Lithe-IDEA/pulls)](https://github.com/1lck/Lithe-IDEA/pulls)

---

## 🤝 参与开发

准备提交代码前，建议至少阅读：

1. [[本地开发与验证指南]]
2. [[仓库目录与共享规则]]
3. 与本次修改相关的架构文档
4. [[AI 协作规范与 Skills 体系]]（如果使用 Agent 辅助开发）

如果文档与当前实现存在差异，请以最新源码为准，并欢迎通过 Issue 或 PR 补充 Wiki。