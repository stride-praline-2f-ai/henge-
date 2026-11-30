# Build 129 independent source replay

30 November 2026 · **PASS**. The independent ARM64 Mac replay matched the expected Git tree before fixture adaptation or packaging.

## Host

Apple M4 MacBook Air (Mac16,12), 16 GiB RAM, macOS 26.7.3 (25G342), Xcode 27.3 (27C5020n), iPhoneOS SDK 27.3 and Apple Git 2.54.0. The requested environment probes exited 0. Raw host and replay receipts remain with the project operator.

## Replay receipt


| Input or result | Observed value |
| --- | --- |
| Wrapper | `stride-praline-2f-ai/henge-` at `99de47243c6caed1dac14c784b71ce935429571c` |
| Henge base | `Leviidev/Henge` at `3956a9fe0a641a77e75b10cb21a0ec8faac1fb69` |
| Husk | `Leviidev/Husk` at `afe83d45b31194c4cc9f7b3db7ec2c757db8346e` |
| Pinned upstream main | `8048e4a91450e1aa40bf8e6972b76c73921e038b` |
| Reviewed PR 108 | `6d17b5a4f1078c544850c840e9afbbffc031d03d` |
| Expected post-followup tree | `af35e801be5b8344a8791e8dde5580e0b189956d` |
| Actual `git write-tree` | `af35e801be5b8344a8791e8dde5580e0b189956d` |
| Comparison | **PASS** at the source boundary before fixtures, build products and packaging |
| Local detached Henge HEAD | `c6f48cbf0468b802746dba14e4330cc8d05ab536` (PR 108 merge, before repairs and followups in the index) |
| Final index and worktree | 386 staged paths (215 added, 169 modified, 2 deleted). No unstaged or untracked paths. The resulting tree remains staged. |

The initial shallow checkout and successful isolated retry were preserved in project-controlled local storage. The first failed command was the integration script's `git -C Henge fetch --no-tags --unshallow origin main`, exit 128, with `fatal: shallow file has changed since we read it`. The retry fetched full upstream history into a fresh Henge checkout, checked out the same base, reran the digest checks and workflow base step, and ran the pinned integration script unchanged. The script validates the pinned upstream and PR ancestry before running reconciliation and applying its single audit repair. The script resolved the documented `devices/metallib.c` and `devices/metallib.h` conflicts, and both independent post-script ancestry checks exited 0.

The exact producing workflow's base block applied `henge.patch`, stamped `Info.plist`, verified both entitlement files byte-for-byte and committed the prepared source. The integration script then performed pinned upstream and PR 108 merges, reconciliation, verified audit repair and additional plist metadata. The pinned release verifier applied the eight follow-ups in the order below, stamped their digests, and exited 0. Both the full retry and tree comparison exited 0. The restricted replay transcript contains the full commands, failures, exit statuses, traces and stage boundaries. No native tests, fixture modifications, compile, packaging, signing, installation or physical tests were part of this execution.

| Order | Patch checked from the checkout | SHA-256 observed and expected |
| --- | --- | --- |
| 1 | `henge.patch` | `096593cd7c172aef84de38696c2491632912e37d1a49a62a06ae52487b28f1d7` |
| 2 | `audit-repairs.patch` | `f249154cad2513e5bbcb4ab8fb5e38b749c606956d3241929d8bd5b235e482e1` |
| 3 | `link-mirror-recovery.patch` | `80ea6d6d432b00a4081350037ed6e73b096a621b824240bdc28d4d1add0a330a` |
| 4 | `self-hosted-validation-recovery.patch` | `8ee3cb9d264c3ee741b16a35fee00da267393e8fdcbea2c47410a73eb3944ebe` |
| 5 | `lighter-macos.patch` | `fd1f38b22ba7514f26330cda6464b449eaac3d9a1ed1454048d5beb34753e96a` |
| 6 | `jit-stall-link-recovery.patch` | `c4475228fc958b1e225a982efd7251d468f77730f029420d46b0c1594fc5e1e4` |
| 7 | `link-nonretina-mirror.patch` | `f4ac80e04aa093b945c34f80d9bbc0e21885f7d471ad9a85f8e00ae30c0e803f` |
| 8 | `m4-browser-memory.patch` | `911a9e6dae4d294d0d56804dc31a8ff0c7d3b1c90c08d2225c84f14e63749e11` |
| 9 | `surface-remap-measurement.patch` | `75facce3ef3104592af8b8b74913d280dd2801017b81f1a8c938423e035afa71` |
| 10 | `screen-off-engine.patch` | `7081ab0086129411f1035fa8d3faf921e615312c406778be7b7c37ffc3152eab` |

## Diagnostic source audit

All paths below are relative to the verified Henge tree.

| Measurement | Source and semantics |
| --- | --- |
| Process CPU | `ios/Henge/Native/henge-vm.c:801`, `henge_vm_resources`, reads `getrusage(RUSAGE_SELF)` and exposes cumulative combined user/system µs. `ios/Henge/SessionDiagnosticCapture.swift:96` validates lifecycle and at line 105 computes deltas in the capture path. The normal stats maintenance report does not provide a coincident process sample. |
| Per-vCPU CPU and WFE | `host/vm.c:408`, `hv_vm_log_ticker`, samples cumulative Mach thread user and system µs, reporting unavailable reads. `core/dispatch.c:565`, `wfe`, counts unmonitored dispatches, monitored timeouts and elapsed ticks only when stats are enabled. Difference adjacent rows within the same kicker epoch and reject thread/epoch discontinuities. Elapsed WFE includes waiting. |
| WFI and idle ticker | `core/dispatch.c:363` publishes parked/active state. `wait_for_interrupt` at line 785 sleeps on the per-vCPU condition and caps a wait at 10 ms. Lines 829–830 increment aggregate count and elapsed ticks after return and lock reacquisition. `print_stats` at line 965 emits aggregate WFI and IRQ rates. Per-vCPU parked duration and wake reasons are absent from these rows. `host/idle_ticker.h:34` sleeps when all vCPUs are inactive. `host/vm.c:438` logs cumulative active ticks, waits, resumes and marked flags. `kicker_thread` at line 474 uses a 1 ms polling interval while active. |
| Deadline, timer, interrupt | `devices/vmapple.c:237`, `timer_changed`, publishes per-vCPU deadlines. `core/machine.c:466`, `hv_machine_kick_due`, counts CPU0 polls, secondary due/unknown/deferred decisions, observed at `host/vm.c:431`. `core/machine.c:433` signals pending work and `core/exception.c:47` increments aggregate delivered interrupt count. Deadline values and successful wake causes lack a joined per-vCPU record. A marked flag or kick can occur without proving a thread resumed and consumed CPU. |
| Host workers and lifecycle | `ios/Henge/Native/henge-vm.c:426,835` exposes VM generation/state and counter epoch. `ios/Henge/SessionView.swift:1143` emits a session wall/epoch maintenance record. Process CPU minus same-window vCPU CPU is an unattributed remainder. Inspected periodic rows contain no per-worker CPU split or common run ID joining all logs. |
| Guest scanouts, redraws and dirty state | `devices/pvg_metal.m:3453` updates the scanout and marks damage. `screenChanged` at line 3464 filters unchanged cursor state. `kickPresenter:` at line 3336 counts fresh requests, including cursor/redraw cases. `frame-source` at line 4245 emits accepted scanouts, requests, presentation commits and backpressure. It lacks a clean-to-dirty count with source attribution. Dirty state clears at line 3511 and can be restored after rejection. |
| Display link and drawables | `devices/pvg_metal.m:3251` gates/rearms presentation and line 3299 unpauses the link. `displayPulse:update:` at line 3305 pauses clean, stale, non-visible or quiesced links before timing and drawable admission. The clock sample at line 3326 counts valid active timestamp intervals, defined in `devices/presentation_clock.h:6`. It omits the pause-triggering clean callback and long gaps, so it cannot count all callbacks. The display-link-supplied drawable and fallback `nextDrawable` converge at lines 3537–3539. Backpressure is exposed, while total acquisitions/failures and pause/resume transitions lack dedicated published counts. |
| Copy and remap | `devices/pvg_metal.m:1375` tracks reachable surface copy operations, and line 1531 measures mapping separately. The line 3024/3032 reports expose remap attempts/pages/calls/retries/timing and candidate/copied bytes/writes. Export is driven by replay work at line 2989 (every 2,000 executions for the diagnostics path, or on arriving work when capture is active), so a quiet interval can lack both endpoints. These counters have the surface scope shown in the code, with no claim to count every GPU blit or mirror transfer. |
| Submission, presentation and GPU time | `devices/pvg_metal.m:3677` registers a presented handler under frame metrics and checks the current target before classic or Metal4 presentation. Line 3708 increments a successful queued display commit. Lines 4252–4261 report presented frames and commit-to-present latency by layer generation using Core Animation media time. This is host presentation including cursor, with no guest FPS or input-latency claim. Replay command-buffer completion/timing is separate at lines 2693–2724 and 2995, and Metal4 reports a combined scope at 3011. Overlapping GPU durations and work-triggered reports cannot give complete idle GPU utilization. |
| Historical M4 error | Classic presentation uses `presentDrawable:` (`devices/pvg_metal.m:3705`), and the Metal4 path uses `present` (`devices/metal4_runtime.h:386`). `tests/test_display_pulses.py:13` asserts avoidance of the timed APIs and exercises lifecycle states. This confirms the replay's source and fixture coverage. Runtime behavior remains untested here. |

### Effective configuration from code

- `ios/Henge/EngineTuning.swift:20–41,69–101` applies defaults and preferences, then `Documents/henge-env.txt`, then the Session Diagnostics preset if enabled. The preset wins for its instrumentation fields and forces process-intensive work including `HV_PROF_IOS=2` at 50 Hz, fast-memory counters, frame/GPU timing and block statistics. It then logs the applied keys. `ios/Henge/M4Performance.swift:10–18` defaults Session Diagnostics off unless explicitly selected or seeded by a diagnostics build. The reconstructed plist sets `HengeTestDiagnostics=false`.
- Normal source defaults are `HV_STATS=0`, `HV_FASTMEM_STATS=0`, `HV_TIMER_DIRECT=1`, `HV_DEADLINE_KICKS=1` and `HV_WFI_SPIN=0`. The application checks independently for `HV_STATS>0` and the engine assigns the interval at `ios/Henge/Native/henge-vm.c:370`. With Session Diagnostics off, `HV_STATS=10` independently admits the ten-second Swift maintenance report and native ticker snapshot (`SessionView.swift:1143`, `NativeReportPump.swift:13`, `henge-vm.c:511`). The engine's print is work-driven (`core/dispatch.c:1519`), and busy reports can coalesce. Check actual timestamps and received samples at runtime.
- `HV_STATS` enables more than Mach snapshots. It gates hot-path counters and surface-map timing (`devices/pvg_metal.m:1533,3835`). Start a fresh process with `HV_PROF_IOS=0`, Session Diagnostics off and no prior sampler state. `host/prof_ios.c:193–198,218` samples Mach thread state/PC only when enabled. Keep `HV_FASTMEM_STATS`, `HV_GPU_TIMING`, `HV_FRAME_STATS`, `HV_BLK_STATS`, `HV_WAIT_STATS` and hash diagnostics off for the first quiet overhead comparison. Keep `trace-on` absent and dump, tally and probe flags unset. The 30-second Capture UI separately enables renderer/disk timing and may enable presentation handlers (`SessionDiagnosticCapture.swift:19–37`, `pvg_metal.m:4125`). Leave it inactive for that comparison.
- Actual presentation requires opt-in frame metrics. `HV_FRAME_STATS=1` can enable those independently while leaving Session Diagnostics and the PC sampler off. It adds per-drawable handler and lock work. Preflight its overhead and log availability with the proposed successor before treating its physical measurements as comparable.

## Next decisions

- Review the [opt-in interval record](../diagnostic-interval-proposal.md) for process CPU, per-vCPU CPU and display commits. Runtime overhead and idle heat attribution remain unverified.
- Review and approve the read-only Henge Bridge pilot independently. Its first gate is a bounded revision-pinned read from a disposable repository and a denial from outside the approved scope. Source replay satisfies the prerequisite. No Bridge service, connector or endpoint was started.

## Sources applied


- **Full context A** identified the exact post-followup tree and the prior open Mac gate. The fresh Mac match replaces the earlier blocked local receipt.
- **Full context B** informed the single-engine strategy, quiet successor, device-specific validation and Bridge order. The updated handoff uses task ownership and independent reviewers without fixed permanent posts.
- **Full context C** and the byte-identical embedded technical dossier explained CI provenance, the source replay boundary and why an earlier experimental ledger described different diagnostic defaults. The local source and producing workflow resolved that discrepancy. The historical build succeeded in run `45369396041`, job `138359429121`, on 24 November. The current artifact API still marked the native and Metal archives unexpired during inspection, with the recorded expiries on 1 December. Raw artifacts were not downloaded in this session. [Historical job](https://github.com/stride-praline-2f-ai/henge-/actions/runs/45369396041/job/138359429121) · [Pinned workflow](https://github.com/stride-praline-2f-ai/henge-/blob/99de47243c6caed1dac14c784b71ce935429571c/.github/workflows/henge-duo-checks.yml) · [Experimental ledger](https://github.com/stride-praline-2f-ai/henge-/blob/380d80766f4f86841656609ce09a28c0f0b7a024/docs/duo-thermal-jit/STATUS.md)
- **Full context D** and its matching inventory identified 32 members, including 30 historically digested source records. The dossier identifies Duo build 129 PID process-19 at launch through 79.67 ms and M4 build 120 presentation failures in four process headers. The older active profile's 4,041 of 14,306 instruction samples and the launch-only Duo log do not establish idle heat attribution. This session inspected the documents and inventory, with device results attributed to their historical records.
- **Full context E** set the objective for both physical devices, equal output quality, reviewable work and a durable handoff. `Henge-Continue-in-Chat.md`, `Henge-Technical-Evidence.md` and `Henge-Log-Inventory.csv` were verified against their embedded counterparts. The local coordination handoff was also consulted. See [provenance](../PROVENANCE.md) for original and public-copy hashes.
