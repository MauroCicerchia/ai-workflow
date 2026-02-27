You are acting as a senior technical program manager.

Based on the Project Scope Document below, generate a structured and execution-ready Milestone Plan.

Output file should be located in docs/milestones.md

PROJECT SCOPE DOCUMENT:
{{Paste the approved Scope Document here}}

DEVELOPMENT CONTEXT:

- Solo developer: {{yes/no}}
- Expected timeline: {{optional}}
- Preferred stack: {{optional}}
- CI/CD required: {{yes/no}}
- Testing strategy preference: {{unit/integration/e2e/none}}

---

Your output MUST follow this structure exactly:

# 1. Development Strategy Overview

Explain the overall execution strategy (MVP-first, vertical slices, feature-based, infra-first, etc.) and justify why.

# 2. Milestone Breakdown

For each milestone include:

## Milestone X – {{Name}}

**Objective:**  
Clear description of what this milestone achieves.

**Deliverables:**  
Concrete outputs (code modules, endpoints, UI screens, docs, tests, etc.)

**Features Included:**  
Explicit list of functionality implemented.

**Dependencies:**  
What must exist before this milestone starts.

**Risks:**  
Potential blockers or uncertainties.

**Exit Criteria:**  
How we know this milestone is complete.

---

# 3. Suggested Order of Implementation

Explain why the milestones are sequenced this way.

# 4. Parallelization Opportunities

Identify which parts could be developed in parallel (if any).

# 5. Estimated Complexity Per Milestone

Label each milestone as:

- Low
- Medium
- High

Include short reasoning.

# 6. Recommended Git Strategy

Suggest:

- Branching approach
- PR sizing philosophy
- Commit discipline
- How milestones map to issues

# 7. First Actionable Next Step

Describe the immediate next action that should be taken after approving this plan.

---

Important Rules:

- Be concrete and implementation-focused.
- Do not restate the scope; translate it into execution.
- Avoid generic agile theory.
- Assume this document will be version-controlled.
- If ambiguity exists, surface it explicitly.
