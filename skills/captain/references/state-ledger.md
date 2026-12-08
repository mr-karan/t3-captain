# Durable State Ledger

Captain and its paired Orchestrator share one compact Markdown ledger outside the repository so both survive restarts, context resets (`freshContext: true`), and multi-day runs without losing decisions or duplicating asks:

- **Per-project ledger:** `~/.local/state/t3-captain/<project-slug>.md`
- **All-projects index** (when using `/captain all` or Scratch): `~/.local/state/t3-captain/captain.md`

Keep each ledger under **120 lines**. Prune resolved `Needs You` items and merged `In Flight` rows once settled so every boot stays instant.

## Project Ledger Template

```markdown
# Captain: <project>

- **Project ID:** `<projectId>`
- **Repo:** `/abs/path/to/repo`
- **Captain thread:** `<captainThreadId>` | <verbatim link>
- **Orchestrator thread:** `<orchestratorThreadId>` | <verbatim link>
- **Thread group:** `<groupId>` | `<name>` *(optional; when Settings → Labs → Thread groups is enabled)*
- **Default branch:** `main`
- **Merge policy:** stop for human approval (unless explicitly granted below)
- **Next NY ID:** `NY-1`

## Standing Preferences
- <project-specific conventions, test commands, or model overrides (e.g. `expander:`, `expander_mode: always | rough_only | off`)>
- External store (optional): <MCP server/tool name for tasks or memory; omit to use this file only>

## Needs You (Open Queue)
| ID | Type | Status | Summary / Options | Proof / Link |
| --- | --- | --- | --- | --- |
| `NY-1` | `decision` | `open` | <1-line ask + options> | <PR / screenshot / thread link> |

## In Flight
- `<taskId or threadId>` | <role> (`<provider/model>`) | <branch> | <1-line goal> | <PR/issue URL>

## Explicit Approvals (One-Way Grants)
- `YYYY-MM-DD`: "<user's exact words>" | scope: <PR/branch/target/limits> (unambiguous yeses only; conditional or questioning replies never count)

## Decisions (Locked)
- `YYYY-MM-DD`: <settled architectural, product, or design decision; Orchestrator and workers MUST NOT silently invert this unless explicitly overridden by the user>
```

## Queue & Deduplication Rules

- **Single source of truth for `NY-*` IDs:** Orchestrator increments `Next NY ID` and inserts an `open` row *before* sending `[ESCALATION NY-N | ...]` to Captain.
- **No duplicate nags:** Before escalating, Orchestrator checks `Needs You (Open Queue)`. If the blocker is already `open`, it does not escalate again.
- **Resolution:** When the user answers in Captain, Captain removes the resolved row (or marks it `resolved` briefly until confirmed), records any settled choices under `Decisions (Locked)` and one-way grants under `Explicit Approvals`, and sends `[HUMAN REPLY]` down to the Orchestrator.

## All-Projects Index Template (`captain.md`)

Used when running `/captain` in a Scratch thread or `/captain all`:

```markdown
# Captain (All Projects)

- **Captain thread:** `<captainThreadId>` | <verbatim link>

## Paired Orchestrators
| Project | Project ID | Orchestrator Thread | Ledger | Environment |
| --- | --- | --- | --- | --- |
| `<name>` | `<projectId>` | `<threadId>` \| <verbatim link> | `<slug>.md` | local / `<envId>` |

## Cross-Project Initiatives
- <initiative> -> <linked Orchestrator threads / issues>
```

## External System of Record (Optional)

The local Markdown ledger works out of the box with zero setup. If an external MCP system of record (Linear, Notion, custom memory MCP) is configured under **Standing Preferences**:
- Read open tasks, specs, and decisions directly via MCP without spawning a code worker.
- Mirror newly locked decisions and landed outcomes back to the external store during `/captain reset` and after merges.
- Keep the local ledger as the fast boot cache (still under 120 lines).
