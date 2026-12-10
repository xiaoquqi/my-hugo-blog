---
title: "RAG Without Embeddings: Our Path from Dify to SourceLens"
description: "A support answer needs the applicable version, not just the right procedure. Our move to on-demand retrieval grew out of that gap—and a VMware example shows what we have actually verified."
date: "2026-12-07T09:00:00+08:00"
slug: "sourcelens-from-dify-to-on-demand-rag"
author: "Ray Sun"
categories: ["Enterprise Agents"]
tags: ["SourceLens", "RAG", "Dify", "Agents", "Open Source", "Knowledge Management"]
draft: false
---

Imagine an overseas customer asking in Spanish at ten in the morning whether their version supports automatic backups. It may be the middle of our night. By the time we reply, their working day may be over.

That is an illustrative support scenario, not a published customer record. It captures why we wanted multilingual technical support for our own products: help customers find the next useful step when they need it.

<!-- more -->

## The first chatbot was quick; preparing the documents was not

We began with Dify. Connecting a model and knowledge base got question-answering running quickly. Preparing the material took much more work.

A manual might explain how to enable a feature while a separate compatibility page says which versions support it. Retrieve only the procedure and the answer can confidently direct someone to a button their version does not have.

In early 2025 we built [KB Builder](https://github.com/cloud2ai/kb_builder) to split Markdown by headings and carry document titles into the resulting sections. Its [first commit dates to January 24](https://github.com/cloud2ai/kb_builder/commit/f8bc58422737058063776c7c5616c2680b1e0b22); a [later title-related change](https://github.com/cloud2ai/kb_builder/commit/a03f98633b8ff0c373936094701e1352a02ae71f) records that work.

We wanted an isolated instruction to retain its context. Cross-document conditions still required retrieval tuning, and new manuals brought new adjustments. That describes our experience, not an inherent inability of Dify or vector retrieval to handle the problem.

## Follow the evidence when the question arrives

Using Cursor, I noticed agents following a clue from one file to another. A support engineer does the same: read the procedure, notice a prerequisite, then verify it against the customer's version.

We began turning that idea into SourceLens in May 2026; the [initial commit is dated May 28](https://github.com/oneprolabs/sourcelens/commit/7360465d570e798925ca59f00a34595869d0bcd3). We call this approach Harness RAG.

The agent locates files, reads relevant passages, and follows version conditions or references with another search. The question determines what to read next. Answers can point back to their evidence. The [search and line-reading tools](https://github.com/oneprolabs/sourcelens/blob/6adaaab801ceb817da6b3cac9b3fb8920c1dd1bf/lensnode/lensnode/agent_tools.py) make that process concrete.

“Without embeddings” describes this retrieval path: it does not require fixed chunks embedded into a vector database beforehand. Parsing, synchronization, document versions, and access controls still need work.

## One VMware question needs two documents

Can HyperBDR perform agentless incremental backups for a VMware VM with virtual hardware version 4?

The [configuration manual](https://github.com/HyperBDR/docs/blob/b5ac8035d82c3564dd1b5f813550935f20d7cb43/src/userguide/dr/configuration/_production-site/vmware.md#L50) explains its use of VMware CBT. The [compatibility table](https://github.com/HyperBDR/docs/blob/b5ac8035d82c3564dd1b5f813550935f20d7cb43/src/product-overview/limitations/vmware-agentless.md#L30) adds the decisive condition: version 4 supports full synchronization only. Here, “version 4” means VM hardware, not the ESXi release.

The verification record from December 7 covers those passages and the keyword-search and line-reading functions. Restricting the first comparison to the configuration page was deliberate. Authentication returned 401 during the full agent test, so an end-to-end answer remains unverified. This is not a completed benchmark showing superior retrieval to Dify.

## Retrieval does not replace document governance

A customer-facing assistant should see public manuals and release information. An internal assistant may also need troubleshooting notes. Administrators must define data access, while document owners keep versions aligned with customer environments.

That is the outcome I want: ask in your own language, receive a useful answer, and inspect the evidence. It needs testing against real documents and questions.

[SourceLens is open source](https://github.com/oneprolabs/sourcelens). For the broader setup, see September's [enterprise knowledge-base article](/en/ai/sourcelens-enterprise-knowledge-base/). This article explains the retrieval problem that led us there.
