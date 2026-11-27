# t3-captain

**The Capy "Captain" pattern, running natively inside [T3 Code](https://github.com/pingdotgg/t3code).**

Talk to one pinned **Captain** thread per project (plus an optional **Chief of Staff** across projects) instead of babysitting 15 separate threads. The Captain plans, dispatches isolated worktree workers on the right models using T3 Code's built-in MCP server, runs independent cross-family reviews, manages PRs and Guided Reviews, settles finished threads, and surfaces a crisp **"Needs You" Digest**.

[Interactive Architecture Walkthrough](docs/architecture-demo.html)

## Why

Developers love Capy's Captain workflow for one reason: **one conversation to talk to, a crew behind it**. You stop acting as a human router across a dozen tabs.

T3 Code already ships ~90% of the same orchestration primitives in its built-in MCP server (`delegate_task`, `t3_thread_*`, `t3_pending_request`, `t3_project_*`, `pull_request_*`, `watch_pull_request`, `write_pull_request_guides`, `list_issues`, `preview_recording_*`, `t3_environment_links`, `schedule_task`). `t3-captain` turns those raw tools into a disciplined Captain operating loop via a single portable skill.

## Install

Using the [Agent Skills](https://skills.sh) CLI:

```bash
npx skills add mr-karan/t3-captain --skill captain
```

Or copy [`skills/captain`](skills/captain) into your agent's skills directory (`~/.agents/skills/captain`, `~/.claude/skills/captain`, etc.).

## Usage in T3 Code

| Command | What it does |
| --- | --- |
| `/captain` | Pin and initialize the current thread as **`Captain: <project>`**. Plans, dispatches isolated `worktree` workers, runs independent reviews, opens/watches PRs, and settles done work. |
| `/captain chief` | Pin a top-level/Scratch thread as **`Chief of Staff`** to coordinate across all projects, route tasks to Project Captains, and dispatch onto linked remote environments. |
| `/captain digest` | Sweep all open threads, pending questions, PRs, and issues into a 3-section **"Needs You" Digest** (Needs your decision / In flight / Landed & settled). |
| `/captain handoff` | Flush durable project memory to `~/.local/state/t3-captain/<slug>.md` so you can clear context cleanly without losing project state. |

## How Capy Captain maps to T3 Code MCP

| Capy Captain concept | T3 Code built-in MCP tool(s) |
| --- | --- |
| Pinned Captain thread | `t3_thread_organize(action:"pin")`, `t3_thread_update(action:"rename")` |
| Project awareness | `t3_project_list`, `t3_project_read`, `t3_project_create`, `t3_project_clone` |
| Isolated Build crew | `delegate_task(isolation:"worktree", mode:"async")` (auto-wakes Captain; zero polling) |
| Cross-project dispatch | `t3_thread_send(mode:"auto")`, `t3_thread_launch(workspaceStrategy:{type:"worktree"})` |
| Model-per-role routing | `orchestrator_capabilities`, `t3_thread_configure` |
| Decision Queue / Digest | `t3_thread_list(allProjects:true)`, `t3_pending_request`, `t3_thread_read` |
| Sidebar decluttering | `t3_thread_organize(action:"settle"\|"archive"\|"snooze")` |
| PRs, CI & Guided Reviews | `pull_request_*`, `watch_pull_request`, `ci_logs`, `write_pull_request_guides` |
| Issue tracking | `list_issues`, `create_issue`, `set_issue_state`, `link_issue` |
| Visual / video proof | `preview_open`, `preview_snapshot`, `preview_recording_start`/`stop`, `device_screenshot` |
| Remote machines ("Dock") | `t3_environment_links`, `t3_environment_link` + `environmentId` |
| Standing sweeps | `schedule_task`, `list_scheduled_tasks`, `run_scheduled_task_now` |

See [`skills/captain/references/t3-mcp-map.md`](skills/captain/references/t3-mcp-map.md) for the complete reference.

## Model Roster (Optional)

`t3-captain` automatically reads live models from `orchestrator_capabilities`. To pin models per role, create `~/.config/t3-captain/roster.md` (or it falls back to `~/.config/t3-pstack/models.md` if you use [t3-pstack](https://github.com/chhoumann/t3-pstack)):

```markdown
implementer: codex/gpt-6.2-sol reasoningEffort=high
reviewer: antigravity/gemini-4-neon thought_level=high, claudeAgent/claude-opus-5-5 effort=high
planner: claudeAgent/claude-fable-5-2 effort=high
verifier: antigravity/gemini-4-neon thought_level=high
```

The Captain enforces **Implementer != Reviewer** independence so the model family that wrote the code is never the sole reviewer.

## Honest trade-offs vs Capy

- **Sidebar UI:** T3 Code doesn't have a dedicated Captain/Inbox view yet. Pinning 1 Captain per project + letting the Captain `settle` finished worker threads keeps the sidebar clean.
- **Reactive wakeup:** Only `delegate_task` auto-wakes the parent thread; top-level `t3_thread_launch` threads are swept during `/captain digest` or `t3_thread_wait`.
- **Long-lived context:** Keep raw diffs/logs inside worker threads and persist durable state to `~/.local/state/t3-captain/<slug>.md` with `/captain handoff`.

## License

[MIT](LICENSE)
