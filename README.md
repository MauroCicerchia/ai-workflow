# AI Workflow

A structured, version-controlled workflow for building software projects using AI agents — without losing architectural control.

This repository defines a disciplined, iterative system to move from idea → scope → milestones → architecture → issues → implementation, while keeping humans in control at every decision boundary.

---

## Philosophy

AI should not replace engineering thinking.  
It should amplify it.

This workflow enforces:

- Explicit planning before coding
- Small, reviewable units of work
- Clear architectural boundaries
- Separation between thinking and execution
- Version-controlled decision making
- Human approval gates at critical steps

The goal is not speed alone.  
The goal is **controlled velocity**.

---

## Repository Structure

```
ai-workflow
├── prompts
│ ├── 01-generate-scope.md
│ ├── 02-generate-milestones.md
│ ├── 03-generate-architecture.md
│ ├── 04-generate-issues.md
│ ├── 05-generate-implementation-plan.md
│ └── 06-execute-plan.md
└── workflow.md
```

### `/prompts`

Contains structured prompt templates for each stage of the workflow:

| Step | File | Purpose |
|------|------|----------|
| 01 | `generate-scope` | Create Project Scope Document |
| 02 | `generate-milestones` | Break scope into development phases |
| 03 | `generate-architecture` | Define high-level system architecture |
| 04 | `generate-issues` | Convert milestone into atomic GitHub issues |
| 05 | `generate-implementation-plan` | Produce structured plan for one issue |
| 06 | `execute-plan` | Implement issue according to approved plan |

### `workflow.md`

Contains the visual system diagram (Mermaid) describing the full lifecycle and iteration loops.

---

## High-Level Workflow

1. Define scope
2. Break into milestones
3. Define architecture
4. Convert milestone → issues
5. For each issue:
   - Generate implementation plan
   - Review & approve plan
   - Execute implementation
   - Review PR
6. Iterate

The system intentionally separates:

- Strategic thinking
- Structural decomposition
- Tactical implementation

---

## Core Design Principles

### 1. Never Delegate a Milestone

Always delegate a single issue.

> 1 Issue = 1 Delegation Unit

---

### 2. Separate Planning from Execution

Every issue goes through:

```
Implementation Plan → Approval → Execution
```

This prevents uncontrolled architectural drift.

---

### 3. Keep PRs Small

If an issue cannot be reviewed in ~10 minutes, it is too large.

---

### 4. Use AI as a Senior Engineer, Not a Code Generator

The prompts enforce:
- Architectural awareness
- Scope discipline
- Explicit acceptance criteria
- Justification of decisions
- Risk surfacing instead of guessing

---

## Iteration Model

The workflow supports iteration at three levels:

1. Planning iteration (scope / milestones / architecture)
2. Structuring iteration (issue refinement)
3. Execution iteration (plan → code → PR)

Each feedback loop has a defined return path in the workflow diagram.

---

## Intended Usage

This repository is designed for:

- Solo developers using AI heavily
- Small teams experimenting with agent-driven workflows
- Engineers who want speed without chaos
- Builders who value traceability

It is especially effective when:
- Working in a monorepo
- Using GitHub issues + PR reviews
- Following conventional commits
- Maintaining CI discipline

---

## What This Is Not

- Not a replacement for architecture thinking
- Not a magic automation framework
- Not a "vibe coding" system

It is a structure for deliberate building.

---

## How to Use

1. Copy this repository into your project or keep it as a reference repo.
2. Follow the workflow starting from scope.
3. Use the prompts at each stage.
4. Commit planning artifacts to `/docs` in your project.
5. Never skip the implementation plan stage.
6. Iterate intentionally.

---

## Future Improvements (Optional Ideas)

- Add GitHub CLI script to auto-create issues from draft
- Add AI review prompts for PR validation
- Add Architecture Decision Record (ADR) template
- Add CI validation checklist prompt

---

## Final Note

AI increases output.  
Structure preserves quality.

Without structure, you scale chaos.  
With structure, you scale leverage.