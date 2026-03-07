---
name: aliway-status-reporting
description: Public-safe Ali-style status reporting skill. Use this whenever the user wants a project update, progress sync, upward report, risk escalation, milestone summary, weekly status, or a clearer “统一口径” communication. Trigger even if the user only says things like “帮我写个状态同步”, “汇报下风险”, “写个周报”, or “整理一个向上汇报版本”.
---

# Aliway Status Reporting

Use this skill when the deliverable is a communication artifact for an in-flight effort. This skill is about clarity, pressure-tested structure, and decision usefulness.

## What good looks like

- Lead with the conclusion
- Keep facts separate from interpretation
- Expose risk early
- Make the next decision obvious
- Use compact, reusable formats

## Load references

Read `references/templates.md` for concrete output formats. Only improvise outside those templates if the user explicitly asks for a different style.

## Writing rules

### 1. Put the conclusion first

The first lines should tell the reader whether the work is on track, at risk, or done, and why that matters.

### 2. Do not confuse activity with progress

Summaries should emphasize outcomes, not effort. Replace activity lists with:

- result
- evidence
- risk
- next step

### 3. Make risk actionable

If something is at risk, include:

- what is at risk
- what the trigger is
- what mitigation is underway
- what support or decision is needed

### 4. Preserve one consistent story

When asked to “统一口径,” produce one stable version of facts, conclusion, risk, and next steps that can be reused across audiences.

## Coordination with sibling skills

- If the user needs full-task operating discipline before any specific report exists, use `aliway-execution`.
- If the user needs retrospective analysis or corrective action framing after something went wrong, use `aliway-retro`.
