# Aliway Skills Documentation Design

**Date:** 2026-03-07

## Goal

Document a reusable, public-safe "Ali-style dialect" knowledge base in this repository. The output should cover three layers:

- A lexicon of high-frequency expressions
- Scenario-based subtext and implied asks
- An AI-agent playbook that translates the tone into executable behavior

## Scope

This initial pass is documentation-only. It does not yet create executable `SKILL.md` behavior files. The repository should be structured so the docs can later be converted into real skills with minimal rewriting.

## Audience

- Humans who want to understand the tone, implied asks, and execution style
- AI-agent builders who want to encode the style into prompts, checklists, and workflows

## Tone And Safety Boundary

The docs should preserve the comedic, high-pressure "Ali-style" flavor, but remain public-safe:

- No personal attacks
- No discriminatory or abusive language
- No glamorization of workplace bullying
- Keep the pressure in the form of execution rigor, not humiliation

## Information Architecture

### Repository entrypoint

`README.md`

- Explain the project position
- Map the documentation
- Explain how the docs can evolve into actual skills later

### Lexicon

`docs/lexicon.md`

Each entry should include:

- Original phrase
- Literal meaning
- Actual workplace meaning
- Typical use case
- AI-agent execution translation

### Scenario subtext

`docs/subtext.md`

Organize by scenario:

- Requirement review
- Project push
- Delay and risk exposure
- Cross-team collaboration
- Upward reporting
- Retrospective

Each scenario should include:

- Common phrases
- Implied ask
- Risk point
- AI response strategy
- Recommended response template

### Agent playbook

`docs/agent-playbook.md`

Organize around executable behavior:

- Role definition
- Core principles
- End-to-end workflow
- Output templates
- Prohibited behaviors

## Writing Rules

- Keep the writing concise and operational
- Every item should support both human interpretation and AI execution
- Prefer reusable structures over joke-only content
- Favor frequency and utility over completeness

## Deliverables

- Updated `README.md`
- New `docs/lexicon.md`
- New `docs/subtext.md`
- New `docs/agent-playbook.md`
- This design doc

## Follow-up Direction

Once the docs are stable, the next step is to extract:

- Shared prompt patterns
- Shared checklists
- Scenario-specific execution templates
- A top-level persona or process `SKILL.md`
