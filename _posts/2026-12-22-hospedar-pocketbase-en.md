---
layout: post
title: "Hosting APIs"
date: 2026-12-22
image: '/assets/img/'
permalink: /en/blog/hosting-apis
lang: en
translation_key: /blog/hospedar-pocketbase
translation_url: /blog/hospedar-pocketbase
description: How to build your web app for free today (Part 2)
---
# How to Host Your Own System for Free (Part 2)

Ever since I started messing around with Excel in my teens and realized the power of VBA for building systems, I’ve always looked for the best way to create personal tools. In fact, I have a financial spreadsheet that I’ve been using **since 2013** to track all my monthly expenses. Of course, it’s not the exact same file—it has evolved over time, and today it lives in Google Sheets, doing the basics well and adapting to my routine.

Earlier this year, I built a system for my wife using the following *stack*:

* **Frontend:** Svelte + Astro
* **Backend:** PocketBase with integrated SQLite

It’s been working great for her: new features have been added and a few bugs fixed, all with the help of AI. To be completely honest, it was all done in **VS Code** using **Copilot** (free tier) and **Antigravity** occasionally.

## Migrating from a Home Server to Fly.io

I originally hosted PocketBase on my *home server*, as mentioned in Part 1, but my old laptop started having some cooling fan issues, so I began decommissioning it. While looking for another place to host it, I ended up choosing **Fly.io**, taking advantage of their **$5/month free tier**.

I installed the Fly CLI on WSL2, deployed the `Dockerfile`, and that was it.

> Since Fly.io runs on **Firecracker**, cold boots happen almost instantaneously, which keeps costs way down. To give you an idea, out of the $5 free tier, I spent about **$0.22** this month with **3 machines running**.

---

## Conclusion and Predictions

Here’s my take: building a simple system with a well-defined scope is a solved problem—the value now lies in **support**. Adding new features to existing systems, on the other hand, still requires a **systemic vision**. That vision depends increasingly on stakeholder needs and less on the technical limitations of developers.

On the technical side, I see real value in the practices that keep these new systems running smoothly:

1. **Reliability**
2. **Security**
3. **Operational excellence**

I’m really just echoing what AWS was already advocating way back in the early days of the cloud with the [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/definitions.html).

The real challenge is balancing this with the flood of new features built with AI assistance. System complexity will inevitably grow as we add them, creating more **cognitive debt** due to the sheer speed at which the underlying code is generated.

Finally, after land, water, electricity, and the internet, AI is the newest layer of infrastructure. What are we going to build on top of it? Time will tell.

---

### References
* [Orchestrating Agents (Blog)](https://www.gawiga.com/en/blog/orchestrating-agents)
* [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/definitions.html)
