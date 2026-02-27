You are acting as a senior software architect.

Based on the Project Scope Document and Milestone Plan below, generate a High-Level Architecture Document.

Output file should be located in docs/architecture.md

PROJECT SCOPE DOCUMENT:
{{Paste approved Scope Document}}

MILESTONE PLAN:
{{Paste approved Milestone Plan}}

TECH PREFERENCES:
{{Stack preferences, hosting choices, database preferences, etc.}}

CONSTRAINTS:
{{Budget, solo developer, scalability expectations, etc.}}

---

Your output MUST follow this structure exactly:

# 1. Architecture Overview
Describe the architectural style (monolith, modular monolith, microservices, serverless, etc.) and justify the choice.

# 2. System Context Diagram (C4 - Level 1)
Provide a textual representation of:
- Users
- External systems
- Main system boundary

Also provide a Mermaid diagram for this level.

# 3. Container Diagram (C4 - Level 2)
Describe major containers such as:
- Frontend
- Backend API
- Database
- Authentication
- External services

Include:
- Responsibilities
- Communication protocols
- Data flow direction

Provide a Mermaid diagram.

# 4. High-Level Data Model
List main entities and their relationships.
Keep it conceptual, not implementation-specific.

# 5. Core Technical Decisions
For each key decision explain:
- Decision
- Rationale
- Tradeoffs
- Alternatives considered

# 6. Non-Functional Considerations
- Scalability
- Security
- Observability
- Error handling
- Deployment strategy

# 7. Environment Strategy
Describe:
- Local development setup
- Staging (if any)
- Production setup

# 8. Future Evolution Paths
How this architecture could evolve if:
- User base grows
- Feature complexity increases
- Team grows beyond one developer

---

Important Rules:
- Keep it high-level and strategic.
- Do not write implementation code.
- Avoid unnecessary complexity.
- Explicitly state uncertainties instead of guessing.
- Include Mermaid diagrams using proper syntax.
- Assume this document will be version-controlled and reviewed.
