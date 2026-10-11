# noetl-worker

> **NATS is removed from the worker's command path (2026-08-01).** Commands come
> from the EHDB bus; the pool comes from `NOETL_FEED_FILTER_SUBJECT`. See
> [deployment-specification](deployment-specification) and
- [Shard election (C2)](shard-election) — minting the fencing token: lease over `coordination.k8s.io/v1`, per-process identity, and why `token_valid` is not `holds_lease`.
> [noetl/ai-meta#220](https://github.com/noetl/ai-meta/issues/220).


The NoETL worker pool: a NATS-driven pull-model executable that consumes command events from JetStream and runs them against the [noetl-tools][tools] registry.

## What the worker is

A stateless atomic compute block, in [§ H.10's][h10] terms: claim a command from NATS, hydrate inputs from the per-execution context, execute one tool, write outputs back to the event log via the [Python control plane][server], release the slot.

- **Stateless** — no per-tenant resident state between commands.
- **Pull model** — subscribes to a JetStream durable consumer; no recursion.
- **Replaceable** — multiple workers process the same queue; KEDA scales them on real consumer lag.

The worker's twin is the [noetl CLI][cli]: same tool dispatch surface, same execution semantics, but the CLI uses a recursive tree walker for local YAML execution where the worker uses a flat pull loop. See [§ H.10][h10] for why the two control loops stay separate.

## Crate dependency graph

```
noetl-worker (this crate)
   ├── noetl-tools = "2.16"         # tool registry (rhai, shell, http, duckdb, postgres,
   │                                #   result_fetch, nats, mcp, ...)
   ├── noetl-executor = "0.3"       # shared utilities + types (condition eval, event envelope,
   │                                #   tool dispatch bridge; ships from the noetl/cli workspace)
   ├── async-nats = "0.38"          # JetStream consumer
   ├── reqwest = "0.12"             # HTTP client for the control plane
   └── tokio = "1"                  # async runtime
```

`noetl-executor` and `noetl-tools` are the shared surface: both the CLI and the worker call into them. The worker keeps its NATS pull loop + control-plane HTTP client + pull-loop control flow (case evaluator, command dispatcher) local because those are worker-specific shapes per [§ H.10][h10].

## Module layout

| Module | Purpose |
|---|---|
| [`worker`][src-worker] | Main worker loop — claim, dispatch, ack/nack. |
| [`config`][src-config] | Runtime config (NATS URL, server URL, worker id, stream/consumer names). |
| [`nats::subscriber`][src-nats] | JetStream consumer + `CommandNotification` envelope. |
| [`client::control_plane`][src-cp] | HTTP client to the [Python control plane][server] — fetch commands, emit events, read/write vars. |
| [`events::emitter`][src-emit] | `EventEmitter` with retry logic over `ControlPlaneClient.emit_event`. |
| [`executor::command`][src-cmd] | `CommandExecutor` — runs one tool, evaluates cases, emits lifecycle events. |
| [`executor::case_evaluator`][src-case] | Worker-specific pull-loop control flow (`Case` / `CaseAction` / `CaseResult` / `CaseEvaluator`). Condition primitives (`Operator`, `Condition`, `evaluate_structured_condition`) delegate to [`noetl_executor::condition`][exec-cond] as of R-1.2 PR-2c. |

## Pages

- **[noetl-executor adoption](https://github.com/noetl/worker/wiki/noetl-executor-adoption)** — what surfaces the worker imports from `noetl-executor`, what stays local, R-1.x landing history (parallels the cli's [executor-crate-architecture][cli-wiki-exec] page from the consumer side).
- **[Release pipeline](https://github.com/noetl/worker/wiki/release-pipeline)** — semantic-release → `release-worker` flow; the GitHub-Actions safeguard gotcha and the workaround.
- **[Worker credentials](https://github.com/noetl/worker/wiki/worker-credentials)** — `NOETL_KEYCHAIN_ENV_VARS` allow-list (5.7.0+, noetl/ai-meta#34) that lifts platform-mounted Secret env vars into the in-process keychain map for playbook `ctx.get_secret(alias)` lookups.
- **[nats and mcp tool kinds](https://github.com/noetl/worker/wiki/nats-mcp-tool-kinds)** — playbook config shape, credential wiring, and dispatch path for the `nats` (2.15.0) and `mcp` (2.16.0) tool kinds picked up by the `noetl-tools` bump in this version.
- **[cmdbus-writer: tier service and the engine lock](https://github.com/noetl/worker/wiki/cmdbus-writer-tier-service)** — the writer role (`NOETL_COMMAND_BUS_HOST` / `NOETL_EVENT_BUS_HOST`): why the `:9102` lag endpoint shares the engine lock with tier reads, the `health`-vs-`read_execution` pairing that tells contention from a wedge, and why the writer's TCP-only probes cannot see a stall.
- **[Deployment specification](https://github.com/noetl/worker/wiki/deployment-specification)** — durable reference for deploying noetl-worker: runtime contract, NATS layout, KEDA scaling, full env-var catalogue with rationale, snowflake node-id derivation, secrets handling, kind-validation procedure.  Updated in lockstep with code per `wiki-maintenance.md`.

## Distribution channels

- **Crates.io**: [`noetl-worker`][crate]
- **Container image**: GHCR/GCR (recommended primary runtime channel)
- **Cloud Build**: for image builds + GKE deploy

## Related

- [noetl-executor crate architecture](https://github.com/noetl/cli/wiki/executor-crate-architecture) — the shared crate's design + R-1.x sub-PR history.
- [§ H.10 — tree walker vs pull model](https://noetl.dev/docs/architecture/noetl_global_hybrid_cloud_grid_distributed_architecture_blueprint#h10-architectural-finding-2026-05-30-tree-walker-vs-pull-model)
- [Appendix H — Rust migration roadmap](https://noetl.dev/docs/architecture/noetl_global_hybrid_cloud_grid_distributed_architecture_blueprint#h-rust-migration-path-and-unified-executor-roadmap)
- [noetl/tools wiki](https://github.com/noetl/tools/wiki) — tool registry the worker dispatches through.
- [noetl/server wiki](https://github.com/noetl/server/wiki) — Python control plane the worker emits events to + fetches commands from.

[cli]: https://github.com/noetl/cli
[server]: https://github.com/noetl/server
[tools]: https://github.com/noetl/tools
[h10]: https://noetl.dev/docs/architecture/noetl_global_hybrid_cloud_grid_distributed_architecture_blueprint#h10-architectural-finding-2026-05-30-tree-walker-vs-pull-model
[crate]: https://crates.io/crates/noetl-worker
[cli-wiki-exec]: https://github.com/noetl/cli/wiki/executor-crate-architecture
[exec-cond]: https://docs.rs/noetl-executor/0.2.1/noetl_executor/condition/index.html
[src-worker]: https://github.com/noetl/worker/blob/main/src/worker.rs
[src-config]: https://github.com/noetl/worker/blob/main/src/config.rs
[src-nats]: https://github.com/noetl/worker/blob/main/src/nats/subscriber.rs
[src-cp]: https://github.com/noetl/worker/blob/main/src/client/control_plane.rs
[src-emit]: https://github.com/noetl/worker/blob/main/src/events/emitter.rs
[src-cmd]: https://github.com/noetl/worker/blob/main/src/executor/command.rs
[src-case]: https://github.com/noetl/worker/blob/main/src/executor/case_evaluator.rs
