# Opt-in Duo interval record

**Status** Proposed for independent CPU and Metal review. Source references are relative to reconstructed tree `af35e801be5b8344a8791e8dde5580e0b189956d`. Use a separately versioned diagnostic successor. Build 129 remains the source reference.

## Initial question

Find how much host CPU is spent on vCPU workers during quiet desktop and whether remaining process work coincides with display commits. A large remainder can include logging, audio, I/O, network, renderer and other workers. The record makes the next attribution decision possible. The Duo idle-heating cause and acceptable capture overhead are open.

## Proposed source changes

| Location in the verified tree | Change to review |
| --- | --- |
| `ios/Henge/EngineTuning.swift:35,72,86,98` and `ios/Henge/M4Performance.swift:10` | Proposed next-VM opt-in `HV_INTERVAL_STATS=1` through the existing tuning file. Set the default explicitly to 0 before loading the tuning file so an inherited value cannot enable it. Only a resolved 1 enables it. Session Diagnostics does not set it. A diagnostic release must leave `HengeTestDiagnostics` false to avoid seeding the broad preset. Record the effective configuration once per run. |
| `ios/Henge/SessionView.swift:1085,1092,1143,1174` and `ios/Henge/NativeReportPump.swift:6` | Reuse the session maintenance waiter and single-flight utility-queue pattern. Admit a separate lightweight read every ten seconds when enabled and at explicit phase boundaries. The switch alone must not trigger the broad maintenance/logging or Capture UI paths. Skip and count an overlapping read, never busy-retry or make the display callback sample. |
| `ios/Henge/Native/henge-vm.h:93` and `henge-vm.c:65,684,703,801` | Add one bounded native snapshot beside the existing observation. Take the VM API read lock once using the try-lock pattern. Accept running state only. Take monotonic timestamps bracketing the reads. Reuse the `getrusage(RUSAGE_SELF)` method with user and system µs supplied separately. Use the existing display-commit getter with explicit renderer availability. Release the lock before formatting or writing. |
| `host/vm.c:408–427` | Reuse `THREAD_BASIC_INFO` accounting for virtual CPU index, cumulative user and system µs. Keep the thread right stable under the existing `req_mu` for the read. Treat a contended/missing thread or failed Mach read as unavailable. Expose a process-local lifetime token that changes when a worker is replaced. Do not expose a raw thread port. |
| `host/vm.c:303`, `devices/pvg_lite.c:430`, `devices/pvg_metal.m:3677–3708,4103` | Reuse the existing atomic display-commit total. A missing renderer must be distinguishable from a live renderer with zero events. Publish a new baseline on renderer replacement even if a new total coincidentally exceeds the old one. Use existing VM lifecycle identity if it covers every replacement, otherwise add a renderer instance token at that boundary. No per-frame instrumentation is needed for this metric. |

## Interval semantics

Emit one versioned record containing a random run ID, app build and source tree, device model and run-local label, VM session ID, native VM generation, counter epoch, phase, sequence, monotonic sample start/end, and availability. Include an anchor pairing UTC with monotonic uptime at run start. Use the same monotonic clock on the producer for interval math. Bracket kernel reads to measure skew, use the midpoint for the interval, and reject a join whose maximum read skew exceeds the run's declared bound. Reset on process restart, generation/epoch change, pause/continue, phase boundary, worker or renderer replacement, a backwards counter, and a missing matching endpoint. Never subtract over a baseline, missing sample or identity change. Track sample/write time and coalesced or unavailable records.

| Field | Meaning |
| --- | --- |
| Process user/system CPU µs | Cumulative CPU execution for this process across all threads. Subtract valid adjacent endpoints. |
| vCPU user/system CPU µs by index | Cumulative CPU execution for a live worker lifetime. Sum the valid vCPU deltas only when coverage is complete. Otherwise the process remainder is unavailable. Elapsed guest WFI/WFE and parked time are separate quantities. |
| Display commits | Cumulative successful queued display submissions. Compute a delta within a stable renderer lifetime. GPU completion, host presentation, guest FPS, and energy each require other evidence. |
| Attribution | Compare process and vCPU deltas over the same wall interval. Treat a small negative remainder within measured collection skew as indeterminate. Repeated out-of-bound negatives indicate accounting or join failure. Do not report negative worker CPU or allocate the remainder to one subsystem without evidence. |

Mark boot, settle, an input-free quiet-desktop window and a fixed active Safari workload with the same run ID. Use stable display quality, resolution and input settings. Keep Duo and M4 results separate.

## Presentation and instrumentation

For both the repeated baseline A/A check and the paired off/on overhead comparison, keep Session Diagnostics, `HV_STATS`, `HV_PROF_IOS`, `HV_FRAME_STATS`, GPU timing and the Capture UI timing path off. Compare the new opt-in off and on. This leaves existing baseline release behaviour in place apart from the requested sampling. `HV_STATS=10` can independently enable the legacy native reports, but also enables hot-path counters and surface-map timing. Its acceptable overhead has not been measured.

Confirmed host presentation is available for a separate attribution run with `HV_FRAME_STATS=1`: `devices/pvg_metal.m:3677–3687` registers an `addPresentedHandler` and reads `presentedTime`. `devices/frame_metrics.h:19,30` handles invalid or unpresented events and counts valid frames. The `frame-presented` and `frame-submit-latency` reports at `pvg_metal.m:4252–4261` expose the outcomes by layer generation. A reporting path must also be explicitly admitted, for example the existing native report with `HV_STATS>0` in a separate attribution run. The callback is independent of PC sampling and has its own overhead. Align Core Animation media time with the run clock only after calibrating the relationship. A new layer resets the frame interval baseline. Present timing includes host cursor changes and excludes an input timestamp unless separately joined.

## Review, tests and rollback

- Request independent CPU/lifecycle and Metal reviewers. Confirm lock order, thread-right lifetime, app/VM epoch handling and all display backend paths.
- Extend the existing settings and lifecycle tests (`tests/test_engine_tuning.swift`, `tests/test_stats_lifecycle.py`, `tests/test_vm_lifecycle.c`) with off-by-default, independent enablement, no extra work when off, process/vCPU conversion, backwards/missing counters, pause/continue, restart and worker replacement coverage. Use synthetic snapshots to verify rate units, overlap handling, drop accounting and stale results.
- Preserve `tests/test_frame_metrics.c` and `tests/test_display_pulses.py`. Cover no renderer versus zero commits, classic and Metal4 submission acceptance, independent presented-handler outcomes, layer replacement, and clean/static versus changed-frame behaviour. Keep display semantics unchanged.
- With separate approval, measure A/A baseline variability, then compare instrumentation off and on using the same workload and device, with sample latency, bytes, drops, CPU, frame pacing and input-response measurements. Set tolerances from baseline variability before choosing a production capture configuration. Device testing and overhead measurements have not run.
- Roll back by removing the proposed flag and starting a new VM session, or by reverting the diagnostic-only change. The proposal introduces no snapshot-format or display-policy changes.
