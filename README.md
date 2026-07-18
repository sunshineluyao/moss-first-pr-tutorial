# 第一次为 Moss 提交 Pull Request：从 Issue 到 Review 的新手实战教程

## 1. 教程简介

本教程面向第一次参与 GitHub 开源协作的开发者，将以一次真实的 Moss Documentation Contribution 为例，介绍如何完成：

> **阅读项目 → 提出 Issue → Fork → 创建 Branch → 修改文档 → Commit → Pull Request → Review → 修改**

完成本教程后，你将了解如何为 Moss 选择一项范围清晰的贡献，并在 GitHub 上留下公开、真实、可验证的 Proof of Work。

---

## 2. Moss 是什么？

Moss 是一个面向 AI Agent 的 Monad 链上交互框架。它将协议交互组织为：

```text
discover → load → action → simulate
```

Agent 可以发现协议操作、读取参数要求、构建未签名交易，并在签名前模拟交易结果。Moss 只构建和验证未签名交易，不会代替用户签名或发送交易。

Moss 当前属于未经审计的 Alpha 软件，不应与生产资金一起使用。

---

## 3. 本教程使用的真实案例

本教程使用以下真实开源贡献作为案例：

### GitHub Issue

**[docs] Add a post-simulation intent-alignment checklist**

https://github.com/nishuzumi/moss/issues/97

### Pull Request

**Docs/intent alignment checklist**

https://github.com/nishuzumi/moss/pull/99

### Contribution Branch

https://github.com/sunshineluyao/moss/tree/docs/intent-alignment-checklist

这次贡献为 Moss 的中英文 Getting Started 文档增加了一份模拟后用户意图核查清单。

---

## 4. 开始前需要准备什么？

### GitHub 账户

注册并登录 GitHub：

https://github.com/

### 基础知识

建议了解：

* GitHub Repository；
* Issue；
* Fork；
* Branch；
* Commit；
* Pull Request；
* Markdown。

### 本地运行 Moss的可选环境

若需要在本地安装和测试 Moss，当前官方要求包括：

* Node.js 22 或更高版本；
* pnpm 11；
* Git；
* 基础命令行能力。

仅完成文档型贡献时，也可以先通过 GitHub 网页编辑器完成修改。

---

## 5. 第一步：阅读项目入口文件

打开 Moss Repository：

https://github.com/nishuzumi/moss

建议按以下顺序阅读：

1. `README.md`
2. `README.zh-CN.md`
3. `docs/getting-started.md`
4. `CONTRIBUTING.md`
5. `CONTEXT.md`
6. 与目标贡献相关的 Issues 和 Pull Requests

阅读 README 时，重点回答：

* 项目为什么存在？
* 它解决什么问题？
* 项目的主要工作流是什么？
* 当前支持什么功能？
* 项目有哪些安全限制？
* 新贡献者应该从哪里开始？

---

## 6. 第二步：选择一个小而真实的问题

第一次贡献不需要修改复杂的核心代码。

适合新手的方向包括：

* 修正文档错误；
* 补充中文说明；
* 改进 README；
* 增加 FAQ；
* 编写 Tutorial；
* 优化 Example；
* 补充错误处理说明；
* 改进开发者体验。

Moss 的贡献指南明确接受：

* Protocol Package 和新 Capability 或 Query；
* 可运行的 Tutorial、Example 和 Documentation；
* Bug Fix、安全检查和范围集中的核心改进。

本案例选择的问题是：

> 模拟中没有 Warning，并不自动说明结果符合用户原始意图；新开发者需要一份更清晰的模拟后核查清单。

---

## 7. 第三步：搜索已有 Issue 和 PR

提交新问题前，应搜索是否已经有人提出或解决了相同问题。

进入 Moss 的 Issues 页面：

https://github.com/nishuzumi/moss/issues

搜索关键词，例如：

```text
intent alignment
simulation checklist
documentation
getting started
warning
```

然后检查 Pull Requests：

https://github.com/nishuzumi/moss/pulls

搜索的目的包括：

* 避免重复 Issue；
* 避免重复 Pull Request；
* 了解 Maintainer 的术语；
* 参考其他贡献者的写法；
* 判断任务是否仍然需要完成。

---

## 8. 第四步：提交 GitHub Issue

点击：

```text
Issues → New issue
```

一个清晰的 Issue 通常包括：

### Problem

说明当前存在什么问题。

### Proposed Change

说明建议如何解决。

### Scope

说明本次修改包括什么，以及不包括什么。

### Expected Value

说明这项改变可以帮助哪些用户。

本案例的 Issue：

https://github.com/nishuzumi/moss/issues/97

Issue 标题：

```text
[docs] Add a post-simulation intent-alignment checklist
```

Issue 的价值是先公开解释：

> 为什么项目需要这个改变？

---

## 9. 第五步：Fork Repository

因为普通贡献者不能直接修改上游仓库，需要先创建 Fork。

打开：

https://github.com/nishuzumi/moss

点击右上角：

```text
Fork
```

选择自己的 GitHub 账户并创建 Fork。

本案例的 Fork：

https://github.com/sunshineluyao/moss

Fork 是上游项目在个人账户中的副本，贡献者可以在自己的 Fork 中创建 Branch 和修改文件。

---

## 10. 第六步：创建独立 Branch

不要直接在 `main` 上开发。

在 Fork 中打开 Branch 菜单，创建：

```text
docs/intent-alignment-checklist
```

本案例的 Branch：

https://github.com/sunshineluyao/moss/tree/docs/intent-alignment-checklist

Branch 名称最好体现：

* 修改类型；
* 修改内容；
* 范围。

常见形式包括：

```text
docs/add-beginner-tutorial
fix/readme-link
feat/new-protocol-adapter
example/agent-demo
```

Moss 的贡献规则要求从 `main` 创建 Branch，并在 PR 中解释修改动机、行为、Package 边界和验证证据。

---

## 11. 第七步：修改 Documentation

本案例修改了：

```text
docs/getting-started.md
docs/getting-started.zh-CN.md
```

英文修改：

https://github.com/sunshineluyao/moss/blob/docs/intent-alignment-checklist/docs/getting-started.md

中文修改：

https://github.com/sunshineluyao/moss/blob/docs/intent-alignment-checklist/docs/getting-started.zh-CN.md

修改时应注意：

* 保持原文的术语；
* 不修改自己尚未理解的技术结论；
* 中英文版本保持一致；
* Markdown 列表正确换行；
* 代码词汇使用反引号；
* 不加入与当前贡献无关的修改；
* 不把计划内容写成已经完成的功能。

---

## 12. 第八步：提交 Commit

完成一组相关修改后，创建 Commit。

Commit message 应简短、明确，例如：

```text
docs: add post-simulation intent checklist
```

中文版本的独立修改也可以使用：

```text
docs: add Chinese intent-alignment checklist
```

本案例的 Commit History：

https://github.com/sunshineluyao/moss/commits/docs/intent-alignment-checklist

好的 Commit 应当：

* 只包含相关修改；
* 使用清晰的 message；
* 方便 Reviewer 理解修改历史；
* 不混入无关格式调整。

---

## 13. 第九步：创建 Pull Request

在个人 Fork 中点击：

```text
Compare & pull request
```

检查 PR 方向：

```text
base repository: nishuzumi/moss
base branch: main

head repository: 你的用户名/moss
compare branch: 你的贡献分支
```

本案例的 Pull Request：

https://github.com/nishuzumi/moss/pull/99

PR 正文建议包括：

### What and Why

解释修改了什么，以及为什么修改。

### Changes

列出具体文件和内容。

### Scope

说明是否只修改文档，是否影响 Runtime 或 Protocol。

### Verification

列出已经真实完成的检查。

### Related Issue

使用：

```text
Closes #97
```

把 PR 与 Issue 关联起来。

---

## 14. 第十步：检查 Files Changed

进入：

https://github.com/nishuzumi/moss/pull/99/files

逐项检查：

* 是否只修改了预期文件；
* 是否有多余空格；
* Markdown 是否正确渲染；
* 是否存在过长的一行；
* 中英文是否一致；
* 是否误删了原内容；
* 是否包含敏感信息。

不要提交：

* 私钥；
* 助记词；
* API Key；
* Token；
* 个人敏感信息。

---

## 15. 第十一步：接受 Review

创建 PR 并不代表贡献已经完成。Reviewer 可能提出：

* Markdown 格式问题；
* 技术表述不准确；
* 内容与项目架构不一致；
* 缺少测试；
* 修改范围过大；
* 术语使用不规范。

本案例收到的 Review 包括：

* 中文 Markdown 需要恢复列表结构；
* `protocol` 不应被假设存在于每个 Outcome 中；
* Slippage 和 Deadline 等限制需要同时核查 Capability 参数；
* Receipt、Outcome 和交易保护需要分别理解。

Review 不是对贡献者的否定，而是开源协作提高质量的核心机制。

---

## 16. 第十二步：根据 Review 修改

不要为了回应 Review 创建一个新的 PR。

继续在原来的 Branch 中修改文件，并提交新的 Commit：

```text
docs: address review feedback
```

新的 Commit 会自动出现在原 PR 中。

回应 Reviewer 时，可以写：

```text
Thank you for the review. I have updated the relevant section in the latest
commit.
```

只有在确实完成修改后，才说明问题已经解决。

---

## 17. 第十三步：运行项目检查

Moss 当前的主要开发检查包括：

```bash
pnpm install
pnpm build
pnpm typecheck
pnpm lint
pnpm test
```

无法连接 Monad 主网时，可使用：

```bash
pnpm test:offline
```

Moss 要求先运行 Build，再运行 Typecheck，因为跨 Package 类型检查依赖构建产物。

如果只完成文档贡献，也应至少检查：

* Markdown Preview；
* 链接；
* 文件差异；
* 中英文术语；
* 修改文件范围。

没有运行的检查不要标记为已完成。

---

## 18. 第十四步：留下 Proof of Work

一次完整的开源贡献可以通过以下链接证明：

### GitHub Issue

https://github.com/nishuzumi/moss/issues/97

### Pull Request

https://github.com/nishuzumi/moss/pull/99

### Files Changed

https://github.com/nishuzumi/moss/pull/99/files

### Commit History

https://github.com/sunshineluyao/moss/commits/docs/intent-alignment-checklist

### Contribution Branch

https://github.com/sunshineluyao/moss/tree/docs/intent-alignment-checklist

即使 PR 尚未被 Merge，只要 Issue、Commit、PR 和 Review 都是真实公开的，它仍然是一份有效的 Proof of Work。

---

## 19. 常见问题

### PR 必须被 Merge 吗？

不一定。

对新手而言，能够完成 Issue、Fork、Branch、Commit、PR 和 Review，已经证明参与了真实开源协作。是否合并由 Maintainer 根据项目标准决定。

### 第一次贡献一定要写代码吗？

不一定。

Documentation、Tutorial、FAQ、Example、测试和开发者体验改进都是有价值的贡献。

### 可以使用 AI 写教程或代码吗？

可以使用 AI 辅助：

* 整理结构；
* 解释代码；
* 检查语法；
* 改进表达；
* 生成初步检查清单。

但贡献者必须亲自：

* 阅读官方文档；
* 核查技术事实；
* 运行测试；
* 判断修改是否真实；
* 回应 Review；
* 对最终贡献负责。

### 可以使用真实资金测试 Moss 吗？

不建议。

Moss 当前是未经审计的 Alpha 软件，官方明确要求不要使用生产资金。示例主要构建和模拟未签名交易，不需要提供私钥或有余额的账户。

---

## 20. 总结

通过 Moss 的第一次 Pull Request 实践，我理解了开源协作不是简单上传一个文件，而是一个公开、可审查和持续迭代的过程：

> **Issue 解释为什么需要改变，Commit 记录改变了什么，Pull Request 请求社区审查，Review 帮助贡献者提高质量。**

第一次贡献不需要很大。选择一个真实、范围清晰并且可以完成的问题，比设计一个过于宏大的功能更加重要。

当问题、修改、Commit、PR 和 Review 都能够被公开验证时，它们就构成了一份真正属于贡献者自己的 Proof of Work。

---

## 参考链接

### Moss Repository

https://github.com/nishuzumi/moss

### Moss README

https://github.com/nishuzumi/moss/blob/main/README.md

### Getting Started

https://github.com/nishuzumi/moss/blob/main/docs/getting-started.md

### Contributing Guide

https://github.com/nishuzumi/moss/blob/main/CONTRIBUTING.md

### Issue #97

https://github.com/nishuzumi/moss/issues/97

### Pull Request #99

https://github.com/nishuzumi/moss/pull/99
