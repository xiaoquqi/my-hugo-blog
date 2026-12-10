---
title: "Why Orca Has Become My Main AI Development Workspace"
description: "I use native Claude Code and Codex sessions for execution, with Orca bringing task status, diffs, remote environments, and bot coordination into one place."
date: "2026-12-06T08:00:00+08:00"
slug: "why-orca-is-my-ai-development-workspace"
author: "Ray Sun"
categories: ["AI Development in Practice"]
tags: ["Orca", "Claude Code", "Codex", "Agents", "Developer Tools"]
draft: false
---

Lately, Cursor and VS Code have stopped being my main development workspaces. After trying several arrangements, the combination that fits me best is native Claude Code and Codex, managed through Orca.

This is a report on my working habits, not a ranking. What matters to me is having agent execution, remote work, and review close together.

<!-- more -->

## My attention has moved beyond the editor

I see three stages in my own use of coding tools. In 2023 and 2024, AI mostly lived inside a conventional IDE: completions, inline predictions, and a sidebar that generated changes for me to approve. Code remained the center of attention.

During 2025, native agents became more important to me. [Claude Code entered research preview in February](https://www.anthropic.com/news/claude-3-7-sonnet). I increasingly opened the editor to understand and inspect a change, rather than to make every edit myself.

By 2026, I needed a better view of several pieces of work happening at once. Tasks, context, branches, and execution environments were becoming the coordination problem.

## Keep the information needed for judgment together

I first thought of Orca as a multi-terminal workspace designed around agents. The center preserves native terminal interaction. A sidebar makes sessions and their status visible. File and diff views let me inspect the result and connect it to GitHub.

The benefit is less tool-switching when I need to assess a task. Orca's [documentation](https://orca.dev/docs) describes a desktop IDE for multiple coding agents, with separate Git worktrees for task isolation.

Remote development is essential to my setup. Client work happens on my Mac; server work often runs on Linux. I combine SSH, browser integration, port forwarding, and a Remote Orca Server reached through Tailscale to continue work from different computers. Chat UI has also made follow-ups on a phone or tablet more comfortable for me.

That is my configuration. The desktop app does not provide a remote machine or private network on its own.

## Bots offer flexible coordination

[Bots](https://orca.dev/docs/bots) can coordinate the agents I already use. A bot can help manage a client task on the Mac and a server task on Linux, creating worktrees and directing the relevant sessions as needed.

I define the objective, dependencies, and acceptance conditions. I do not want to encode every intermediate call into a rigid diagram.

The same arrangement can support personal-assistant work: scheduled tasks, checks, and reminders. I can reuse existing agent subscriptions, subject to each provider's authorization and usage limits, rather than buy another model service for every assistant role.

## Specify the result and leave room for execution

I have studied projects such as Paperclip and built similar tools myself. In my experiments, reproducing human management hierarchies and fixed workflows for agents did not work as well as I hoped.

Orca suits me because it organizes the environment around how agents work. As their execution improves, I want to spend more effort defining goals, constraints, and evidence of completion, while leaving them room to choose the path.

I still review changes and verify tests. Delegating execution does not delegate accountability. It changes where I apply attention, as I explain in [From Managing Steps to Owning Outcomes](/en/ai/from-process-to-outcomes/).
