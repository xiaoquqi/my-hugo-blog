---
title: "Give AI the Work, Keep Time for Thinking: Five Practical Habits"
description: "Working with colleagues outside engineering, I found five habits that matter more than prompt tricks: choose an execution mode, specify the outcome, learn from past work, demand evidence, and reuse the method."
date: "2026-12-09T08:00:00+08:00"
slug: "give-ai-the-work-keep-time-to-think"
author: "Ray Sun"
categories: ["AI at Work"]
tags: ["AI", "Agents", "Office Automation", "Prompting", "Work Practices"]
draft: false
---

I recently trained several colleagues in marketing, HR, and other non-engineering roles. We worked on their actual tasks rather than memorizing prompt templates.

Five habits stood out. Together, they move repetitive execution to an agent while keeping definition, judgment, and verification with the person who understands the work.

<!-- more -->

## 1. Choose a setup that can do the task

Advice in a chat and an agent that reads the source material, updates a file, and checks its work are different arrangements. I start by asking whether the tool can access the required information and produce an inspectable deliverable.

For colleagues in China, WorkBuddy is one option I recommend trying. In the interface I used, Work handles office tasks and Code handles development. DeepSeek V4.1 Flash is a reasonable starting choice for my workflow; its [official update notes](https://api-docs.deepseek.com/updates/) mention optimizations for WorkBuddy and other frameworks.

With Claude, I consider Cowork and [Sonnet 5.5](https://www.anthropic.com/claude-sonnet-5-5). My current OpenAI preference is Codex with GPT-6.2 Sol, which is also available in [ChatGPT Work](https://learn.chatgpt.com/docs/whats-new/gpt-62-astra-sol). The underlying capability matters more than a rule insisting on one product label. Availability, interfaces, and model choices will change.

## 2. Assign an outcome, sources, and acceptance conditions

Think of assigning work to a colleague. Explain what you need and where to find the evidence; avoid prescribing every click.

For example, here is an anonymized payroll task:

> Fill the attendance fields in this month's payroll workbook. Use the Attendance Confirmation module in Feishu HR for the three company entities. Infer the conventions from earlier workbooks and follow this month's format. Reconcile against the original attendance reports and historical records. Explain how you checked correctness, and list missing or conflicting information separately.

Let the agent plan the execution. Correct its understanding as necessary. A clear result and acceptance conditions make those corrections easier to assess.

## 3. Derive rules from previous deliverables

I call this reverse prompting: give the agent completed examples, ask it to infer the rules, then review those rules with someone who knows the business.

Our order-tracking records draw on emails, purchase orders, and invoices. Rather than specify every field from scratch, we can ask:

> Study the historical records and propose the meaning, conventions, and source for each field. Review the past month's emails and attachments for new or changed orders. Prepare one sample entry with evidence for each field. Flag ambiguity and wait for approval of the rules before processing the batch.

Historical work can contain mistakes. Matching its format does not prove the inferred rules are right. The sample and source check are essential.

## 4. Try to break the conclusion

Quality assurance looks for failure cases. Business users can apply the same habit to an agent's output.

Suppose a customer owes $1,000 and $800 arrives. Is the $200 difference necessarily tax? It could involve bank charges, currency conversion, a partial payment, or a mismatched record. This is an illustrative example, not a classification rule.

Ask for the original payment record and supporting documents. Compare explanations against the evidence. If the evidence is missing, keep the item unresolved instead of making the table look artificially complete.

Domain knowledge tells us what to question. Evidence tells us whether the answer holds.

## 5. Invest in a method you can reuse

Teaching an agent may take twenty minutes for a task I could do in two. The relevant question is how often that task recurs and how many colleagues repeat it.

Keep the useful examples, rules, source references, and verification steps. Share them internally so one person's experiment becomes something the team can reuse.

I want an assistant that gradually takes repetitive work off my hands. The time saved should go into understanding the problem and making better decisions—the same shift I describe in [From Managing Steps to Owning Outcomes](/en/ai/from-process-to-outcomes/).
