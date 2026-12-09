# Captain & Orchestrator T3 Code MCP Map

Exact split of T3 Code's built-in MCP server tools between **Captain (Main Session)** and **Orchestrator** threads. Keeping execution, PR/CI, and scheduling tools strictly in the Orchestrator is what guarantees zero noise in Captain.

## Captain (Main Session) — Minimal Tool Surface

| Capability | T3 Code MCP tool(s) | Notes |
| --- | --- | --- |
| Boot & identity | `orchestrator_capabilities` | Call once on boot to read `parentThreadId` (Captain's own ID) and live provider catalog. |
| Pin, rename, group & notify | `t3_thread_organize(action:"pin"\|"mark_unread")`, `t3_thread_update(action:"rename")`, `t3_thread_group(action:"group"\|"ungroup")` | Pin Captain once (`Captain: <project>` or `Captain`); mark unread on escalations; when Thread Groups is enabled, group `Captain: <project>` + `Orchestrator: <project>` under `<project>` (and keep global `/captain all` ungrouped from per-project Orchestrators). |
| Interactive Needs You UI | `send_to_user` + native user-input (`ask_question` / `AskUserQuestion` / `request_user_input`) | Call `send_to_user` for compact links/proof/diagnosis above the card, then batch up to 4 open `NY-*` items into T3's native step-through user-input panel with `(Recommended)` defaults first. |
| Pair Orchestrator | `t3_thread_list`, `t3_project_list`, `t3_thread_launch` | Reuse an existing `Orchestrator: <project>` thread if present; otherwise launch one with `workspaceStrategy:{type:"root"}`, left unpinned. |
| Relay directives & answers | `t3_thread_send(mode:"auto"\|"freshContext")` | Downward `[DIRECTIVE]` and `[HUMAN REPLY]`, plus `freshContext:true` to recycle a heavy Orchestrator. |
| On-demand visibility | `t3_thread_read`, `t3_thread_search`, `t3_pending_request(action:"list"\|"read")`, `pull_request_list` | Inspect Orchestrator/worker activity when the user asks *"what's going on?"* or runs `/captain status` — prevents blind spots if an Orchestrator stalls. |
| Multi-machine routing | `t3_environment_links`, `t3_environment_link` + `environmentId` | Route from global `Captain` (`/captain all`) to Orchestrators on linked remote machines. |

## Orchestrator — Execution & Noise-Sink Tool Surface

| Capability | T3 Code MCP tool(s) | Notes |
| --- | --- | --- |
| Spawn isolated crew | `delegate_task(isolation:"worktree", mode:"async")` | Preferred for implementation, research, planning, and independent review. Wakes **Orchestrator** on completion; never poll `task_status`. Calls in one turn start serially, so dispatch critical-path lanes first. |
| Steer, inspect & cancel | `t3_thread_read(view:"activity")`, `t3_thread_send(mode:"steer")`, `task_cancel` | Inspect stalled workers with `limit:10, maxCharsPerItem:2000`. Use `task_cancel` for `delegate_task` children (never `t3_thread_interrupt` on a `childThreadId`). |
| Prompt expansion & proof | `t3_project_read`, `preview_open`, `preview_snapshot`, `preview_recording_start`, `preview_recording_stop`, `device_open`, `device_screenshot`, `html_preview`, `html_render` | Diagnose rough prompts (*"the design is horrible"*) and collect irrefutable visual proof before escalating to Captain. |
| PR lifecycle & CI watch | `pull_request_create`, `pull_request_read`, `pull_request_update`, `pull_request_merge`, `watch_pull_request`, `unwatch_pull_request`, `ci_logs`, `ci_rerun`, `write_pull_request_guides` | Top-level Orchestrator threads can own `watch_pull_request` (delegated children cannot). All CI/review wakes land here, keeping Captain silent until ready. |
| Issue tracker | `list_issues`, `read_issue`, `create_issue`, `comment_on_issue`, `set_issue_state`, `link_issue`, `unlink_issue` | Link every issue taken on or filed. |
| Proactive watch sweeps | `schedule_task(bindToCurrentThread:true)`, `list_scheduled_tasks`, `delete_scheduled_task`, `run_scheduled_task_now` | Bind `/captain watch` sweeps to the **Orchestrator** thread so quiet sweeps never wake Captain. |
| Upward escalation | `t3_thread_send(threadId:<captainThreadId>, mode:"auto")` | One-shot `[ESCALATION NY-N | action\|decision\|review\|result]` only when human action is genuinely needed. |
| Secrets | `request_secret` | Request credentials/tokens securely without putting them in chat. |
| Sidebar & worktree cleanup | `t3_thread_organize(action:"settle"\|"archive")`, `git worktree remove` | Settle finished worker threads and clean merged worktrees automatically. |
| External event clients | `io.modelcontextprotocol/events` (SEP-3415 over `https://<env>/mcp`) | Optional protocol-level event stream (poll, SSE `events/stream`, webhooks) for outside MCP clients tracking `thread.run_settled`, `thread.needs_input`, and `pr.watch_wake`. |

## Model Roster Resolution

Both Captain (when launching an Orchestrator) and the Orchestrator (when dispatching workers) resolve models in order:

1. `~/.config/t3-captain/roster.md` (dedicated roster)
2. `~/.config/t3-pstack/models.md` (automatic fallback if present)
3. Live `orchestrator_capabilities` defaults, keeping distinct model families for `implementer` vs. `reviewer`

Example `~/.config/t3-captain/roster.md`:

```markdown
orchestrator: claude/claude-opus-5-5 effort=high
expander: antigravity-personal/gemini-4-neon thought_level=high
expander_mode: always # always | rough_only (default) | off
planner: claude/claude-fable-5-2 effort=high
implementer: codex/gpt-6.2-sol reasoningEffort=high
reviewer: antigravity-personal/gemini-4-neon thought_level=high, claude/claude-opus-5-5 effort=high
verifier: antigravity-personal/gemini-4-neon thought_level=high
```

- Set `expander` to dedicate a specific provider/model to prompt expansion (runs as a read-only `delegate_task(role:"research", isolation:"shared")`).
- Set `expander_mode: always` to expand every incoming directive before dispatching code workers, or leave `rough_only` to expand only brief/subjective prompts. Per-project overrides can be placed under `Standing Preferences` in the project ledger.
