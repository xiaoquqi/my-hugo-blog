---
title: "From Managing Steps to Owning Outcomes"
description: "As coding agents take on longer implementation and testing loops, I am spending more time defining business goals, judging results, and reconsidering what interfaces should do."
date: "2026-11-27T08:00:00+08:00"
slug: "from-process-to-outcomes"
author: "Ray Sun"
categories: ["AI Development in Practice"]
tags: ["AI", "Agents", "AI Coding", "Product Thinking"]
draft: false
---

I remember my first day with ChatGPT unusually well. It was late 2022, and I had just caught COVID. I felt terrible, but I was excited enough to give my team a presentation at three that afternoon.

What amazed me then was that a machine could answer questions this way. Four years later, a different question shapes my work: when AI can carry a task through, how much of the process should I still manage by hand?

<!-- more -->

## The implementation loop is getting longer

In 2023, AI-assisted coding meant copying code from a chat window into an editor, running it, and pasting errors back. I supplied the continuity between each step.

I started paying for Cursor in April 2024. Completion, edits across files, and eventually agent workflows reduced that friction. Still, I was usually directing the sequence while AI helped me execute it faster.

The change became much more noticeable in the second half of 2025 and through 2026. On many of our routine development tasks, an agent can now write code, run tests, inspect a failure, and make a correction without my coordinating every transition.

That is an observation from my projects, not a claim that agents have stopped making mistakes. What matters is that they can sustain a longer execution-and-checking loop. I no longer have to be the messenger at every turn.

## Working code can solve the wrong problem

A passing test does not establish that we understood the customer. The test may omit the very condition that matters to the business.

As a CTO, I increasingly spend my time on questions upstream of implementation. Who needs this? What should improve when they use it? Why is that improvement worth pursuing? What evidence would convince us that we delivered it?

Our team's working methods have shifted accordingly. We prescribe fewer implementation details and spend more time understanding the business, defining requirements, and assessing the outcome. Engineering standards still matter; the center of human attention is moving.

A wrong goal implemented quickly is an efficient way to create rework.

## Interfaces need a different job

The same reasoning changes how I think about products. We used to design menus, forms, and workflows that helped users carry out a task. Often, customers first had to learn the software's own vocabulary.

If an agent can perform much of that work, making a person repeat the steps deserves scrutiny. I want an interface to show what happened, why the result is credible, and where a human decision is required. The interface still matters, but its value comes increasingly from helping someone understand and control an outcome.

My tools, my team's organization, and my product thinking are moving together: define the result clearly, then organize execution around it.

That puts more weight on deciding what to do and why. It also raises the question I explore in [Why the Same AI Produces Such Different Results](/en/ai/same-ai-different-results/).
