---
title: Why an AI agent needs least privilege
date: 2026-12-23
description: An agent that reads untrusted text can be tricked, so give it only the access its job needs.
---
If you are building your first AI agent pipeline, start with one question: what is the least access this agent needs to do its job?

NIST describes [least privilege](https://csrc.nist.gov/glossary/term/least_privilege) as restricting access to the minimum necessary to accomplish assigned tasks. For an agent, that matters more than usual.

## Why agents are different

OWASP lists [prompt injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) as LLM01:2025. Input can change a model's behaviour in unintended ways. So an agent that reads tickets can be tricked by the text in them.

Least privilege does not prevent prompt injection. The agent can still be fooled. What least privilege does is limit the damage when it happens.

OWASP also names [excessive agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/) as LLM06:2025. Its root cause is typically too much functionality, too many permissions or too much autonomy. Each of those is something you choose to grant.

## Example: this site's pipeline

The writing agent that drafts changes to this site can read and edit files. It has no shell, no web access and a read-only GitHub token.

After the agent finishes, separate steps check which files changed and scan for secrets. Only then is a one-hour token created to push the branch and open the pull request. The agent never receives that write token, and a person approves each production deploy.

Defaults can change, too. A dependency update would have let tools outside the agent's allowed list run after an automatic review. We set the strict mode explicitly, so they stay denied.

## Before you give an agent a new permission

1. Does the agent's job fail without it?
2. If injected text misused it, what is the worst that could happen?
3. Can a separate step, outside the agent, do this after checks?
4. Is the setting explicit, so a changed default cannot widen it?
