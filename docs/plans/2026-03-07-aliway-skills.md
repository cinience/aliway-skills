# Aliway Skills Documentation Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build the first local documentation set for a public-safe, Ali-style execution language repository.

**Architecture:** Use a layered documentation structure. `README.md` serves as the entrypoint, while three focused documents cover vocabulary, subtext, and AI-agent execution rules. Keep the content reusable so it can later be converted into real skills.

**Tech Stack:** Markdown, git, repository documentation conventions

---

### Task 1: Create documentation directories and process docs

**Files:**
- Create: `docs/plans/2026-03-07-aliway-skills-design.md`
- Create: `docs/plans/2026-03-07-aliway-skills.md`

**Step 1: Create the design doc**

Write the approved design into `docs/plans/2026-03-07-aliway-skills-design.md`.

**Step 2: Create the implementation plan**

Write this plan into `docs/plans/2026-03-07-aliway-skills.md`.

**Step 3: Verify both files exist**

Run: `find docs/plans -maxdepth 1 -type f | sort`
Expected: both dated plan files are listed

### Task 2: Rewrite the repository entrypoint

**Files:**
- Modify: `README.md`

**Step 1: Draft the repository positioning**

Explain what "aliway-skills" is and what it is not.

**Step 2: Add the documentation map**

Link to the lexicon, subtext, and playbook docs.

**Step 3: Add evolution guidance**

Describe how these docs can evolve into reusable skills later.

**Step 4: Verify rendering**

Run: `sed -n '1,220p' README.md`
Expected: clear intro, doc map, and next-step section

### Task 3: Author the lexicon

**Files:**
- Create: `docs/lexicon.md`

**Step 1: Define the entry format**

Document the fixed fields for each phrase.

**Step 2: Add high-frequency phrases**

Write an initial set of Ali-style expressions with literal meaning, actual meaning, scenario, and AI translation.

**Step 3: Group the phrases**

Add category sections such as alignment, push, risk, and review.

**Step 4: Verify structure**

Run: `sed -n '1,260p' docs/lexicon.md`
Expected: repeated, consistent entry format

### Task 4: Author the scenario subtext guide

**Files:**
- Create: `docs/subtext.md`

**Step 1: Define scenario structure**

Use the fixed format for phrases, implied asks, risk points, AI strategy, and reply template.

**Step 2: Add key workplace scenarios**

Cover requirement review, project push, delay handling, cross-team collaboration, upward reporting, and retrospective.

**Step 3: Verify the guide**

Run: `sed -n '1,320p' docs/subtext.md`
Expected: each scenario follows the same structure

### Task 5: Author the AI-agent playbook

**Files:**
- Create: `docs/agent-playbook.md`

**Step 1: Define the agent role**

Describe what an Ali-style execution-focused agent is supposed to do.

**Step 2: Add core principles and workflow**

Document intake, context gathering, planning, execution, verification, and reporting.

**Step 3: Add output templates**

Include start update, risk update, completion report, and retrospective templates.

**Step 4: Add anti-patterns**

List prohibited behaviors such as guessing, hiding risk, and skipping verification.

**Step 5: Verify the guide**

Run: `sed -n '1,320p' docs/agent-playbook.md`
Expected: actionable rules and reusable templates

### Task 6: Repository verification

**Files:**
- Verify: `README.md`
- Verify: `docs/lexicon.md`
- Verify: `docs/subtext.md`
- Verify: `docs/agent-playbook.md`

**Step 1: List the repository docs**

Run: `find . -maxdepth 2 -type f | sort`
Expected: README and the new docs are present

**Step 2: Review file contents**

Run: `sed -n '1,220p' README.md`
Run: `sed -n '1,260p' docs/lexicon.md`
Run: `sed -n '1,320p' docs/subtext.md`
Run: `sed -n '1,320p' docs/agent-playbook.md`
Expected: the docs match the approved design

**Step 3: Check git state**

Run: `git status --short`
Expected: only intended documentation files are changed
