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

## In Flight
- `<taskId or threadId>` | <role> (`<provider/model>`) | <branch> | <1-line goal> | <PR/issue URL>

## Waiting on Human
- <question or PR ready for merge>

## Recent Decisions
- `YYYY-MM-DD`: <durable architectural or product decision so future workers do not re-litigate it>
```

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
