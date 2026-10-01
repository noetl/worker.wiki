# Off-server state builder — where the drive-build cost actually is

Measured on prod 2026-10-01. Recorded because a design decision rests on it:
see [noetl/ai-meta#367](https://github.com/noetl/ai-meta/issues/367) and
[noetl/ai-meta#366](https://github.com/noetl/ai-meta/issues/366).

## Which pod runs it

`NOETL_STATE_BUILDER=offserver` is set on **`noetl-worker-system-pool`**, not on
`noetl-worker-rust`. The user pool's state builder has never run — over 2d15h of
uptime every `noetl_worker_state_builder_builds_total` outcome read 0 and
`index_events` was 0. Look at the system pool when investigating drive builds.

## The distribution (live system pool, 2d19h uptime)

| outcome | builds | share | mean | total |
| :-- | --: | --: | --: | --: |
| `cold_rebuild` | 740 | 9.8% | **0.23 ms** | 0.17 s |
| `cache_hit` | 1096 | 14.6% | 2.84 ms | 3.12 s |
| `incremental` | 3380 | 45.0% | 3.88 ms | 13.13 s |
| **`incomplete`** | 2297 | **30.6%** | **49.1 ms** | **112.83 s** |

`chain_hops_sum / chain_hops_count = 8245 / 740 = 11.1` hops per cold rebuild.
`index_events` 156 resident.

Series to read (note the `noetl_worker_` prefix — not `noetl_state_builder_`):

```
noetl_worker_state_builder_builds_total{outcome}
noetl_worker_state_builder_build_duration_seconds_{sum,count}{outcome}
noetl_worker_state_builder_chain_hops_{sum,count}
noetl_worker_state_builder_drive_builds_total{outcome}
noetl_worker_state_builder_index_events
```

## Two things this overturns

**1. `cold_rebuild` is the cheapest outcome, not the expensive one.** 0.23 ms and
11 hops. The name invites the opposite assumption. The chain walk is not a
bottleneck at this chain length, and `advance_to` already short-circuits an
unchanged chain to `CacheHit` by comparing `head_event_id` — an O(1) change
detector that already exists.

**2. 87% of state-builder time is `incomplete`.** That outcome means the
worker's WAL index has not yet seen the server's `expected_head`, so the build
correctly refuses and the drive retries (`stateless_retry` 129,
`fallback_incomplete` 129 over the same window). It costs ~49 ms per occurrence —
20x any productive outcome — and it is a **waiting** problem, not a folding
problem. Anything that optimises folding leaves it untouched.

## Consequence for chain-certified projections (ai-meta#366)

A chain certificate here would be a redundant and more expensive version of the
`head_event_id` comparison `advance_to` already does, and the total work it could
remove is **16.4 s over 2d19h** (cache_hit + cold_rebuild + incremental
combined). The worker-side consumer was therefore **not built** — see
ai-meta#367 for the decision and the conditions that would reopen it.

## Related

- [Chain-certified fold skip](https://github.com/noetl/server/wiki/chain-certified-fold-skip)
  — the server-side consumer, merged and flag-off.
- `worker/src/state_builder.rs` — `ExecutionChain::advance_to`, the incremental
  walk and its cache.
