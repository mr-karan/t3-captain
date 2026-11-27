# Needs You Digest Format

Keep digests scannable in under 30 seconds. Filter out routine progress and raw worker logs; surface only decisions, ready reviews, and active tracking links.

## Template

```markdown
## Needs You Digest (<scope>)

### Needs your decision
- **[<project / topic>]** <1-line question or merge request> | <verbatim thread link> | <PR URL if any>

### In flight
- **[<project / role>]** <1-line task> on `<provider/model>` | <verbatim thread link>

### Landed & settled
- **[<project>]** <1-line outcome + verification proof> | <PR URL or commit>
```

## Rules

- Omit any section that has zero items (except write `Nothing blocked on you.` under **Needs your decision** when empty).
- Every thread reference must use the verbatim `link` returned by T3 (`t3_thread_list` / `t3_thread_read`).
- Never paste diffs or full CI logs into the digest; link the PR or Guided Review (`write_pull_request_guides`) instead.
- If a waiting thread has a pending user question (`t3_pending_request(action:"list")`), quote the exact options concisely so the user can answer in one reply.
- Settle completed top-level worker threads (`t3_thread_organize(action:"settle")`) before listing them under **Landed & settled**.
