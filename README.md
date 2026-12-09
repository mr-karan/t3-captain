# t3-captain

A **quiet Main Session (`Captain`) layered over noise-absorbing `Orchestrator` threads**, built natively on [T3 Code](https://github.com/pingdotgg/t3code)'s MCP server.

Instead of talking directly to a noisy orchestrator whose log scrolls with subagents starting/finishing, CI retries, review loops, and automated reminders, **Captain** puts a thin human-facing layer on top:

- **Captain** *(pinned Main Session)* stays quiet. You drop rough intent (*"the design is horrible"*), ask *"what's going on?"*, or sit down to knock out a numbered **Needs You** queue in one reply until it reads **All clear**.
- **Orchestrator** *(dedicated top-level thread per project, unpinned)* absorbs 100% of machine noise — worker completions, `watch_pull_request` CI/review wakes, and `/captain watch` sweeps. It expands rough prompts into concrete diagnoses and specs, runs builds and independent reviews, and pushes each human-needed item upward **once** with a stable ID.
- **Workers** *(isolated worktree threads)* write code, capture proof, run cross-family reviews, and auto-settle when done.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/architecture-light.png">
  <img alt="t3-captain architecture: You talk to a quiet pinned Captain (Main Session), which pairs with unpinned Orchestrator threads that absorb all delegate_task, PR/CI, and schedule_task noise and manage isolated worktree workers" src="assets/architecture-dark.png">
</picture>

## Install

```bash
npx skills add mr-karan/t3-captain --skill captain
```

Or copy [`skills/captain`](skills/captain) directly into your agent's skills directory (`~/.agents/skills/captain`, `~/.claude/skills/captain`, etc.).

## Commands

| Command | Scope | What it does |
| --- | --- | --- |
| `/captain` | Current project | Pins and names this thread `Captain: <project>`, pairs (or launches) `Orchestrator: <project>`, groups them under `<project>` when Thread Groups is enabled, and loads the shared project ledger. |
| `/captain all` *(or `/captain` in Scratch)* | All projects + linked machines | Pins a single workspace-wide `Captain` thread that routes across every project's `Orchestrator: <project>` thread and remote environments. |
| `/captain status` | Paired Orchestrator(s) | Sweeps the **Needs You** queue, live Orchestrator activity (catching silent stalls/errors), open PRs, and pending questions. |
| `/captain watch` | Paired Orchestrator(s) | Binds a recurring `schedule_task` sweep on the **Orchestrator** thread (never on Captain). Quiet sweeps stay silent upward; only new blockers wake Captain. |
| `/captain reset` | Ledger + Orchestrator | Flushes live state to `~/.local/state/t3-captain/<slug>.md` and optionally recycles a heavy Orchestrator thread via `freshContext: true` without disturbing Captain. |

### Typical session

```text
# Drop rough feedback in your pinned Captain thread
/captain
The design on the billing page is horrible. Also add idempotency keys to the Stripe webhook handler.

# Captain forwards straight to Orchestrator: billing and stays free.
# Behind the scenes, the Orchestrator inspects the billing UI + code,
# dispatches the webhook fix + reviews + CI autonomously, and expands
# "the design is horrible" into a concrete diagnosis + proposal.
```

When you sit back down, Captain has **zero worker/CI spam** — it posts compact links/proof via `send_to_user` and opens T3 Code's native interactive **Ask User Input** card with `(Recommended)` defaults pre-ordered so you can click or press Enter through every item (or attach screenshots / type tweaks in `Other`):

```markdown
# Shown verbatim above the interactive card (via send_to_user):
### Needs You (2) — Context & Proof
- NY-4 · decision · [billing] Redesign diagnosis: (1) cramped 4-col plan cards,
  (2) low-contrast muted labels, (3) invoice history below fold | [Orchestrator: billing](...)
- NY-5 · review · [billing] PR #418 (Stripe webhook idempotency): 38/38 checks green,
  2 independent reviews clean, Guided Review ready | [Orchestrator: billing](...) | #418

# Interactive T3 Code User-Input Panel (2 questions, step-through):
Q1/2 [NY-4 · billing]: Approve the 3-part billing page redesign?
  ● (Recommended) Approve full redesign plan
  ○ Keep layout, only fix contrast & spacing
  ○ Hold / skip for now
  ✎ Other (custom text + image/file attachments)

Q2/2 [NY-5 · billing]: PR #418 (Stripe webhook idempotency) is green — merge to main?
  ● (Recommended) Merge PR #418 to main
  ○ Request changes
  ○ Hold for later
```

You click through both defaults and submit → Captain logs your explicit approval, relays both answers down to the Orchestrator, and returns:

```markdown
**All clear** — relayed to [Orchestrator: billing](...). Nothing needs you.
```

## Why two layers above workers?

A single Captain thread that also runs `delegate_task`, `watch_pull_request`, and `schedule_task` still gets flooded with wakeups, burying genuine asks and forcing you to scroll through noise. Splitting **Captain** from **Orchestrator** fixes that cleanly on T3 Code:

1. **Orchestrator is a dedicated top-level thread (`t3_thread_launch`), not a `delegate_task` child.**
   In T3 Code, delegated children cannot call `watch_pull_request` and wake their parent whenever a turn ends. A dedicated top-level `Orchestrator: <project>` thread can own `delegate_task` wakes, PR/CI watches, and `schedule_task(bindToCurrentThread: true)` sweeps independently — waking Captain **only** when it explicitly sends a structured `[ESCALATION NY-N | ...]` via `t3_thread_send`.
2. **Configurable prompt expansion without upfront interrogation.**
   Rough prompts (*"the design is horrible"*, *"checkout feels flaky"*) go straight from Captain to the Orchestrator. You can dedicate a specific model (`expander:`) and set `expander_mode: always` in `~/.config/t3-captain/roster.md` to expand **every** directive (or default `rough_only` for brief/subjective ones): the expander reads the code, captures UI previews/logs, and returns a grounded diagnosis + contract. Clear/reversible fixes execute end-to-end and wake Captain once with proof; broad or subjective overhauls escalate a concrete diagnosis + proposal for blessing before code workers start.
3. **One-shot escalations + loop prevention.**
   Every upward item gets a stable `NY-N` ID (`action`, `decision`, `review`, or `result`) in the shared ledger. Once passed up, the Orchestrator marks it `open`, stops nagging, and keeps running unblocked work. On an `[ESCALATION]` wake, Captain renders the card, marks unread, and waits for you — never pinging back down in a loop.
4. **Never blind when something breaks.**
   Captain keeps direct `t3_thread_read` visibility into every paired Orchestrator and worker thread. Ask *"what's going on?"* or run `/captain status` at any time to inspect live Orchestrator activity and recover stalled runs.
5. **Scored `Implementer != Reviewer` reviews & irrefutable proof.**
   Inside the Orchestrator, workers run in isolated git worktrees (`delegate_task(isolation: "worktree", mode: "async")`) and must return real executed/pass/fail check counts (plus caller checks for shared auth/billing/gate helpers) or visual proof (`preview_snapshot`, recordings, live URLs). Independent reviewers from a distinct model family score extra findings `Frequency × Severity` (blocking at `>= 15`, or severity `>= 8` on money/privacy/auth) and stop nitpicking after Round 2.
6. **Independent context hygiene.**
   All 200+ worker/CI/sweep turns stay in the Orchestrator, keeping Captain's context razor-thin for weeks. When the Orchestrator gets heavy, `/captain reset` flushes the ledger (`~/.local/state/t3-captain/<slug>.md`, under 120 lines) and recycles the Orchestrator with `t3_thread_send(freshContext: true)`.

## T3 Code MCP split

| Layer | T3 Code MCP tools |
| --- | --- |
| **Captain** *(Main Session — minimal)* | `orchestrator_capabilities` (`parentThreadId`), `send_to_user` + native user-input (`ask_question` / `AskUserQuestion` / `request_user_input`), `t3_thread_organize` (`pin`, `mark_unread`), `t3_thread_update`, `t3_thread_group` (optional Thread Groups), `t3_thread_launch` (pair Orchestrator), `t3_thread_send`, `t3_thread_read`, `t3_thread_list`, `t3_pending_request`, `t3_environment_links` |
| **Orchestrator** *(Noise sink & execution)* | `delegate_task` (`isolation:"worktree"`, `mode:"async"`), `task_cancel`, `pull_request_*`, `watch_pull_request`, `unwatch_pull_request`, `ci_logs`, `ci_rerun`, `write_pull_request_guides`, `list/create/link_issue`, `preview_*` / `device_*`, `schedule_task(bindToCurrentThread:true)`, `request_secret`, `t3_thread_organize(action:"settle")` |

Full split and protocol live in:
- [`skills/captain/SKILL.md`](skills/captain/SKILL.md) — Captain (Main Session) instructions
- [`skills/captain/references/orchestrator-protocol.md`](skills/captain/references/orchestrator-protocol.md) — Orchestrator execution & escalation protocol
- [`skills/captain/references/state-ledger.md`](skills/captain/references/state-ledger.md) — Shared ledger & `NY-*` queue schema
- [`skills/captain/references/needs-you-format.md`](skills/captain/references/needs-you-format.md) — Quiet queue & `/captain status` formatting
- [`skills/captain/references/t3-mcp-map.md`](skills/captain/references/t3-mcp-map.md) — Tool map & model roster resolution

## Model routing

Resolved in order from live `orchestrator_capabilities` (never inventing providers or overriding a model you explicitly ask for):

1. `~/.config/t3-captain/roster.md`
2. `~/.config/t3-pstack/models.md`
3. Live enabled providers, keeping distinct model families for `implementer` vs. `reviewer`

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

Set `expander` + `expander_mode: always` to run every incoming directive through a dedicated prompt-expansion model before implementation starts (override per repo under `Standing Preferences` in the project ledger).

## Trade-offs & limits

- **One unpinned Orchestrator thread per active project:** Keeping the Orchestrator as a top-level thread lets it own `watch_pull_request` and `schedule_task` cleanly without waking Captain. Pin only Captain so your sidebar stays uncluttered.
- **Two-hop steering:** Directives flow `You → Captain → Orchestrator → Worker`, adding one short hop in exchange for keeping Captain completely quiet. You can always open the Orchestrator thread directly via its verbatim link if you want to watch the raw feed.
- **Shared ledger discipline:** Both threads rely on `~/.local/state/t3-captain/<slug>.md` for `NY-*` deduplication and locked decisions; run `/captain reset` periodically to prune settled rows and recycle heavy Orchestrator sessions.

## License

[MIT](LICENSE)
