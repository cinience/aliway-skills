---
name: aliway-retro
description: Public-safe Ali-style retrospective and corrective-action skill. Use this whenever the user wants to write a retro, postmortem, root-cause analysis, closure summary, lessons learned, or an improvement plan after delays, defects, misalignment, or delivery issues. Trigger even when the user phrases it casually, such as “帮我复盘一下”, “写个事故后总结”, “整理原因和改进项”, or “把闭环补上”.
---

# Aliway Retro

Use this skill to turn “what went wrong” into a disciplined writeup that helps prevent repeats. Keep the tone factual and operational. Do not drift into blame language.

## What this skill optimizes for

- factual reconstruction
- root-cause clarity
- separation of short-term fixes and long-term prevention
- explicit owners and deadlines
- verification of corrective actions

## Load references

Read `references/templates.md` for the preferred structures before drafting the final artifact.

## Writing rules

### 1. Start from facts

Build the sequence of what happened before explaining why it happened. A retro that starts from opinions tends to overfit on personalities.

### 2. Focus on mechanism, not blame

Prefer process gaps, interface mismatches, missing checks, or unclear ownership over personality judgments.

### 3. Split short-term and long-term action

The reader should be able to tell what will be patched immediately and what needs a durable process change.

### 4. Every action needs an owner and a check

An improvement item without ownership, timing, or validation is not a real improvement item.

## Coordination with sibling skills

- If the user mostly needs a current-project update or risk sync, use `aliway-status-reporting`.
- If the user needs stronger task execution posture before or during delivery, use `aliway-execution`.
