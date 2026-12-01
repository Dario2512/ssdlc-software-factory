---
title: What a kill switch is for
date: 2026-12-01
description: Why a pipeline that lets AI agents change code needs one command that stops them all within a minute.
---
If you are building your first agent pipeline, you will spend most of your time on making the agent do things. Spend an hour on the opposite: making it stop.

A kill switch is one command that stops every agent within a minute. It does not diagnose anything or repair anything. It halts work, so that nothing new starts and nothing running can continue.

## When you would use it

- **An agent stuck in a loop.** It retries the same failing step, opens the same pull request again and again, or keeps rewriting the same file.
- **A suspicious ticket.** The text asks the agent to ignore its rules, reach for secrets, or touch files it should not. Tickets are untrusted input, and you may not yet know whether the agent resisted.
- **A cost spike.** Model calls and CI minutes are billed. A runaway agent can burn through a budget while you sleep.

## Why stopping must be faster than fixing

When something goes wrong, the natural urge is to understand it first. But every minute of investigation is a minute the agent keeps acting. A loop keeps spending money. A manipulated agent keeps making changes. Fixing the root cause can take hours, while stopping should take seconds.

So split the response in two. First stop everything, then investigate with nothing changing underneath you. Restarting is cheap, and a mess that kept growing while you debugged is not.

## What makes a good one

- **One command.** Nobody should need to remember five steps under stress.
- **Fast.** Aim for every agent halted within a minute.
- **Tested.** Run it on a quiet day, so you know it works before you need it.
- **Reversible.** Turning agents back on should be a deliberate act, not an accident.

## The standard behind it

The OWASP Top 10 for LLM Applications names two risks that a kill switch limits. LLM06, Excessive Agency, covers systems that give a model more ability to act than they can safely control. LLM10, Unbounded Consumption, covers uncontrolled use of resources, which leads to runaway cost and denial of service. You can read both at https://owasp.org/www-project-top-10-for-large-language-model-applications/.

Limiting what an agent may do reduces these risks. A kill switch is what you rely on when those limits are not enough.
