---
title: "不用向量化也能做 RAG？从 Dify 到 SourceLens 的按需检索"
description: "从多语言技术支持出发，我们把重心从提前切块和向量化，转向让 Agent 按问题查原文、追版本条件。一个 VMware 兼容性案例说明了差别与验证边界。"
date: "2026-12-07T09:00:00+08:00"
slug: "sourcelens-from-dify-to-on-demand-rag"
author: "老孙正经胡说"
categories: ["企业智能体"]
tags: ["SourceLens", "RAG", "Dify", "Agent", "开源", "知识管理"]
draft: false
---

一个海外客户早上十点，用西班牙语问：“我这个版本支持自动备份吗？”他刚开始工作，我们这边却可能已经是半夜。等我们上班回复，他那边又可能下班了。

这是一个说明跨语言、跨时区支持需求的场景示例，不是一条公开客户记录。我们给自己的出海产品做 AI 技术支持，想解决的就是这样的问题：客户卡住时，能用自己的语言问一句，尽快知道下一步怎么做。

<!-- more -->

## 第一版很快跑起来，文档准备却一直在调

第一版我们用 Dify，模型和知识库接上，问答很快就能运行。真正费时间的是准备和组织文档。

比如怎么开启备份，写在操作手册里；哪个版本支持，却在另一份兼容说明里。只找到操作步骤，AI 就可能教客户寻找一个该版本没有的按钮。语言再流畅，也不能弥补依据缺失。

2025 年初，我们写了 [KB Builder](https://github.com/cloud2ai/kb_builder)，按 Markdown 标题拆文档，再把标题补到小节中。项目[最早提交](https://github.com/cloud2ai/kb_builder/commit/f8bc58422737058063776c7c5616c2680b1e0b22)可以追溯到 1 月 24 日，[补充标题的提交](https://github.com/cloud2ai/kb_builder/commit/a03f98633b8ff0c373936094701e1352a02ae71f)也保留着当时的思路。

这么做，是想让单独召回的“点击启用”仍然带着功能上下文。步骤和限制分开写时，还需要让检索同时找到几处资料。换一套手册，规则又要继续调。这是我们的实践经历，不是说 Dify 或向量检索必然无法解决这些问题。

## 能不能像工程师一样，顺着线索继续查

后来使用 Cursor 查资料，我注意到 Agent 会顺着当前文件里的线索去翻另一份文件。人工技术支持也是如此：看到手册提及兼容条件，就拿客户的版本继续核对。

2026 年 5 月，我们开始把这个思路做成 SourceLens，项目的[首次提交在 5 月 28 日](https://github.com/oneprolabs/sourcelens/commit/7360465d570e798925ca59f00a34595869d0bcd3)。我们把这条实现路线称为 Harness RAG。

它先定位相关文件，再读对应原文；遇到版本、前置条件和跨文档引用，就继续搜索。读哪几段、下一步查什么，由当前问题决定。回答使用的依据，也能回到原文核对。实现中的[关键词、文件匹配和按行读取工具](https://github.com/oneprolabs/sourcelens/blob/6adaaab801ceb817da6b3cac9b3fb8920c1dd1bf/lensnode/lensnode/agent_tools.py)体现了这个过程。

这里说“不用向量化”，特指这条文档检索路径不要求先固定切块、生成嵌入并放入向量数据库。文档仍然要解析、同步、管理版本和权限，Agent 也仍然需要检索工具。

## 一个 VMware 版本问题，要读两份资料

用我们自己的 HyperBDR 手册举例：

> HyperBDR 对 VMware 虚拟硬件版本 4 的虚拟机，能做无代理增量备份吗？

[配置手册](https://github.com/HyperBDR/docs/blob/b5ac8035d82c3564dd1b5f813550935f20d7cb43/src/userguide/dr/configuration/_production-site/vmware.md#L50)说明 HyperBDR 使用 VMware CBT 做增量备份。但这段操作说明没有给出版本 4 的限制。

继续查 [VMware 无代理兼容表](https://github.com/HyperBDR/docs/blob/b5ac8035d82c3564dd1b5f813550935f20d7cb43/src/product-overview/limitations/vmware-agentless.md#L30)，才会看到版本 4 仅支持全量同步。所以针对这个问题，答案应是不能使用无代理增量备份，并附上兼容表的依据。这里的“版本 4”是**虚拟机硬件版本**，不是 ESXi 版本。

需要把验证范围讲清楚：12 月 7 日的核对记录验证了两处原文及关键词搜索、按行读取函数；“只看配置页”是人为限定的对照。完整 Agent 问答当时遇到服务认证 401，尚未完成，不能把它写成已经跑通的端到端演示，也不能据此宣称全面优于 Dify 的向量召回。

## 省掉一类预处理，不等于省掉资料治理

客户助手应该查对外手册和版本说明，内部工程师的助手才可能需要排障笔记。管理员要决定每个助手接什么数据、谁能使用，文档维护者还要保证资料版本与客户实际环境对应。

我的目标是让客户按自己的语言提出问题，系统找到足够的依据，再给出可核对的回答。是否做到，要用自己的问题集和真实文档验证。

[SourceLens 已开源](https://github.com/oneprolabs/sourcelens)。关于企业文档接入和助手配置的完整介绍，可以延伸阅读 9 月的[如何用 Office 文档直接构建企业 AI 知识库](/ai/sourcelens-enterprise-knowledge-base/)。这篇记录的，是我们为什么从预先处理文档，走向按问题检索。
