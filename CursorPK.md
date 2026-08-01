# Cursor Project Kernel (CursorPK)

This file defines mandatory execution rules for all work in this repository.

## Non-negotiable rules

1. One-percent task coding only (one task at a time).
2. Respect task dependencies; if prerequisites are missing, stop and build them first.
3. Apply Pro UI Engineering Skill (`SKILL.md`) for all UI work; default specification source is Linear.
4. Strict file scope: touch only files required for the current task; no unrelated refactors.
5. Canonical models live only in `/src/models`.
6. Mock services live only in `/src/services` and must use seeded deterministic data.
7. For every completed task, output:
   - files changed
   - what changed
   - how to verify
   - acceptance check status

## Commit hygiene

- Keep commits small and task-scoped.
- Include clear, descriptive commit messages.
- Do not mix unrelated changes in the same commit.
