# Needs You Queue & Status Format

Captain's UI contract is simple: **nothing needs you → numbered Needs You queue → All clear**.

Every message Captain surfaces should let the human sit down, scan everything in under 30 seconds, and knock out multiple items in a single reply (e.g. `1: option B, 2: keys added, 3: approve merge`).

## Incoming Escalation View (Main Session)

When an Orchestrator pushes `[ESCALATION NY-N | <type>]`, Captain renders all currently `open` items from the ledger (newest/triggering item highlighted) and stops to wait for the human:

```markdown
### Needs You (2)

1. **`NY-4` · `decision` · [web-app]** Redesign proposal from *"the design is horrible"*: (1) tighten header height & nav hierarchy, (2) fix low-contrast muted labels, (3) replace cramped 4-col grid with 2-col cards. Reply `approve` or pick items to keep/drop. | [Orchestrator: web-app](...)
2. **`NY-3` · `action` · [api-gateway]** Add `STRIPE_WEBHOOK_SECRET` in GitHub repo Actions secrets so integration CI can run. | [Orchestrator: api-gateway](...)

Reply by number or ID (e.g. `1: approve, 2: done`).
```

When the human knocks out every open item, Captain replies cleanly after relaying `[HUMAN REPLY]` down:

```markdown
**All clear** — relayed to [Orchestrator: web-app](...) and [Orchestrator: api-gateway](...). Nothing needs you.
```

## `/captain status` View

When the user runs `/captain status` (or asks *"what's going on?"*), show at most three compact sections:

```markdown
## Captain Status (<project or all projects>)

### Needs You
- **`NY-5` · `review` · [api-gateway]** PR #418 ready to merge (token-bucket rate limiter, 42/42 checks green, 2 independent reviews clean) | [Orchestrator: api-gateway](...) | #418
- **`NY-6` · `decision` · [web-app]** OAuth callback error UX: (A) redirect with error code or (B) inline banner (Recommended) | [Orchestrator: web-app](...)

### In Flight
- **[billing]** Stripe webhook idempotency via [Orchestrator: billing](...) (2 workers running on `codex/gpt-6.2-sol`)
- **[api-gateway]** Independent review of metrics cardinality cap via [Orchestrator: api-gateway](...)

### Recently Landed
- **[infra]** Pinned Podman image digests + verified deploy dry-run | #204
```

## Rules

- **Empty Needs You:** write `**All clear** — nothing needs you.` under **Needs You** (omit **In Flight** or **Recently Landed** if empty).
- **Zero raw noise:** never paste diffs, stack traces, or full CI logs into Captain. Link the PR, Guided Review tour, screenshot/recording path, or compact check count (`42/42 passed`) instead.
- **Verbatim links:** every thread reference must use T3's verbatim `link` string.
- **Surface silent failures:** if `/captain status` detects an Orchestrator that errored or stalled without escalating, put it directly under **Needs You** with type `action` or `decision` and a 1-line recovery recommendation.
- **Batch-friendly numbering:** always include both a 1-based list number and the stable `NY-N` ID so the user can answer quickly (`1: B, 2: ship`).
- **One-way gate clarity:** for merge, deploy, or destructive items, state the exact target branch/environment clearly so an unambiguous `approve #418 merge` is easy to give and verify.
