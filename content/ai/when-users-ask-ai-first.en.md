---
title: "When Users Ask AI First, Is the App Still the Entry Point?"
description: "Assistants can hear the request before a customer chooses an app. Products then need to earn the service call and provide the right interface when a person needs to decide."
date: "2026-12-10T09:00:00+08:00"
slug: "when-users-ask-ai-first"
author: "Ray Sun"
categories: ["AI Products and Business"]
tags: ["AI", "Agents", "Product Design", "Distribution", "Generative Interfaces"]
draft: false
---

Suppose I need a hotel in Paris with parking. I used to open Booking.com, enter dates and guests, then find the relevant filter. I can now begin by describing the need to ChatGPT and have Booking.com results appear in the conversation.

[OpenAI's apps announcement](https://openai.com/index/introducing-apps-in-chatgpt/) demonstrates this kind of integration. I am discussing search inside a conversation, not claiming to have tested an end-to-end hotel payment flow.

<!-- more -->

## The request can come before the app choice

Traditionally, I picked an app and then expressed my need through its controls. An assistant allows another sequence: explain what I want, then choose a service.

For Booking.com, that can be a new acquisition channel. But the customer's next hotel search may begin with ChatGPT again. Receiving a transaction does not necessarily mean owning the next starting point.

Alibaba described a similar direction in its [January 2026 announcement](https://www.alibabagroup.com/en-US/document-1948497434959151104): Qwen integrates services including Fliggy for travel planning and booking. A family request for a seaside hotel with children's facilities in Sanya is an illustrative use case, not my verification of every filter or booking step.

The shift concerns who first understands the intent and presents the available services.

## Specialized service and distribution are different assets

I might build a travel-budget app in a few days. If an assistant already calculates the budget in a conversation, a user may never need to discover that app.

Booking a hotel is different. Someone must provide live availability, prices, order handling, and support. Those capabilities still matter. The party hearing the request first, however, can influence which supplier gets the opportunity.

Anything [announced the withdrawal of its app-building and hosting services](https://www.anything.com/docs/closure) in December 2026. It has not publicly explained why, so I cannot attribute that decision to changing AI distribution. It nevertheless brings a useful distinction into focus: building an app and getting discovered are separate problems.

I discuss the business questions in [the companion Anything article](/en/ai/anything-closure-building-is-not-a-business/). Here I want to consider the design implications.

## Remove repetitive steps, preserve human decisions

My provocative criticism of UI and UX was aimed at repetitive manual operation: learning where every app hides a filter, re-entering the same criteria, and copying information between screens.

An agent can invoke a service or, where supported and authorized, operate an existing site. [ChatGPT agent's announcement](https://openai.com/index/introducing-chatgpt-agent/) gives examples of browser-based work. That is not a guarantee for every website or task.

Yet I still want to see the hotel before choosing. Location calls for a map; alternatives call for a clear comparison. Before payment, I need the amount, cancellation terms, and recipient, with a meaningful chance to confirm.

Those are design requirements I would apply. I am not describing verified features of the hotel-search example.

## Generate the interface around the decision

Google's [Dynamic View experiment in Gemini](https://blog.google/products-and-platforms/products/gemini/gemini-3-gemini-app/) explores generating interactive interfaces from a prompt. That suggests an interface can appear around the decision at hand rather than requiring a fixed sequence of screens.

Designers still need to make information complete, options comparable, consequences understandable, and corrections possible.

When considering a new product, I now assume the user has already told an assistant what they want. I then ask: why would the agent find and choose my service? And when the human needs to decide, what should I show them?

Those questions influence both where I put the product's value and when I put an interface in front of the user.
