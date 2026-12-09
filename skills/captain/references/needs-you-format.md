# Needs You Queue & Interactive Prompt Format

Captain's UX contract is simple: **nothing needs you → interactive Needs You prompt with recommended defaults → All clear**.

Instead of dumping a wall of text and asking the human to type `1: B, 2: approve, 3: merge`, Captain uses T3 Code's native interactive user-input panel (`ComposerPendingUserInputPanel`) paired with `send_to_user` so the user can step through every open item with single clicks/keystrokes (or type a custom tweak / attach screenshots in T3's built-in custom answer field).

## Two-Step Escalation Pattern (`send_to_user` + Native Ask-User-Input)

When one or more actionable `NY-*` items (`decision`, `review`, `action`) are open:

### 1. Show compact context first with `send_to_user`
Call T3 Code's `send_to_user` MCP tool **before** asking the questions whenever items have PR links, proof artifacts, check counts, or a diagnosis summary the user must see while answering (important on Claude 5.1+ too, where pre-tool prose can be summarized whereas `send_to_user` renders verbatim). Do not repeat this block after the prompt.

```markdown
### Needs You (2) — Context & Proof

- **`NY-4` · `decision` · [billing]** Diagnosis from *"the design is horrible"*: (1) cramped 4-col plan cards, (2) low-contrast muted labels, (3) invoice history pushes usage meter below the fold. | [Orchestrator: billing](...)
- **`NY-5` · `review` · [billing]** PR #418 (Stripe webhook idempotency): 38/38 checks green, 2 independent reviews clean, Guided Review ready. | [Orchestrator: billing](...) | #418
```

### 2. Batch actionable items into T3's native interactive user-input tool
Call your provider's interactive user-input tool **last** in the turn:
- **Antigravity:** `ask_question` (`questions: [{ question, options, is_multi_select }]`)
- **Claude:** `AskUserQuestion`
- **Codex:** `request_user_input`
- **OpenCode / ACP:** native question / `elicitation` tool

Rules for building the interactive prompt:
- **1 question per open `NY-*` item**, up to **4 questions per card** (matches Claude/T3's card limit). If more than 4 actionable items are open, prompt the highest-priority 4 first, relay their answers, then immediately open the next batch.
- **Put the recommended default FIRST** and prefix it with `(Recommended)` so the user can fly through the queue with rapid clicks/Enter.
- **Keep options crisp (2–4 short choices)** — T3 Code automatically provides custom free-text (`Other`) plus file/image attachments when the user wants to tweak a plan or paste a screenshot.
- **Option patterns by item type:**
  - `decision` (plan blessing / architectural fork):
    - `(Recommended) Approve full plan` *(or `(Recommended) Option A — <short summary>`)*
    - `Option B — <short summary>` *(or `Pick specific items in custom answer`)*
    - `Hold / skip for now`
  - `review` (green PR / verified output ready for sign-off):
    - `(Recommended) Merge PR #418 to main` *(only when CI is green & reviews are clean; otherwise `(Recommended) Looks good — keep open`)*
    - `Request changes (describe in Other)`
    - `Hold for later`
  - `action` (external human-only step; use `request_secret` instead for tokens/passwords):
    - `(Recommended) Done — resume work`
    - `Not yet — keep paused`
    - `Cancel this task`
- **Skip `result` items in the question card:** pure completions that require no human action belong only in `send_to_user` / the closing message — never spend a question slot on them.
- **Fallback:** only if the active provider exposes no interactive user-input tool, render a compact numbered Markdown list with `(Recommended)` marked on each default so the user can reply in one line (`1: default, 2: merge`).

### 3. After the user submits
1. Treat an explicit button selection like `(Recommended) Merge PR #418 to main` as an unambiguous one-way approval; treat a custom text answer ending in a question or condition as **not** approval (ask a single follow-up confirmation).
2. Resolve the answered `NY-*` rows in the ledger, log settled choices in `Decisions (Locked)` and explicit grants in `Explicit Approvals`, and send one `[HUMAN REPLY]` per affected Orchestrator via `t3_thread_send(mode:"auto")`.
3. If zero open `NY-*` items remain, finish cleanly:

```markdown
**All clear** — relayed to [Orchestrator: billing](...). Nothing needs you.
```

## `/captain status` View

When the user runs `/captain status` (or asks *"what's going on?"*), show at most three compact sections (via `send_to_user` followed by the interactive prompt if open actionable `NY-*` items exist, or as a normal reply if `All clear`):

```markdown
## Captain Status (<project or all projects>)

### Needs You
- **`NY-5` · `review` · [api-gateway]** PR #418 ready (42/42 checks green, 2 independent reviews clean) | [Orchestrator: api-gateway](...) | #418
- **`NY-6` · `decision` · [web-app]** OAuth callback error UX: inline banner vs. redirect | [Orchestrator: web-app](...)

### In Flight
- **[billing]** Stripe webhook idempotency via [Orchestrator: billing](...) (2 workers on `codex/gpt-6.2-sol`)
- **[api-gateway]** Independent review of metrics cardinality cap via [Orchestrator: api-gateway](...)

### Recently Landed
- **[infra]** Pinned Podman image digests + verified deploy dry-run | #204
```

## Rules

- **Empty Needs You:** write `**All clear** — nothing needs you.` under **Needs You** (omit **In Flight** or **Recently Landed** if empty).
- **Zero raw noise:** never paste diffs, stack traces, or full CI logs into Captain. Link the PR, Guided Review tour, screenshot/recording path, or compact check count (`42/42 passed`) instead.
- **Verbatim links:** every thread reference must use T3's verbatim `link` string.
- **Surface silent failures:** if `/captain status` detects an Orchestrator that errored or stalled without escalating, put it directly under **Needs You** with a `(Recommended)` recovery action (e.g. `Resume Orchestrator`, `Reset with freshContext`, `Inspect activity`).
