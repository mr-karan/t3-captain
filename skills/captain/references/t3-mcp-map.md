# Captain to T3 Code MCP Map

Exact mapping from Captain and Chief of Staff orchestration primitives to T3 Code's built-in MCP server tools (`apps/server/src/mcp/toolkits/`).

| Captain capability | T3 Code MCP tool(s) | Notes |
| --- | --- | --- |
| Pin & name the Captain | `t3_thread_organize(action:"pin")`, `t3_thread_update(action:"rename")` | Keep 1 pinned Captain per project (`Captain: <project>`) and 1 `Chief of Staff`. |
| Discover projects & scripts | `t3_project_list`, `t3_project_read`, `t3_project_create`, `t3_project_clone` | Read saved build/test/preview scripts before briefing workers. |
| Discover & search threads | `t3_thread_list`, `t3_thread_search`, `t3_thread_read` | Use `allProjects:true, settled:false` for cross-project digests. Always cite returned `link` verbatim. |
| Spawn isolated crew | `delegate_task(isolation:"worktree", mode:"async")` | Preferred for same-project workers: T3 wakes the Captain automatically on completion. Never poll `task_status`. Calls in one turn start serially (~6s each), so dispatch critical-path lanes first; `isolation:"worktree"` starts from local HEAD (fetch/switch to explicit `origin/main` SHA in brief if local lags). |
| Spawn cross-project thread | `t3_thread_launch(workspaceStrategy:{type:"worktree", ...})` | Use from Chief of Staff for another project, or when an independent top-level thread with `outputSchema` is needed. |
| Steer, queue, cancel | `t3_thread_send(mode:"steer"\|"queue")`, `t3_queue`, `task_cancel`, `t3_thread_interrupt`, `t3_thread_read(view:"activity")` | Use `t3_thread_read(view:"activity", limit:10, maxCharsPerItem:2000)` to inspect stalled children. Use `task_cancel` for `delegate_task` children, `t3_thread_interrupt` only for top-level threads. |
| Declutter sidebar | `t3_thread_organize(action:"settle"\|"archive"\|"snooze")` | Settle completed worker threads after merging or recording findings, and `git worktree remove` merged worktrees. |
| Decision queue / blockers | `t3_pending_request(action:"list"\|"read"\|"respond")`, `ask_question`, `request_secret` | Check pending questions on waiting threads; never approve permission prompts via `t3_pending_request`. Always place `ask_question` last in a turn so it does not block incoming worker wakeups. |
| Model routing | `orchestrator_capabilities`, `t3_thread_configure` | Call `orchestrator_capabilities` once per thread; pass options in `target.options`. |
| PR lifecycle & Guided Review | `pull_request_create`, `pull_request_read`, `pull_request_review`, `pull_request_respond`, `pull_request_merge`, `watch_pull_request`, `unwatch_pull_request`, `ci_logs`, `ci_rerun`, `write_pull_request_guides`, `read_pull_request_guide` | Call `write_pull_request_guides` when opening a non-trivial PR so the human gets a structured review tour. |
| Issue tracker | `list_issues`, `read_issue`, `create_issue`, `comment_on_issue`, `set_issue_state`, `link_issue`, `unlink_issue` | Link every issue taken on or filed to the thread working it. |
| Visual & E2E proof | `preview_open`, `preview_snapshot`, `preview_recording_start`, `preview_recording_stop`, `device_open`, `device_screenshot`, `html_preview`, `html_render` | Require irrefutable proof (screenshots, recordings, preview URLs, or E2E check matrices) instead of relying on unit tests or worker self-reports. |
| Remote machines | `t3_environment_links`, `t3_environment_link` + `environmentId` | Pass `environmentId` to target linked remote hosts from Chief of Staff. |
| Proactive sweeps (`/captain watch`) | `schedule_task`, `list_scheduled_tasks`, `delete_scheduled_task`, `run_scheduled_task_now` | Standing sweeps that detect stalled threads/PRs and surface a `Needs You` digest only when action is needed. |
| Outside-agent event stream | `io.modelcontextprotocol/events` (SEP-3415 over `https://<env>/mcp`) | Protocol-level events for **outside** MCP clients (not listed inside T3 threads): poll, SSE `events/stream`, or HTTPS webhooks (1-hour leases, 1,000-event buffer) for `thread.run_settled`, `thread.needs_input`, `pr.watch_wake`, and `workflow.needs_input`. Use `t3_thread_launch` + `t3_thread_send` when running Chief of Staff from an external MCP-Events client. |
| Context handoff | `t3_thread_transfer(action:"fork"\|"merge_back")`, `t3_thread_send(freshContext:true)` | Pair with `~/.local/state/t3-captain/<slug>.md` to keep Captain context small. |

## Roster Resolution Order

1. `~/.config/t3-captain/roster.md` (optional dedicated Captain roster)
2. `~/.config/t3-pstack/models.md` (reuses existing `t3-pstack` role mappings if present)
3. Live `orchestrator_capabilities` defaults (picking distinct families for Implementer vs Reviewer)

Example `~/.config/t3-captain/roster.md`:

```markdown
implementer: codex/gpt-6.2-sol reasoningEffort=high
reviewer: antigravity/gemini-4-neon thought_level=high, claudeAgent/claude-opus-5-5 effort=high
planner: claudeAgent/claude-fable-5-2 effort=high
verifier: antigravity/gemini-4-neon thought_level=high
```
