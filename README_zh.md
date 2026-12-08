# Claude Code 源码解析

**从51万行泄露代码中，拆解Anthropic的AI工程决策**

> 橙皮书系列 | 2026年4月 | 花叔 著

> 📖 **在线网页版阅读（支持目录跳转、章节检索与移动端排版）**：[在 huasheng.ai 免费阅读全书 →](https://www.huasheng.ai/orange-books/source-code/?utm_source=github&utm_medium=readme&utm_campaign=claude-code-source-analysis-orange-book)

<p align="center">
  <img src="screenshots/cover-zh.png" alt="Claude Code 源码解析 - 中文封面" width="400">
</p>

## 关于这本书

2026年3月31日，Anthropic不小心把Claude Code的全部源码打包进了npm发布包。1902个TypeScript文件，51万行代码，所有设计决策一览无余。

这本书不是源码阅读笔记。它拆解的是Claude Code背后的**设计决策** -- 目前最成熟的AI编程工具之一。搜索为什么用grep不用向量数据库？记忆系统为什么只记偏好不记代码？Auto模式背后为什么跑着第二个AI做安全审查？为什么选Bun不选Node.js？

每个选择背后都有理由。这些理由比代码本身更有价值，因为它们是可迁移的。

## 下载

| 版本 | 文件 | 页数 |
|------|------|------|
| 中文版 | [Claude-Code-Source-Analysis-zh-v260411.pdf](Claude-Code-Source-Analysis-zh-v260411.pdf) | ~80页 |
| English | [Claude-Code-Source-Code-Analysis-v260411.pdf](Claude-Code-Source-Code-Analysis-v260411.pdf) | ~80 |

> 💡 PDF 文件建议下载后阅读，体验更佳。GitHub 在线预览可能无法完整渲染。

## 目录

### Part I -- 全景
- **第1章** 一个价值数十亿美元的设计蓝图
- **第2章** 架构全景：Harness的骨架

### Part II -- 核心系统
- **第3章** System Prompt工程
- **第4章** 工具系统：4个原语，59个工具
- **第5章** 权限系统：信任是设计出来的
- **第6章** 记忆系统：只记偏好，不记代码
- **第7章** 上下文管理：长对话的生存术
- **第8章** 搜索：为什么grep打败了RAG

### Part III -- 高级架构
- **第9章** 多Agent架构：像公司一样运转
- **第10章** Feature Flags里的未来
- **第11章** 两个Claude Code

### Part IV -- 方法论
- **第12章** Harness Engineering方法论

## 核心洞察

- **60/40法则**：Claude Code好用，60%靠模型能力，40%靠harness工程
- **grep > RAG**：51万行代码，零向量数据库 -- 因为LLM够聪明
- **记住偏好，忘记代码**：记忆存变化慢的东西，搜索获取变化快的东西
- **四层权限流水线**：规则匹配 -> 低风险跳过 -> 白名单 -> ML分类器
- **9段式结构化压缩**：不是让AI随便总结，而是严格的模板规定必须保留什么
- **简单组件 + 聪明大脑**：文件通信、纯文本记忆、grep搜索 -- 每个组件都很简单，但组合起来超越复杂方案

## 关于作者

**花叔** -- AI Native Coder，独立开发者，AI自媒体博主，30万+粉丝

代表作：小猫补光灯（AppStore付费榜Top1）、《一本书玩转DeepSeek》

### 联系方式

- X/Twitter: [@AlchainHust](https://x.com/AlchainHust)
- YouTube: [@Alchain](https://www.youtube.com/@Alchain)
- B站: [花叔](https://space.bilibili.com/14097567/)
- 公众号: 花叔
- 官网: [huasheng.ai](https://www.huasheng.ai/)

## 橙皮书系列

本书是「AI编程橙皮书」系列之一：

1. 《Claude Code 从入门到精通》-- 怎么用这个工具
2. 《Claude Code 源码解析》-- 它是怎么造的（本书）
3. 《Harness Engineering》-- 方法论
4. 《Agent Skills》-- 扩展AI的能力边界
5. 《OpenClaw》-- 养一只你自己的AI
6. 《Polymarket 指南》-- 预测市场

## 免责声明

本书基于2026年3月Claude Code v2.1.88源码泄露事件中公开的TypeScript源码分析编写。分析对象为客户端工具代码，不涉及模型权重、训练数据或用户信息。

## 📚 在线阅读（WorkBuddy）

本书已同步到 WorkBuddy 资料库：每章一个网页，也可以直接把链接丢给你的 Agent 当上下文。

https://www.workbuddy.cn/space/d/XFmwjvAbcxmujlmXdftvlK

全部橙皮书入口：https://www.workbuddy.cn/space/d/YcllWXknAUoMk6lFSWdfbI

**花叔的其他作品**：[Bird Album 鸟类图鉴](https://birdalbum.com/zh/?utm_source=github&utm_medium=readme&utm_campaign=footer-claude-code-source-analysis-orange-book)，世界上每一种鸟一张插画 · [Sea Album 海洋生物图鉴](https://seaalbum.com/zh/?utm_source=github&utm_medium=readme&utm_campaign=footer-claude-code-source-analysis-orange-book)，按颜色和类别认海洋生物 · [全部作品](https://www.huasheng.ai/works/?utm_source=github&utm_medium=readme&utm_campaign=footer-claude-code-source-analysis-orange-book)
