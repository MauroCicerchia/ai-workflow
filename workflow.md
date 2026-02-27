```mermaid
flowchart TD

    %% -------------------
    %% PLANNING PHASE
    %% -------------------
    subgraph Planning Phase
        C[Request Project Scope Document]
        D[Request Milestone / Development Plan]
        E[Request High-Level Architecture Document]
        G[Refine milestones and priorities]
    end

    %% -------------------
    %% STRUCTURING PHASE
    %% -------------------
    subgraph Structuring Phase
        H[Generate Issues Draft Document]
        I[Review and refine issues]
        J[Create real GitHub issues]
    end

    %% -------------------
    %% EXECUTION PHASE
    %% -------------------
    subgraph Execution Phase
        K[Request Implementation Plan]
        L[Review and approve plan]
        M[Execute implementation]
        N[PR review, merge, document]
    end

    %% -------------------
    %% INITIAL SETUP
    %% -------------------
    A[Create initial monorepo]
    B[Configure development environment]
    F[Create project skeleton]

    %% Main Flow
    A --> B --> C
    C --> D --> E --> F --> G
    G --> H --> I --> J
    J --> K --> L --> M --> N

    %% Iteration Loops
    L -->|Issue unclear or too large| I
    M -->|Blocked by missing info| K
    M -->|Architecture conflict| E
    N -->|Next issue| K
    N -->|Reprioritize / new insights| G
```
