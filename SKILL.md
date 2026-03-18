---
name: project-approach
description: Decide between spec-driven and prototype-driven development before starting a project. Use when planning a new build, structuring work for sub-agents, writing specifications, running retrospectives, or when unsure whether to prototype or spec first. NOT for executing builds — this is the planning and process layer.
---

# Project Approach

> Decide how to build, then build it well.

Two development approaches. Pick the right one before you start — or pay for it later.

---

## Decision Framework

### Use Spec-Driven When:
- Requirements are understood (even if details need clarifying)
- Clear contracts/interfaces exist between components
- Multiple agents might implement different parts
- Maintainability and documentation matter
- The build should land clean on the first pass
- You've built something similar before (or prototyped it already)

### Use Prototype-Driven When:
- The problem space is fuzzy or unexplored
- APIs are undocumented or poorly documented
- You need to discover capabilities by doing
- You're not sure what "done" looks like yet
- Speed of learning matters more than speed of delivery

### Use Hybrid When:
- You suspect you know what you want but aren't sure about feasibility
- A core component is well-understood but a dependency is unknown
- You prototyped something messy and now need to rebuild it properly

**Rule of thumb:** If you can write acceptance tests before building, go spec-first. If you can't articulate what the output should look like, prototype first.

### When Signals Conflict
Sometimes criteria point both ways. Tie-breakers:
1. Uncertainty is about **feasibility** (can this be done?) → Prototype
2. Uncertainty is about **preference** (should we do it this way?) → Spec
3. Still unclear → Do a 1-hour spike to clarify the question, then decide

### Verify Your Assessment
Before committing, check:
- [ ] Can you write 3+ concrete acceptance tests right now? → Spec
- [ ] Can you list all major inputs and outputs? → Spec
- [ ] Do edge cases outnumber happy paths? → Prototype
- [ ] Have you checked for existing work that solves this? → Always do this first

---

## Roles

In multi-agent work, make roles explicit:
- **Spec Author:** Writes ambiguity questions, drafts spec, incorporates feedback (usually Kal)
- **Reviewer:** Approves/rejects spec, answers ambiguity questions (usually Drake)
- **Implementer:** Builds to spec, runs acceptance tests, escalates deviations (usually Neo)
- Same agent can play multiple roles, but handoffs should be explicit
- **Question protocol during build:** Implementer should make reasonable assumptions for trivial decisions, escalate for anything that changes behavior or interfaces

---

## Spec-Driven Workflow

### Phase 1: Ambiguity Questions
Before writing a single line of spec, identify what's unclear.

**Starter checklist (adapt per project):**
- What's the primary input source? Format?
- What happens if input is empty, malformed, or huge?
- Who or what consumes the output?
- What's explicitly NOT in scope?
- Are there existing systems this must integrate with?
- What's the failure mode? (crash gracefully? retry? alert?)
- Any taste calls or judgment decisions needed?
- What does "done" look like — what's the first thing you'd test?

**Stopping criteria:** After 6-8 questions, if you're still fundamentally uncertain, switch to prototyping. More questions won't help — you need to build to learn.

*Why this matters:* Getting ambiguity questions right means the spec gets approved on the first draft. Every question you skip is a revision cycle later.

### Phase 2: Write the Spec
The spec answers **what** and **why**. It is NOT a task brief.

Use the [Spec Template](#spec-template) below.

Key principles:
- **Acceptance tests are mandatory.** Concrete scenarios with expected outputs. Not vibes, not "success criteria" — actual testable cases. If you can't paste the test into a script, it's not concrete enough.
- **Flag judgment calls.** If you made a decision based on taste, domain knowledge, or preference rather than requirements, call it out explicitly with a `⚠️ JUDGMENT CALL` tag so the reviewer can approve or override. (See: [Recognizing Judgment Calls](#recognizing-judgment-calls))
- **Separate the spec from the task brief.** Spec = what to build and why. Task brief = how to build it and where things go. They're different documents for different audiences.
- **Pre-mortem.** Before submitting for review, ask yourself: "Imagine this project failed. What's the most likely cause?" Add mitigations for anything credible.

### Phase 3: Review
Submit the spec for approval. Expect one of:
- ✅ Approved — proceed to build
- 🔄 Revise — address feedback, resubmit
- ❌ Rejected — rethink approach (maybe prototype first?)

### Phase 4: Build
Hand the spec (and task brief) to the implementing agent. The spec is the contract — deviations require explicit approval.

**If the spec proves wrong during build:**
1. Stop building
2. Document the discovery (what's wrong, why, evidence)
3. Escalate to reviewer with a recommendation (revise spec, switch to prototype, or abandon)
4. Do NOT continue building to a spec you know is invalid

### Phase 5: Verify
Run acceptance tests from the spec. Binary pass/fail, no "close enough."

**If acceptance tests fail:**
1. Diagnose — is the implementation wrong or is the test wrong?
2. If implementation: fix and re-run
3. If test: escalate to spec author — the spec may need revision
4. All acceptance tests must pass before shipping

### Phase 6: Retrospective
Use the [Retro Template](#retro-template). Do this while it's fresh.

---

## Prototype-Driven Workflow

### Phase 1: Explore
Define a loose goal and a **learning question**. "Figure out if X is possible" or "Learn how Y works." No spec — just a direction.

**Define the stop condition upfront.** When is the prototype's learning goal answered? Without this, prototypes drift into poorly-built products.

### Phase 2: Build Fast
Priority is learning, not quality. Cut corners. Hardcode things. Skip error handling. The code is disposable — the knowledge isn't.

### Phase 3: Discover
Document what you learned as you go:
- What works? What doesn't?
- What surprised you?
- What capabilities exist that you didn't expect?
- What constraints exist that you didn't expect?

### Phase 4: Iterate
Refine the prototype based on discoveries. Each iteration should narrow the problem space. When you can articulate clear requirements, you're ready to either:
- **Ship the prototype** (if it's good enough and low-stakes), or
- **Switch to spec-driven** (if it needs to be robust, maintainable, or handed off)

### Phase 5: Document
Even for prototypes, capture what you learned. Future-you needs this. Write a brief retro covering:
- What the prototype taught you
- Whether it should be rebuilt properly (and if so, what the spec should look like)
- Any gotchas for the next person

---

## Hybrid Patterns

### Pattern: Prototype → Spec → Rebuild
1. Prototype to discover the problem space
2. Write a spec based on what you learned
3. Rebuild from scratch using the spec

**When:** You built something that works but is held together with duct tape. Common after exploratory work that turned into something you actually want to keep.

*Example: Timberborn Automation — 3 iterations and a full refactor. Would have benefited from a spec after the first prototype proved feasibility.*

### Pattern: Spec Core + Prototype Edges
1. Spec the well-understood core
2. Prototype the uncertain integrations
3. Update the spec with discoveries
4. Build the full system

**When:** The architecture is clear but a specific dependency or API is unknown.

### Pattern: Spike → Spec
1. Time-boxed spike to answer a specific feasibility question
2. Timebox: 1-2 hours for isolated questions ("can we parse this API?"), up to 4 hours for architectural questions ("will this approach scale?")
3. If feasible, write the spec
4. If not, pivot or abandon
5. If the spike doesn't answer the question in time, decide: extend (with a new timebox), spec with assumptions, or abandon

**When:** You have one critical uncertainty blocking the spec. Don't prototype the whole thing — just answer the question.

### Pattern: Tracer Bullet
1. Build the simplest end-to-end version (happy path only)
2. Verify the architecture works
3. Iteratively flesh out error handling, edge cases, features

**When:** You understand the problem but want to validate the architecture before full build. Unlike a spike, this code is kept and expanded.

---

## Recognizing Judgment Calls

It's a judgment call if:
- You chose option A over B based on "better" without defining "better"
- The requirement said something vague ("user-friendly") and you decided what that means
- You made a performance/readability tradeoff without explicit guidance
- You picked a tool, library, or data format without explicit guidance
- You curated or generated data (like a seed file) based on domain knowledge

Always tag these: `⚠️ JUDGMENT CALL: [what you decided and why]`

---

## Spec Template

```markdown
# [Project Name] — Specification

> **Status:** Draft | Approved | Superseded
> **Author:** [name]
> **Date:** YYYY-MM-DD

## Overview
One paragraph: what this is and why it exists.

## Goals
- What success looks like (concrete, not aspirational)

## Non-Goals
- What this explicitly does NOT do

## Architecture
How the pieces fit together. Diagrams welcome but not required.

## Data Model
Inputs, outputs, storage formats, schemas.

## Behavior
What the system does, step by step. Cover the happy path and key edge cases.

## Acceptance Tests
Concrete scenarios with expected outputs.

| # | Scenario | Input | Expected Output |
|---|----------|-------|-----------------|
| 1 | Happy path | ... | ... |
| 2 | Edge: empty input | ... | ... |
| 3 | Edge: malformed data | ... | ... |
| 4 | Failure: dependency down | ... | ... |

Tests should be executable — if you can't paste it into a script, it's not concrete enough.
Generate additional test cases beyond the obvious examples. Probe boundaries and unexpected inputs.

## ⚠️ Judgment Calls
Decisions made based on taste/preference rather than hard requirements.

- **[Decision]** — [Rationale]. Alternative considered: [X].

## Pre-Mortem
Imagine this project failed. Most likely causes and mitigations:

- **[Risk]** — [Mitigation]

## Open Questions
Anything unresolved that needs input before or during build.
```

### Task Brief (Separate Document)

```markdown
# [Project Name] — Task Brief

## Implementation Notes
How to build it. Language, framework, file structure, conventions.

## File Layout
Where things go in the project/repo.

## Dependencies
What to install, what exists already.

## Definition of Done
- [ ] All acceptance tests pass
- [ ] Error handling for known failure modes
- [ ] Code is readable (comments where non-obvious)
- [ ] Dependencies documented
- [ ] [Other project-specific criteria]

## Agent Instructions
Specific guidance for the implementing agent.
Include the spec by reference, not by copy.
```

---

## Retro Template

```markdown
# [Project Name] — Retrospective

**Date:** YYYY-MM-DD
**Approach:** Spec-driven | Prototype-driven | Hybrid
**Duration:** [time from start to ship]

## Metrics
- Estimated effort: [X hours]
- Actual effort: [Y hours]
- Spec revisions: [N]
- Prototype iterations: [N]
- Acceptance test pass rate (first run): [%]

## What Worked
- ...

## What Didn't
- ...

## What We'd Do Differently
- ...

## Domain Learnings
What we learned about the problem space, tools, or APIs.

## Process Learnings
What we learned about how to run projects better.

## Approach Evaluation
Was this the right approach? Would a different one have been better? Why?

## Skill Updates
Should anything in the Project Approach skill change based on this project?
```

---

## Anti-Patterns

### ❌ Spec-ing the Unknown
Writing a detailed spec when you don't understand the problem yet. You'll either write the wrong spec or stall trying to anticipate everything. **Prototype first.**

### ❌ Prototyping Forever
Iterating on a prototype indefinitely instead of stepping back to spec and rebuild. If you've done 3+ iterations, stop and write a spec. The prototype has served its purpose.

### ❌ Blurring Spec and Task Brief
Mixing "what to build" with "how to build it" in one document. The spec should be readable by anyone; the task brief is for the implementer. Keep them separate.

### ❌ Vibes-Based Acceptance
"It should work well" is not an acceptance test. Write concrete scenarios with concrete expected outputs. If you can't test it, you can't verify it.

### ❌ Silent Judgment Calls
Making taste-based decisions in the spec without flagging them. The reviewer can't approve what they can't see. Tag every judgment call explicitly.

### ❌ Skipping the Retro
"We shipped, we're done." No. The retro is how the process improves. It takes 10 minutes. Do it.

### ❌ Wrong-Tool Stubbornness
Picking an approach and sticking with it when evidence says to switch. If your spec keeps getting revised because requirements are unclear, switch to prototyping. If your prototype is on iteration 4, switch to spec-driven.

### ❌ Building Without Reading
Starting implementation without checking existing code, docs, or past project notes. AI agents don't automatically remember past work — search for related solutions before starting fresh.

### ❌ Overfit to Examples
Testing only with the specific examples provided in the spec. Acceptance tests should probe boundaries and unexpected inputs, not just replay the happy path examples.

### ❌ Analysis Paralysis
Asking 20+ clarifying questions, stalling progress. After 6-8 ambiguity questions, if you're still fundamentally uncertain, switch to prototyping. More questions won't help.

### ❌ Bikeshedding
Spending spec review cycles on naming, formatting, or other low-stakes choices. Focus review on architecture, behavior, and acceptance tests. Defer cosmetics to implementation.

---

## Quick Reference

| Signal | Approach |
|--------|----------|
| Can write acceptance tests upfront | Spec-driven |
| Don't know what "done" looks like | Prototype-driven |
| Core is clear, one piece is uncertain | Hybrid (spike → spec) |
| Prototype works but is messy | Hybrid (prototype → spec → rebuild) |
| Multiple agents implementing | Spec-driven (always) |
| Learning a new API/tool | Prototype-driven |
| Rebuilding something that exists | Spec-driven |
| Feasibility uncertain | Prototype or spike |
| Preference uncertain | Spec (ask the reviewer) |

---

## File Conventions

```
specs/[project-name]-spec.md        — Specification
specs/[project-name]-task-brief.md  — Task brief (separate)
retros/[project-name]-YYYY-MM-DD.md — Retrospective
prototypes/[project-name]/          — Prototype code (with README)
```
