---
title: "Not Every Software Engineer Is Suited to FDE Work"
description: "A customer asks for a dashboard, but may need an early-warning system. Forward-deployed work demands discovery, communication, and responsibility beyond working code."
date: "2026-12-01T08:00:00+08:00"
slug: "not-every-engineer-is-an-fde"
author: "Ray Sun"
categories: ["AI Engineering and Delivery"]
tags: ["FDE", "Enterprise AI", "Requirements", "Software Engineering"]
draft: false
---

The Forward Deployed Engineer, or FDE, is closely associated with Palantir's approach to working with customers. Its [role description](https://jobs.lever.co/palantir/7ea66860-ae93-4139-9388-b7284cb33f37) emphasizes understanding difficult customer problems and building practical solutions around them.

That work appeals to me. It also asks for capabilities that not every software engineer has developed. A course or certification cannot replace them.

<!-- more -->

## A technical explanation may miss the question

Many engineers are used to solving problems someone else has already defined. At a customer site, defining the problem is often a substantial part of the job.

A customer wants to lower an operating cost. The engineer responds with an explanation of databases and architecture. The explanation can be technically excellent and still leave the business question unanswered.

I look for two communication skills: listening and asking. Listening means understanding why the customer describes the situation in that particular way. Asking means using the answer to choose the next useful question, rather than working through a fixed technical checklist.

## Start with the decision behind the dashboard

Consider an illustrative request: “We need a management dashboard.” It is tempting to jump into metrics, charts, and queries. I would first ask who will read it, how often, and what they intend to do after reading it.

A business owner tracking revenue, profit, receivables, and inventory may actually be worried about falling sales, stock that is not moving, or a customer whose payments are overdue.

The appropriate outcome might be business analysis and exception alerts. It might also be a simple report. The point is to understand the decision before choosing the system's complexity.

The requested artifact gives us a starting point for discovery. It does not necessarily define the entire requirement.

## Delivery continues after the code runs

No engineer can personally work in every industry. We can, however, study other people's solutions deeply: why a design works, which business conditions it assumes, and where it would fail in a different organization.

Then we need the engineering ability to deliver it. How will the software be deployed? Who will monitor it? How will it recover after an incident? Can a backup actually be restored? Who will maintain and upgrade the system?

Customers need something that keeps working in their environment. Running code is only part of that commitment.

My view is that FDE work combines business understanding, communication, and software engineering. AI can accelerate implementation. It does not assume our responsibility for the customer's outcome.

The next article covers [how engineers can develop these skills](/en/ai/how-engineers-grow-into-fdes/). I also examine the commercial and organizational tensions in [whether FDE becomes another form of outsourcing in China](/en/ai/fde-china-outsourcing/).
