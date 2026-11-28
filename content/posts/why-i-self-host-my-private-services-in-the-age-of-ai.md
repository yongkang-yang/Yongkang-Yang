---
title: "Why I Self-Host My Most Private Services in the Age of AI"
date: 2026-11-28T15:05:00+01:00
author: Yongkang Yang
description: "Personal data is becoming the real foundation of useful AI. Here is why I moved my most sensitive workflows—finance, passwords, tasks, mail, and reading—onto my own cloud server."
tags:
  - AI
  - self-hosting
  - privacy
  - OpenClaw
  - productivity
  - infrastructure
categories:
  - Technology
draft: false
---

For most of the past decade, personal data lived in disconnected silos. My bank transactions sat in banking apps, my passwords in Apple's ecosystem, my tasks in a SaaS project tracker, my reading in algorithm-driven feeds, my running logs in a sports watch app, and my emails across several inboxes. Each tool worked well enough on its own, so I rarely thought about who held the data or how those pieces fit together.

AI changes that equation completely.

Once you start working with personal AI agents—not just chatbots in a browser tab, but agents that read your schedule, track your projects, monitor your reading, and summarize your week—**your personal data stops being passive archives and becomes live context**. The more cleanly your data can be connected, the more genuinely personal and useful the assistant becomes. An agent that can cross-reference your calendar, your training load, your pending tasks, and your recent spending is in a different league from one that starts every conversation from zero.

## The Privacy Trade-Off Nobody Can Ignore

That connectivity, however, comes with an obvious catch: **the most valuable personal context is also the most sensitive**.

Financial statements, passwords, private emails, daily task lists, and health metrics are not things I want scattered across half a dozen third-party SaaS APIs—or fed indiscriminately into external platforms whose data retention policies I do not control. Even when individual services are trustworthy, gluing them together through third-party cloud connectors multiplies the attack surface and hands someone else a remarkably complete portrait of my life.

Over the past few months, my answer to this tension has been simple: **if I want AI to connect my personal data, I should own the infrastructure where that data lives**.

Instead of relying purely on hosted SaaS tools, I moved my most privacy-sensitive services onto my own cloud server.

## What I Currently Self-Host

My setup runs on a single personal cloud VPS, with all sensitive web interfaces kept off the public internet and accessible only through a private mesh VPN (Tailscale). Around my multi-agent assistant system (**OpenClaw**), I host a small set of core services:

- **Personal Finance (`Actual Budget`)**: A self-hosted, multi-currency ledger covering my everyday accounts and statements. Keeping it on my own server lets my assistant check past payments or summarize monthly spending locally, without uploading years of financial history to a third-party app.
- **Password Management (`Bitwarden`)**: I previously relied on Apple Passwords, which works smoothly as long as you stay inside Apple's ecosystem. Because I spend a lot of time on Linux and work across multiple machines and servers, I needed a cross-platform password manager that I actually control—self-hosting Bitwarden solved that cleanly.
- **Task and Project Management (`Plane`)**: Plane is an open-source, self-hostable project and issue tracker (similar in spirit to Linear or Jira). Moving my research milestones, manuscript deadlines, and personal errands onto my own Plane instance keeps my day-to-day plans under my own roof and lets my agents read and update tasks directly.
- **Custom-Domain Mail (`Stalwart`)**: I wanted to move away from Gmail for two simple reasons: first, I own my own domain and wanted to unify my email addresses under a single domain I control; second, I was increasingly uncomfortable with Gmail's privacy trade-offs. Running my own mail server also lets me give each AI agent or service its own dedicated alias for notifications and verification codes, keeping my primary inbox clean.
- **RSS, Reading, and Market Data (`RSSHub` + `Postgres`)**: I have long disliked algorithm-driven feeds—they optimize for engagement rather than signal, and I wanted to take back control of my own attention. By pulling curated RSS sources and raw market data into my own databases, I decide what enters my information diet, and my agents filter out the noise into concise daily and weekly briefings.
- **Health and Training Logs**: Snapshots from my running watch and daily nutrition notes are stored as structured local files alongside my server workflows, so training advice and daily planning stay grounded in actual recovery data.
- **Host Monitoring**: A lightweight self-hosted dashboard tracks server health, containers, and cloud resource usage—accessible only over my private network.

## What Used to Feel Like a Luxury

Not long ago, running all of your own services—mail, finance, passwords, project tracking, data pipelines—inside containers you actually control felt like an extreme, almost unrealistic luxury. Unless you were a full-time systems administrator with weekends to spare, maintaining Docker stacks, reverse proxies, SSL renewals, backups, and glue scripts was simply too much friction for one person.

AI has quietly flipped that.

The same AI tools that make personal data more valuable are also what finally make self-hosting practical for an individual. Setting up a new container, writing a small CLI wrapper, debugging a mail routing rule, or automating database backups no longer takes days of trial and error. What used to require a dedicated ops mindset is now something you can build and maintain alongside your actual work.

In the AI era, personal data is only going to become more valuable—and more revealing. Thanks to AI itself, keeping the core of it under your own roof is no longer a pipe dream; it is one of the most practical ways to enjoy genuinely personal AI without giving up control over your digital life.
