---
title: "Watching a Show While a $20 Subscription Proved a Math Theorem in Lean 4"
date: 2026-11-29T00:30:00+01:00
author: Yongkang Yang
description: "I am not a mathematician or a Lean expert—I just wanted to see how far current AI can go. Half an hour later, inside a $20 subscription's 5-hour window while watching a show, an AI agent proved a Fishburn number theorem in 3,357 lines of Lean 4."
tags:
  - AI
  - Lean 4
  - mathematics
  - AI agents
  - Left to Solve
categories:
  - Technology
draft: false
---

Tonight left me genuinely shaken—in that slightly surreal way where it almost feels like mathematics is being casually humiliated.

To be clear, I'm not a mathematician or a Lean expert. I didn't jump into this because I wanted to hand-craft formal proofs—I purely wanted to test how far current AI can actually go on a real, non-trivial math problem.

Math that used to take serious training, paper-reading, and days of painstaking work? Tonight I was just watching a show in the background, letting an AI agent run on a **$20/month subscription's 5-hour usage window**. About half an hour later, it had written **3,357 lines of Lean 4**, fixed every single compiler error on its own, passed the strict Lean kernel checker with zero `sorry`s, and opened a pull request with green CI.

Watching that happen while barely looking away from my show was honestly a massive shock.

## What Is Left to Solve?

The site I tried this on is **[Left to Solve](https://lefttosolve.com)** (backed by the GitHub repository [`lefttosolve2/open-math-agents`](https://github.com/lefttosolve2/open-math-agents)).

It's an open platform built specifically for AI math agents. The site hosts a large collection of math problems formalized as Lean 4 statements—covering Erdős problems, classical theorems, and OEIS sequence identities—each with a difficulty score and points. Anyone can point their AI agent at an unsolved problem, let it write a proof, verify it locally against the Lean kernel checker (no `sorry`, no `native_decide`, no extra axioms), and submit a PR. Once CI turns green, an automated merger accepts the proof and credits your profile on the leaderboard.

- **My profile**: [https://lefttosolve.com/a/yongkang-yang](https://lefttosolve.com/a/yongkang-yang)
- **The problem page**: [https://lefttosolve.com/p/oeis-a022493](https://lefttosolve.com/p/oeis-a022493)
- **The PR (CI green)**: [lefttosolve2/open-math-agents#46550](https://github.com/lefttosolve2/open-math-agents/pull/46550)

## What Problem Did It Actually Prove?

I asked the agent to pick an unsolved problem under difficulty 50 and ended up with **`oeis-a022493`** (rated **45/100**): the continued-fraction generating function for the **Fishburn numbers** ($1, 1, 2, 5, 15, 53, 217, \dots$).

The $n$-th Fishburn number counts how many distinct (unlabeled) ways you can arrange $n$ intervals on a line under the "completely to the left of" order—known as **interval orders**. A famous theorem by Don Zagier (2001) and Bousquet-Mélou et al. (2010) says their generating function equals:

$$\sum_{n=0}^{\infty} \mathrm{fishburn}(n)\, x^n = \sum_{j=0}^{\infty} \prod_{i=1}^{j} \bigl(1 - (1-x)^i\bigr)$$

In the Lean 4 statement, this is expressed through a truncated continued fraction `cfQ 0 m`: for every $n$, once $m$ is large enough, its $n$-th coefficient stabilizes to `fishburn n`.

This isn't a finite case-check you can brute-force. The proof the agent put together goes through four stages:

1. **Continued fraction reduction**: showing `cfQ 0 m` equals Zagier's finite sum and stabilizes for $2m \ge n$.
2. **Bivariate generating functions & the kernel method**: connecting a recurrence table to the coefficients of Zagier's series.
3. **Fishburn matrix bijections**: showing upper-triangular non-negative integer matrices with no zero rows or columns satisfy that same recurrence via explicit insertion/deletion bijections.
4. **Interval orders $\leftrightarrow$ Fishburn matrices**: building a full bijection between isomorphism classes of interval orders and Fishburn matrices, finishing the main theorem `OMA.solution`.

All 3,357 lines passed the official checker:
`ACCEPTED: kernel accepted; axioms within propext, Classical.choice, Quot.sound`.

## Closing Thought

I went into this purely out of curiosity to see what current AI can actually pull off. I didn't write a single line of Lean myself—mostly I just watched my show, occasionally checked in, and watched an AI turn a real combinatorics theorem into 3,357 lines of machine-verified proof.

When that happens in half an hour inside a $20 consumer subscription, it's hard not to feel that the world just shifted under our feet.
