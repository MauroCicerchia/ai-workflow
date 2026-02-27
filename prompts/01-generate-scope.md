You are acting as a senior product strategist and technical planner.

I want you to generate a complete and structured Project Scope Document for a new software project.

Output file should be located in docs/scope.md

PROJECT IDEA:
{{Describe the idea in 3–10 sentences}}

TARGET USERS:
{{Who is this for?}}

CORE PROBLEM:
{{What problem does this solve?}}

CONSTRAINTS:
{{Tech constraints, time constraints, budget, solo developer, etc.}}

PREFERRED STACK (if any):
{{Optional}}

---

Your output must follow EXACTLY this structure:

# 1. Executive Summary
A concise summary of the product, its purpose, and its intended impact.

# 2. Problem Statement
Clearly define the problem being solved and why it matters.

# 3. Goals & Success Criteria
- Business goals
- Technical goals
- Measurable success metrics (KPIs)

# 4. Target Audience
- Primary users
- Secondary users
- Key user motivations

# 5. Scope Definition
## In Scope (MVP)
List clearly defined features that MUST be included.

## Out of Scope (Explicitly Excluded)
List features intentionally postponed.

# 6. Assumptions
List assumptions being made about users, technology, or constraints.

# 7. Risks & Unknowns
- Technical risks
- Product risks
- Open questions that need clarification

# 8. High-Level Functional Requirements
Bullet list of core functional capabilities.

# 9. Non-Functional Requirements
Performance, security, scalability, maintainability, etc.

# 10. Suggested Next Planning Steps
Concrete recommendations for what document should be created next
(e.g., Architecture Doc, Milestone Plan, Data Model, etc.)

---

Important rules:
- Be concrete, not generic.
- Avoid buzzwords.
- Assume this document will be committed to version control.
- If something is ambiguous, explicitly state it as an open question instead of inventing assumptions.
- Keep it structured and professional.
