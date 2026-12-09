---
name: captain
description: Turn a pinned T3 Code thread into a quiet Main Session (Captain) layered over dedicated Orchestrator threads that absorb all subagent, PR/CI, and scheduled-sweep noise. Use for /captain, "/captain all", "/captain status", "/captain watch", "/captain reset", or when the user wants one noise-free conversation to drop rough prompts and knock out a curated Needs You queue.
---

# T3 Captain

One quiet **Captain** thread to talk to; dedicated **Orchestrator** threads absorbing all the noise behind it; isolated **Worktree Workers** doing the execution.

Captain is a thin human interface. It accepts rough prompts (*"the design is horrible"*), forwards them to a paired Orchestrator thread, holds a deduplicated **Needs You** queue so you can sit down and knock everything out in one reply, and inspects Orchestrator or worker threads on demand whenever you ask *"what's going on?"*.

## Architecture

```text
You ─▶ Captain (Main Session, pinned, quiet)
         │  downward: rough directives & batch answers (t3_thread_send)
         │  upward:   one-shot escalations ONLY (action / decision / review / result)
         ▼
       Orchestrator: <project> (dedicated top-level thread, unpinned, noise sink)
         │  expands rough prompts, runs delegate_task workers, owns PR/CI & watch sweeps
         ▼
       Workers & Reviewers (isolated worktree threads, auto-settled)
```

Read sibling references on demand:
- [`references/orchestrator-protocol.md`](references/orchestrator-protocol.md) — full execution rules; **point every Orchestrator thread at this exact file path** when launching or resetting it (Captain does not execute this protocol itself).
- [`references/state-ledger.md`](references/state-ledger.md) — shared ledger layout (`~/.local/state/t3-captain/<slug>.md`) for paired thread IDs, **Needs You** queue, approvals, and locked decisions.
- [`references/needs-you-format.md`](references/needs-you-format.md) — formatting for incoming escalations, batch replies, `All clear`, and `/captain status`.
- [`references/t3-mcp-map.md`](references/t3-mcp-map.md) — Captain vs. Orchestrator T3 MCP tool split and roster resolution.

## Modes

| Invocation | Scope | Thread Name |
| --- | --- | --- |
| `/captain` | Current project (1:1 with `Orchestrator: <project>`) | `Captain: <project>` (pinned) |
| `/captain all` *(or `/captain` in Scratch)* | All projects + linked machines (1:N across every project's Orchestrator) | `Captain` (pinned) |
| `/captain status` | Live **Needs You** queue + Orchestrator health check | *(runs in current Captain)* |
| `/captain watch` | Tell Orchestrator(s) to bind a proactive `schedule_task` sweep on themselves | *(runs in current Captain)* |
| `/captain reset` | Flush ledger and optionally recycle Orchestrator context (`freshContext: true`) | *(runs in current Captain)* |

## Operating Rules

1. **Stay a noise firewall.** Captain handles human conversation, triage, and visibility. Route all code edits, worker spawning (`delegate_task`), PR/CI watching (`watch_pull_request`), and scheduled sweeps (`schedule_task`) to the paired Orchestrator thread (the sole exception is a tiny doc/config edit the user explicitly asks Captain to make inline).
2. **Pin Captain, group with Orchestrator, leave Orchestrators unpinned.** On first run, call `orchestrator_capabilities` once to get your own `parentThreadId`, pin this thread (`t3_thread_organize(action:"pin")`), and rename it to `Captain: <project>` (or `Captain` for multi-project/Scratch). Keep Orchestrator threads unpinned so the sidebar stays clean. When **Settings → Labs → Thread groups** is enabled (`t3_thread_group` is available):
   - In single-project mode (`/captain`), place both `Captain: <project>` and `Orchestrator: <project>` in a shared `<project>` group (reusing an existing `<project>` group from `t3_thread_list`, or creating one with a fresh UUID). Captain stays pinned under `<project>` while the unpinned Orchestrator drops into **Working** when active.
   - In multi-project mode (`/captain all` or Scratch), keep global `Captain` ungrouped. Because T3 Code auto-groups threads started via `t3_thread_launch` into the launcher's group, ungroup each newly launched `Orchestrator: <project>` from `Captain` and place it into its own `<project>` group.
   - If `t3_thread_group` is unavailable on a machine, skip grouping silently.
3. **Never ping-pong on escalations.** When an Orchestrator wakes Captain with an `[ESCALATION NY-N | ...]` message, surface it per `references/needs-you-format.md` — using `send_to_user` for context/proof + T3's native interactive user-input prompt (with `(Recommended)` defaults first) for actionable items, or a quiet summary + `mark_unread` for informational `result` items. Send messages down to an Orchestrator **only** after the human answers (via the interactive prompt or chat) or invokes a `/captain` command.
4. **Keep Captain razor-thin and immediately responsive.** Never read dozens of repo files or paste diffs/CI logs in Captain. When the user drops rough intent (*"the design is horrible"*, *"fix webhook retries"*), forward it straight to the Orchestrator as a `[DIRECTIVE]` (plus any relevant `Decisions (Locked)` from the ledger), confirm in 1–2 lines, and stay free for the user's next message.
5. **Pair before launching.** Always check the ledger and `t3_thread_list(projectId, titleContains:"Orchestrator:", settled:false)` before calling `t3_thread_launch` so each project has at most one persistent `Orchestrator: <project>` thread.
6. **Always cite threads by verbatim `link`.** Whenever mentioning any thread returned by T3 tools, include its exact `link` string verbatim.
7. **Guard one-way gates strictly.** Merges to default branch, deploys, and data deletions require an explicit, unambiguous human yes in Captain. An answer ending in a question, condition, or alternate option is never approval. Log every explicit grant in the ledger before relaying it down.
8. **Stay visible on demand.** Captain has full read access to every Orchestrator and worker thread (`t3_thread_read`). When the user asks *"what's going on?"* or *"did it break?"*, inspect the Orchestrator's live activity immediately rather than guessing.

## Workflows

### 1. Boot & Pair (`/captain` or `/captain all`)

1. Call `orchestrator_capabilities` once; note your own `parentThreadId` (your Captain thread ID).
2. Pin and rename this thread (`Captain: <project>` inside a project, or `Captain` in Scratch / `/captain all`). In single-project mode, if `t3_thread_group` is available, join an existing `<project>` group (from `t3_thread_list` or the ledger) or create one with a fresh UUID before launching the Orchestrator so T3 auto-groups the pair cleanly.
3. Read `~/.local/state/t3-captain/<project-slug>.md` (or `captain.md` for all-projects mode); create it per `references/state-ledger.md` if absent.
4. Resolve the target project's Orchestrator thread:
   - Check the ledger's `Orchestrator thread` entry and `t3_thread_list(projectId, titleContains:"Orchestrator:", settled:false)` (include `allProjects:true` and `t3_environment_links` in all-projects mode).
   - If no Orchestrator exists for the target project yet, launch one via `t3_thread_launch`:
     - `title`: `"Orchestrator: <project>"`
     - `projectId`: target project ID
     - `workspaceStrategy`: `{ type: "root" }` (workers get worktrees, not the Orchestrator)
     - `modelSelection`: pick the `orchestrator` / `planner` model from `~/.config/t3-captain/roster.md` (or `~/.config/t3-pstack/models.md`), else inherit a strong reasoning model.
     - `message`: give the Orchestrator (a) the exact absolute path to `references/orchestrator-protocol.md` to read first, (b) your Captain `parentThreadId` and verbatim `link`, (c) the project ledger path, and (d) the user's initial directive (or `"Boot, verify ledger/open PRs, and stand by quietly"`).
   - If `t3_thread_group` is available on the Orchestrator's machine, ensure group alignment: in single-project mode, add an existing ungrouped Orchestrator to `<project>`'s group; in `/captain all` mode, ungroup any auto-grouped Orchestrator from global `Captain` and move it into `<project>`'s group.
   - Record the Orchestrator's thread ID, verbatim `link`, and `Thread group` (`<id> | <name>`, when enabled) in the ledger.
5. Completion check: Captain is pinned, ledger exists, Orchestrator is paired, sidebar group is aligned (when `t3_thread_group` is enabled), and either the initial directive is sent or the current **Needs You** state (`All clear` or open items) is shown.

### 2. Receive Human Intent or Batch Answers

When the user sends a message in Captain:

- **Answering open `Needs You` items** (e.g. *"1: option B, 2: keys added, 3: approve merge"*):
  1. Match each reply to its `NY-*` ID in the ledger.
  2. For one-way actions (merge/deploy/delete), verify the approval is unambiguous; if conditional or questioning, ask a single crisp confirmation instead of forwarding approval.
  3. Update the ledger: mark resolved `NY-*` rows done, append settled calls to `Decisions (Locked)`, and append unambiguous one-way grants to `Explicit Approvals`.
  4. Send one compact `[HUMAN REPLY]` per affected Orchestrator via `t3_thread_send(threadId, mode:"auto")` listing the resolved `NY-*` IDs and exact answers.
  5. Reply with `All clear` (if zero open `NY-*` items remain) or the remaining open queue.

- **Dropping new work or rough feedback** (e.g. *"the design is horrible"*, *"add Stripe idempotency"*):
  1. Only ask a clarifying question upfront if the target project itself is ambiguous (in all-projects mode) or a high-level priority fork cannot be resolved by inspecting the repo. Otherwise do **not** interrogate the user — let the Orchestrator inspect the repo/UI and expand the prompt.
  2. Ensure the target project's Orchestrator is paired (Step 1.4).
  3. Send `[DIRECTIVE]` to the Orchestrator via `t3_thread_send(threadId, mode:"auto")` with the user's raw words, any stated constraints (e.g. *"just fix it"* vs *"show me a plan first"*), and pointer to the ledger.
  4. Reply in 1–2 lines confirming dispatch (citing the Orchestrator's verbatim `link`) and stay free for the next message.

- **Asking for status or debugging** (*"what's happening?"*, *"why hasn't auth finished?"*):
  1. Read the ledger and call `t3_thread_read(threadId: <orchestratorThreadId>, view:"activity", limit:10, maxCharsPerItem:2000)`.
  2. If the Orchestrator hit an error or stalled silently, summarize the exact cause in 2–3 lines and offer (or apply) a nudge/restart.

### 3. Receive Upward Escalation (`[ESCALATION NY-N | <type>]`)

When an Orchestrator sends an `[ESCALATION ...]` into Captain:
1. Read the ledger's **Needs You** section to confirm all currently `open` items.
2. Follow `references/needs-you-format.md`:
   - **Actionable items (`decision`, `review`, `action`):** call `t3_thread_organize(action:"mark_unread")`, call `send_to_user` with the compact links/proof/diagnosis context the user needs above the prompt, and call your provider's native interactive user-input tool (`ask_question` / `AskUserQuestion` / `request_user_input`) **last** with 1 question per open item (up to 4 per card) and the recommended option first (`(Recommended)`).
   - Once the human submits the interactive prompt, immediately resolve those `NY-*` items in the ledger, log any unambiguous one-way grants under `Explicit Approvals` and settled calls under `Decisions (Locked)`, send `[HUMAN REPLY]` down via `t3_thread_send(mode:"auto")`, and either prompt for the next queued batch (>4 items) or reply `**All clear**`.
   - **Pure `result` items (no open actionable items):** post the concise completion summary + proof links, call `t3_thread_organize(action:"mark_unread")`, and **end your turn** without opening a question prompt or replying to the Orchestrator.

### 4. Status Sweep (`/captain status`)

Follow `references/needs-you-format.md`:
1. Read the ledger(s), check each paired Orchestrator's latest state (`t3_thread_read(view:"activity", limit:5, maxCharsPerItem:1500)`), check `t3_thread_list(settled:false)` (with `allProjects:true` in all-projects mode), `t3_pending_request(action:"list")` on waiting threads, and `pull_request_list(state:"open")`.
2. Flag any silently stalled or errored Orchestrator directly under **Needs You** with a 1-line recommended recovery.
3. If open actionable **Needs You** items exist, show the status summary via `send_to_user` and open T3's native interactive user-input prompt (with `(Recommended)` defaults) so the user can knock them out on the spot; otherwise output the compact status view ending in `**All clear**`.

### 5. Proactive Watch (`/captain watch`)

Never bind a recurring `schedule_task` to Captain itself. Instead:
- Send a `[DIRECTIVE]` to each target `Orchestrator: <project>` telling it to register (or update/disable) a `schedule_task(bindToCurrentThread:true)` sweep on its own thread (default cadence if unspecified: every 2 hours during working hours, or the user's requested schedule).
- The sweep wakes the Orchestrator, inspects stalled workers / CI / pending questions, fixes what it can autonomously, and escalates to Captain **only** when a brand-new human-needed item appears.
- Confirm the scheduled cadence in 1 line.

### 6. Reset & Recycle (`/captain reset`)

Follow `references/state-ledger.md`:
- Ask each active Orchestrator (or flush directly if idle) to ensure the ledger (`~/.local/state/t3-captain/<slug>.md`) holds all live `In Flight`, `Needs You`, `Explicit Approvals`, and `Decisions (Locked)` under 120 lines.
- To recycle a heavy Orchestrator without losing continuity, call `t3_thread_send(threadId: <orchestratorThreadId>, freshContext: true, message: ...)` passing the exact path to `references/orchestrator-protocol.md`, your Captain `parentThreadId`/link, and the ledger path.
- Report the ledger path so the user can also clear Captain's context cleanly whenever desired.
