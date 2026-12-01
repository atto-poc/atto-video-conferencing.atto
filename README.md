# atto-video-conferencing.atto

Meeting rooms, participant lifecycles, signaling and bounded WebRTC SFU media routing.

## Proof of concept

Reconnect a participant and verify its stream subscriptions recover.

## Related proposals

This project covers the scope proposed under `atto-webrtc-sfu.atto`.

## Status

This repository currently documents the proposed scope.

<!-- atto-poc-roadmap-v1 -->
## Implementation roadmap

Proposed work, not verified functionality. Preserve existing evidence and holds.

**First executable demo:** Join synthetic local streams and simulate loss and participant departure.

### Architecture
- room actor
- signaling
- media adapter
- jitter buffer

Use typed operations, explicit state ownership, bounded queues and replaceable I/O adapters.

### Milestones
1. Define state, operations, errors, package entry point and deterministic reference fixture.
2. Implement the components above and compare the demo against the reference.
3. Add applicable concurrency, cancellation, backpressure, resource bounds and negative tests.
4. Add applicable persistence and networking; exercise interruption, duplication and recovery.
5. Check domain invariants through property tests and bounded model checking or SMT where appropriate; record assumptions and counterexamples.
6. Qualify real guest execution and benchmark throughput, p50/p95/p99 latency, peak memory and allocations on pinned workloads.

### Acceptance
- Bounded buffering; resources reclaimed; consent and access checks.
- Distinguish planned, implemented, executed, host-only, unsupported and NOT_EXECUTED; zero-step CI is not evidence.
- Test applicable Java, Rust, LLVM, Forge, Cranelift, .NET, WASM and JS independently. AOT/zero guest GC are targets where supported; pin source/compiler SHAs and runner receipts.
- Keep reproducible fixtures and report compiler/runtime/library gaps upstream.

Layout: `src/` domain/adapters, `tests/` fixtures, `formal/` models, `bench/` workloads, `docs/` evidence. See [spec](https://github.com/atto-lang/atto-spec) and [POC conformance](https://github.com/atto-poc/atto-poc-conformance).
<!-- /atto-poc-roadmap-v1 -->

<!-- atto-poc-implementation-v2 -->
## Detailed implementation design (proposed)

**Components:** Room actor, signaling adapter, media router, congestion/quality state. Explicit ownership, typed interfaces and bounded queues.

### Algorithm and implementation order
Start with synthetic frame sources and loopback signaling; use maintained media transport, explicit room membership, bounded jitter buffers and cancellation; no production media claims.

### Executable acceptance workload
Three simulated participants join/leave, one becomes slow; verify membership, bounded buffers and unaffected streams.

### Formal obligations
Room isolation, legal session lifecycle and bounded jitter/queue state. Document bounds, assumptions and counterexamples.

### Benchmark
End-to-end frame delay, dropped frames, CPU and bandwidth. Pin source/compiler SHAs, workload and executed runner; measure allocations and peak memory.

### Delivery gates
1. Deterministic Atto fixture and negative tests.
2. Actual guest integration and bounded-resource/failure tests.
3. Formal checks and applicable backend parity; report unsupported and NOT_EXECUTED explicitly. AOT and zero-guest-GC require measured evidence.
<!-- /atto-poc-implementation-v2 -->
