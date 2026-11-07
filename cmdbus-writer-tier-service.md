# cmdbus-writer: the tier service and the shared Tokio runtime

The `noetl-worker` binary has a second role beyond the pull loop. With
`NOETL_COMMAND_BUS_HOST=true` and `NOETL_EVENT_BUS_HOST=true` it becomes the
**writer** — in prod, the single StatefulSet pod `noetl-cmdbus-writer-0` that
hosts the command bus, the event bus and the EHDB tier service together.

This page records two facts about that role that are not obvious from the code
and cost a production diagnosis to establish
([noetl/ai-meta#351](https://github.com/noetl/ai-meta/issues/351), 2026-09-22).

## 1. The tier service and the buses share a RUNTIME, not a lock

> ⚠ **Corrected 2026-09-23.** An earlier version of this page said the tier
> service "takes the engine lock" and that a slow tier operation holding that
> lock blocks the `:9102` scrape. **That is wrong**, and it was wrong in a page
> written to `representation-drift.md`. The two subsystems share no lock:
>
> * `tier_store` uses `ehdb_reference` with a per-store-path
>   `tokio::sync::RwLock` (`src/ehdb/tier_store.rs:163`); it is **not** an L0
>   engine — the file says so itself at `tier_store.rs:211`.
> * The command/event buses use `ehdb_l0::L0Engine` behind a
>   `std::sync::Mutex` (`ehdb-feed/src/lib.rs:57`, `:500`).
>
> Grepping `ehdb_l0|L0Engine` in `tier_store.rs` / `tier_service.rs` matches
> **comments only** — no type, no import, no call.

What actually couples them is the **shared Tokio runtime**. `src/main.rs` is a
bare `#[tokio::main]`, so every face — command-bus ingest/claim/lag, event bus,
tier service, metrics — runs on one multi-threaded runtime whose worker count is
`available_parallelism()`.

Every tier **data** path is synchronous and runs to completion *on a runtime
worker thread*, with no `spawn_blocking`:

| path | file:line |
| :-- | :-- |
| `append_locked` | `tier_store.rs:535` |
| `append_batch_locked` | `tier_store.rs:469` |
| `read_execution_locked` | `tier_store.rs:643` |
| `scan_locked` | `tier_store.rs:1080` |

The only `spawn_blocking` in the file is `tier_store.rs:713`, the off-request
index backfill.

**Measured in production, `noetl-cmdbus-writer-0`, 2026-09-23T20:34Z:**

```
tokio-rt-worker threads : 2          (of 8 total in the process)
NOETL_EHDB_TIER_MAX_INFLIGHT : 4
cpu.max                 : 200000 100000   (= 2.0 cores)
nproc (uncapped view)   : 4
```

`available_parallelism()` honours the cgroup quota, so the runtime has **two**
worker threads while the tier permits **four** concurrent synchronous
multi-hundred-MB file replays. Four such operations therefore occupy the entire
worker pool and **nothing else in the process runs** — that is the stall, and it
needs no shared lock to explain the correlation with the buses, the server's
HTTP surface, or the scrape.

⚠ Moving the tier work to `spawn_blocking` is necessary but **not sufficient**:
measured in kind, 8 concurrent reads of a 973 MiB segment at `cpu=2` still
starved a cost-free request, because the blocking pool does not create CPU. The
same gate with a 243 MiB segment served normally — **segment size is the other
half of the mechanism.**

So a slow tier operation starves the `:9102` scrape of CPU, and the scrape's
client sees a connection that was accepted and then never answered. KEDA
(3s timeout, 10s poll) reports this as:

```
context deadline exceeded (Client.Timeout exceeded while awaiting headers)
```

which reads like an unreachable endpoint and is not one.

**The same lock is in the path of the server's command- and event-bus calls.**
The server points `NOETL_COMMAND_BUS_WRITER_ADDRS` and
`NOETL_EVENT_BUS_WRITER_ADDRS` at this one pod, so when a tier operation stalls,
the server's own HTTP surface stalls with it — including request paths that
never touch the bus at all. On 2026-09-22 that reached the SPA as a hung UI,
with `/api/auth/validate` (a Postgres lookup) taking 16–68s.

Measured on prod, worker `6.1.6`, from one `:9090/metrics` scrape:

| `tier_service` op | count | mean | >1s | tail mean |
| :-- | --: | --: | --: | --: |
| `read_execution` | 7086 | 5.587s | 15.3% | **~36.4s** |
| `append` | 2607 | 2.217s | 12.1% | ~18.1s |
| `append_batch` | 593 | 3.774s | 11.8% | ~31.8s |
| `scan` | 1 | **75.92s** | 100% | 75.9s |
| `health` | 367 | **0.000376s** | 0% | — |

**`health` against `read_execution` is the diagnostic pairing.** Both are served
by the same process on the same listener; 0.38ms next to 5.6s says the control
path is fine and the data path is contended. Reach for that comparison before
concluding a writer pod is sick — a stalled writer and a saturated one look
identical from outside, and six plausible external theories (disk full, DNS, CPU
throttling, cold cache, an autoscaler feedback loop, node pressure) were all
wrong on the way to it.

Saturation shows up in the connection outcomes, against
`NOETL_EHDB_TIER_MAX_INFLIGHT` (4 in prod, `max_waiters=32`,
`shed_after_ms=1000`):

```
tier_service.conn  accepted=10656  closed=9751
                   shed_busy=805  shed_waiters_full=68  write_error=901
```

16.6% shed or failed. Averaged over the pod's life the tier ran at ~41% of its
inflight capacity, so the shedding is bursty and concentrated in the stall
windows rather than a steady overload.

## 2. The writer's probes cannot see any of this

The deployed StatefulSet uses **TCP-only probes, for liveness as well as
readiness**, and points both at the claim port rather than at any of the faces
that stall:

```yaml
livenessProbe:  { tcpSocket: { port: cmdbus-claim }, timeoutSeconds: 1,
                  periodSeconds: 20, failureThreshold: 3 }
readinessProbe: { tcpSocket: { port: cmdbus-claim }, timeoutSeconds: 1,
                  periodSeconds: 5,  failureThreshold: 3 }
```

A listening socket answers a TCP probe whatever the process is doing behind it.
So the writer stays `Ready` with `Restart Count: 0` through stalls of any
duration — the 2026-09-22 incident ran **18 hours** without alerting anyone, and
was found only because a user reported a hanging UI.

⚠ **Do not "simplify" these to match — they are already the weak form.** The
binary serves `/healthz`, `/readyz` and `/livez` on `:9090`
(see [deployment-specification](deployment-specification)); the writer's probes
should use them. This is the same defect class as
[noetl/ai-meta#322](https://github.com/noetl/ai-meta/issues/322), which found a
TCP readiness probe weaker than its HTTP liveness probe on the system pool —
here *both* are TCP, on the pod that carries both buses.

## 3. Crash recovery of the bus engines (ehdb v0.14.11, worker v6.11.6)

The writer opens three L0 engines — command bus (`/data/cmdbus`), events feed
(`/data/eventbus`), KV (`/data/eventkv`) — and each logs
`recovered_active_records=N` at open. From worker **v6.11.6** (ehdb `v0.14.11`,
[noetl/ehdb#426](https://github.com/noetl/ehdb/issues/426)) that number means
what it says:

- The engine continues the active part whose last record has the **highest key**.
  Before, it always reopened `part-000000.active`, which is gone after the first
  seal. With the writer's 5 s age-seal sweep the live id climbs fast — kind showed
  `part-000086.active` on the command bus — so after a crash the part holding the
  last acked records was stranded and `recovered_active_records` read 0 while
  records were missing.
- Sealed-but-unuploaded parts are re-registered, and retention's
  `reclaim_orphans` deletes only parts the manifest covers.
- ⚠ Bit-rot in **any** `*.active` file now fails the engine open, naming the file.

**Measured on kind (2026-11-04):** executions started, then the writer process
`SIGKILL`ed with `cmdbus/…/part-000086.active` and `eventbus/…/part-000004.active`
unsealed → command bus recovered **25**, events feed **38**; Ready ~9 s later;
all in-flight executions COMPLETED.

⚠ **How to reproduce it honestly.** The kind writer's `/data` is an `emptyDir`: a
pod delete wipes the store and `recovered_active_records=0` proves nothing. And
`kubectl exec … kill -9 1` is silently ignored (a PID namespace's init cannot be
signalled from inside). Kill the process from the node:
`podman exec noetl-control-plane kill -9 <host pid>`, host pid from
`crictl inspect --output go-template --template '{{.info.pid}}' <container id>`.

⚠ After any writer restart, the first execution takes ~80 s on kind (old and new
images alike) while clients reconnect; it is not a regression signal.

### 3b. v6.11.9 (ehdb v0.15.1) + `EHDB_BLOOM_SCHEME=2` on the writer: on prod since 2026-11-07

[worker#396](https://github.com/noetl/worker/pull/396) moves the five ehdb pins to
v0.15.1. With [ehdb#440](https://github.com/noetl/ehdb/pull/440), a bus manifest that is
well-formed but undecodable **refuses the open** instead of silently falling back to an
older snapshot. That makes v6.11.9 the safe rollback target once scheme-2 parts exist.

Prod order on 2026-11-07, all on AR `sha256:f866f614…` (rollback v6.11.8):
1. user pool 15:11Z;
2. `system-pool` 15:20Z;
3. `-shard1` 15:31Z, after the first pool's catch-up settled;
4. writer 15:51Z;
5. writer armed with `EHDB_BLOOM_SCHEME=2` at 16:34Z.

- **Only the writer is armed.** The pool workers own no store (no `/data`, no PVC), so
  the variable would do nothing there.
- **Catch-up after a system-pool roll:** 27 and 22 `WAL chain incomplete` INFO lines
  over about 7 minutes each, against 2–3 on the v6.11.8 roll. The run that straddled
  it still completed.
- **On the arm:** the lease moved (transitions 33), every cursor resumed
  `origin="persisted"`, and 12 fence refusals fell in the takeover minute.
- **By 16:44Z:** cmdbus held 24 scheme-2 parts and eventbus 28, including the newest 5
  of each. `eventkv` switches on its next seal.
- **False-negative check on prod** (part bytes against blooms): no false negatives on
  either bus.
  - Scheme 2: 0 false positives (0/2,460 and 0/2,798).
  - The newest 200 legacy parts still ran 0.37% and 0.20%, which is the collapse being
    retired.

⚠⚠ **Rollback is unsetting the env, never an image below v0.15.0.** Kind rehearsed the
three shapes on a writer PVC holding scheme-2 parts, each with e2e 7/7:
- restart while armed;
- un-armed on v6.11.9, which reads scheme 2 and seals legacy;
- v6.11.8 (ehdb v0.15.0) over the mixed store, which kept all 19 scheme-2 parts.

⚠ #523 struck again on both writer restarts here (15:51Z and 16:34Z): one ranch turn
each, completed server-side but never pollable.

### 3a. v6.11.8 (ehdb v0.15.0): on prod 2026-11-06 to 2026-11-07

[worker#395](https://github.com/noetl/worker/pull/395) moves all five ehdb pins to
v0.15.0, Release A of the bloom fix
([ai-meta#517](https://github.com/noetl/ai-meta/issues/517)). Readers accept the
`scheme`/`b64` bloom fields. With `EHDB_BLOOM_SCHEME` unset, nothing writes them.

Prod order: user pool 06:34Z, `system-pool` 06:50Z, `-shard1` 07:08Z, writer 07:34Z, all
on `sha256:70c36c12…`; rollback v6.11.7 `sha256:3f81edaf…`. On the writer roll:
- the new pod took the shard lease at 07:35:00Z (transitions 29 → 30);
- the 9 `age-seal sweep refused by the epoch fence` warnings fell in the takeover minute
  and then stopped;
- every claim and feed cursor resumed `origin="persisted"`;
- cmdbus and eventbus kept sealing legacy parts, with 0 `scheme`.

⚠ **Kind's writer `/data` is an `emptyDir`**, so a writer roll on kind starts from an
empty store and proves nothing about reopening one. To validate a writer image, put the
kind writer on a PVC. On one persisted store, v0.14.12 → v0.15.0 → v0.14.12 → v0.15.0
resumed every cursor from persisted state, and the manifests carried on.

⚠ **The first turn after a writer restart can lose its gateway ownership record.** The
gateway keeps execution ownership in this process's KV (`:9107`). Its first write after
a restart goes over a connection to the old pod and fails with `early eof`. That one
execution then runs to completion but can never be polled
([ai-meta#523](https://github.com/noetl/ai-meta/issues/523)). It happened on both the
v6.11.7 and v6.11.8 writer rolls.

### 3a-prev. v6.11.7 (ehdb v0.14.12): on prod 2026-11-04 07:27Z to 2026-11-06

v6.11.6 was never rolled. [ehdb#437](https://github.com/noetl/ehdb/pull/437) fixes the
live-part choice: when the live part is **empty** because it has just sealed, a stale
stranded part could be resumed and then sealed over newer parts. v6.11.7 carries the
fix.

On the prod roll:
- Ready in 23 s. The election moved from epoch 28 to 29 with the lease held, and
  `ehdb_fencing_stale_refused_total` stayed 0.
- Both bus engines opened with `recovered_active_records=0`, which is correct: their
  live parts were empty.
- The KV engine also read 0, because the old process sealed its 129-record active part
  on SIGTERM (`…1199-…1327.eslog`). Only an **unclean** exit leaves records to replay.

On kind, the writer was SIGKILLed with a stale active part planted in cmdbus. It
came back in 5 s, opened a fresh part, left the planted file byte-identical, and every
sealed range stayed disjoint.

⚠ **Restart cost on prod is the election, not recovery.** Plan for a 20–60 s write
outage: the lease is 15 s, and the measured `ehdb_election_failover_window_seconds` is
21. The 9 s seen on kind has no election.

⚠ The prod bus stores already contain **overlapping sealed parts**: cmdbus 36 pairs,
eventbus 18. The newest of them was sealed on 2026-09-23, long before v6.11.x.
Disposition is [ai-meta#520](https://github.com/noetl/ai-meta/issues/520).

## What to watch

| signal | where | means |
| :-- | :-- | :-- |
| `ehdb_l0_durability_sample_ok` | `:9102`, `:9106` | ⚠ `0` means the engine mutex was **POISONED** (a thread panicked holding it), **not** contended. `std::sync::Mutex::lock()` blocks; the provider's `.lock().ok()` maps only `PoisonError` to `None` (`command_bus.rs:401`). On a contended lock the scrape does not degrade to `0` — it **blocks**. The HELP text (`command_bus.rs:438`, `event_bus.rs:524`) asserts a contention check the code does not implement. |
| `noetl_ehdb_tier_service_duration_seconds{operation}` | `:9090` | ⚠ do **not** compare `health` against `read_execution` to detect saturation. The measured window starts after the permit is acquired (`tier_service.rs:591`), so a `health` that queued 999ms still records ~0.38ms, and one shed for lack of a permit is recorded under `conn`/`shed_busy` and never under `health` at all. `health` is a `format!` over a constant with no await point, so it cannot observe runtime starvation either. The series is structurally incapable of showing saturation. |
| `noetl_ehdb_dataplane_ops_total{outcome="shed_busy"}` | `:9090` | rising = past `NOETL_EHDB_TIER_MAX_INFLIGHT` |
| `ehdb_feed_subject_lag{subject}` | `:9102` | **per-pool**, so read the right subject: `commands.shared.*` is the user pool, `commands.system.*` the system pool. They diverge. |

That last row is worth its own warning. On 2026-09-22 `commands.shared.shard.0`
sat at 0 for a full day while `commands.system.shard.0` climbed past 600. Read
only the total (`ehdb_feed_total_lag`) or only the pool you expected, and you
will attribute a backlog to the wrong pool and size the wrong deployment.

## Related

- [deployment-specification](deployment-specification) — ports, probes, and the
  `NOETL_EHDB_*` / `NOETL_COMMAND_BUS_*` / `NOETL_EVENT_BUS_*` catalogue.
- [noetl/ai-meta#351](https://github.com/noetl/ai-meta/issues/351) — the
  diagnosis this page comes from, with the full evidence chain.
- [noetl/ai-meta#322](https://github.com/noetl/ai-meta/issues/322) — probe
  weakness on the system pool.
- [noetl/ai-meta#344](https://github.com/noetl/ai-meta/issues/344),
  [#343](https://github.com/noetl/ai-meta/issues/343) — tier batch append and
  frame cap.
- [noetl/ai-meta#318](https://github.com/noetl/ai-meta/issues/318) — the system
  pool has no autoscaler, which is what the `commands.system` backlog lands on.
