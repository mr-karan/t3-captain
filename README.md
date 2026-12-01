# t3-captain

A **Captain + Chief of Staff** orchestration skill built natively on [T3 Code](https://github.com/pingdotgg/t3code)'s built-in MCP server.

Talk to one pinned **Captain** thread per project (or one **Chief of Staff** across all projects and linked machines) instead of babysitting 15 tabs. You describe the work; the Captain writes crisp worker briefs, dispatches isolated worktree agents, runs independent cross-family reviews, owns PRs and CI, settles finished threads, and only interrupts you when a human decision is needed.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/architecture-light.png">
  <img alt="t3-captain architecture: Chief of Staff and Project Captains dispatching isolated worktree workers, independent reviewers, and PR/CI workflows over T3 Code MCP" src="assets/architecture-dark.png">
</picture>

## Install

```bash
npx skills add mr-karan/t3-captain --skill captain
```

Or copy [`skills/captain`](skills/captain) directly into your agent's skills directory (`~/.agents/skills/captain`, `~/.claude/skills/captain`, etc.).

## Commands

| Command | Role | What it does |
| --- | --- | --- |
| `/captain` | **Project Captain** | Pins and renames the current thread to `Captain: <project>`, loads its project ledger, reconciles open threads/PRs, and runs the spec, delegation, review, and PR loop. |
| `/captain chief` | **Chief of Staff** | Pins a Scratch or top-level thread as `Chief of Staff` to route work to existing Project Captains, launch cross-project worktree threads, and coordinate linked remote machines. |
| `/captain digest` | **Needs You Digest** | Sweeps unsettled threads, pending user questions, open PRs, and open issues into a 3-section decision queue. |
| `/captain watch` | **Proactive Sweep** | Registers a recurring `schedule_task` sweep that flags stalled workers, pending questions, and ready merges without you having to ask. |
| `/captain handoff` | **Ledger Flush** | Distills active tasks, open PRs, open and locked decisions, and standing preferences into `~/.local/state/t3-captain/<slug>.md` so you can clear context cleanly. |

### Typical session

```text
# In a project thread
/captain
Add idempotency keys to the Stripe webhook handler and fix the flaky retry test.

# Across projects in a Scratch thread
/captain chief
Roll out the new Go 1.24 linter config across api-gateway and billing.

# Morning triage or set up a recurring proactive sweep
/captain digest
/captain watch
```

### Example `/captain digest` output

```markdown
## Needs You Digest (all projects)

### Needs your decision
- **[api-gateway]** Ready to merge PR #418 (token-bucket rate limiter, CI green, 2 independent reviews clean) | [Captain: api-gateway](...) | #418
- **[web-app]** Pending question on OAuth callback error handling: (A) redirect with error code or (B) render inline banner | [auth-callback-fix](...)

### In flight
- **[billing]** Stripe webhook idempotency tests on `codex/gpt-6.2-sol` | [webhook-idempotency](...)
- **[api-gateway]** Independent review of metrics cardinality cap on `claudeAgent/claude-opus-5-5` | [review-metrics-cap](...)

### Landed & settled
- **[infra]** Pin Podman image digests and verify deploy dry-run | #204
```

## How it works

1. **Captain never writes production code, and gets plans blessed first.**
   Except for tiny docs or config edits you explicitly ask to do inline, the Captain stays out of the editor. For multi-task or ambiguous asks, it researches first, resolves defensible defaults, surfaces only genuine unknowns in one pass, and dispatches zero code workers until you bless the plan. For hard-to-undo architectural choices, it asks a fresh planner for an unbiased second opinion without leaking its own preference.

2. **Reactive worktree delegation with scored `Implementer != Reviewer` gates and irrefutable proof.**
   Same-project workers launch via `delegate_task(isolation:"worktree", mode:"async")` (critical-path lanes first, pinned to a fresh base SHA). The Captain ends its turn and sleeps; T3 Code wakes it automatically when a worker finishes (no polling loops, no `sleep`). Workers must return real executed/pass/fail check counts (and test callers of shared auth/billing/gate helpers) or visual proof (screenshots, recordings, live preview links), never bare exit 0 self-reports. Independent reviewers on a different model family score extra findings `Frequency x Severity` (blocking at `>= 15`, or `>= 8` severity on money/privacy/auth) and close nitpicking after Round 2.

3. **PR, CI, Guided Review, and proactive sweeps.**
   The Captain opens and updates PRs (`pull_request_create`), generates T3 Code's structured review tour (`write_pull_request_guides`), watches CI and review threads (`watch_pull_request`), inspects failing logs (`ci_logs`), and dispatches fixes autonomously. With `/captain watch`, a standing `schedule_task` sweeps stalled workers and pending decisions proactively (and external Chief of Staff clients can subscribe directly to T3 Code's `io.modelcontextprotocol/events` stream for `thread.run_settled` and `thread.needs_input`). It stops before any one-way merge, deploy, or deletion unless you gave an unambiguous approval.

4. **Thin context, locked decisions, pluggable memory, clean sidebar.**
   Raw diffs, build logs, and file dumps stay inside worker threads. Long-lived state persists outside the repo at `~/.local/state/t3-captain/<project-slug>.md` (and `chief-of-staff.md`), capped under 120 lines, with separate **Open Decisions** and **Decisions (Locked)** sections so settled choices do not silently invert over long runs (and optional hooks to sync an external MCP task or memory server if configured). Once work merges or research is recorded, the Captain calls `t3_thread_organize(action:"settle")` on finished worker threads so the sidebar holds only Captains and active blockers.

## T3 Code MCP primitives used

| Capability | T3 Code MCP tools |
| --- | --- |
| Pin, rename & declutter | `t3_thread_organize` (`pin`, `settle`, `archive`, `snooze`), `t3_thread_update` |
| Discovery & search | `t3_project_list`, `t3_project_read`, `t3_thread_list`, `t3_thread_search`, `t3_thread_read` |
| Isolated crew | `delegate_task` (`isolation:"worktree"`, `mode:"async"`), `task_cancel` |
| Cross-project & steering | `t3_thread_launch`, `t3_thread_send` (`auto`, `steer`, `queue`, `freshContext`), `t3_queue`, `t3_thread_interrupt`, `t3_thread_transfer` |
| Decisions & blockers | `t3_pending_request`, `ask_question`, `request_secret` |
| Model routing | `orchestrator_capabilities`, `t3_thread_configure` |
| PRs, CI & Guided Review | `pull_request_*`, `watch_pull_request`, `unwatch_pull_request`, `ci_logs`, `ci_rerun`, `write_pull_request_guides`, `read_pull_request_guide` |
| Issues | `list_issues`, `read_issue`, `create_issue`, `comment_on_issue`, `set_issue_state`, `link_issue`, `unlink_issue` |
| Visual proof | `preview_open`, `preview_snapshot`, `preview_recording_start`, `preview_recording_stop`, `device_open`, `device_screenshot` |
| Remote environments | `t3_environment_links`, `t3_environment_link` (with `environmentId`) |
| Standing sweeps | `schedule_task`, `list_scheduled_tasks`, `delete_scheduled_task`, `run_scheduled_task_now` |

Full mapping and workflow rules live in [`skills/captain/SKILL.md`](skills/captain/SKILL.md) and [`skills/captain/references/t3-mcp-map.md`](skills/captain/references/t3-mcp-map.md).

## Model routing

On first run in a thread, the Captain calls `orchestrator_capabilities` once to discover live enabled providers and models. Role assignments resolve in order:

1. `~/.config/t3-captain/roster.md` (optional dedicated roster)
2. `~/.config/t3-pstack/models.md` (automatic fallback if present)
3. Live `orchestrator_capabilities` defaults, picking distinct model families for `implementer` vs `reviewer`

Example `~/.config/t3-captain/roster.md`:

```markdown
implementer: codex/gpt-6.2-sol reasoningEffort=high
reviewer: antigravity/gemini-4-neon thought_level=high, claudeAgent/claude-opus-5-5 effort=high
planner: claudeAgent/claude-fable-5-2 effort=high
verifier: antigravity/gemini-4-neon thought_level=high
```

The Captain never invents a provider or silently switches away from a model you explicitly request.

## Trade-offs & limits

- **Sidebar relies on pinning and settling:** T3 Code does not have a dedicated Captain inbox view. Keeping the sidebar readable depends on pinning one Captain per project (plus one Chief of Staff) and letting the Captain `settle` finished worker threads.
- **Wakeup asymmetry (`delegate_task` vs `t3_thread_launch`):** Only `delegate_task` automatically wakes the parent thread on completion. Top-level threads started via `t3_thread_launch` (used by Chief of Staff across projects) are checked via `/captain digest` or awaited with `t3_thread_wait`.
- **Long-lived context still grows:** Keeping diffs inside worker threads stretches a Captain thread far, but not forever. Use `/captain handoff` periodically to flush durable state to `~/.local/state/t3-captain/<slug>.md` and reset context cleanly.

## License

[MIT](LICENSE)
