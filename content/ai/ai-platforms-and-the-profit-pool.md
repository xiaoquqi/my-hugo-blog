---
title: "AI 时代，谁在吃掉谁的生意？"
description: "从抖音 CLI 的接口边界，到模型公司进入编程、设计与会议市场，合作关系正在变化。我的关注点是数据、执行入口和利润如何重新分配。"
date: "2026-12-07T08:00:00+08:00"
slug: "ai-platforms-and-the-profit-pool"
author: "老孙正经胡说"
categories: ["AI产业观察"]
tags: ["AI", "Agent", "MCP", "商业模式", "产业竞争"]
draft: false
---

我测试抖音 CLI 1.0.10 时，发现部分接口已经无法调用。一个刚开放的能力，为什么这么快就收紧了？

我不能仅凭这个现象判断下线原因，但它让我更关注一个问题：平台把哪些数据和业务能力交给外部 Agent，也是在决定自己未来处在产业链的什么位置。

<!-- more -->

## 数据访问，也是业务边界

这是我的特定版本实测，不代表现在所有版本的能力。抖音的[官方 CLI 使用说明](https://lf3-cdn-tos.draftstatic.com/obj/ies-hotsoon-draft/microapp/86028a46-aa98-44d8-96eb-7b6add11cbe9.html)也明确保留了调整接口范围、字段、频次和下线能力的空间。

作品、点赞、收藏、关注和观看记录，既有用户隐私，也包含理解用户兴趣的上下文。私人聊天更是如此。以微信聊天记录为例，外部 Agent 能否访问，应取决于明确授权和产品边界，而不是因为技术上能读，就应该全部开放。

对平台而言，接口开放还有商业含义：谁能接触需求，谁能调用服务，谁能最终完成一项工作？

## 模型供应商开始进入应用层

Anthropic 在 2025 年 2 月[发布 Claude Code 研究预览](https://www.anthropic.com/news/claude-3-7-sonnet)，从提供模型进一步进入编程工作流。2026 年 4 月，它又[发布 Claude Design](https://www.anthropic.com/news/claude-design-anthropic-labs)，把原型和视觉设计纳入产品范围。到 11 月，[Claude Meetings 开始测试](https://claude.com/resources/articles/claude-meetings)，进入会议里的记录和协作。

这些变化并不证明原有专业软件会消失，却说明上下游的分工已经不再固定。一个原来供你调用的模型，也可能推出处理同类任务的应用。

API、MCP 和 Connector 让 Agent 在授权范围内读取业务信息、调用工具。我想强调一个区别：**获得任务所需的数据访问，不等于获得用这些数据训练模型的许可。**

但即使不涉及训练，模型在一次任务里读到上下文、调动工具，也可能完成过去必须在专业软件中完成的工作。这已经足以改变用户从哪里开始，以及为哪一部分付费。

## 产品仍然增长，利润预期也可能改变

2026 年 2 月，Anthropic 用[COBOL 现代化](https://claude.com/resources/articles/how-ai-helps-break-cost-barrier-cobol-modernization)说明 Agent 如何参与旧系统的探索和分析。这里不能直接推导出迁移、安全和运行责任都被自动解决了。

同样，设计领域的竞争加剧，也不等于 Figma 已经没有生意。它的[2026 年第三季度财报](https://investor.figma.com/news-events/news/news-details/2026/Figma-Announces-Third-Quarter-2026-Financial-Results/)显示，收入同比增长 43%。

我更关注未来利润的归属，而不是拿某天的股价波动来证明某个产品必然胜出。今天的收入增长，与市场担心未来议价权下降，可以同时存在。

## 基础设施、模型和应用正在重新组合

Cursor 在 2026 年 8 月[确认被 SpaceX 收购](https://prod.cursor.com/blog/joining-spacex)。OpenAI 后续的[官方说明](https://openai.com/index/our-decision-on-cursor-following-its-acquisition-by-spacex/)又记录了 Grok Build 这一名称，以及 12 月 2 日达成的新模型供应安排。

因此，不能把一次合作变化写成供应关系永远中断。恰恰相反，算力、模型、应用会竞争，也会重新合作。

这让我想到 Windows 与 IE 的历史：分发入口能改变应用竞争，微软也因此经历了[著名的反垄断诉讼](https://www.justice.gov/archive/atr/public/press_releases/1998/1764.htm)。这是关于产业位置的类比，不是对今天企业行为的法律定性。

我的判断是，专业软件仍然可以凭借领域能力、可靠交付和客户信任创造价值，但不能只把模型当成一个永远不会进入自己市场的零部件。

接入 Agent，可能获得新的用户，也可能让出一部分入口。基础能力决定能不能参与，产业链位置影响最后能留下多少利润。关于用户入口本身的变化，可以继续读[当用户先问 AI，App 还是入口吗](/ai/when-users-ask-ai-first/)。
