# Durable State Ledger

Long-lived Captain threads survive context compaction and restarts by keeping a compact Markdown ledger outside the repo:

- Project Captain: `~/.local/state/t3-captain/<project-slug>.md`
- Chief of Staff: `~/.local/state/t3-captain/chief-of-staff.md`

Keep each ledger under **120 lines**. Delete settled items once merged so the file stays fast to read on every boot.

## Project Ledger Template

```markdown
# Captain: <project>

- **Project ID:** `<projectId>`
- **Repo:** `/abs/path/to/repo`
- **Captain thread:** <verbatim link>
- **Default branch:** `main`
- **Merge policy:** stop for human approval (unless authorized per task)

## Standing Preferences
- <project-specific conventions, test commands, or model overrides>
- External store (optional): <MCP server/tool name for tasks or memory, e.g. Linear / Notion / custom MCP; omit to use this file only>

## In Flight
- `<taskId or threadId>` | <role> (`<provider/model>`) | <branch> | <1-line goal> | <PR/issue URL>

## Open Decisions
- `<id>`: <unresolved question or design fork awaiting human call> | options: <A / B> | <thread link>

## Explicit Approvals (One-Way Grants)
- `YYYY-MM-DD`: "<user's exact words>" | scope: <PR/branch/target/limits> (only log unambiguous yeses; conditional or questioning replies are not approval)

## Decisions (Locked)
- `YYYY-MM-DD`: <settled architectural or product decision; workers and future Captain sessions MUST NOT silently invert this unless explicitly overridden by the user>
```

## External System of Record (Optional)

The local Markdown ledger works on day one with zero setup. If the user has an external MCP system of record (task tracker, docs, or memory server) configured under **Standing Preferences**:
- Read open tasks, plans, and decisions directly via MCP from the Captain thread without spawning a code worker.
- Mirror newly locked decisions and completed outcomes back to the external store during `/captain handoff` and after merges.
- Keep the local Markdown file as the fast boot cache (still capped under 120 lines).

## Chief of Staff Ledger Template

```markdown
# Chief of Staff

- **Thread:** <verbatim link>

## Project Captains
| Project | Project ID | Captain Thread | Environment |
| --- | --- | --- | --- |
| `<name>` | `<projectId>` | <verbatim link> | local / `<envId>` |

## Cross-Project Initiatives
- <initiative> -> <linked Captain threads / issues>
```
