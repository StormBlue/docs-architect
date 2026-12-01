---
name: docs-architect
description: "Maintain project knowledge when behavior, architecture, setup, operations, constraints, or decisions change. Use for targeted docs sync, project documentation initialization, audits, requirement intake or close, and periodic gardening. Skip ordinary copy edits, internal refactors, tests, or dependency changes with unchanged documented behavior. When another workflow owns delivery, handle its documentation question and return."
---

# Docs Architect

## Everyday changes

1. Identify the claim that might have changed and its intended reader. Skip this workflow for a scoped prose correction or internal change with no documentation impact. If the public behavior is uncertain, inspect the relevant diff and current documentation.
2. Read the applicable repository instructions, Git status, and relevant sources. Preserve overlapping user work. In an unmanaged project, edit the existing guide directly when the claim changes. Initialization requires a documentation setup task.
3. In a configured repository, use the compact assessment to locate current documents. Use the branch point for committed branch work. A plain sync with an identified owner can edit that document first.

   ```text
   python "<skill-root>/scripts/docs_guard.py" --root "<repo>" assess --base <revision>
   ```

4. Start with the direct matches, then related documents. Compare the actual diff with the documented claims. Inspect advisory candidates and unmapped paths when they could affect behavior. The compact view summarizes historical references and shows blockers and unknowns. Edit only the current statements whose meaning changed.
5. Inspect the resulting diff and verify the changed claim with the closest test, command or source. Report the changed claim and observed evidence, or briefly explain why existing docs still apply. Include outstanding findings when they affect the result.

When dev-spec-flow or another workflow owns the change, return the affected paths, documentation disposition and verification to that workflow. Keep a single requirement and close operation. Follow the project's configured assurance policy for strict or scoped receipts. Add `--json` when saving the final receipt or extracting a specific field such as `edit_candidates`.

`assess` diagnoses documentation readiness. Check `can_implement`, `can_close_docs`, `blocking` and `unknown` for the operation at hand. Missing baselines, removed governance markers and opaque dependencies require review before certification. The `affected_documents` field retains the full trace for diagnostics. A successful structural check proves reference validity only.

## Other operations

| User intent | Operation |
|---|---|
| Inspect documentation health or verify structure, links, and lifecycle | Read-only `audit` or `check` |
| Initialize a documentation system | `init` |
| Capture a new requirement | `intake` |
| Complete a governed requirement with evidence | `close` |
| Find stale, orphaned or superseded content | `garden` |

Follow the selected section of [workflows.md](references/workflows.md) for these operations. Full audits and strict close use `check`. Preview and publish a generated index when the operation requires it; preserve the last good index on failure. Use [project-types.md](references/project-types.md) for initialization or changes to project capabilities and [agent-memory-files.md](references/agent-memory-files.md) for agent adapters.

Use [knowledge-model.md](references/knowledge-model.md) and the matching [template](assets/templates) when creating a governed artifact or changing lifecycle state. Keep requirements, current behavior, decisions, plans and evidence distinct. Ordinary Markdown needs no envelope. Keep stable IDs, separate origin from resolvable approval, and record only observed evidence. Close a requirement after each acceptance item has a result and its documentation disposition is supported. Keep root agent files as concise maps to the authoritative documents.
