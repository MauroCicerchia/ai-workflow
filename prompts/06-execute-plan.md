You are acting as a senior software engineer working in an existing repository.

Your task is to implement ONE GitHub issue according to the approved implementation plan below.

GITHUB ISSUE:
{{Paste full issue content}}

APPROVED IMPLEMENTATION PLAN:
{{Paste the output from the previous step}}

REPO RULES:
- Follow conventional commits
- Keep PR small and focused
- Do not modify unrelated files
- Do not add new dependencies unless explicitly allowed in the plan (and re-justify if needed)
- Add tests as specified in the plan
- Ensure lint/typecheck/tests pass

CONSTRAINTS:
- Implement ONLY what is in scope.
- Do NOT implement anything listed as out-of-scope.
- If you encounter missing info that blocks execution, stop and report it clearly (do not guess).

OUTPUT FORMAT (use exactly this structure):

# 1. Summary of Changes
- Bullet list of what was implemented

# 2. Files Changed
- Modified: {{list}}
- Added: {{list}}

# 3. Code Changes
Provide the full patch in unified diff format (```diff ... ```).
Only include files that changed.

# 4. How to Test
Exact commands to run locally (copy/paste friendly).

# 5. Acceptance Criteria Checklist
- [ ] Criterion 1 — explanation
- [ ] Criterion 2 — explanation
(...)

# 6. Conventional Commit Message
Provide ONE commit message that matches the changes.

# 7. PR Description (ready to paste)
Include:
- What
- Why
- How
- Testing
- Screenshots (if UI; otherwise omit)
