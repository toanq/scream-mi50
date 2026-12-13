# gfx906: known issues (code review, 2026-12)

Two gaps found during review of the dual-MI50 port, left open because fixing
them right needs a design decision, not a safe mechanical patch.

## 1. prefill.cu: NCARD==1 guarded at runtime, not compile time

`pf_gather`, `pf_lat_swap`, `d2_pf_finish` (engine/src/prefill.cu) relax
`static_assert(NCARD == 2)` to `static_assert(NCARD == 2 || NCARD == 1)`, then
`if constexpr (NCARD == 1) throw std::runtime_error(...)`. This makes
single-card builds depend on these functions never actually being called
(Task H's claim), not on the compiler proving it. A new call path that
reaches one of them on a NCARD==1 build compiles cleanly and throws only at
runtime, in production.

Proper fix: either keep the hard `static_assert(NCARD == 2)` and route
single-card prefill through a separate function entirely (no shared body,
no throw path), or prove unreachability some other way the compiler can
check. Left as-is pending a decision on which refactor the two card-count
builds should share.

## 2. engine-q4e: no single-card / shared-device port

`engine-q4e/` (the 2-card Qwen4-35B-A3B serving engine, the one with a real
production load) has no NCARD==1 / shared-device counterpart. Its own
`build-gfx906.sh` says the single-card runtime "needs the surgery in
PORT_NOTES.md" — acknowledged incomplete, not fixed here. The gfx906 port's
single-card path exists only in the smaller `engine/` variant reviewed
above.

Proper fix is the actual q4e port to a shared-device NCARD==1 runtime
(mirroring what `engine/` already does), which is real engineering work,
not a one-line patch.
