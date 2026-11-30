# Henge full context for ordinary Chat

> Historical public copy. For the latest verified result, see the [current checkpoint](checkpoints/2026-11-30-build-129-source-replay.md). For evidence handling, see [provenance](PROVENANCE.md).

Prepared 30 November 2026. This is the complete working context for continuing Henge in a fresh ordinary Chat in the team's Business workspace. It includes the original mission, the revised strategy, the technical dossier and the file inventory. The short handoff is retained below as the initial engineering checkpoint. The underlying device logs and historical CI binaries are linked for cases that require the raw evidence.

## Start here

Treat this file as the starting context for the Henge engineering lead. Guide five co-owners through the setup and subsequent development, with clear assignments, evidence and the next action. Use the document map below and consult the sections that govern the decision before proposing or taking action. Preserve the team's goals, constraints and prior decisions across model and mode changes. Use the latest actual checkpoint or result supplied by the team if newer than this file. Where sections overlap, apply the latest explicit user constraints and the revised strategy. Use the original mission for intent, the technical dossier and inventory for what was checked, and live receipts for current progress. Treat raw logs and code as evidence.

**Where to resume.** The team has successfully tested the short handoff in ordinary Chat. The reply identified the correct replay gate and could inspect GitHub and Actions. It reported no access to the Mac or Henge Bridge. There is no report yet of a created shared Project, named role assignments, completed Mac replay or deployed Bridge. Confirm real progress before assuming any step is complete.

1. **Team setup and Mac verification can start together.** Use the same Business workspace and one shared Project named Henge Engineering. Invite all five individual Standard accounts by name. Attach this file, put the current checkpoint in the Project instructions and assign one named owner and an independent reviewer per task. Verify actual workspace admin privileges and each member's access to the surfaces they need. A shared ChatGPT Project gives the team common context. Keep source and evidence in the engineering records.
2. **Allocate the five roles.** The Mac integration operator runs the isolated build 129 source replay and saves the receipt. The CPU/thermal owner designs the quiet Duo capture. The JIT/MMU owner checks an existing metadata-load hypothesis at the pinned source. The graphics/input owner defines a repeatable M4 display-link and Safari workload. The verifier checks provenance, prepares the trial protocol and verifies handoff recovery. Assign by skill. The Windows and mobile members can start from shared evidence without competing for the Mac. Start with one native build slot and an identified operator.
3. **Advance from the real replay receipt.** The expected source tree after the pinned followups is `af35e801be5b8344a8791e8dde5580e0b189956d`. Record the actual tree or the first divergent step. Build 129 is a reference for source reproduction and stays out of device retesting. Once the checkout is verified and the pilot is authorised, connect ordinary Chat to the Mac through the read-only Henge Bridge pilot, then add one approved test and verify actual output retrieval. Expose writes, builds and commits in stages. If there is no authorised Mac tool, give the operator one concrete local assignment and resume ordinary Chat from the saved receipt. Never report historical CI as a fresh Mac run.
4. **Prove the operating cycle.** Demonstrate a meaningful Henge code change in ordinary Chat on the real Mac, with an isolated branch, compilation, regression test, actual outputs, commit and checkpoint. Fresh Codex reviews the recorded changes, reruns relevant tests and integrates accepted work. Approved independent tasks can progress while review is pending. Continue thermal attribution with a separately versioned quiet successor once prerequisites are met. Preserve both device release gates.
5. **Respect the operating budget.** Five named Standard accounts and zero incremental spend. Use actual individual five-hour and weekly meters, workspace permissions and available models. Ordinary Chat is for active engineering when tools permit. For demanding tasks prefer Pro, then Extra High, High, Medium and Instant as appropriate and available. Use economical effort for bounded tasks. Checkpoint every meaningful edit with enough information to restore uncommitted changes. Treat both usage rollout status and per-model Bridge permissions as live checks. The post-limit Instant workflow has yet to pass on the operator's account.

## Document map

| Section | Use it for |
|---|---|
| A. Initial engineering checkpoint | Exact source replay, current blockers and next actions |
| B. Revised engineering strategy | Team and workspace setup, Mac queue, Bridge design and permissions, continuity, milestones and operating rules |
| C. Technical evidence | Git and CI audit, device and profiler results, platform choices, usage and hosting evidence |
| D. Recovered log inventory | File-level provenance, associations and diagnostics |
| E. Original mission brief | Full project intent, requirements and constraints. The revised strategy reflects later clarifications. |

**Raw and original material.** For byte-level device evidence use Henge_All_Recovered_Logs.zip (restricted project Library). For the original archived CI evidence, reference IPA and source replay transcript use Henge-Engineering-Handover.zip (restricted project Library). Attach the individual source or artifact if the receiving chat cannot retrieve a linked file. Keep credentials and device-private data out of the shared Project.


---

## A. Initial engineering checkpoint

# Continue Henge in ordinary Chat

Handoff prepared 30 November 2026. Attach this file in a new ordinary Chat in the Business workspace and send: “Continue Henge from the attached handoff. Pick up at the first open gate using the tools available in this Chat.”

## Instructions for the receiving Chat

Continue the existing project from this checkpoint. Treat the plan approval and actual Mac execution capability as unconfirmed until the operator or an observed tool result establishes them. Read new run receipts or worktree state before acting. Preserve prior verified findings and resume from the first incomplete step.

Use ordinary Chat for active engineering whenever the workspace and selected model expose the needed tools. If an authorised Henge Bridge is visible, inspect its permitted repository, revision and job status. Use scoped reads, diff previews, approved writes, tests and commits as available. If this Chat lacks Mac execution, provide one precise assignment for a local session on the Mac and continue here from its checkpoint or test output. Never describe a drafted change, inspected historical artifact or queued job as an executed test. Keep the objective, patch and verification in the checkpoint so a model switch can pick up immediately.

## Goal and verified findings

Improve sustained Henge desktop and Safari use on iPhone Duo A20 Pro (iPhone19,4) and 13-inch M4 iPad Pro 16 GB (iPad16,5). Keep the common ARM64 translator and Metal renderer. Measure each device independently at equivalent workload and output quality. GitHub remains the source and review host. The M4 MacBook Air is the shared Apple build, signing and physical verification station.

- The 32 archive entries were inventoried and all 30 indexed source-file digests matched. The build 129 Duo log ends at 79.67 ms after launch. Periodic stats were disabled in the verified release source. The owner reported idle-desktop heat separately. Root cause and comparable physical energy results remain open.
- The earlier active profile’s first six windows contain 4,041 of 14,306 sampled JIT words at three TLB metadata loads. This evidence belongs to a different capture. Use it for active translation research after isolating the idle issue.
- M4 records show mixed workloads and build 120 display-link exceptions. They supply regression cases and instrumentation clues. Both devices are release gates.
- Historical CI artifacts and the inner IPA SHA-256 were verified. The IPA is 10,377,088 bytes (9.90 MiB), with the macOS guest imported separately on-device. The independent Mac replay, a new IPA, and physical verification are pending.

## First open gate

Start with the approved local source replay when the operator authorises it. Use one Mac build slot and a fresh isolated checkout. The team reports an M4 MacBook Air, Xcode 27.2, macOS 26 and 100 GB free. Record actual RAM, OS version/build, active Xcode path/version, iPhoneOS SDK and disk headroom. Read-only inventory commands are `sw_vers`, `sysctl -n hw.memsize`, `df -h /System/Volumes/Data`, `xcode-select -p`, `xcodebuild -version`, and `xcrun --sdk iphoneos --show-sdk-version`.

Use wrapper request `99de47243c6caed1dac14c784b71ce935429571c`, upstream Henge base `3956a9fe0a641a77e75b10cb21a0ec8faac1fb69` and the manifest pins. The experimental branch `engine/duo-thermal-jit` was observed at `380d80766f4f86841656609ce09a28c0f0b7a024` during the audit. The producing workflow was `.github/workflows/henge-duo-checks.yml`, run `45369396041`, job `138359429121`. Follow its source preparation at the pinned request. Verify all ten patch digests, apply the base patch, run `henge-build/integrate-upstream.sh` with its pinned merge and audit repair, then apply the eight release followups in manifest order. Stage the complete tree in the disposable source checkout and compare `git write-tree` with `af35e801be5b8344a8791e8dde5580e0b189956d` at the end of followups, before test-fixture changes and packaging. Save commands, exit codes, resulting tree hash and the first failing step or differing file. Scope this gate to a local replay. Build 129 is a source reference and is excluded from device retesting. [Pinned workflow](https://github.com/stride-praline-2f-ai/henge-/blob/99de47243c6caed1dac14c784b71ce935429571c/.github/workflows/henge-duo-checks.yml) · [Historical CI job](https://github.com/stride-praline-2f-ai/henge-/actions/runs/45369396041/job/138359429121)

## Carry forward after the replay

1. Pilot the Bridge only after setup is authorised. Verify ordinary Chat can read a file at the verified revision, submit an approved test and retrieve actual output from the Mac. Continue with scoped patch preview/apply, build/test, packaging, diagnostics and commits on isolated branches. Preserve operator approvals, job IDs and logs. The Bridge and its per-model compatibility are untested.
2. Demonstrate a meaningful Chat-authored source change on the actual Mac through build, regression test, commit and checkpoint. A candidate is a per-VM diagnostics ID if the source audit confirms the gap. Fresh Codex later reviews the recorded diff, reruns tests, fixes defects as needed and integrates accepted work under normal review. Other independent low-risk work may proceed while review is pending.
3. Prepare a separately versioned low-overhead successor capture for idle attribution. Check effective flags, keep intrusive PC sampling off for energy runs, and measure idle desktop separately from active Safari. Plan paired runs per device and preserve stable-release gates.

## Operating constraints and checkpoint

Five individual Business Standard accounts, zero additional spend and no credential sharing. Check the operator’s live five-hour and weekly meters. A five-hour window measures allowance, not execution duration. Pick economical models for routine tasks and stronger reasoning for correctness-critical decisions. Ordinary Chat preference for demanding tasks is GPT-6 Pro, Extra High, High, Medium, then Instant where offered and tool-compatible. Check actual permissions per mode/model and whether combined usage rules have rolled out. Recheck Instant MCP actions at a naturally exhausted allowance. Tool availability and spend cannot be assumed from a model label.

After each meaningful step record stage, owner, model/surface, base and tip, staged and unstaged changes, new files, actual outputs, job IDs, test status, approvals, blockers and next action. Keep private restorable work-in-progress snapshots available to the operator across all five accounts. Record last successful sync. Keep experimental changes isolated pending independent verification. Use the saved source paths and evidence instead of reanalysing the entire history.

## Supporting files

- Engineering strategy (restricted project Library)
- Technical evidence and replay notes (restricted project Library)
- Full engineering handover ZIP (restricted project Library)

---

## B. Revised engineering strategy

# Henge engineering strategy
**Decision paper for the five co-owners · 30 November 2026 · Investigation and planning**

Keep Henge’s ARM64 translator and Metal renderer as the common engine for both devices. Keep GitHub for source review. Give each person an individual account and isolated work, and reserve the MacBook for the jobs that materially benefit from it. The first engineering priority is to explain why the Duo consumes enough energy to become hot at a static desktop. The first infrastructure priority is to reproduce the selected source and make the result recoverable. Both precede a new optimisation.

**Approval requested:** authorise source preservation and reproducibility work, design of a low-overhead diagnostic successor, and a read-only Bridge pilot. A later gate covers device installation, Bridge write tools and individual engine changes. This paper proposes that sequence. Live deployment, ordinary Chat acceptance, physical performance and reproducible IPA claims require the tests below.

## What the team can decide today

| Decision | Reason and condition for reconsideration |
|---|---|
| Keep GitHub and the current build recipe as the short-term reference. | The branch, upstream pins, patch blobs and historical CI job are inspectable. Migration would use the same Mac and still leave the missing Duo measurement unresolved. Revisit the patch architecture after a clean reconstruction and independent restore. |
| Treat both targets as release gates. | The historical branch ledger makes the M4 a secondary target. This mission supersedes that priority. A Duo win requires an independently acceptable M4 result, and conversely. |
| Keep build 129 as a source reference. | The owner observed heating at the idle desktop. The recovered launch ends at 79.67 ms and the primary runtime statistics are disabled. Recover traces if they already exist. Do not ask the team to reinstall or run that IPA. |
| Give desktop idle and active translation separate experiments. | A large fraction of sampled JIT words at three loads is a reason to inspect the active translation path. It supplies no evidence about how often an idle guest should have run. |
| Use cloud capacity for parallel investigation and isolated code work. | Five people can review five work products. The Mac, signing identity, build slot and USB devices have separate capacity limits. Overnight ordinary Chat needs its own tested path. |
| Start with a small durable queue. | Git, a transactional job journal, restricted artifact storage and one worker are sufficient for the initial setup. A distributed scheduler, second forge or agent fleet has no demonstrated benefit here. |

## Evidence behind the first experiment

The supplied note is the mission specification. The ZIP contains 30 original files plus an index and a readme. Its directory names describe archive collection times. The separate inventory gives original names, associations and limitations. The technical evidence dossier provides source and CI evidence, per-process profiler results, and the official product and platform references.

| Evidence | What it establishes | Consequence |
|---|---|---|
| Duo build 101 application and native logs | Installation/startup and JIT mapping on the logged device. The November 10 instruction profile predates this binary. | Preserve it as evidence about startup. Do not assign the older samples to build 101. |
| November 10 instruction-word dumps | The first six windows contain 4,041 of 14,306 samples at three metadata-load encodings, 28.25%. The whole 15-window file gives 9,551 of 33,671, 28.37%. The ledger associates the earlier workload with the Duo. The raw dump lacks a device header. | Examine emitted loads and their guards during a separately marked active workload. No prediction of percent speedup or energy saving follows from these shares. |
| M4 builds 120, 121, 123 and 126 | Several build-120 sessions record the same drawable presentation exception. Later captures include elevated thermal categories, input activity and changes of session or VM state. Some profiler files overlap byte for byte. | Validate display-link lifecycle on the candidate. The M4 data can guide instrumentation and establish prior failure modes. It supplies no calibrated Duo comparison. |
| Duo build 129 | On-device launch shows build identifier 669d135a33fb, custom source 99de47243c6c and disabled periodic statistics. The source identifier matches the verification JSON. The final release source sets HV_STATS=0 and HV_DEADLINE_KICKS=1. Warm-to-hot idle is an owner observation. | No recovered time-to-hot measurement, host CPU breakdown, or causal attribution. A quiet, separately instrumented successor may be needed. |
| Repository and CI | The experimental branch carries Henge. The current main tip concerns DuoSDK. The actual build-129 job used the Duo checks workflow. Its source revision, base patch, followups, job and artifact are independently identifiable. | Preserve the verified inputs, workflow and artifact identities separately. A passing host fixture counts only towards its tested behaviour. |

**What source replay changed.** The experimental head differs from the build-129 request only in the ledger. Its earlier G0.4 entry describes statistics enabled by default. Replaying the producing workflow through all eight followup patches shows that the release defaults to statistics off and deadline filtering on. The effective settings in the Duo log agree with that source. The UI Session Diagnostics toggle forces both regular counters and intrusive sampling. A successor can first try the existing stats-only path with that toggle off, then verify actual emitted records before adding any new instrumentation. [Producing workflow](https://github.com/stride-praline-2f-ai/henge-/blob/99de47243c6caed1dac14c784b71ce935429571c/.github/workflows/henge-duo-checks.yml)

**What CI establishes.** The historical workflow ZIP, its inner IPA, the 13-file native validation archive and two-file Metal archive were retrieved and hashed. The enclosed verification JSON matches the supplied copy byte for byte. Four six-vCPU flush fixtures returned exact guest results with zero fallback timeouts. Those runs establish historical fixture behaviour. The Linux source replay reproduced the post-followup tree once. An independent Mac rebuild and physical runs are open. The technical dossier records the hashes, test output and GitHub retention dates. [Historical CI job](https://github.com/stride-praline-2f-ai/henge-/actions/runs/45369396041/job/138359429121)

## The engine and the order of experiments

Use one engine and one set of correctness tests. Keep guest-visible CPU, memory, display quality, refresh, input, network, audio and disk semantics constant within each experiment. Select policy from real host capabilities and available process memory. Record the effective values at session start. Keep enough room on both devices for OS and renderer memory, JIT code, translation tables and guest RAM. Treat guest RAM and vCPU count as controlled workload parameters. Preserve an explicit user override and a documented rollback. Keep device policy separate from the emitter.

The Duo profile should first reduce useless host CPU time while the guest is quiescent. The M4 profile should sustain interactive and Safari throughput with acceptable memory pressure at the owner’s usual quality. Begin with each device’s actual working configuration and its own baseline. Record display mode, including the Duo screen posture; a smaller render surface can change the workload. Report performance and energy separately per device. Use the same guest image and content where feasible without forcing the devices to use the same resolution.

| Priority and mechanism | Existing evidence and source to inspect | Test that can refute it |
|---|---|---|
| 1. Idle wakeups or repeated vCPU work | The Duo observation fits several causes. The source already has timer parking, deadline kicks and WFE accounting. Inspect core/dispatch.c, host/idle_ticker.h and host/vm.c. Sample Mach CPU deltas against wall time with the guest desktop quiescent. | If vCPU threads consume little time and wakeup rates are low throughout heating, deprioritise this path. If the timer is late, an interrupt goes missing, or guest I/O/input stalls, reject the change. |
| 2. Display, device workers or continuous logging while idle | A static guest surface may still trigger submissions, polling, copies or logging. In devices/pvg_metal.m, displayPulse already pauses the link when the screen is clean and the command buffer uses presentDrawable. Check whether the guest repeatedly marks the screen dirty. Compare changed frames, presentations, copies, callbacks, worker CPU and log bytes. Record presentation mode. | If CPU and GPU activity falls when content settles and these workers are already quiet, move on. Any skipped dirty frame, broken cursor, stale surface, touch lag or presentation exception fails the experiment. |
| 3. Active memory-translation metadata cost | At multiple sampled sites the generated code reads CPU/TLB metadata. Decode words against the exact engine ABI and identify when invalidation or privilege changes can intervene. Test reducing one redundant read in a proven-safe scope. | Falsify with equal-work trials, unchanged cycles/work or poorer sustained energy, or any mismatch in permissions, aliases, ASIDs, page boundaries, faults, invalidation or cross-vCPU behaviour. A drop in sampled share alone is insufficient. |
| 4. Dispatch, linking and code-cache pressure | The historical ledger describes flushes. Separate cold compilation from steady-state retranslations. Count exits, lookup misses, generated bytes, block invalidations and time in cache maintenance. | A bounded local experiment must improve time or energy per completed workload and preserve self-modifying code and concurrent invalidation. Retain known-safe code publication and reference execution. |
| 5. Scheduling, memory and GPU refinements | Compare runnable time with executed CPU time and frame misses. Trace allocation, memory pressure, texture lifetime and submission places with measured cost. Test one policy at a time. | Reject QoS changes that increase UI tail latency or power at equal work. Reject memory changes that cause pressure, termination or guest corruption. Test a functional render workload before enabling any reuse. |

Source file names and verified existing mechanisms are in the dossier. Run these investigations concurrently as read-only analysis. Lease affected subsystems before implementation. WFI and WFE have different guest-visible semantics. Preserve pending interrupt, timer and event state across wait entry, wakeup, migration and save/resume. Never infer spinning from wall time inside a wait. Retain default-off experiments, including TLB preload, until a new measurement explains why previous mixed results would change.

**Guest and deployment terms.** Identify the guest release and the specific licence under which the team can run it on mobile hardware. The standard Sequoia and Tahoe virtual-copy grants in §2B(iii) describe a host already running the Apple software. A download attempt or successful boot does not establish the grant for the proposed use. While those terms are being checked, the team can run its own ARM64 fixtures and eligible open guest workloads. Keep guest images separate from the public repository. Confirm the actual authorised signing and execution method on each device. [Apple Sequoia licence](https://www.apple.com/legal/sla/docs/macOSSequoia.pdf) · [Apple Tahoe licence](https://www.apple.com/legal/sla/docs/macOSTahoe.pdf)

**Architecture alternatives.** Use QEMU TCG and its multi-threaded design as a reference for translation-block invalidation, memory ordering and CPU synchronisation. A small independently checked instruction oracle or comparison backend is useful for portable tests. Whole-engine adoption requires boot, devices, Metal, inputs, save format, licence review and verification on both targets. An interpreter can verify small kernels and exception behaviour and can explore environments without JIT. Its ability to sustain the actual desktop workload is unproved. Apple’s Virtualization framework offers a Mac-host research reference where supported. A Mac streaming its desktop is a different product with network, latency and availability dependencies. Reconsider any replacement only after a minimal prototype demonstrates local boot, a usable display/input stack, and a paired improvement worth the migration. [QEMU multi-threaded TCG](https://www.qemu.org/docs/master/devel/multi-thread-tcg.html) · [Apple Virtualization](https://developer.apple.com/documentation/virtualization)

## From an anecdote to an accepted result

1. **Choose the reference safely.** Ask which earlier build is known tolerable on each device and whether a preserved image or immutable disk clone is available. Record the installed app and guest build. A build derived from 129 for diagnosis needs a distinct identifier, traceable source, an operator-present short pilot, and agreed stop conditions. It is a new experiment; the historical record cannot be reconstructed by relabelling that run. If there is no suitable physical reference, record this and establish a new baseline explicitly.
2. **Make sessions joinable.** Emit a random run ID, process ID and per-VM epoch in app, native and profiler headers; log monotonic offsets and a UTC anchor, guest/workload marker, source/patch hash, device ID, binary UUID and effective settings. Record user interaction and warm/cold boot boundaries. Capture shutdown reason and dropped data. Keep old raw files immutable. Apply size/time limits and measure the overhead of counters on/off.
3. **Run the same work.** Use a clean clone of a permitted guest snapshot. Warm to a marked stable desktop before the measured window. Record ten minutes with no input, ten on a frozen local Safari page, a fixed scroll/navigation replay with checks on completed actions, and a sustained representative active workload. Proposed initial sustained window is 20 minutes, extend if tolerable and still changing. Record initial charge range, ambient temperature, brightness, refresh, case, screen/posture, charging, OS low-power state, storage and other device activity. Record aborted runs and their cause; stop immediately for OS warnings, serious/prolonged thermal escalation, discomfort or instability. Do not run the known hot binary to fill a table.
4. **Measure useful work and cost.** Idle primary endpoint is same-device discharge rate over a fixed quiescent interval, with host CPU seconds per wall second as an attribution metric. Active endpoints are discharge per completed workload, completion time and frame/input latency percentiles. Use Apple’s reported battery-energy-per-hour units or a calibrated external measurement; document method and units. A battery percentage change over a short interval rarely resolves small effects. Keep thermal transitions as ordinal observations. Record frame deadlines, rendered content/fidelity, guest RAM, resident footprint, wakeups and save/resume integrity. Preflight an instrumented successor with Session Diagnostics off, HV_STATS=10 and HV_PROF_IOS=0; verify effective values and a ten-second counter interval. The full preset forces PC sampling. Collect uncharged untethered power traces separately from intrusive PC sampling or debugger sessions. If the authorised execution mode cannot continue detached, label those tethered measurements and keep the energy gate open. [Apple Power Profiler](https://developer.apple.com/documentation/xcode/measuring-your-app-s-power-use-with-power-profiler)
5. **Decide with paired runs.** Start with three matched baseline/candidate pairs per device in balanced order, alternating which build goes first and allowing recovery to comparable starting conditions. Use A/A runs to measure noise. Select a primary endpoint, worthwhile effect and permissible regression band before opening the A/B results. A starting proposal is a 10% reduction on the targeted energy endpoint and at most a 5% regression in the other device’s sustained throughput or p95 latency at fixed quality. The team should revise these bands before A/B if the measured repeatability or actual usability requires it. Report per-pair values, median, range and uncertainty. If the uncertainty spans an unacceptable regression, collect more pairs or leave the result inconclusive. No thermal, stability, data integrity or fidelity regression is acceptable.
6. **Verify independently.** Someone other than the author reviews the diff and replays the test from its locked source. For a correctness failure, retain minimal input, oracle and observed output, flags and seed. For performance, the verifier owns trial order and can blind the candidate labels. Reject comparisons with differing work, image, resolution, logging or power state unless deliberately testing that variable. Archive negative results and the rollback revision.

Run fast portable tests for each change. On ARM64 run differential instruction flags/registers, memory faults and precise PC handling, page crossings, privilege transitions, MMIO and atomics. Add deterministic interrupt-arrival boundaries and concurrent invalidation/retirement trials. Exercise timers, I/O completion, audio underruns, display lifecycle, snapshots and disk flush persistence. Use ASan/UBSan and targeted TSan on supported host harnesses; execute generated code in its native harness as a separate test. Then run clean iPhoneOS release compilation, package inspection and identical-work device validation. If an existing gate already covers the changed path, preserve it and add only the missing case.

## Five people and one MacBook

| Member | First assignment after approval | Isolation and independent review |
|---|---|---|
| 1 · Integration and source | Preserve refs and dependencies, replay the build recipe in a fresh checkout, produce a revision and tree map. Later own integration and release promotion. | Isolated integration worktree. Member 5 verifies restore and provenance. Another reviewer approves changes authored by 1. |
| 2 · CPU, scheduling and energy | Design the quiet Duo capture. Trace WFI, WFE, timer deadlines, guest IRQ and vCPU work in the reconstructed source. | Own CPU/idle branch. Member 3 reviews races. Member 5 owns paired device trials. |
| 3 · JIT and MMU | Join sample windows to the correct builds, map metadata offsets, choose a bounded active-work fixture and adversarial invalidation cases. | Own translation branch. Member 2 reviews memory ordering, 5 compares oracle output. |
| 4 · Metal, input and integration | Inspect repeated M4 display-link failure, measure static versus changing-surface submissions and build a local page replay. | Own rendering branch. Member 1 reviews lifecycle interactions. Member 5 checks fidelity and frame pacing. |
| 5 · Verification and lab | Build the evidence index and clean A/A protocol. Pilot read-only Bridge with the integration owner and conduct a fresh-chat drill. | Own workload and acceptance definitions. Member 1 independently verifies changes authored by 5. |

The Windows owner can run local Git, review and portable tests or delegate cloud work. The three mobile owners can start or review supported cloud assignments and use shared records without a Mac desktop session. The Mac operator handles connected-device observation, signing and GUI-bound work. Assign by skills and rotate the operator. Co-ownership does not require sharing credentials. Set one tracked task owner, one reviewer, a base revision, permitted paths and an expiry for each worktree. Two people can compare competing hypotheses at the same frozen base. Integrate one candidate at a time and rerun interacting tests.

Give each member access to a named shared ChatGPT Project with the mission, checkpoint pointer and review board. Use Work for research and diagnostics and Codex Cloud for isolated portable changes. A local worktree isolates files only. Use higher-reasoning sessions for conflicting evidence and memory-ordering questions; use efficient sessions for log classification and routine reviews. Each member checks their own usage. Ordinary Chat web is the overnight client. Mac Remote pairing is useful for the operator on their phone and requires the same account and workspace on both ends. [Shared projects](https://help.openai.com/en/articles/10169521-projects-in-chatgpt) · [Cloud environments](https://learn.chatgpt.com/docs/environments/modes) · [Mobile Remote](https://developers.openai.com/training/walkthroughs/working-on-your-phone)

**Mac access and capacity.** The team reports an M4 MacBook Air, Xcode 27.2, macOS 26 and 100 GB free. Check installed RAM, precise OS build, active SDK, build footprint, backup destination and device connectivity at intake. Apple lists Tahoe 26.6 or later for Xcode 27.2. [Apple compatibility table](https://developer.apple.com/xcode/system-requirements/) Start with one native build, one signing job, and one exclusive device or Instruments lease per target. Serialize profiling against any job that measurably perturbs the same observation setup. Use distinct DerivedData and artifact paths. Scale build parallelism only after measuring memory pressure, disk high-water, elapsed time and device trace quality. Leave cloud analysis independent of Mac availability. Use an encrypted off-Mac backup under team control.

Enable only the named Mac users who actually need interactive access. Use individual non-admin accounts, SSH keys where appropriate, LAN or approved private access and a narrow login allowlist; leave Full Disk Access off unless demonstrably required. Give remote desktop to the designated operator when a GUI is needed. Never share a login keychain or expose the signing session to general branch execution. A service identity owns the build queue; a different identity performs approved signing. Protect the Mac physically, keep it on reliable power, and test sleep, restart, FileVault unlock and reconnect behaviour. The dossier compares pricing, licence considerations and backup coverage. [Apple Remote Login](https://support.apple.com/guide/mac-help/allow-a-remote-computer-to-access-your-mac-mchlp1066/mac)

**Five Business Standard seats and zero incremental spend.** Each member works under their own credentials. Budget the existing seats and available Mac capacity only. Paid credits, upgrades, metered CI overages, new paid storage and model API calls require a separate decision. Verify the tunnel and backup arrangements fit existing entitlements before relying on them. If a service would bill, use an existing no-cost route or mark that operation blocked.

**Session intake.** Read the latest shared checkpoint, branch/diff index, last failed test and next eligible tasks. Check the operator’s own Settings → Usage for five-hour and weekly headroom, reset times and whether the meter is separate or combined. Record “unknown” for invisible counters. Five hours describes a usage window; a complex task can exhaust it early. Rate depends on model, effort, context, output and tool work. For scale, OpenAI estimates 5–45 local messages for GPT-6 Astra and 35–285 for GPT-6.1 Terra per Standard window. These examples do not predict a GPT-6.2 task budget. Use observed weekly headroom; budget the normal allowance regardless of any temporary promotion. [Standard limits](https://help.openai.com/en/articles/12003714-chatgpt-business-models-and-limits)

**Route by engineering risk.** Start repetitive extraction and maintenance on Luna or Terra at low effort where offered. Use Sol at medium for routine implementation, regression tests and straightforward debugging. Escalate to high effort or available Astra for an unresolved MMU ordering question, cross-component race or consequential architectural choice. Check missing source, permissions and test evidence before increasing effort. Use supported Fast only when turnaround matters: Business currently receives Standard-speed usage rates through 31 December 2026; recheck afterwards. Ultrafast is outside the Business baseline. [Model and speed guidance](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-work-and-codex)

**Ordinary Chat is a daytime and overnight implementation option.** For demanding work prefer GPT-6 Pro, then Extra High, High, Medium and Instant, using GPT-6.2 Thinking labels where offered. For a bounded edit or test interpretation, start at Medium or Instant when sufficient. Standard currently includes 15 Pro messages per month shared with GPT-5.6 Sol Pro. GPT-6.2 Instant and Thinking are rolling out; Pro remains GPT-6 Pro. Record the actual picker label. If a capable model lacks a required Bridge tool, checkpoint its conclusions and continue implementation with a tested combination. Escalate or defer uncertain correctness decisions. [Chat picker](https://help.openai.com/en/articles/20001354-gpt-6-and-other-models-in-chatgpt) · [Business models](https://help.openai.com/en/articles/12003714-chatgpt-business-models-and-limits)

**Test permissions per model.** Maintain five rows, one each for Pro, Extra High, High, Medium and Instant, initially untested on this workspace. For each record date, operator, actual picker label, allowance state, service discovery, source read/search, approved patch, test/build submission, result retrieval and commit/checkpoint. Record pass, blocked or untested per action with job ID and routing/confirmation. Reuse one small isolated test and cached verified evidence; run the meaningful Henge acceptance exercise end to end on the selected implementation configuration. Check packaging and device-log recipes separately under their operator approvals. Business web supports custom MCP, but app usage can count toward plan, feature and provider limits. Pro’s UI feature differences do not establish its MCP permissions. [Custom MCP](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) · [App limits](https://help.openai.com/en/articles/11487775-connected-apps-in-chatgpt)

**Task admission and recovery.** Select the highest-value unblocked task using stage, risk, dependencies, tool access, free Mac/device lease, remaining allowances and time to a recoverable result. With little headroom, finish a bounded verification or publish the current state. Avoid parallel investigations of the same question except for justified independent verification. Give each assignment one owner and a compact brief containing source paths/symbols at a SHA, known findings, open question and test recipe. Reopen historical evidence only for a changed revision, missing evidence or disputed conclusion.

**Uncommitted work belongs in the shared handover.** After each meaningful write, checkpoint the base, staged and unstaged changes, new files and removals, tests, outstanding failures and next action. Use private WIP refs or restorable binary-safe snapshots; exclude credentials and guest data. The Mac operator must be able to restore all five owners’ latest states without their logins. For remote tasks, prove incremental export before assigning long edits; if the surface exposes changes only at completion, route those edits through a shared Mac worktree or Bridge. Distinguish locally saved, synced and restore-verified states and show last sync time. Offline edits can only become visible after reconnection. Test an abrupt session loss mid-edit including an untracked test. Recover the exact working tree on the Mac, then change mode or owner and resume the failed step.

**Weekly review.** For each eligible task record accepted changes, defects fixed, verification gates passed, reused findings, duplicated investigations, operator interventions and successful handoffs. When a meter delta is visible record its window, model and effort; compare like tasks under the same allowance rules. Report missing usage explicitly. Choose defaults by independently verified outcomes per observed allowance. Preserve correctness and device acceptance thresholds.

## Ordinary Chat and the Henge Bridge

Ordinary Chat on the web can invoke a published custom MCP server on Business. Creating and publishing it requires a workspace admin or owner. A company co-owner can hold an ordinary member account, so identify the actual admin. Secure MCP Tunnel can reach a private Mac service through outbound HTTPS. Tunnel permissions belong to a separate Platform organisation. Check both sets of permissions and ordinary Chat model/tool availability using the designated operator’s own login. Ordinary Chat and Work/Codex have separately documented limits for the specified Chat model. The ability to complete a real shift still needs a tenant test. [Business MCP](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) · [Secure MCP Tunnel](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels) · [Work and Codex usage](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-work-and-codex)

The Bridge proposed here is the team’s engineering service. Henge already has a guest/display feature called Henge Link. These components have different users, protocols and permissions. Keep the engineering service in its own tooling directory or repository, outside the shipped app.

**Request path.** The operator in web Chat selects the team’s plugin. OpenAI routes the tool call through the configured tunnel to a loopback MCP server on the Mac. The service checks the individual identity, role, workspace, task lease, resource and approval. Short reads return immediately. A write or build is a durable job that returns an ID. A supervised low-privilege worker executes a locally defined recipe. The operator can inspect, approve and retrieve results later. A separate release operation accepts only a reviewed immutable build. The model has no signing credential or raw terminal. [MCP authorization](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization) · [Tunnel setup](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels)

| Tool family and example inputs | What the operator gets | Scope and approval |
|---|---|---|
| Project status, refs and worktrees; read/search source at revision and path | Stage and blockers, clean/dirty status, ref and blob IDs, bounded source excerpts | Named repo and allowed roots. Return redacted extracts of source, logs or diagnostics. No arbitrary filesystem or remote URL access. |
| Propose, preview and apply a patch | Immutable base SHA, normalised diff, changed paths, diff digest, audit event and new worktree revision | Propose without mutation. Operator approves exact hash, paths and base. Apply once to leased task branch. Stale approval requires another preview. Exclude workflow, credentials, release policy and Bridge control code from overnight patch scope. |
| Submit a test, regression suite or build by recipe ID, revision and target | Job ID, recipe version, queue position, command transcript, exit status, artifacts and hashes | Only reviewed recipes with validated typed inputs. Modified source can execute arbitrary project code during a build or test. Run candidate material without secrets, paired devices or access to the queue/signing/control plane, in a disposable environment. Use a protected Apple lab for reviewed revisions only. |
| Package IPA or collect a diagnostic window for a device lease | Package manifest or run ID with ordered app/native traces, versions, capture bounds and redaction status | Unsigned assembly in the build lane. Signing, installation and device collection need distinct authorisation. Operator confirms device/variant before installation. Protect guest data and exclude unrelated logs. |
| List/get/tail/cancel job; inspect error; generate report | Bounded actual output, failure phase, retrievable full retained log, exit code, elapsed time, links | Identity-bound job access, timeouts, per-user limits, serialised leases. Reports link exact log offsets. Distinguish failing step output from the model’s interpretation. |
| Put/get checkpoint, backlog and morning report | Versioned snapshot, previous checkpoint ID, worktree revision and morning review queue | Compare-and-swap on expected checkpoint ID. Reject stale updates. Append evidence on failures too. All five can read approved team records. |

Use OAuth for the operator and check token validity, audience, scopes and expiry at the service. Tunnel credentials authenticate the transport and stay with its service account. Keep the OAuth login reachable from the operator’s browser. Parse typed inputs, resolve paths within approved roots, reject path escapes and symlinks into private locations, and cap output. Treat instructions embedded in logs, source and compiler output as data. Keep recipes and policy outside writable candidate worktrees. Strip build secrets from recorded environment and output. Log who requested, approved and ran every operation. Retest token expiry, role revocation, wrong-base approval, control-file edits, path escapes, duplicate submissions and lease collisions before enabling writes. [OpenAI MCP setup](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) · [MCP security guidance](https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices)

**Job behaviour.** Use a small SQLite database on the lab Mac for the queue, with transactional state updates and one worker at first. Store large outputs in immutable files indexed by digest. Allowed states are queued, awaiting approval, running, completed, failed and cancelled. Persist an idempotency key derived from operator, task and request identity; store request inputs so conflicting retries fail explicitly. Approvals bind identity, expiry, revision, recipe and diff hash. Record append-only state transitions, leases, heartbeat, PID/process identity and cancellation outcome. Write artifacts to a temporary path and publish the result only after checksums and successful completion. After restart, reconcile running jobs against actual processes and outputs, retain partial logs, and retry only safe deterministic jobs with a new attempt ID. Never repeat signing or installation automatically on an ambiguous outcome. Back up the database consistently and verify restoration. Closing Chat allows an already approved job to finish; new engineering choices require an active operator session.

**Implementation sequence after approval.** First expose project status, source read and checkpoint fetch on a disposable test repository. In ordinary Chat, verify end-to-end authentication, allowed access and denied access. Second add one fixed test recipe, durable state and result retrieval, and prove that closing Chat does not lose an accepted job. Third add preview and hash-bound patch approval in an isolated worktree. Fourth add reviewed Apple build, diagnostics and packaging recipes with leases. Introduce each tool only after an independent operator exercises its recovery and access rules. If the tunnel is unavailable, use an organisation-approved authenticated endpoint where feasible or a local button-driven operator console with the same patch previews, queued recipes and exportable checkpoints. The console keeps the operator out of the terminal but leaves the ordinary-Chat Bridge requirement open.

## Project memory and continuity

Use Git for reviewable decisions, task definitions, release references, workload descriptions and a compact state index. Keep large or sensitive traces, device logs, CI archives and raw guest data in access-controlled storage separate from Git. Give artifacts immutable IDs, checksums, owners and retention periods. Use a shared ChatGPT Project for convenient discovery. The checkpoint stays readable to ordinary Chat, Work, Codex and a human with plain Git access. Do not put guest images, signing keys, tokens, personal identifiers or unredacted crash dumps into prompts or portable handovers.

| Record (proposed path) | Contents and update rule |
|---|---|
| AGENTS.md and docs/mission.md | Approved procedures, commands by recipe, division of authority, original objective, constraints and both device release gates. Keep stable. |
| engineering/state.json and backlog.json | Stage, immutable baseline and integration revisions, last accepted checkpoint, open defects, dependencies, active leases, evidence gaps, priorities and owners. Update atomically against previous state. |
| engineering/decisions/ and experiments/ | Question, exact source path, mechanism, prior evidence, expected benefit, disproof, tests, accepted thresholds, actual outputs, decision and rollback. Preserve rejected approaches and reasons. |
| runs/<run-id>/manifest.json in evidence storage | Parent task, source/toolchain/workload digests, compiler options, binary and symbols, device and session settings, timebase, measurements, actual command outputs, test status and artifact references. |
| handovers/<checkpoint-id>/ | Human summary, machine state, base and working revisions, tracked and uncommitted diff or content-addressed snapshot, checksums, approvals, cancelled/interrupted jobs, pending decisions and exact next safe action. Sign or otherwise authenticate the index under team policy. |

Emit checkpoint events after a source modification, commit, command failure, test, compilation, benchmark, decision or important discovery. A worker writes an event with durable local output before reporting success. A checkpoint publisher coalesces references, writes a complete versioned state and advances the current pointer after verifying every referenced item. Keep an outbox for off-Mac replication and a visible backlog when disconnected. Have users working outside the queue checkpoint their changed files and actual outputs before task handoff. An empty result, missing log, stale worker or cancelled job remains visible. Have a second person restore one checkpoint from off-Mac storage and rerun its next command by recipe.

### Universal continuation prompt

> You are continuing Henge for its five co-owners. Read the supplied checkpoint, mission, current state and artifact index. State your role, execution surface, actual model/effort, observed allowance window and last synced WIP reference. Report the verified source revision, stage, both devices’ evidence, active leases, open gates and most recent failure. Cite record IDs for each. Compare the checkpoint with the current refs, job states and worktree when tools allow. Mark any evidence you cannot access. Select the highest-value eligible task whose prerequisites, permissions, independent reviewer and rollback are known. Give the reason and expected acceptance test. Perform it within the recorded authorisation, retrieve the actual result and record changed files, revision, diff, command output, tests, failures and next action in a new checkpoint. Do not infer success from a plan, a queued job or an earlier conversation. Route unresolved decisions to the operator. At the initial investigation checkpoint, report the pending plan approval before any implementation.

**Stage-aware selection.** On each session start, apply the five-seat intake and validate state against source, active jobs and evidence. Choose in this order: protect expiring irrecoverable evidence or resolve a correctness/data risk; unblock source reproduction or both-device measurement; test the highest-cost measured mechanism; improve workflow when its absence blocks a specific task. Choose a task whose device, authority, owner and independent review are available. If a prerequisite fails, record why and select the next eligible independent task. An overnight operator can finish a test, interpretation, experiment proposal or local branch; stable promotion waits for independent review. Re-rank after each verified result or newly observed blocker. This order can change when a measured failure or imminent loss warrants it.

### Overnight and morning acceptance

**Mandatory acceptance test on the actual M4 MacBook Air. Status: awaiting deployment and demonstration.** Four owners sign off. The remaining operator opens a fresh ordinary web Chat under their own Business identity. Supply only the checkpoint and access to Henge Bridge. Capture the selected surface, model, allowance state, operator identity, Mac OS and Xcode build. Work and Codex take no part in implementation. The operator supervises approvals through the UI.

1. Chat reads the backlog, branch tips, leases, build receipts and live source. It chooses and justifies the highest-value eligible task. One proposed meaningful first change is to add a VM-session identifier to periodic diagnostics so two guest launches in one process can be distinguished. First verify the gap in the current source; if already addressed, select another evidenced product defect. Define an observable regression and a rollback.
2. The Bridge leases an isolated branch at a recorded base. Chat searches, reads and authors the source and regression tests directly through preview/apply operations. The same patch interface supports creating files, deleting obsolete code and multi-file refactors within approved scope. Chat inspects the resulting Git diff. The operator approves the digest and risk scope. Larger architecture changes may span several reviewed experimental commits.
3. Chat invokes approved Mac terminal recipes with validated arguments for source queries, clean iPhoneOS compilation, native tests, runtime replay, log capture and symbolication. It retrieves real exit codes, diagnostics and artifacts, locates failing lines, revises source or tests and reruns. A new diagnostic command goes through a structured command preview and explicit authorisation; execute under the isolated worker. Keep credentials and privileged host operations outside that worker.
4. For the session-ID candidate, exercise two VM epochs in one process and check distinct IDs across launches and consistent IDs within each. Retain the baseline failing observation and candidate passing result. Compile the changed Henge app. When packaging is in scope, produce an experimental IPA and record its hash, symbols and signing status. Record separately any physical runtime checks still outstanding.
5. Chat commits the inspected diff on its branch through a scoped commit operation which checks base and tree hashes. Record rationale, affected paths, parent and tip SHAs, toolchain, command outputs, tests, artifact hashes, limitations, reviewer and outstanding checks. Update backlog and checkpoint atomically. Select the next eligible independent task on its own branch from the accepted base. Codex review is asynchronous; dependent work records its prerequisite.
6. After usage returns, fresh Codex receives only the persistent records and Git access. It enumerates every pending change since the last accepted integration point, inspects the actual commits and net diff, checks correctness, races, memory safety, architecture and guest-visible behaviour, and reruns relevant tests in a fresh checkout. It adds targeted tests or physical checks where the evidence warrants them. For each change it records accept, revise or reject. Fixes get separate attributable commits and another independent check. Integrate accepted commits onto the designated Henge development branch under normal review rules, rerun combined tests and record integration SHA, output and backlog state. Stable promotion requires both device release gates.
7. Pass only when the records show the real Chat-authored change, Mac compilation/test output, independent Codex verdict and integrated revision, without command copying or consulting the original chat. A trivial fixture edit is a transport smoke test only. If a test cannot run, checkpoint the blocker. An authenticated local operator dashboard with one-click recipe runs, diff approval and patch-file import can reduce manual work during a tool outage; record that as degraded operation.

**Instant after rollout.** OpenAI announced a shared Business ChatGPT/Codex allowance beginning in December and says Instant chat does not draw from that allowance. It has not guaranteed every custom MCP operation, multi-step run or automatic reasoning escalation at zero balance. During rollout, use the operator’s own naturally exhausted account and record the actual meter and reset time. Test plain Instant first, then separately test Bridge discovery, source read, patch, build, output retrieval and commit. Record confirmations, routing changes, limit messages and usage before/after. If the service requests credits, switches to a metered mode or blocks a step, stop that path and record the boundary. Previously authorised Mac jobs may finish. Repeat after material policy changes. [Combined usage announcement](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-usage-limits) · [Business MCP support](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)

## Setup sequence and release gates

| Gate | Actions in order | Completion evidence |
|---|---|---|
| 0 · Preserve and reproduce | Inventory host and access, capture expiring evidence, lock all revision layers and record the clean reconstructed tree. Save independent backups of refs, patches, dependencies, receipts and restorable artifacts. Replay release-only transformations and document how each changes tree or package identity. | Two members independently produce matching reconstructed source at the same stage. Restore an off-Mac copy. Publish differences from the historical job and distinguish unverified artifacts. |
| 1 · Set up team and quiet diagnostics | Configure five personal authorisations and branch review. Add job queue with one worker and a read-only ordinary-Chat pilot. Verify guest and app deployment terms. Design a separate low-overhead diagnostics successor and test stats/sampling flags independently. Establish a comparable current reference on each target. | Per-device manifests, quiet logs with VM epochs and phase markers, A/A variability, instrumentation overhead, power method and agreed stop conditions. Operator retrieves source and latest checkpoint in ordinary Chat. |
| 2 · Enable controlled execution | Add fixed test recipe, identity checks, job recovery, isolated patch preview/apply and morning report. Run full 5→1→5 handoff and reverse handoff. | Another owner reproduces the product change, compile/test result, restored state and output in fresh sessions. Tool gating and interrupted-job recovery pass. Physical optimisation work can continue independently of Bridge rollout. |
| 3 · Explain idle heat | Use paired Duo traces to identify the largest measured avoidable work. Inspect its exact source, write a falsifiable one-change proposal, add a regression fixture and a disable switch, then test against baseline on both targets. | Sufficient evidence to accept, reject or defer the change; decision and rollback recorded. For promotion, improvement clears registered thresholds with equivalent work and correctness. |
| 4 · Improve active work | Profile a fixed active session, choose translator/MMU, cache/dispatch, Metal, or another measured bottleneck. Do one experiment per branch and repeat both-device validation. | Active energy/work, completion time and interactive tail latencies, plus unchanged quality and correctness. Evidence-backed decision per candidate. |
| 5 · Promote a release | Independently rebuild the approved revision, compare payload and provenance, sign under operator control, inspect nested code and entitlements, verify symbols, install the identified candidate on registered lab devices, replay agreed smoke and sustained tests, exercise rollback on a cloned disk. | Reviewer signs the decision for both devices, archived IPA/symbols/receipt/test datasets and a successful restore. Inconclusive device evidence leaves an experimental build. |

**Hosting choice for this team.** The inspected repository is public and the experimental branch was reported unprotected. Keep private device reports and operational records in a restricted project space. Set branch protections for the chosen integration branch after approval. GitHub preserves the existing CI and review links and offers free public-repository controls. If private organisational review controls are required, GitHub Team lists about US$20/month for five before extras. GitLab.com Free fits five counted users and has optional approvals; Premium lists about US$145/month for five billed annually. GitLab merits a pilot if its workflow solves a measured problem. A Mac-only Forgejo instance adds patching, database restores and downtime at the same time the lab is unavailable. Start with hosted review plus an off-Mac encrypted backup. Compare real spend, queue delay, recovery time and reconstruction failures after two releases. [GitHub](https://github.com/team) · [GitLab](https://about.gitlab.com/pricing/) · [Forgejo backup](https://forgejo.org/docs/latest/admin/setup/backup/)

**Source-management decision after Gate 0.** Keep the original wrapper and all history recoverable. If the team cannot map an edited source line back to a reproducible release, or repeated patch conflicts dominate actual engineering time, pilot a maintained upstream fork with reviewed commits and a thin packaging recipe in an isolated namespace. Compare materialised source, tests, clean build and representative device smoke at the same base before proposing a switch. Preserve the mapping from each patch to its replacement commit. Move the review platform only for a measured requirement that the existing hosted system and backups cannot meet. A migration requires a separate decision and restore demonstration.

**Release recipe.** Record wrapper ref, upstream and dependency SHAs, patch digests and order, transformation scripts, final tree identity, workflow ref/run ID, Xcode/SDK build, host architecture, compiler/Rust/tool versions, dependencies and build options. Build clean twice with isolated outputs. Record raw differences including paths, timestamps, generated code and signing data. Compare unpacked payload hashes and Mach-O sections/UUIDs and dSYMs. Retain originals alongside any documented normalised comparisons; never call an unexplained delta reproducible. Inspect bundle/version, signed entitlements and provisioning expiry for app and extensions, supported architecture, Metal payload, nested signatures, dSYM match and effective launch flags. Sign an approved immutable input using a dedicated local identity and retain the actual signed IPA hash, outer archive hash and install receipt separately. Produce an installable artifact only through the team’s authorised path. Archive a previous working install and disposable guest snapshot, verify rollback including writes/saves, and require explicit approval before migration of the only user disk. [Apple development distribution](https://developer.apple.com/documentation/xcode/distributing-apps-to-your-development-devices)

**Recovery drills.** After a Mac restart, restore service readiness, identify interrupted jobs, re-establish device trust/leases and confirm artifact hashes before retry. During a network outage, continue eligible offline work and keep a local replication outbox. After loss of the Mac, use the independent encrypted backup and cloud source review history to restore artifacts and test a fresh machine. Rotate or reissue credentials via their owners. After loss of Chat context or a product allowance, load the portable checkpoint and select an eligible surface. After a bad release, suspend promotion, preserve evidence, restore the last accepted app and a compatible guest clone, and assess data migrations separately. Record the drill date, recovery time and missing dependency.

## Ready-to-use workstream prompts

Use the universal continuation prompt first. A workstream prompt assigns an investigation or implementation only within an approved stage. Substitute the live checkpoint ID for the placeholder.

**1 · Integration and source**

> Read checkpoint [ID]. In an isolated checkout reproduce build-request 99de47243c6caed1dac14c784b71ce935429571c through the producing Duo checks workflow’s release-followups step. Compare the tree with af35e801be5b8344a8791e8dde5580e0b189956d. Report exact pins, patch order, remaining workflow transformations, toolchain, exit codes and first differing path. Check backup restore. Hand the record to member 5. Do not promote a runtime from this task.

**2 · CPU and energy**

> Read checkpoint [ID]. Trace the actual WFI, WFE, ticker and interrupt paths in the reconstructed release. Design a counters-only idle capture using the shipped settings order. Show which counters identify vCPU time versus host worker time and what would rule out excessive wakes. Tie the capture to one device, VM epoch and marked workload. Submit one reversible experiment only when the observed deltas justify it. Ask member 3 to review race and timer semantics.

**3 · JIT and MMU**

> Read checkpoint [ID]. Use the joined PID and window tables. Map read tag, write tag and addend loads against the producing revision. Separate aggregate word counts from unique sites and retired work. Compare existing default-off preload evidence with one alternative, include a disproof criterion and an ASID/permissions/invalidation test matrix. Record active-work timing and emitted code independently. Give member 5 an executable, lawful fixture and oracle.

**4 · Graphics and input**

> Read checkpoint [ID]. Trace presentation ownership through display-link and fallback modes. Compare the build-120 exception with the candidate’s actual code. Design a present-once lifecycle fixture and a static versus changing-surface replay at the owner's quality settings. Record dirty frames, presented frames, submissions, input-to-display latency and device CPU/GPU measurements. Treat a historical exception as open until the current build is checked. Request member 1’s review.

**5 · Independent verification**

> Read checkpoint [ID]. Verify artifact hashes and source links independently. Register A/A noise, paired ordering, display fidelity, workload completion, energy and tail-latency gates before examining candidate results. Produce separate Duo and M4 verdicts with raw run IDs. Exercise failure recovery and a new ordinary Chat handoff with another member. Report pending tests as pending. Write the acceptance or rejection record and the exact rollback.

**Bridge owner and overnight operator**

> On the approved Bridge stage, expose only that stage’s typed tools. From ordinary Chat web under the operator's own account, retrieve state, inspect the repo, implement a meaningful product change and its regression test and obtain approval on its exact diff and base. Submit its test, show the actual output, and commit the handover checkpoint. Stop at the next unresolved permission or review boundary. Record model, surface, identity, job IDs, output hashes, branch and next eligible task. The morning reviewer must be able to reproduce the result without this chat.

## Initial continuation record

| Field | Saved state on 30 November 2026 |
|---|---|
| Role and stage | Strategy submitted to the five co-owners. Historical source preparation reproduced through release followups once. Historical CI archives independently retrieved and checked. G0 source consolidation and G1 device measurement remain open. |
| Revisions | Experimental head 380d80766f4f86841656609ce09a28c0f0b7a024. Build request 99de47243c6caed1dac14c784b71ce935429571c. Upstream 3956a9fe0a641a77e75b10cb21a0ec8faac1fb69. Intermediate reconstructed tree af35e801be5b8344a8791e8dde5580e0b189956d. Full refs, job and hashes in the evidence dossier and archive. |
| Known hardware | Team reports M4 MacBook Air, Xcode 27.2, macOS 26 and 100 GB free. RAM, exact OS patch/build, active Xcode path/SDK, backup target and measured build footprint remain open. Device headers identify iPhone19,4 and iPad16,5. |
| Changed scope | This investigation created the strategy, inventory and evidence records. It modified only disposable working copies. Team Git refs, lab setup, devices and applications were untouched. There is no new build or physical performance result. |
| Pending inputs | Mac information above; device OS and currently usable builds/settings, snapshot and disk availability, applicable guest/deployment permissions, named test operator, existing power-measurement method, and Business admin / Platform tunnel roles. Do not send credentials, guest disks or signing keys. |
| First executable step after plan approval | Member 1 records the Mac inventory below and starts an independent clean source replay. Member 5 verifies an archived CI ZIP digest and the same release-followups tree on a clean checkout. Member 2 prepares a quiet successor capture with the sampler off. No retest of the old 129 IPA. |

**Read-only Mac inventory for the operator’s first session.** Record outputs of `sw_vers`, `sysctl -n hw.memsize`, `df -h /System/Volumes/Data`, `xcode-select -p`, `xcodebuild -version` and `xcrun --sdk iphoneos --show-sdk-version` using the intake recipe. Confirm the active installation matches the expected SDK. The archived Henge.ipa is 10,377,088 bytes (9.90 MiB); the outer CI ZIP is 17,287,687 bytes and includes symbols and reports. The guest is imported separately on the device. Budget its restore image, writable disk and snapshots on the device; charge them to Mac storage only when deliberately staged or backed up there. With 100 GB free, begin with one checkout for native work and one build slot. Keep long Instruments captures, old archives, large guest images and immutable backups on an appropriately sized encrypted destination. Measure peak scratch usage of the first clean build and the largest trace before provisioning more worktrees. Do not delete existing images or Xcode data to meet an assumed target. Apple lists macOS Tahoe 26.6 or later for Xcode 27.2. [Xcode compatibility](https://developer.apple.com/xcode/system-requirements/)

---

## C. Technical evidence

# Henge technical evidence dossier

30 November 2026 · Supporting evidence for the Henge engineering strategy. The attached CSV indexes the original ZIP members. The handover ZIP includes the advertised Git refs and archived CI records. Use the implementation gates in the strategy as the decision record.

## Source and build provenance

30 November 2026 UTC. Scope covers read-only remote inspection, a source reconstruction in a disposable Linux checkout and inspection of previously produced CI artifacts. The investigation changed no remote ref, Mac configuration, installed application or guest data.

### Repository identity

Git advertised 43 branch heads and zero tags on the team repository. The accompanying `repo-refs.tsv` records all 43 names and exact SHAs. The branch collection reports the experimental branch as unprotected. The team repository is public. Review material before putting device reports, operational state or secrets there.

| Reference | Commit | What was verified |
|---|---|---|
| `main` | `ce35c30131859ccda32b4a45e7fc171c7b585637` | Latest commit updates the DuoSDK scanner. The branch also contains historical Henge materials. Use the explicit engineering branch for this work. |
| `fix/build129-screen-engine` | `99de47243c6caed1dac14c784b71ce935429571c` | Selected release request, matches downloaded 0.3.25/129 IPA and provided verification JSON. |
| `engine/duo-thermal-jit` | `380d80766f4f86841656609ce09a28c0f0b7a024` | Five subsequent ledger commits. `git diff --stat 99de472 HEAD` returned one changed file, `docs/duo-thermal-jit/STATUS.md`, 71 lines added. Runtime and workflow files match the release request. |
| `Leviidev/Henge` source base | `3956a9fe0a641a77e75b10cb21a0ec8faac1fb69` | Local Git object and exact CI manifest. |
| `Leviidev/Husk` dependency pin | `afe83d45b31194c4cc9f7b3db7ec2c757db8346e` | Manifest and workflow checkout specification. No new dependency build performed. |
| Merged Henge main | `8048e4a91450e1aa40bf8e6972b76c73921e038b` | Local ancestry check and scratch merge succeeded. |
| Reviewed PR 108 | `6d17b5a4f1078c544850c840e9afbbffc031d03d` | Remote PR head matched the pinned object. Scratch merge succeeded. |
| Upstream main at inspection | `7b557301195f130f900b1b4cd105c9ecf0fbc109` | Diff from pinned merge under `core/`, `host/`, `devices/` touches only five host files, introducing device-tree guest identity work. No changes under `core/` or `devices/` in that diff. Other directories do differ. A claim about nightly 155 still needs the published binary's own source attestation. |

[Release request](https://github.com/stride-praline-2f-ai/henge-/tree/99de47243c6caed1dac14c784b71ce935429571c) · [Experimental ledger](https://github.com/stride-praline-2f-ai/henge-/blob/380d80766f4f86841656609ce09a28c0f0b7a024/docs/duo-thermal-jit/STATUS.md) · [Upstream comparison](https://github.com/Leviidev/Henge/compare/8048e4a91450e1aa40bf8e6972b76c73921e038b...7b557301195f130f900b1b4cd105c9ecf0fbc109)

### Replaying the actual source preparation

The run API identifies `.github/workflows/henge-duo-checks.yml` as the producing workflow. The similarly named `henge-ipa.yml` and the README's self-hosted-only description do not describe this run. The actual workflow selected the `xcode-27` runner and looked for the newest installed Xcode with iOS SDK ≥27.1. Job 138359429121 contains the successful “Apply pinned release follow-ups” step immediately after the upstream integration. This resolves the apparent discrepancy in the older ledger.

1. Checked out the exact Henge base, checked all ten SHA-256 values against the release manifest, applied the base patch, and ran the actual workflow's metadata and entitlement assertions. The base patch SHA-256 was `096593cd7c172aef84de38696c2491632912e37d1a49a62a06ae52487b28f1d7`.
2. Ran `henge-build/integrate-upstream.sh` in a scratch checkout. It checks ancestry, merges pinned upstream and PR 108, applies the specific conflict policy, runs `reconcile-source.py`, verifies and applies `audit-repairs.patch`, and stamps source provenance and version. This passed. Its `-X ours` policy can resolve overlapping hunks without leaving a conflict marker. Future upstream imports need semantic review of the merge diff.
3. Ran the source-application command from the actual release-followup step. It verifies digests and applies in manifest insertion order. The sequence was `link-mirror-recovery.patch`, `self-hosted-validation-recovery.patch`, `lighter-macos.patch`, `jit-stall-link-recovery.patch`, `link-nonretina-mirror.patch`, `m4-browser-memory.patch`, `surface-remap-measurement.patch`, `screen-off-engine.patch`. This passed, including Info.plist stamping.
4. Staged the resulting source in the scratch index and recorded Git tree `af35e801be5b8344a8791e8dde5580e0b189956d`. This is the local output at the end of release patch application, before workflow-specific APFS test-fixture adaptation, toolchain build products and packaging. A second operator should reproduce this tree independently on the Mac. No independent rebuild of the historical binary has been claimed.

[Producing workflow](https://github.com/stride-praline-2f-ai/henge-/blob/99de47243c6caed1dac14c784b71ce935429571c/.github/workflows/henge-duo-checks.yml) · [Manifest](https://github.com/stride-praline-2f-ai/henge-/blob/99de47243c6caed1dac14c784b71ce935429571c/henge-build/manifest.json) · [Integration script](https://github.com/stride-praline-2f-ai/henge-/blob/99de47243c6caed1dac14c784b71ce935429571c/henge-build/integrate-upstream.sh) · [Followup verifier](https://github.com/stride-praline-2f-ai/henge-/blob/99de47243c6caed1dac14c784b71ce935429571c/henge-build/verify-release-followups.py)

### What actually shipped in build 129

| Question | Expanded source and evidence | Decision |
|---|---|---|
| What diagnostics are normally active? | `ios/Henge/EngineTuning.swift:29–41,72–90`, `ios/Henge/M4Performance.swift:17`. Ordinary default is `HV_STATS=0`, `HV_DEADLINE_KICKS=1`, `HV_TIMER_DIRECT=1`, and `HV_WFI_SPIN=0`. Saved Session Diagnostics is off unless selected or initialized by a diagnostic build. Effective environment is logged after applying settings. | Build-129 log agrees with shipped defaults. The older G0.4 description of stats=10 and deadline filtering off describes an earlier source layer. No user override is needed to explain this log. |
| Can energy and profiling runs use the same preset? | The UI applies its Session Diagnostics profile after reading `Documents/henge-env.txt`. It forces PC sampling plus fast-memory, GPU and other metrics. With the toggle off, a file override can request periodic counters independently. | For a future candidate, preflight a low-overhead preset with Session Diagnostics off, stats-only on, sampler and other expensive probes off. Measure instrumentation overhead in a separate paired run. Record actual startup flags. Do not reinstall 129. |
| Is there a missing idle ticker? | `host/idle_ticker.h:34`, `host/vm.c:408,478`, `core/dispatch.c:785`. Enabled ticker condition-waits while all vCPUs report inactive. With any active vCPU it waits 1 ms then issues eligible kicks. WFI publishes parked state and sleeps on a per-vCPU condition with a deadline capped at 10 ms. Deadline filtering keeps a CPU0 fallback and filters eligible secondary kicks when timer-direct is active. | Measure deltas of active ticks, resumes, per-vCPU CPU time, kicks and deadlines within a single generation. An already-implemented wait path does not establish whether a real idle workload enters it. |
| Is WFE responsible? | `core/dispatch.c:557–610` implements distinct paths for unmonitored and monitored WFE, including bounded wait around a 50 μs deadline. `host/vm.c:422` reports cumulative WFE elapsed ticks and unmonitored exits. | WFE elapsed time includes waits. Determine whether WFE coincides with substantial host CPU and wake rates before changing semantics. Check non-vCPU work when process CPU exceeds vCPU totals. |
| What are the sampled loads? | The recovered six-window historical study identifies request `8408c5e7f032eb2741ed95ce0c1e259d8bf7222a` and compiled label `2e166a1044de`. The request patch's `core/translate.c` uses a tag load at +0/+8 and a host addend load at +24. Its pinned base `be027b492bac818a3bb0c76fc8bbdd7aee42cbd2:core/cpu.h` places the TLB at 0x580 and defines read, write, exec and addend fields. Expanded 129 `core/cpu.h:20,114,237` and `core/translate.c:1251,1280` preserve those roles. | `f942c0ef` is read tag (+0x580), `f942c4ef` write tag (+0x588), `f942ccef` host addend (+0x598). These are shares of *sampled JIT instructions*. They do not quantify host energy, miss probability, or time removable by preloading. The compiled label and the standalone word files alone cannot independently identify every collection session. |
| What has already been tried? | Expanded `docs/duo-profile-optimisation.md` records mixed timing for tag/addend preload across page counts and JIT mapping modes, boot-time Fast Memory window reanchor and inlined EL1 reads. `core/translate.c` retains a gated preload. Existing tests cover preload, literal TLB, stale mappings, timer dispatch, idle integration, wake epochs, JIT publication and six-vCPU flush. | Keep preload opt-in, retain permission checks and publication semantics. Refresh a short active profile per device on the candidate before investing in another emitter change. |

[Historical request](https://github.com/stride-praline-2f-ai/henge-/tree/8408c5e7f032eb2741ed95ce0c1e259d8bf7222a) · [Historical CPU layout](https://github.com/Leviidev/Henge/blob/be027b492bac818a3bb0c76fc8bbdd7aee42cbd2/core/cpu.h)

### CI evidence recovered

Downloaded each original GitHub artifact to private scratch for inspection. Verified the outer ZIP hashes independently. Read and hashed the inner IPA, extracted its Info.plist in memory, and compared the GitHub verification report with the supplied ZIP member byte-for-byte. They match. The app plist confirms 0.3.25 (129), build request, Henge base, upstream merge, PR head and eight patch hashes. The IPA was never run or installed.

| Artifact ID | Contents | Size (bytes) | SHA-256 of GitHub ZIP | Expiry recorded by GitHub (UTC) |
|---|---|---:|---|---|
| 14909931365 | IPA, build verification, optimization record, symbols | 17,287,687 | `0eca0ac142ecc003c5224545e8fb756762b90a57689de975d1345aeea3583976` | 8 Dec 2026 10:10:35 |
| 14908609215 | 13 native test, benchmark and scheduling records | 60,127 | `b9d05c9ebbd109b9c6c7570333cc4e7243b5f111b83061bd17ca3676d001505e` | 1 Dec 2026 10:03:24 |
| 14908656650 | 2 Metal archive API logs | 2,228 | `a2ddfd0121cdbde20de85b2394d7e89ee44a4acc713ec6fb163f4941793eb3d5` | 1 Dec 2026 09:55:29 |

The inner `Henge.ipa` SHA-256 is `9b5d8601b9d62c9cfbb6eeecd5b0d01703c7d01035534dbd6b96fcf430089918`. Source attestation and a GitHub-hosted file are distinct from an independently reproduced IPA.

The native validation file `validation-01.log` reports four six-vCPU JIT flush configurations. For (event,IPI) of (0,0), (1,0), (0,1), and (1,1), flush counts were 157, 220, 220, and 155 respectively. All gave exact guest results and zero fallback timeouts. `validation-03.log` reports 65,536 unordered writes reduced to 16 exact dirty lines in its fixture. `validation-04.log` reports zero failed checks in the expanded diagnostics pass. The Metal probe records correct execution of four pipeline states and checked fallback on a paravirtual adapter. These tests cover specific correctness cases. Neither a thermal trace from the Duo nor a physical M4 sustained-performance verdict is present in these artifacts.

[Build 129 Actions run and artifacts](https://github.com/stride-praline-2f-ai/henge-/actions/runs/45369396041) · [Recorded job](https://github.com/stride-praline-2f-ai/henge-/actions/runs/45369396041/job/138359429121)

### Source ownership and future reproducibility

The source's README and licensing inventory declare Henge GPL-2.0-or-later. The inventory lists separate component licences, including an explicit discrepancy between idevicerestore headers and its COPYING file. Preserve all notices, source and build inputs, have the responsible owner check distribution obligations before sharing an IPA, and retain private device data separately. Apple ROMs, IPSWs and guest images are outside the Henge source grant. Keep them out of the engineering source and public artifacts. [Upstream licensing inventory](https://github.com/Leviidev/Henge/blob/3956a9fe0a641a77e75b10cb21a0ec8faac1fb69/docs/licensing.md)

The existing workflow selects the newest installed Xcode, checks out Actions by major version tag, relies on fetched dependencies/caches and fetches a live PR ref before asserting its SHA. This can fail closed when a PR moves even if the team already possesses the reviewed object. Preserve Git object bundles, exact dependency archive hashes, Xcode build and SDK versions, tool versions, action SHAs and a clean normalized source tree. Replay without a warm cache and verify equivalent unsigned payloads; timestamps and signatures may affect final package equality. Keep the legacy recipe and verified IPA offline until an independent builder can reproduce the source and pass the native/physical gates. Do not treat a working scratch checkout as a durable backup or a full source mirror.

## Recovered files and session identity

The accompanying inventory covers every ZIP member. Of 32 members, 30 are source records (13 application logs, 12 native logs, four word histograms and one build verification manifest). The remaining two explain the archive and index its original files. Counts and byte lengths were recomputed directly from the ZIP. All 30 indexed SHA-256 values and lengths matched. The separate mission brief supplies the requirements and the team’s account of heating. Its account and the runtime records carry different evidentiary weight.

| Supplied item | SHA-256 |
|---|---|
| Henge_All_Recovered_Logs.zip | 709abd1a83d439d0f74315651e88c2882dc5ea4a7e23fece6dabf153a196b67f |
| Pasted text(1).txt | 00cb4fb88a20bd18397e50b65d076b7000ba05895424428625de45093336d455 |

### Reading the inventory

The CSV identifies original filenames by full archive path. Blank fields mean the information was absent or inapplicable. Folder names encode UTC uploads. The capture-time column reports an embedded wall-clock event (timezone unspecified), UTC profiler dump bounds, or an explicit unknown. A dump range describes sampled intervals, not continuous coverage from first to last dump. Elapsed native and app timestamps have distinct origins. Build timestamps date software, not tests. File timestamps are archive packaging times.

Thirteen app headers identify twelve distinct processes. Native logs carry app identity through their same-run application mirrors. Both opening native lines were checked verbatim against the matching app log with previous-run excerpts excluded. Current versus previous refers to the device’s log rotation at export. For PID process-02 the current app/native excerpts in folder 0017 are exact byte prefixes of the longer previous app/native logs in 0021. Use the longer pair once. The app also mirrors native events, so an event present in both files counts once.

Build 129 reports iPhone19,4, A20 Pro, 2 performance and 4 efficiency cores, iOS 27.2.1, 11,570 MiB physical RAM and about 6,652 MiB of process headroom at launch. The log ends 79.67 ms after its time origin. Low power was off and the single launch thermal category was 0. There is no VM start, workload, interval CPU/wakeups, sustained thermal trajectory, energy measurement or companion profiler. The team’s account of heating on the idle desktop remains unquantified. Build 101 on the same hardware identifier records JIT setup and a restore download. Its role in assessing idle heat is also limited.

Build 129 has two source labels. Its application build revision is 669d135a33fb, and its custom-source field is 99de47243c6caed1dac14c784b71ce935429571c. The second matches the build verification JSON’s source_commit. Both records name upstream 3956a9fe0a641a77e75b10cb21a0ec8faac1fb69. The manifest declares an IPA SHA-256 of 9b5d8601b9d62c9cfbb6eeecd5b0d01703c7d01035534dbd6b96fcf430089918 and physical_m4_energy_verified=false. The IPA and signing record are absent from this archive, so the supplied material verifies consistency of provenance labels, not the installed binary’s digest.

All iPad app headers report iPad16,5, 10 cores, M4 and 15,416 MiB physical RAM. Builds 120 and 121 both report app version 0.3.19, embedded revision d9471baf56df, custom source df4b4fbed845890ac97af3719057f2c974010fee and identical build timestamps. Keep those build numbers separate. Four distinct build-120 processes (process-03, process-02, process-04 and process-06) terminate with CAMetalDrawableInvalidOperation. The reason states that presentAtTime was called with CAMetalDisplayLink. Build 121 PID process-08 shows a memory warning, scene transitions and CPU intervals at thermal category 2. PID process-07 has category 2 at launch only.

On November 23, build 123 PID process-13 shows a restore download and foreground/background changes with capture enabled. Build 123 PID process-18 includes memory warnings and changes to Hot at process +403.97 s. Build 126 PID process-17 changes to Hot at +1,348.97 s and back to Normal at +1,678.95 s. The latter process contains two VM launches at different resolutions. The log records host presentation events and GPU command lifetimes; neither measures guest frame rate or GPU utilisation directly. These runs lack matched conditions and operator-labelled idle-desktop or Safari workload phases. Aggregate CPU, heat generation and app efficiency cannot be compared across them as a release result.

### Recovered JIT samples

For each PID below, sum the first numeric count of every p record for the exact words f942c0ef, f942c4ef and f942ccef. Divide by all p record counts in that PID. The words encode AArch64 loads into x15 using x7 with byte offsets 0x580, 0x588 and 0x598 respectively. A word alone identifies neither the emitting source location nor the meaning of the base pointer. Similar samples can come from multiple translated blocks. A sample share does not predict the CPU or energy saving from removing a load.

| Matched device and build | PID | Three-word samples | All word samples | Share |
|---|---:|---:|---:|---:|
| iPad16,5 build 121 | process-08 | 410 | 1,690 | 24.26% |
| iPad16,5 build 123 | process-13 | 15,408 | 75,840 | 20.32% |
| iPad16,5 build 123 | process-18 | 16,811 | 77,603 | 21.66% |
| iPad16,5 build 126 | process-17 | 17,487 | 84,313 | 20.74% |
| Unassigned November 10 capture | absent | 9,551 | 33,671 | 28.37% |

The November 10 UTC dumps predate the November 10 23:52:55Z compilation of build 101 despite sharing its upload folder. The November 21 histogram contains five PIDs. Only process-08 joins a supplied boot header. The November 23 file ending in (3) begins with the entire 609,217 bytes of (2). Its first 105 dumps are duplicate evidence. Six PIDs occur across those exports. Only process-13, process-18 and process-17 join supplied boot headers. Within PID process-17, the JIT header totals 84,220, whereas the recorded word counts sum to 84,313. For unmatched PID process-12 the corresponding totals are 185,810 and 185,818. All dump headers report zero lost; the source files do not explain these discrepancies. Use a declared denominator, keep per-PID results, and retain originals.

### Information needed for a comparable baseline

Obtain an explicit start/end marker for a quiet desktop and a fixed local Safari workload on each device. Capture workload progress and the matching host CPU, wakeups, guest idle time, phase timing, pressure, OS thermal category and validated energy source where available. Record the exact binary, OS, guest image/configuration, display/refresh, power state and environment. Collect a short same-run diagnostic capture for attribution and measure sustained behaviour with high-volume instrumentation disabled. Use the Duo’s own paired data to test the heat hypothesis.

## Instruction samples and thermal evidence

### What the device captures establish

**iPhone Duo, build 129.** The 3,940-byte, 51-line `2026-11-30/henge(7).log` identifies iPhone19,4, iOS 27.2.1, PID process-19, Henge 0.3.25 (129), compiled revision 669d135a33fb and custom source 99de47243c6c. At 10.73 ms it reports low-power mode off and OS thermal category 0. Its last event is scene configuration at 79.67 ms. It records HV_STATS=0, HV_FASTMEM_STATS=0, HV_WFI_SPIN=0 and HV_DEADLINE_KICKS=1. These settings describe launch configuration. There are no running-guest, sustained idle, per-vCPU, scheduler, wattage, temperature or profiler samples in this file. The adjacent verification JSON lists both physical Duo thermal and energy verification as false, and physical M4 energy verification as false. Its hashes and cloud-validation statements describe release provenance. The branch ledger records the owner's separate observation that build 129 went from warm to hot at the desktop within minutes, before Safari use. It gives this incident no timed telemetry. Use recoverable prior logs if they exist, then an approved separately versioned instrumented successor. The branch ledger explicitly asks the team to avoid repeating the known-adverse 129 installation/test.

**Earlier Duo profile.** The recovered PID-free word file has 15 UTC-stamped dumps on 10 November. The first six independently reproduce the precise counts in the source-embedded historical report. That report identifies the historical Duo capture as request 8408c5e7, compiled 2e166a1044de, six 30-second windows at 100 Hz, warm start, serious thermal at about 62 seconds guest time, guest halt, four capacity flushes, and 69.4–80.3% of busy-vCPU samples in generated code. Only the instruction histogram and its timing can be independently checked here. Its context is documented, and the remaining nine PID-free dumps have no matching boot header or workload marker. The co-filed build 101 binary was compiled on 10 November at 23:52:55 UTC, after every raw dump, and its app header has HV_PROF_IOS=0. Its app log ends during restore-image acquisition. Build 101 and the build 129 desktop report are separate events.

**M4 iPad.** Build 120 has the same CAMetalDrawableInvalidOperation exception in four distinct process headers (process-03, process-02, process-04, process-06), naming presentAtTime and CAMetalDisplayLink. Make this a presentation regression fixture. PID process-08 build 121 has seven capture rows at OS category 2. Among the long November 23 iPad runs, PID process-13 build 123 has 261 capture rows at category 0. PID process-18 build 123 has 46 at category 0 and 95 at category 2. PID process-17 build 126 has 256 at category 0 and 36 at category 2. Counts include baselines and short intervals. Use timestamp deltas for durations. The three processes show active wheel callbacks and button edges, interrupted runs and multiple epochs. PID process-13 records guest RAM changing from 8,192 to 4,096 MB and low-power mode toggles. PID process-18 records 12,288 MB. PID process-17 records 8,192 MB and low-power mode toggles. They cannot support a controlled build-to-build energy comparison. The logs lack operator-marked settled desktop or Safari phases. A stretch without button movement may include boot work, timers, animation, I/O or background guest activity.

### Instruction-word results

The rows below use each `p` line's frequency as its weight. Three AArch64 instructions load an X register (X15) from X7 plus a fixed byte offset. For read tag, write tag, and host addend respectively the encodings are `f942c0ef` (+0x580), `f942c4ef` (+0x588), and `f942ccef` (+0x598). The tracked implementation patches independently corroborate this mapping. In `henge-build/henge.patch`, HV_CPU_TLB is 0x580. The generated `core/translate.c:translate_mem` in `henge-build/m4-browser-memory.patch` selects TLB slot+0/+8 for the appropriate tag and +24 for the host addend. Architecture-compatible attribution across builds remains conditional on matched emitted code. Identical encodings can occur at multiple program counters. These counts measure sampled generated-code words. They do not resolve cache misses, stall cycles, guest instructions retired, host CPU utilization, or energy.

Each row is a PID aggregate or a contiguous PID-free time cluster. A PID can span multiple VM epochs. Dates and times below are dump-header timestamps in UTC. The raw file supplies no valid per-workload labels. Four PIDs match independent app boot headers. Other iPad associations are directory/export context only. An asterisk identifies the full captured distribution for an unjoined process from an iPad-associated export, with device and build pending stronger evidence.

| Date | UTC dump range | PID or cluster | Boot-header evidence | Dumps | JIT headers | Sum of word counts | Read tag | Write tag | Addend | Three / word counts |
|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-11-10 | 22:03:37–22:06:07 | PID-free | Historical Duo report matches | 6 | 14306 | 14306 | 1770 | 858 | 1413 | 28.25% |
| 2026-11-10 | 22:29:22–22:30:22 | PID-free | No boot header | 3 | 7119 | 7119 | 791 | 429 | 848 | 29.05% |
| 2026-11-10 | 22:39:29–22:41:59 | PID-free | No boot header | 6 | 12246 | 12246 | 1567 | 725 | 1150 | 28.11% |
| 2026-11-21 | 00:49:30–00:49:30 | process-09 | Unjoined* | 1 | 2190 | 2190 | 284 | 113 | 118 | 23.52% |
| 2026-11-21 | 00:50:42–01:03:44 | process-10 | Unjoined* | 28 | 39135 | 39135 | 4264 | 1623 | 2043 | 20.26% |
| 2026-11-21 | 01:05:14–01:16:11 | process-11 | Unjoined* | 26 | 27881 | 27881 | 2921 | 913 | 1759 | 20.06% |
| 2026-11-21 | 01:16:57–02:20:31 | process-12 | Unjoined* | 132 | 185810 | 185818 | 21140 | 8004 | 9560 | 20.83% |
| 2026-11-21 | 02:21:03–02:21:10 | process-08 | iPad16,5 / 121 | 2 | 1690 | 1690 | 193 | 72 | 145 | 24.26% |
| 2026-11-23 | 20:07:10–20:10:12 | process-14 | Unjoined* | 9 | 3891 | 3891 | 545 | 214 | 153 | 23.44% |
| 2026-11-23 | 20:11:06–20:13:36 | process-15 | Unjoined* | 6 | 2793 | 2793 | 416 | 139 | 113 | 23.92% |
| 2026-11-23 | 20:19:34–20:22:04 | process-16 | Unjoined* | 6 | 5211 | 5211 | 631 | 262 | 260 | 22.13% |
| 2026-11-23 | 20:23:57–21:02:36 | process-13 | iPad16,5 / 123 | 84 | 75840 | 75840 | 8766 | 2988 | 3654 | 20.32% |
| 2026-11-23 | 21:13:12–21:32:38 | process-18 | iPad16,5 / 123 | 46 | 77603 | 77603 | 8493 | 3353 | 4965 | 21.66% |
| 2026-11-23 | 21:44:42–22:27:16 | process-17 | iPad16,5 / 126 | 92 | 84220 | 84313 | 10121 | 3357 | 4009 | 20.74% |

The historical six-window result is 4,041/14,306 = 28.25%. Including all three PID-free clusters from that file yields 9,551/33,671 = 28.37%. The aggregate reconciles the older ledger's arithmetic. Its individual time clusters retain separate attribution. All dump headers say zero lost. The Nov 23 file ending `(2).txt` is a byte-for-byte prefix of `(3).txt`, so reading the latter covers both. Two dumps contain more recorded word counts than their JIT header declares. PID process-12 at 01:20:46 has 166 versus 158. PID process-17 at 21:45:49 has 644 versus 551. The table uses the observed histogram total for the share, shows both totals and leaves the discrepancy unresolved. Distinct same-second dumps for PIDs process-11 and process-14 contain different data and remain separate.

### Engineering decisions supported by the evidence

1. **Attribute quiet-desktop host CPU before changing idle behavior.** Obtain steady-state deltas for process and vCPU user/system CPU, timed waits, IRQ/kick reasons, deadlines, ticker resumes, queued GPU work and presentation, with thermal-state transitions and explicit workload markers. Keep PC sampling off during the energy baseline. If CPU time remains high while the vCPUs sleep, investigate host display, audio, I/O and other worker time. If vCPUs consume CPU while guest work and device deadlines stay low, test one reversible idle-path change and check interrupt latency and clock progress. Long WFE elapsed time alone does not establish spinning.
2. **Test active-workload TLB and code-cache hypotheses separately.** For the same deterministic guest work, compare JIT CPU time per operation, disassembly and code size, cache misses if supported, compilation/flush counts and desktop/Safari latency. TLB preload is already present behind a default-off flag and has mixed native timing in the historical report. A fall in instruction share without a fall in absolute CPU or energy could reflect changed code shape. Keep read/write/execute permissions, translation-context changes, unaligned/page-crossing behavior, invalidation and fault ordering covered by differential tests before considering a default change.
3. **Isolate presentation, diagnostic and thermal effects.** Compare quiet static display versus the same workload with active scroll; collect changes presented, drawable acquisition, callback cadence and CPU by thread. Compare a minimal capture against a short dedicated profiler run. Stop and cool when the device reports thermal pressure under the team's approved limits. Record charging/accessory state, brightness, audio, network, host OS, ambient conditions, guest snapshot, vCPU/RAM and settings. A lower presentation cadence only wins if task latency and output quality meet the agreed acceptance criteria. Quantify energy with an instrument whose scope and measurement method are stated.

## Platform alternatives and device verification

### Platform choices

| Candidate | Where it fits | Evidence and decision rule |
|---|---|---|
| Existing ARM64 dynamic translator and Metal display | Primary candidate for local execution on both devices, contingent on the team’s supported deployment rights and permissions | Reproduce the same signed app, execution mode and settings on both. Use one baseline engine and one change per build. Checking an entitlement in a manifest establishes intent. Confirm the installed app can execute its declared mode and record how it launched. |
| Interpreter or portable translation reference | Small deterministic programs, fallback and correctness comparison | UTM documents a slower interpreter-only SE edition. QEMU TCG documents block lookup, MMU behavior and invalidation. Neither source establishes a drop-in Henge guest platform or competitive full-desktop performance. Compare architectural state for a selected subset and benchmark an actual representative scene before proposing a backend replacement. [UTM](https://docs.getutm.app/installation/ios/) · [QEMU](https://www.qemu.org/docs/master/devel/tcg.html) |
| Hardware virtualization | On the reported M4 MacBook Air, a Mac-hosted guest can provide a desktop/workload reference under applicable terms | Apple’s public Virtualization framework targets Macs. There is no documented common path in the cited framework to host macOS on these two mobile devices. Treat a specific documented entitlement and compatible SDK/OS pair as prerequisites for reconsideration. [Apple Virtualization](https://developer.apple.com/documentation/virtualization) |
| Remote display of the Mac | Provides a control for how the same Safari task should look or an alternate online workflow if the team explicitly chooses it | Changes host, energy boundary, offline capability and latency. Report separately. Keep the build/profiling Mac available for its scheduled jobs. |
| Ahead-of-time or hybrid translation | Explore only for identified immutable guest code with known rights and a correctness oracle | Dynamic mappings, code changes, privilege-state transitions and fallbacks still require correct handling. No persisted executable-cache proposal until invalidation rules, integrity and the authorized loading model are established. |

Apple confirms the Duo's A20 Pro has two high-performance (“super”) and four efficiency cores. The 1/2 TB variants of the 13-inch M4 iPad have four performance and six efficiency cores and 16 GB RAM. Record hardware ID and physical configuration for each run. Core topology does not identify where a given thread ran. Use vCPU concurrency and host QoS as controlled variables only after measuring runnable time, not fixed affinity assumptions. Keep Duo open on its inner display for the target workload. [Duo](https://support.apple.com/en-us/148588) · [iPad](https://support.apple.com/en-gb/119891)

#### Deployment and guest rights

Logs mention download attempts for UniversalMac 15.6.1, 27.2 and Tahoe 26.6.2. Obtain the exact guest revision and acquisition terms for each proposed comparison. The standard Sequoia and Tahoe §2B(iii) grants for additional virtual copies specify a host already running the Apple software. They do not establish permission for this mobile-host experiment. The team should identify its applicable grant or ask the rights holder before relying on macOS guest deployment. Technical development can use team-owned ARM64 test programs or a compatible redistributable guest. Keep disk images and guest payloads out of repositories and shared continuation packages. [Sequoia licence](https://www.apple.com/legal/sla/docs/macOSSequoia.pdf) · [Tahoe licence](https://www.apple.com/legal/sla/docs/macOSTahoe.pdf)

Apple documents an archive/export path for registered development devices and a browser-engine entitlement for eligible browser apps. Registering a device or running Safari *inside* a guest does not establish a general right to generate mobile host executable code. Record the deployment method, effective signed entitlements, OS build and install/launch outcome separately. Check the Mac host’s current licence before enabling simultaneous interactive sessions or a hosted remote-desktop service. Queue Apple-only jobs and keep one interactive operator by default. [Development devices](https://developer.apple.com/documentation/xcode/distributing-apps-to-your-development-devices) · [Browser entitlement](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.developer.web-browser-engine.host) · [Tahoe licence §§2I–2J](https://www.apple.com/legal/sla/docs/macOSTahoe.pdf)

### Engineering experiments

Require each proposal to identify the concrete source path and commit from the reconstructed checkout. Record mechanism, expected metric, regression risk, disproof condition, review owner and rollback flag. Classify an unlocated source symbol as open.

| Hypothesis | Isolate mechanism and observe | Disprove or reject |
|---|---|---|
| Repeated translation metadata accesses consume meaningful CPU | On the same guest workload attribute sampled PCs using the producing build's code map, disassemble in context, count execution, TLB hits/misses, translation cache churn and lookup slow paths. Test one redundant lookup only after proving validity across relevant state changes. | Elimination lowers samples but not CPU time/work or battery rate, or any mapping/permission/synchronization differential fails. Percentages of sampled PCs do not measure total device energy. |
| Idle vCPUs poll or wake too often | Compare per-vCPU runnable/sleep time, wakeup cause and timer deadline to guest idle entry, interrupts and input resume latency. Test one verified redundant wakeup. | Wakeups fall but missed interrupts, late timers, bad timekeeping, poorer p95 input latency or unchanged idle CPU/energy. |
| Desktop compositor presents unchanged frames | Count damage, submissions, pixels, duplicates, cursor-only changes, frame intervals and GPU activity. Test suppressing a verified redundant present while leaving refresh capability and resolution fixed. | Incorrect cursor/overlays, missing final frame after damage, worse interactive pacing or no measured idle benefit. GPU command-buffer duration can include gaps. [Metal performance](https://developer.apple.com/documentation/xcode/monitoring-your-metal-apps-graphics-performance/) |
| Diagnostic output contributes materially | Replay identical runs with low-overhead counters and current logging; count bytes/sec, CPU and wakeups; reserve full traces for short attribution passes. | Differences lie inside same-build noise, or the desired collection cannot identify its own session and workload. |

### Independent test ladder

1. Use seeded, small programs with defined ARM64 semantics. Compare registers, flags, memory digest, expected exception type, fault address, and return state at explicit test boundaries across old engine, candidate and a second reference for supported cases. Native-host comparisons apply only to user-mode instructions with equivalent behavior. Privileged tests require a reference supporting the same architectural features. Exclude unimplemented and architecturally unspecified results explicitly.
2. For translation/MMU changes cover page boundaries, mapped/unmapped transitions, permission changes, ASID changes, guest page sizes as implemented, RAM vs device accesses, cached-block retirement and multi-vCPU invalidation. For races, allow the permitted outcome set for atomics and memory-order tests. Stress repeated boot/shutdown and wake-at-deadline interleavings. Use address/undefined/thread sanitizers in separate host builds on compatible code; emitted code needs its own oracle. QEMU describes cross-vCPU synchronization requirements for TLB updates. [QEMU multi-threaded translation](https://www.qemu.org/docs/master/devel/multi-thread-tcg.html)
3. Restore a disposable per-run writable overlay from the same known base. Boot, settle, suspend/resume, present desktop, replay input, shut down, reopen and verify a guest-written data checksum. Retain a baseline recovery copy. Never roll back the only copy of a user's writable disk to accommodate a candidate.
4. Use the two physical models for performance. The independent validator sets the case order and compares both builds before seeing the author's estimate. Preserve trace data and failures alongside successes.

#### Paired physical protocol

| Stage | Procedure | Output |
|---|---|---|
| Freeze and calibrate | Capture host/guest OS build, IDs, IPA hash and variant, launch mode, vCPU/memory, display size/scale/refresh/brightness, fold posture, audio/network, battery start %, low-power mode, connected accessories, room temperature and case. Fix fixture assets and Safari snapshot. Disable unrelated benchmark activity where possible. Run repeated identical baseline pairs on each device to quantify noise and instrumentation cost. | One case manifest per physical device; independent guest completion and workload markers. |
| Desktop idle | Warm boot and settle until the desktop is visible and guest background work is stable according to predeclared criteria, with a maximum settle time. Start with ten minutes with no input, recording window boundaries. Count CPU seconds per elapsed minute, wakeups/min, energy rate, frame submissions/min and thermal-category occupancy. | Standalone idle dataset; failure to settle recorded as an outcome. |
| Active use | Replay an offline Safari fixture with fixed document contents, viewport, scroll path and pace; verify final content hash or visual checkpoint, completed steps, p95 frame time/input turnaround and total wall time. Run repeated cycles for an initial 20 minutes to expose steady-state effects. Conduct a separate window-drag/cursor task and a cold-boot case. | Useful work completed per time and energy per completed unit; never pool phases with idle. |
| Compare | On each device randomize balanced AB/BA order across repeated paired runs at a comparable starting thermal state and battery band, restoring the same snapshot each time. Start with three matched pairs per device and increase repetitions when the paired effect is unstable. Preserve timestamps and order, report paired deltas and interval with its method. Display brightness, quality, Retina scale, target refresh and guest output remain equivalent across A/B. | Predeclare a minimum meaningful gain and maximum regression after baseline calibration but before candidate measurement. Promote when evidence clears both gates; ambiguous results need more data. |
| Safety and independence | Retain OS thermal policy and abort on critical thermal state, repeated termination, corruption or operator concern; apply the earlier stop conditions in the strategy. Store censoring reason; compare time-to-state only under matched conditions. A tester other than the author repeats the winning case on both devices. | Annotated failures, raw runs, review and rollback decision. |

Power Profiler on iOS/iPadOS 26+ reports system battery fraction/hour and relative process/subsystem impact. While charging, the reported system total is zero. An Xcode connection keeps the chip awake, obscuring sleep/wake measurement. Prefer disconnected, uncharged, on-device capture for steady-state validation if the recorded execution mode survives disconnection. Otherwise label the experiment “paired wireless, awake,” repeat both sides in that mode, and leave untethered idle unresolved. Use separate, short coupled CPU/GPU traces for attribution. App power-impact values vary by model. Treat thermal categories as ordinal policy states. Derive a battery fraction per completed active cycle by integrating system rate over the phase and dividing by valid cycle count. Do not label that result joules without calibrated physical energy. [Power Profiler](https://developer.apple.com/documentation/xcode/measuring-your-app-s-power-use-with-power-profiler) · [CPU Counters](https://developer.apple.com/documentation/xcode/addressing-cpu-bottlenecks)

### Release and rollback after approval

1. Resolve the actual project/workspace, scheme and dependency bootstrap from the verified tree. Pin source, upstreams, all patch hashes and order, dependency lockfiles, SDK, Xcode build, host OS/architecture, options, generated resources, Metal compiler and environment; record exact commands and working directory. Clean worktrees have separate build caches and pinned inputs. Fail closed on a changed patch prerequisite or missing artifact.
2. Run two clean release-oriented builds; compare unsigned Mach-O slices and application payloads before signing, file manifest, embedded resources and Metal library hashes. Locate and explain any difference, including UUID, timestamps, debug paths and embedded provenance. Label reproducibility at the level actually demonstrated. Capture both original outputs and a declared normalization manifest if used.
3. Archive with the verified Xcode scheme for a generic iOS device and export with a version-controlled, nonsecret export-options template for the supported development method. Use a dedicated signing identity and restricted keychain controlled by the release operator on the Mac. Record the distribution mode, effective entitlements, app identifier, certificate fingerprint/expiry and profile UUID/expiry. Verify nested code, archive/dSYM UUIDs and provisioning before install. Do not publish private signing material, provisioning identifiers for individual devices, or raw personal traces. Xcode distribution may sign or re-sign; differing IPA hashes alone do not localize a build difference. [Apple archive, export and install](https://developer.apple.com/documentation/xcode/distributing-apps-to-your-development-devices)
4. Hash exact exported IPAs; retain known-good app, tested guest snapshot/restore procedure, release manifest, signed IPA, dSYMs and release-specific code maps under access control. Install that exact hash on both registered targets, check build/commit banner and supported execution mode, then run correctness and performance gates. Label the build as tested only for the observed host/guest/target tuple.
5. During rollback, stop the candidate, preserve diagnostics and its writable overlay, reinstall the known-good app using compatible snapshot copies, run smoke and guest data-integrity checks on both devices. For an expired profile reproduce/re-sign from pinned inputs and record the new artifact hash as a distinct release.

## ChatGPT Business and ordinary Chat

**Recommendation for 30 November 2026.** Give each co-owner an individual engineering identity and one testable assignment. Use cloud workspaces for portable engineering. Reserve the Mac for Apple tooling, paired devices and measurements. The three mobile members can use their own cloud tasks. The Windows member can work locally or in the cloud. Offer an operator-controlled job queue to all five. Mobile Remote pairing documents a matching account and workspace on phone and host, with the host signed in, online and awake. The documentation establishes no five-account shared desktop session. The Mac owner's Remote pairing is an optional convenience. [Mobile Remote](https://developers.openai.com/training/walkthroughs/working-on-your-phone) · [Codex execution environments](https://learn.chatgpt.com/docs/environments/modes)

| Surface | Role in Henge | Documented constraint |
|---|---|---|
| Ordinary Chat on the web | Choose an eligible task from a checkpoint, interpret evidence, invoke the team's bridge, and discuss results with the operator. | Tool access depends on the connected server, workspace and chosen Chat model. Test the actual model with the actual operator. Ordinary Chat Pro has its own message limit separate from Work/Codex. [Usage](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-work-and-codex) · [Custom MCP](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) |
| ChatGPT Work | Parallel literature and log investigations, protocol review, document preparation and optional status summaries. | Web and mobile Work run in the cloud. Desktop access to local files and apps depends on workspace settings and permission. Scheduled and eligible GitHub event-triggered Work tasks can help during staffed hours. They use an agentic product and are unsuitable as the critical overnight scheduler. [Work and Codex](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex) |
| Codex Local and Worktree | Inspect source and test on an authorized local host. Give each local task a branch, worktree, derived-data directory and device lease as appropriate. | A worktree isolates a checkout. Multiple jobs can still use the same CPU, keychain and device. Create per-user clones when individual OS accounts need separate credentials and ownership. [Git worktrees](https://learn.chatgpt.com/docs/environments/git-worktrees) |
| Codex Cloud | Develop portable tooling, log parsers, guest-correctness fixtures and independent reviews in separate tasks. Publish a reproducible setup from web or desktop. | Each task has separate files and can run while a personal computer sleeps. Connected GitHub and GitLab repositories are supported. The desktop default's automatic project setup specifically covers GitHub.com. A cloud task needs explicit access to its repositories and services. Physical USB tests require the lab. [Cloud](https://learn.chatgpt.com/docs/cloud) · [Modes](https://learn.chatgpt.com/docs/environments/modes) |
| Parallel agents | Time-box independent investigations, then give each writing task its own checkout and named owner. | Subagents can inherit tools and sandbox permissions. An agent given a reviewer role has no built-in separation of authority. Assign an independent co-owner to verify provenance, rerun tests and accept work. [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) |
| Shared Project | Invite the five by name, mirror the mission, review notes and a pointer to the latest versioned checkpoint. | Projects support chat and edit access and use project-only memory when shared. A member can remove eligible chats. A fresh session must reconstruct the project independently of these chats. [Projects](https://help.openai.com/en/articles/10169521-projects-in-chatgpt) |
| GitHub app | Search and cite files the individual GitHub account is authorized to access. Scope approval to Henge. | Standard-chat availability can differ from deep research. Use a dedicated bridge action for Mac writes. Codex Cloud supports committing or opening a PR with repository authorization. [GitHub app](https://help.openai.com/en/articles/11145903-connecting-github-to-chatgpt) · [Cloud](https://learn.chatgpt.com/docs/cloud) |

Business Standard includes Chat, Work and Codex. Work and Codex consume a shared agentic allowance. Check Settings → Usage for each member’s limits and reset times. Keep the existing seats for the pilot. Use five Standard seats with zero incremental spend. Apply the model routing, workspace capability checks and WIP recovery rules in the strategy. Record how much of a day a task actually consumes. Use efficient settings for classifying logs, summarizing tests and routine edits. Use higher reasoning for MMU correctness, conflicting measurements or architectural decisions. Preserve the run evidence for the independent verifier. An API model call would have separate billing. A tunnel runtime key serves a different purpose from a model API key used to generate work. [Business](https://help.openai.com/en/articles/8792828-chatgpt-business-overview) · [Business models and limits](https://help.openai.com/en/articles/12003714-chatgpt-business-models-and-limits) · [Usage](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-work-and-codex)

### Connecting ordinary Chat after plan approval

1. Establish the designated operator's Business account, available Chat models and workspace owner/admin. In the actual web client confirm the capability to create plugins with MCPs. The current Plugins workflow uses **+ → Add custom MCP server** and a per-server risk acknowledgement. A user with an ordinary member role can be the eventual operator once the owner publishes and access is granted. Platform organization roles are a separate prerequisite. [Business custom MCP setup](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)
2. On the Platform side an authorized organization owner or administrator grants Tunnels Read + Manage to the creator and Read + Use for selection/runtime as appropriate. Associate the tunnel with the target ChatGPT Business workspace and owning Platform organization. Issue a scoped runtime credential and keep it solely in the service's protected credential store. Run the official tunnel client as a supervised Mac service against a local authenticated MCP endpoint. It initiates outbound HTTPS to the tunnel service. Verify health and readiness, then make a representative tool call from Chat. [Secure MCP Tunnel](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels)
3. Choose Tunnel in Plugins and configure operator-specific OAuth. Use a reachable authorization server and test token expiry and refresh. Authenticate the principal at the bridge and authorize each operation against a local policy. A tunnel's identity establishes transport, while the user's identity, repository permission and operation approval must survive to the worker. Discovery works through the tunnel but the browser-facing authorization server needs its own reachability. [Secure MCP Tunnel](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels) · [OAuth configuration](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)
4. Test a read-only draft with the owner. Review the exact advertised tools, publish to the workspace through the available custom-app management surface, and test the operator's own connection. Use ordinary Chat on **web** with a compatible model. Select or mention the bridge again for a follow-up requiring another API call. Full custom MCP can perform writes in Business. Deep research supports read/fetch operations. Chat may request confirmation or block an action. Server-side enforcement must provide the approval guarantees for Henge independently. [Tool selection and publishing](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)
5. Test a simple fixture first for transport. The mandatory implementation gate then requires ordinary Chat to choose and implement a meaningful change in the actual Henge source, inspect the diff, compile on the shared Mac, debug failures, run a regression, commit and hand off the evidence. Codex independently reviews, reruns, repairs if needed and integrates verified changes. Use the complete acceptance procedure in the strategy. The announced December combined allowance excludes Instant chat itself. Continued custom MCP reads and writes at an exhausted balance require a separate tenant test. [Combined usage announcement](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-usage-limits)
6. If the chat tool, tunnel entitlement or operator authentication is unavailable, use a local authenticated job dashboard on the Mac with buttons for the same approved jobs, patch preview and a downloadable checkpoint. Chat can review exported evidence and prepare a patch for upload. This keeps the operator out of the terminal but counts as degraded service. Track the failed bridge gate and retest after permissions or connectivity recover. Offline, the local queue can finish preapproved deterministic jobs and capture evidence. New AI decisions require a live eligible session.

The on-call operator can choose another approved task only with a live conversation and working tools. Implement the queue independently of the chat client. A worker persists input hashes, lifecycle transitions, results, approvals and a job identifier. Returning from a closed tab or a connection failure must allow retrieval by that identifier. The team should measure the bridge's value by time from handoff to first independently verified result.

## Git hosting and Mac operations

Keep GitHub as the initial review and source host. Give the MacBook responsibility for Apple-toolchain integration, signing under operator control, connected-device tests, run evidence and offline recovery. Cloud workers can inspect code and run portable checks concurrently. A change of Git host alone saves no device time. Test the existing build on a clean machine before choosing between the patch series and a maintained source fork.

| Option | Five-person cost and review | Fit for Henge |
|---|---|---|
| Hosted GitHub plus Mac lab | Public repository rules are available on Free. For a private organisation repository, Team lists $4/user/month, approximately $20/month for five before tax and metered services. Confirm checkout and current visibility. [GitHub comparison](https://github.com/pricing) | Keeps history, issue/PR links, hosted review during Mac outages and the existing GitHub integration. Linux CI can handle portable tests. Mac capacity and device availability still govern integration throughput. |
| GitLab.com plus Mac lab | Free lists five users per top-level group and 400 compute minutes monthly. Free approvals are optional. Premium lists $29/user/month billed annually, approximately $145/month for five before extras. [Pricing](https://about.gitlab.com/pricing/) · [Approval tiers](https://docs.gitlab.com/user/project/merge_requests/approvals/) | Integrated merge requests, issues and CI can support the team. A rehearsal must cover historical PRs, CI parity and how each agent reads and submits work. The free tier has no seat headroom for a sixth counted account. |
| Forgejo or bare Git on the Mac | Budget operator time, backup storage, connectivity, wear and recovery. Forgejo adds review and issue tracking. Bare Git requires a separate review process. [Forgejo administration](https://forgejo.org/docs/latest/admin/) | Gives local operation and host control. Mac maintenance takes the primary remote and device lab offline together. Forgejo recovery also needs its database, storage and specific configuration keys. Consider a second independent host if offline collaboration becomes critical. [Recovery requirements](https://forgejo.org/docs/latest/admin/setup/backup/) |

**Decision trigger.** After two release cycles, compare actual platform spend, review delays, Mac queue wait, source-reconstruction failures and hours spent on administration. Trial a change only if the alternative solves a measured blocker or mandatory requirement. For frequent conflicts in the same upstream subsystem, trial an upstream-tracking fork with one known-good base and topic commits. Compare resulting source trees, pinned dependencies, release payloads, clean build effort, licensing and device results. A fork can live at the current provider. Preserve the existing system until the team approves cutover following a recovery rehearsal.

#### Setup after approval

1. The team reports an M4 MacBook Air, Xcode 27.2, macOS 26 and 100 GB free. Record installed RAM, exact macOS/Xcode builds, active SDKs, usable disk at intake, network, Apple signing-team access and pairing state for each device. Measure a single clean build's peak memory, disk growth and duration. Start with one build slot, one profiling lease per device, and one operator-controlled signing slot. Increase build concurrency only after measuring contention. Schedule critical thermal runs on an otherwise quiet lab setup.
2. Keep five individual identities. For daily work use the hosted task board, cloud worktrees and reviewed branches. Windows and mobile members can request jobs and review results from their own accounts. Assign one owner of the GUI/device session per shift. For members needing direct maintenance, use individually revocable keys on a private network with a named standard macOS account, restricted SSH access and no remote full-disk access. Reserve administrator access for maintenance. The model receives tool-specific job permissions. Screen sharing is useful for a paired troubleshooting session under the active operator. [Apple Remote Login](https://support.apple.com/guide/mac-help/allow-a-remote-computer-to-access-your-mac-mchlp1066/mac)
3. Distinguish disposable CI, the local build account and the release operator. Run incoming PR code in isolated disposable jobs with no signing identity or paired-device access. A local worker pulls approved, pinned revisions, verifies the requested SHA and uses a fresh checkout or dedicated worktree, a distinct build-output directory and a job timeout. Store signing identities in the release operator's keychain and sign only reviewed artifacts. A separate standard account alone provides limited isolation for unreviewed code. Restrict writable caches to trusted jobs. [GitHub secure workflow guidance](https://docs.github.com/en/actions/reference/security/secure-use)
4. Before migration capture advertised refs, object IDs and tag targets, PR-only work where relevant, all locally held branches and uncommitted work with its owner's permission, submodule repositories at pinned SHAs, LFS objects, patch inputs and build scripts. Export wiki, issue/PR records and attachments, release assets, CI recipes, required checks, permission policy and dependency/toolchain manifests. Preserve known-good IPA, matching symbols, device evidence and hashes in access-controlled storage. Keep secret recovery material under a separate access policy. Record any missing item and its owner. [GitHub repository backups](https://docs.github.com/en/repositories/archiving-a-github-repository/backing-up-a-repository)
5. On a fresh directory after approval, use a read-only repository credential to create a mirror, record refs with object IDs, run Git integrity checks and make a self-contained bundle with all refs. Fetch LFS and pinned nested repositories separately if present. Restore the bundle to another directory, compare sorted refs, verify LFS/media hashes and run a clean offline reconstruction from the archived inputs. Retain dated snapshots so a deletion propagated by a mirror remains recoverable. [Git bundle](https://git-scm.com/docs/git-bundle) · [GitHub backup coverage](https://docs.github.com/en/repositories/archiving-a-github-repository/backing-up-a-repository)
6. Use encrypted Time Machine storage and a second, independently recoverable encrypted off-site copy of approved material. Keep a second custodian for recovery credentials. Rehearse restoring on a spare volume before trusting the backup, repeat monthly and after a toolchain change. Test source, an actual release artifact and a linked run record. Record elapsed restore time and any manual steps. During a network outage, retain local task leases and append evidence to a durable queue. Reconcile job IDs and source SHAs on reconnect before any publish or retry. After restart, inspect interrupted jobs and re-establish device readiness and keychain access. [Apple Time Machine](https://support.apple.com/en-gb/104984)
7. For any proposed host migration, import a copy with outbound jobs and notifications disabled. Compare refs, historical review records, access controls, required reviewers, signed-build provenance and links. Have a second member rebuild and trace a historical experiment from the new host. Bring the final source and metadata delta over in an agreed cutover window. Keep the old host recoverable and retain a documented rollback owner and switchback point.

---

## D. Recovered log inventory

```csv
archive_path,original_filename,kind,bytes,sha256,index_verification,device_identifier,hardware_model,app_version,app_build,embedded_build_rev,custom_source,os,pid,captured_time_evidence,upload_folder_UTC,workload_and_conditions,instrumentation_present,associated_files,attribution_and_limits
Henge_Logs/2026-11-11/henge-native.log,henge-native.log,Native stderr,2398,a3bbc8be42082b990f01e3c2ea974615a036c15bec48819d5b4c0e0c08155f97,size + SHA-256 match,"iPhone19,4","iPhone Duo (A20 Pro, team model mapping)",0.3.0,101,3ff5cfe64e58,,iOS 27.2.1,process-01,2026-11-11 (local device time withheld),2026-11-11,"Launch, JIT setup and restore-image download. Current run has no desktop interval.",Native launch footprint and JIT guard; Native JIT/engine output,2026-11-11/henge.log,Runtime identity from paired app header; first two native lines matched verbatim in its current-run mirror. Earlier untagged profiler cannot be assigned to build 101.
Henge_Logs/2026-11-11/henge.log,henge.log,Application log,11116,d767e17b47c96b000dbb8c9d246f7af66323cf6a283ea2993f14ca47cd5f7c9c,size + SHA-256 match,"iPhone19,4","iPhone Duo (A20 Pro, team model mapping)",0.3.0,101,3ff5cfe64e58,,iOS 27.2.1,process-01,2026-11-11 (local device time withheld),2026-11-11,"Launch, JIT setup and restore-image download. Current run has no desktop interval.","Boot identity, tuning and launch footprint; HV_PROF_IOS=0, HV_GPU_TIMING=0",2026-11-11/henge-native.log,Device/build from boot header; [prev] excerpts excluded from current-run conditions. Earlier untagged profiler cannot be assigned to build 101.
Henge_Logs/2026-11-11/hvprof-words.txt,hvprof-words.txt,JIT word histogram,168166,b37a47e171a64bed504ec308c0cda91fdfa8912dede85d6c0e8196b45bf632e3,size + SHA-256 match,Unidentified,Unidentified,Unidentified,Unidentified,,,,unknown,2026-11-10 22:03:37Z to 2026-11-10 22:41:59Z (dump timestamps),2026-11-11,Sampled JIT execution. No operator phase markers in histogram; see only PID-matched app logs.,"15 epoch-stamped JIT word dumps, per-word counts, header JIT and lost counts",,"No PID, build or hardware header. All dump times precede build 101 compilation."
Henge_Logs/2026-11-21_0017/henge(1).log,henge(1).log,Application log,9515,b19c335f8929864c23ca7aac86fef07f2f353713b43c4ff586b70191de2fe010,size + SHA-256 match,"iPad16,5",13-inch M4 iPad Pro,0.3.19,120,d9471baf56df,df4b4fbed845890ac97af3719057f2c974010fee,iPadOS 27.2,process-02,2026-11-21 (same PID in longer excerpt),2026-11-21_0017,"Launch excerpt. Later copy of PID process-02 includes restore download, VM startup and fatal CAMetalDrawableInvalidOperation.","Boot identity, tuning and launch footprint; launch LPM off, thermal category 0; session diagnostics configured 50 Hz hot-code / 10 s engine-I/O reports",2026-11-21_0017/henge-native(1).log | 2026-11-21_0021/henge-prev(1).log (same PID),"Device/build from boot header; [prev] excerpts excluded from current-run conditions. Exact capture time absent here. 0017 current app/native files are byte prefixes of 0021 previous files, one process."
Henge_Logs/2026-11-21_0017/henge-native(1).log,henge-native(1).log,Native stderr,180,ac738e0b09335b4acb789f1caff55cb7ec9d5117a7051a1bfc8b6528acc211ba,size + SHA-256 match,"iPad16,5",13-inch M4 iPad Pro,0.3.19,120,d9471baf56df,df4b4fbed845890ac97af3719057f2c974010fee,iPadOS 27.2,process-02,2026-11-21 (same PID in longer excerpt),2026-11-21_0017,"Launch excerpt. Later copy of PID process-02 includes restore download, VM startup and fatal CAMetalDrawableInvalidOperation.",Native launch footprint and JIT guard,2026-11-21_0017/henge(1).log | 2026-11-21_0021/henge-prev(1).log (same PID),"Runtime identity from paired app header; first two native lines matched verbatim in its current-run mirror. Exact capture time absent here. 0017 current app/native files are byte prefixes of 0021 previous files, one process."
Henge_Logs/2026-11-21_0017/henge-native-prev.log,henge-native-prev.log,Native stderr,33641,bf2d8c328ef32391acddadf12c58f18512a927206003dcebfa11735d76381502,size + SHA-256 match,"iPad16,5",13-inch M4 iPad Pro,0.3.19,120,d9471baf56df,df4b4fbed845890ac97af3719057f2c974010fee,iPadOS 27.2,process-03,Unspecified; elapsed time only. See upload folder.,2026-11-21_0017,VM startup followed by fatal CAMetalDrawableInvalidOperation. Session screen(s) 1280x960 retina false; CPUs 6. RAM choice(s) reported 16384 MB.,Native launch footprint and JIT guard; Native JIT/engine output; exception reason/backtrace; disk diagnostics,2026-11-21_0017/henge-prev.log,Runtime identity from paired app header; first two native lines matched verbatim in its current-run mirror. Exact capture time absent here.
Henge_Logs/2026-11-21_0017/henge-prev.log,henge-prev.log,Application log,55152,cbd2833f69854c9f1f2411fadfbd655233014a2818aa27ccb772bd3803007482,size + SHA-256 match,"iPad16,5",13-inch M4 iPad Pro,0.3.19,120,d9471baf56df,df4b4fbed845890ac97af3719057f2c974010fee,iPadOS 27.2,process-03,Unspecified; elapsed time only. See upload folder.,2026-11-21_0017,VM startup followed by fatal CAMetalDrawableInvalidOperation. Session screen(s) 1280x960 retina false; CPUs 6. RAM choice(s) reported 16384 MB.,"Boot identity, tuning and launch footprint; launch LPM off, thermal category 0; session diagnostics configured 50 Hz hot-code / 10 s engine-I/O reports; continuous capture starts (process CPU, VM/JIT/memory, network and presentation); numeric CPU intervals by thermal category 0=1; crash records",2026-11-21_0017/henge-native-prev.log,Device/build from boot header; [prev] excerpts excluded from current-run conditions. Exact capture time absent here.
Henge_Logs/2026-11-21_0021/henge(2).log,henge(2).log,Application log,43525,d45482401e4a1a515a8b9ba63c515042d11a6278773617eb7c64e600d4d1163f,size + SHA-256 match,"iPad16,5",13-inch M4 iPad Pro,0.3.19,120,d9471baf56df,df4b4fbed845890ac97af3719057f2c974010fee,iPadOS 27.2,process-04,Unspecified; elapsed time only. See upload folder.,2026-11-21_0021,VM startup followed by fatal CAMetalDrawableInvalidOperation. Session screen(s) 2560x1920 retina true; CPUs 6. RAM choice(s) reported 14336 MB.,"Boot identity, tuning and launch footprint; launch LPM off, thermal category 0; session diagnostics configured 50 Hz hot-code / 10 s engine-I/O reports; continuous capture starts (process CPU, VM/JIT/memory, network and presentation); crash records",2026-11-21_0021/henge-native(2).log,Device/build from boot header; [prev] excerpts excluded from current-run conditions. Exact capture time absent here.
Henge_Logs/2026-11-21_0021/henge-native(2).log,henge-native(2).log,Native stderr,20667,f6dc466e2637b60d761ec1f38605dbddc08eeca85cec42a1d1f536ec4d2a6ca5,size + SHA-256 match,"iPad16,5",13-inch M4 iPad Pro,0.3.19,120,d9471baf56df,df4b4fbed845890ac97af3719057f2c974010fee,iPadOS 27.2,process-04,Unspecified; elapsed time only. See upload folder.,2026-11-21_0021,VM startup followed by fatal CAMetalDrawableInvalidOperation. Session screen(s) 2560x1920 retina true; CPUs 6. RAM choice(s) reported 14336 MB.,Native launch footprint and JIT guard; Native JIT/engine output; exception reason/backtrace,2026-11-21_0021/henge(2).log,Runtime identity from paired app header; first two native lines matched verbatim in its current-run mirror. Exact capture time absent here.
Henge_Logs/2026-11-21_0021/henge-native-prev(1).log,henge-native-prev(1).log,Native stderr,33174,8e9559614bd89c27f8ba91632d787b52be9489b9a7a3f766ae7fc8bbf8af2c2e,size + SHA-256 match,"iPad16,5",13-inch M4 iPad Pro,0.3.19,120,d9471baf56df,df4b4fbed845890ac97af3719057f2c974010fee,iPadOS 27.2,process-02,2026-11-21 (local device time withheld),2026-11-21_0021,"Restore-image download, VM startup and fatal CAMetalDrawableInvalidOperation. Session screen(s) 1920x1080 retina false; CPUs 6. RAM choice(s) reported 14336 MB.",Native launch footprint and JIT guard; Native JIT/engine output; exception reason/backtrace; disk diagnostics,2026-11-21_0021/henge-prev(1).log | 2026-11-21_0017/henge(1).log (same PID),"Runtime identity from paired app header; first two native lines matched verbatim in its current-run mirror. 0017 current app/native files are byte prefixes of 0021 previous files, one process."
Henge_Logs/2026-11-21_0021/henge-prev(1).log,henge-prev(1).log,Application log,57707,25005bde50dbf13785868de777b913bab3a158246bb6d1b42622e639aa9b3cb1,size + SHA-256 match,"iPad16,5",13-inch M4 iPad Pro,0.3.19,120,d9471baf56df,df4b4fbed845890ac97af3719057f2c974010fee,iPadOS 27.2,process-02,2026-11-21 (local device time withheld),2026-11-21_0021,"Restore-image download, VM startup and fatal CAMetalDrawableInvalidOperation. Session screen(s) 1920x1080 retina false; CPUs 6. RAM choice(s) reported 14336 MB.","Boot identity, tuning and launch footprint; launch LPM off, thermal category 0; session diagnostics configured 50 Hz hot-code / 10 s engine-I/O reports; continuous capture starts (process CPU, VM/JIT/memory, network and presentation); numeric CPU intervals by thermal category 0=1; crash records",2026-11-21_0021/henge-native-prev(1).log | 2026-11-21_0017/henge(1).log (same PID),"Device/build from boot header; [prev] excerpts excluded from current-run conditions. 0017 current app/native files are byte prefixes of 0021 previous files, one process."
Henge_Logs/2026-11-21_0026/henge(3).log,henge(3).log,Application log,9603,f1432cb89b4172a2f2775d098f2b9dd9184d5ff6b3b519afdbcde9fa3232fc70,size + SHA-256 match,"iPad16,5",13-inch M4 iPad Pro,0.3.19,120,d9471baf56df,df4b4fbed845890ac97af3719057f2c974010fee,iPadOS 27.2,process-05,Unspecified; elapsed time only. See upload folder.,2026-11-21_0026,Application launch and scene configuration only.,"Boot identity, tuning and launch footprint; launch LPM off, thermal category 0; session diagnostics configured 50 Hz hot-code / 10 s engine-I/O reports",2026-11-21_0026/henge-native(3).log,Device/build from boot header; [prev] excerpts excluded from current-run conditions. Exact capture time absent here.
Henge_Logs/2026-11-21_0026/henge-native(3).log,henge-native(3).log,Native stderr,180,659ff6a695859e3707120e4d77ace1dd32730b58a2ead16083b49327f4416b62,size + SHA-256 match,"iPad16,5",13-inch M4 iPad Pro,0.3.19,120,d9471baf56df,df4b4fbed845890ac97af3719057f2c974010fee,iPadOS 27.2,process-05,Unspecified; elapsed time only. See upload folder.,2026-11-21_0026,Application launch and scene configuration only.,Native launch footprint and JIT guard,2026-11-21_0026/henge(3).log,Runtime identity from paired app header; first two native lines matched verbatim in its current-run mirror. Exact capture time absent here.
Henge_Logs/2026-11-21_0026/henge-native-prev(2).log,henge-native-prev(2).log,Native stderr,19369,d5e48236a94cf56fb62a7e3963b14286e22e22fbd127f5211e00785ee50a4305,size + SHA-256 match,"iPad16,5",13-inch M4 iPad Pro,0.3.19,120,d9471baf56df,df4b4fbed845890ac97af3719057f2c974010fee,iPadOS 27.2,process-06,Unspecified; elapsed time only. See upload folder.,2026-11-21_0026,VM startup followed by fatal CAMetalDrawableInvalidOperation. Session screen(s) 2560x1920 retina true; CPUs 6. RAM choice(s) reported 14336 MB.,Native launch footprint and JIT guard; Native JIT/engine output; exception reason/backtrace,2026-11-21_0026/henge-prev(2).log,Runtime identity from paired app header; first two native lines matched verbatim in its current-run mirror. Exact capture time absent here.
Henge_Logs/2026-11-21_0026/henge-prev(2).log,henge-prev(2).log,Application log,39551,cdc4693d914d04e34b95a838cc358c22beacaa01dbfab47c9695c34e04dcfc8b,size + SHA-256 match,"iPad16,5",13-inch M4 iPad Pro,0.3.19,120,d9471baf56df,df4b4fbed845890ac97af3719057f2c974010fee,iPadOS 27.2,process-06,Unspecified; elapsed time only. See upload folder.,2026-11-21_0026,VM startup followed by fatal CAMetalDrawableInvalidOperation. Session screen(s) 2560x1920 retina true; CPUs 6. RAM choice(s) reported 14336 MB.,"Boot identity, tuning and launch footprint; launch LPM off, thermal category 0; session diagnostics configured 50 Hz hot-code / 10 s engine-I/O reports; continuous capture starts (process CPU, VM/JIT/memory, network and presentation); crash records",2026-11-21_0026/henge-native-prev(2).log,Device/build from boot header; [prev] excerpts excluded from current-run conditions. Exact capture time absent here.
Henge_Logs/2026-11-21_0222/henge(4).log,henge(4).log,Application log,11944,19e98cc9c5139f5db7c96aaf673c76fe97b88ad593c7ee978ee51e4fe2e283b8,size + SHA-256 match,"iPad16,5",13-inch M4 iPad Pro,0.3.19,121,d9471baf56df,df4b4fbed845890ac97af3719057f2c974010fee,iPadOS 27.2,process-07,Unspecified; elapsed time only. See upload folder.,2026-11-21_0222,Application launch and scene configuration only.,"Boot identity, tuning and launch footprint; launch LPM off, thermal category 2; session diagnostics configured 50 Hz hot-code / 10 s engine-I/O reports",2026-11-21_0222/henge-native(4).log,Device/build from boot header; [prev] excerpts excluded from current-run conditions. Exact capture time absent here.
Henge_Logs/2026-11-21_0222/henge-native(4).log,henge-native(4).log,Native stderr,180,2b9137933b57f4dc8d54f7842f62d8602318fe2c464851091e893b46875dd696,size + SHA-256 match,"iPad16,5",13-inch M4 iPad Pro,0.3.19,121,d9471baf56df,df4b4fbed845890ac97af3719057f2c974010fee,iPadOS 27.2,process-07,Unspecified; elapsed time only. See upload folder.,2026-11-21_0222,Application launch and scene configuration only.,Native launch footprint and JIT guard,2026-11-21_0222/henge(4).log,Runtime identity from paired app header; first two native lines matched verbatim in its current-run mirror. Exact capture time absent here.
Henge_Logs/2026-11-21_0222/henge-native-prev(3).log,henge-native-prev(3).log,Native stderr,82516,1eb3b703148a84620efb1d6930bea7dce4c37eb40ff1d5cb53cf2f91d09ba27b,size + SHA-256 match,"iPad16,5",13-inch M4 iPad Pro,0.3.19,121,d9471baf56df,df4b4fbed845890ac97af3719057f2c974010fee,iPadOS 27.2,process-08,2026-11-21 02:21:03Z to 2026-11-21 02:21:10Z (same-PID profiler bounds),2026-11-21_0222,"VM run with foreground/background transitions, memory warning and disk activity. Session screen(s) 2560x1920 retina true; CPUs 6. RAM choice(s) reported 15360 MB.",Native launch footprint and JIT guard; Native JIT/engine output; disk diagnostics; sampled JIT word summaries,2026-11-21_0222/henge-prev(3).log | 2026-11-21_0222/hvprof-words(1).txt (PID process-08),Runtime identity from paired app header; first two native lines matched verbatim in its current-run mirror.
Henge_Logs/2026-11-21_0222/henge-prev(3).log,henge-prev(3).log,Application log,109557,f585e9cf81eabf1488caad0288225a1d4c300abb583b3010fe3c363ae263b038,size + SHA-256 match,"iPad16,5",13-inch M4 iPad Pro,0.3.19,121,d9471baf56df,df4b4fbed845890ac97af3719057f2c974010fee,iPadOS 27.2,process-08,2026-11-21 02:21:03Z to 2026-11-21 02:21:10Z (same-PID profiler bounds),2026-11-21_0222,"VM run with foreground/background transitions, memory warning and disk activity. Session screen(s) 2560x1920 retina true; CPUs 6. RAM choice(s) reported 15360 MB.","Boot identity, tuning and launch footprint; launch LPM off, thermal category 2; session diagnostics configured 50 Hz hot-code / 10 s engine-I/O reports; continuous capture starts (process CPU, VM/JIT/memory, network and presentation); numeric CPU intervals by thermal category 2=5",2026-11-21_0222/henge-native-prev(3).log | 2026-11-21_0222/hvprof-words(1).txt (PID process-08),Device/build from boot header; [prev] excerpts excluded from current-run conditions.
Henge_Logs/2026-11-21_0222/hvprof-words(1).txt,hvprof-words(1).txt,JIT word histogram,1557957,c706bff4936ed455e841c746dff89171228413f957075c981bb0b8d351e2542a,size + SHA-256 match,"iPad16,5 for PID(s) process-08; others unconfirmed",13-inch M4 iPad Pro for matched PIDs,process-08=0.3.19,process-08=121,process-08=d9471baf56df,,,"process-09, process-10, process-11, process-12, process-08",2026-11-21 00:49:30Z to 2026-11-21 02:21:10Z (dump timestamps),2026-11-21_0222,Sampled JIT execution. No operator phase markers in histogram; see only PID-matched app logs.,"189 epoch-stamped JIT word dumps, per-word counts, header JIT and lost counts",2026-11-21_0222/henge-prev(3).log,No device or build header. Same PID and chronology establish listed joins. Unmatched PIDs remain unidentified.
Henge_Logs/2026-11-23_2104/henge(5).log,henge(5).log,Application log,9734287,d2fb1b9df9afd2713dfe74ff3a142428d9e5fd14940c594daa638b8eafc427ad,size + SHA-256 match,"iPad16,5",13-inch M4 iPad Pro,0.3.19,123,7140e8eabe96,0678d03be53946b3e579db8ec81f23695abe6631,iPadOS 27.2.1,process-13,2026-11-23 (local device time withheld) / 2026-11-23 20:23:57Z to 2026-11-23 21:02:36Z (same-PID profiler bounds),2026-11-23_2104,"Mixed run with restore-image download, input, scene transitions and save. No verified idle or Safari phase. Session screen(s) 1280x960 retina false; CPUs 4. RAM choice(s) reported 8192, 4096 MB.","Boot identity, tuning and launch footprint; launch LPM off, thermal category 0; session diagnostics configured 50 Hz hot-code / 10 s engine-I/O reports; continuous capture starts (process CPU, VM/JIT/memory, network and presentation); numeric CPU intervals by thermal category 0=252",2026-11-23_2104/henge-native(5).log | 2026-11-23_2104/hvprof-words(2).txt (PID process-13) | 2026-11-23_2228/hvprof-words(3).txt (PID process-13),Device/build from boot header; [prev] excerpts excluded from current-run conditions.
Henge_Logs/2026-11-23_2104/henge-native(5).log,henge-native(5).log,Native stderr,9103514,e8e0320bc5ec58cc0c119edeebb9b740d9d98c1b675a77c093233d9c363fe823,size + SHA-256 match,"iPad16,5",13-inch M4 iPad Pro,0.3.19,123,7140e8eabe96,0678d03be53946b3e579db8ec81f23695abe6631,iPadOS 27.2.1,process-13,2026-11-23 (local device time withheld) / 2026-11-23 20:23:57Z to 2026-11-23 21:02:36Z (same-PID profiler bounds),2026-11-23_2104,"Mixed run with restore-image download, input, scene transitions and save. No verified idle or Safari phase. Session screen(s) 1280x960 retina false; CPUs 4. RAM choice(s) reported 8192, 4096 MB.",Native launch footprint and JIT guard; Native JIT/engine output; disk diagnostics; sampled JIT word summaries; Metal runtime counters,2026-11-23_2104/henge(5).log | 2026-11-23_2104/hvprof-words(2).txt (PID process-13) | 2026-11-23_2228/hvprof-words(3).txt (PID process-13),Runtime identity from paired app header; first two native lines matched verbatim in its current-run mirror.
Henge_Logs/2026-11-23_2104/hvprof-words(2).txt,hvprof-words(2).txt,JIT word histogram,609217,df57b7747f47435a8753f14bdcc0c9d5f80fa4713196444a55780dcd6ff10cf4,size + SHA-256 match,"iPad16,5 for PID(s) process-13; others unconfirmed",13-inch M4 iPad Pro for matched PIDs,process-13=0.3.19,process-13=123,process-13=7140e8eabe96,,,"process-14, process-15, process-16, process-13",2026-11-23 20:07:10Z to 2026-11-23 21:02:36Z (dump timestamps),2026-11-23_2104,Sampled JIT execution. No operator phase markers in histogram; see only PID-matched app logs.,"105 epoch-stamped JIT word dumps, per-word counts, header JIT and lost counts",2026-11-23_2104/henge(5).log | 2026-11-23_2228/hvprof-words(3).txt (contains full copy as prefix),No device or build header. Same PID and chronology establish listed joins. Unmatched PIDs remain unidentified.
Henge_Logs/2026-11-23_2228/henge(6).log,henge(6).log,Application log,10988605,42a116671a551fc3496e67f59f3c5ccf12e028c31de3d4ebc38853abb68a4028,size + SHA-256 match,"iPad16,5",13-inch M4 iPad Pro,0.3.22,126,e0846e2212ae,1a23c491a25dc49fdb7dea4864c476461d2a91ca,iPadOS 27.2.1,process-17,2026-11-23 (local device time withheld) / 2026-11-23 21:44:42Z to 2026-11-23 22:27:16Z (same-PID profiler bounds),2026-11-23_2228,"Two VM generations in one process, different resolutions, input, scene changes, Link activity and save. No verified idle or Safari phase. Session screen(s) 1280x960 retina false; CPUs 4, 2560x1920 retina true; CPUs 4. RAM choice(s) reported 8192, 8192 MB.","Boot identity, tuning and launch footprint; launch LPM off, thermal category 0; session diagnostics configured 50 Hz hot-code / 10 s engine-I/O reports; continuous capture starts (process CPU, VM/JIT/memory, network and presentation); numeric CPU intervals by thermal category 0=239, 2=35",2026-11-23_2228/henge-native(6).log | 2026-11-23_2228/hvprof-words(3).txt (PID process-17),Device/build from boot header; [prev] excerpts excluded from current-run conditions.
Henge_Logs/2026-11-23_2228/henge-native(6).log,henge-native(6).log,Native stderr,10285179,aa43fe64f43646e3e0129d965df0f0883507b5d2cedf14683536e52782d1e39d,size + SHA-256 match,"iPad16,5",13-inch M4 iPad Pro,0.3.22,126,e0846e2212ae,1a23c491a25dc49fdb7dea4864c476461d2a91ca,iPadOS 27.2.1,process-17,2026-11-23 (local device time withheld) / 2026-11-23 21:44:42Z to 2026-11-23 22:27:16Z (same-PID profiler bounds),2026-11-23_2228,"Two VM generations in one process, different resolutions, input, scene changes, Link activity and save. No verified idle or Safari phase. Session screen(s) 1280x960 retina false; CPUs 4, 2560x1920 retina true; CPUs 4. RAM choice(s) reported 8192, 8192 MB.",Native launch footprint and JIT guard; Native JIT/engine output; disk diagnostics; sampled JIT word summaries; Metal runtime counters,2026-11-23_2228/henge(6).log | 2026-11-23_2228/hvprof-words(3).txt (PID process-17),Runtime identity from paired app header; first two native lines matched verbatim in its current-run mirror.
Henge_Logs/2026-11-23_2228/henge-native-prev(4).log,henge-native-prev(4).log,Native stderr,5675314,cbe237f3f1f30a6a86c05f454e51d679d3203aaaf096419a91af008b7af2936e,size + SHA-256 match,"iPad16,5",13-inch M4 iPad Pro,0.3.19,123,7140e8eabe96,0678d03be53946b3e579db8ec81f23695abe6631,iPadOS 27.2.1,process-18,2026-11-23 21:13:12Z to 2026-11-23 21:32:38Z (same-PID profiler bounds),2026-11-23_2228,"Mixed VM run with input, memory warnings, scene transitions and host stop. No verified idle or Safari phase. Session screen(s) 2560x1920 retina true; CPUs 4. RAM choice(s) reported 12288 MB.",Native launch footprint and JIT guard; Native JIT/engine output; disk diagnostics; sampled JIT word summaries; Metal runtime counters,2026-11-23_2228/henge-prev(4).log | 2026-11-23_2228/hvprof-words(3).txt (PID process-18),Runtime identity from paired app header; first two native lines matched verbatim in its current-run mirror.
Henge_Logs/2026-11-23_2228/henge-prev(4).log,henge-prev(4).log,Application log,6024873,ee0fa9d3df1a7906dfb17fee8787016f28cb52cb81d4c6badea6a9f6652e90cc,size + SHA-256 match,"iPad16,5",13-inch M4 iPad Pro,0.3.19,123,7140e8eabe96,0678d03be53946b3e579db8ec81f23695abe6631,iPadOS 27.2.1,process-18,2026-11-23 21:13:12Z to 2026-11-23 21:32:38Z (same-PID profiler bounds),2026-11-23_2228,"Mixed VM run with input, memory warnings, scene transitions and host stop. No verified idle or Safari phase. Session screen(s) 2560x1920 retina true; CPUs 4. RAM choice(s) reported 12288 MB.","Boot identity, tuning and launch footprint; launch LPM off, thermal category 0; session diagnostics configured 50 Hz hot-code / 10 s engine-I/O reports; continuous capture starts (process CPU, VM/JIT/memory, network and presentation); numeric CPU intervals by thermal category 0=42, 2=93",2026-11-23_2228/henge-native-prev(4).log | 2026-11-23_2228/hvprof-words(3).txt (PID process-18),Device/build from boot header; [prev] excerpts excluded from current-run conditions.
Henge_Logs/2026-11-23_2228/hvprof-words(3).txt,hvprof-words(3).txt,JIT word histogram,1641773,cf88df53412a6babe2694e7354b34b18b17597712c3b7694c34a39824449dfb0,size + SHA-256 match,"iPad16,5 for PID(s) process-13, process-18, process-17; others unconfirmed",13-inch M4 iPad Pro for matched PIDs,process-13=0.3.19 | process-18=0.3.19 | process-17=0.3.22,process-13=123 | process-18=123 | process-17=126,process-13=7140e8eabe96 | process-18=7140e8eabe96 | process-17=e0846e2212ae,,,"process-14, process-15, process-16, process-13, process-18, process-17",2026-11-23 20:07:10Z to 2026-11-23 22:27:16Z (dump timestamps),2026-11-23_2228,Sampled JIT execution. No operator phase markers in histogram; see only PID-matched app logs.,"243 epoch-stamped JIT word dumps, per-word counts, header JIT and lost counts",2026-11-23_2104/henge(5).log | 2026-11-23_2228/henge-prev(4).log | 2026-11-23_2228/henge(6).log | 2026-11-23_2104/hvprof-words(2).txt (its contents are the prefix of this file),No device or build header. Same PID and chronology establish listed joins. Unmatched PIDs remain unidentified.
Henge_Logs/2026-11-30/Henge-0.3.25-129-verification.json,Henge-0.3.25-129-verification.json,Build verification manifest,436487,3ecaf0afa4650969959ca270b86b8915348c19bdc95c96f2456d699fc7c211ad,size + SHA-256 match,No runtime device,No runtime device,0.3.25,129 (filename and paired boot header),,99de47243c6caed1dac14c784b71ce935429571c,,,Packaging record; no on-device capture time,2026-11-30,"Packaging, validation and source provenance declarations","IPA/patch hashes, runner claims, build validation fields",2026-11-30/henge(7).log,"Not a physical run. physical_m4_energy_verified=false. IPA absent; manifest checksum independently checked, IPA checksum untested."
Henge_Logs/2026-11-30/henge(7).log,henge(7).log,Application log,3940,a55b3862fbcf54e721aca6eb4109234e32ab4674a72db50716a44a80dfdabe14,size + SHA-256 match,"iPhone19,4","iPhone Duo (A20 Pro, team model mapping)",0.3.25,129,669d135a33fb,99de47243c6caed1dac14c784b71ce935429571c,iOS 27.2.1,process-19,Unspecified; elapsed time only. See upload folder.,2026-11-30,"App launch ends at 79.67 ms. OS thermal category 0 at launch, low-power off. No VM workload or continuous diagnostics.","Boot identity, tuning and launch footprint; launch LPM off, thermal category 0; HV_STATS=0, HV_FASTMEM_STATS=0, HV_WFI_SPIN=0",2026-11-30/Henge-0.3.25-129-verification.json (build record),Device/build from boot header; [prev] excerpts excluded from current-run conditions. Exact capture time absent here.
Henge_Logs/INDEX.csv,INDEX.csv,Archive index,4116,8f5482e0d305a248dee73decbadae5450053335cf51b32c586ff36f5a3c81a93,archive metadata outside INDEX,,,,,,,,,Archive dated 2026-11-30 by README,,Archive metadata,"Size, SHA-256, header metadata",All 30 original files,No runtime capture
Henge_Logs/README.txt,README.txt,Archive scope notes,859,08e5b5909ccb8c76489e1bc4abe9f3c90d049d8059fcb129deca8758a764123f,archive metadata outside INDEX,,,,,,,,,Archive dated 2026-11-30 by README,,Archive metadata,Provenance and coverage caveats,All 30 original files,No runtime capture
```

---

## E. Original mission brief

# HENGE ENGINEERING
## Master Mission: Architecture, Research, Multi-Agent Development and Continuous Engineering

**Mission:** Build the best practically achievable implementation of macOS on iOS and iPadOS, with exceptional sustained performance, thermal efficiency, stability and usability.

**Your role:** Principal Systems Architect, Engineering Director, Research Lead and Development Infrastructure Architect.

**Operating principle:** Think independently, challenge existing assumptions, research thoroughly, plan intelligently, implement systematically and verify everything.

---

# PART 1: OUR TEAM AND AVAILABLE RESOURCES

We are five co-owners working together in the same room. Each person has their own ChatGPT Business account within our shared Business workspace.

All five members trust each other and have equal ownership of the project.

Our available resources:

1. Five individual ChatGPT Business accounts.
2. ChatGPT Chat, Work mode, Codex and their available research, reasoning and execution capabilities.
3. One physical MacBook available as a shared engineering resource.
4. One iPhone Duo with an A20 Pro processor.
5. One 13-inch M4 iPad Pro with 16 GB RAM.
6. An existing Henge codebase, GitHub repository, historical research, diagnostic logs, development infrastructure and previous engineering work.
7. Physical access to both target devices for installation, testing and profiling.

Determine the most effective way to use all these resources.

Do not assume that our current tools or organisational structure are optimal.

## The two essential target devices

### Device A: iPhone Duo

- A20 Pro.
- 2 performance cores and 4 efficiency cores.
- Foldable device with an inner display.
- Primary target for thermal and energy-efficiency improvements.
- Must support sustained macOS desktop and Safari use.

The Duo currently experiences substantially worse heating than the M4 iPad. Previous builds have become hot within minutes, even when macOS is sitting at the desktop.

### Device B: 13-inch M4 iPad Pro

- M4 processor.
- 16 GB RAM.
- 4 performance cores and 6 efficiency cores.
- Primary target for high-quality sustained performance.
- Already runs Henge reasonably well, although it becomes warm.

We intend to use Henge regularly on BOTH devices.

Neither device is merely a compatibility test platform.

Develop one coherent architecture with appropriate hardware-aware optimisations and device-specific profiles.

Do not improve the Duo by introducing unacceptable performance regressions on the iPad, or vice versa.

Maintain separate performance, thermal, memory and energy measurements for each device.

---

# PART 2: EXISTING PROJECT AND HISTORICAL EVIDENCE

Current repository:

https://github.com/stride-praline-2f-ai/henge-

Existing experimental branch:

`engine/duo-thermal-jit`

Existing engineering ledger:

https://github.com/stride-praline-2f-ai/henge-/blob/engine/duo-thermal-jit/docs/duo-thermal-jit/STATUS.md

Henge runs macOS on iOS and iPadOS through ARM64 dynamic binary translation and Metal graphics acceleration.

We are providing historical mission documentation and a ZIP containing recovered application logs, native logs and JIT profiler captures.

You must inspect these materials rather than simply relying on descriptions of them.

### Historical log investigation

Identify each file by:

- Original filename.
- Device identifier.
- Hardware model.
- Build number and application version.
- Capture date.
- Test conditions.
- Available diagnostic instrumentation.
- Associated profiler or native logs.

Known hardware identifiers include:

- `iPhone19,4`: iPhone Duo.
- `iPad16,5`: 13-inch M4 iPad Pro.

Use hardware identifiers as the primary classification method, not guest resolution.

Guest resolutions can vary between configurations on the same physical device.

Keep measurements from different devices and sessions separate.

Distinguish idle desktop workloads from active workloads.

Investigate the historical JIT profiling, including the previously identified concentration of instruction samples in repeated metadata loads.

Investigate the previous Duo heating problem and the limitations of the available build 129 diagnostics.

Do not invent missing thermal measurements.

Historical hypotheses must be independently checked against the actual source code.

---

# PART 3: COMPLETE ARCHITECTURAL AND PLATFORM FREEDOM

Nothing about the existing Henge implementation is sacred.

The project does not have to remain on GitHub.

It does not have to retain:

- Its current repository structure.
- Its existing patch-based source reconstruction.
- Its current upstream integration mechanism.
- Its current build system.
- Its current development environment.
- Its existing engineering organisation.
- Its historical architectural decisions.

You may recommend:

- Migrating to another repository platform.
- Establishing an independent fork.
- Reorganising the complete source tree.
- Replacing major subsystems.
- Rewriting components where technically justified.
- Introducing different compilation or execution architectures.
- Building new development and testing infrastructure.
- Creating custom internal engineering tools.
- Using local, cloud or hybrid development environments.
- Adopting alternative approaches to running macOS on iOS.

Existing work is valuable evidence, not an obligation to preserve every historical decision.

However, preserve recoverable copies, respect software licences and justify major architectural changes.

Do not rewrite functioning components merely for aesthetic reasons.

## 3.1 GitHub is optional, not mandatory

GitHub is our current repository location, not a required long-term platform.

You are not required to use:

- GitHub.
- GitHub Actions.
- GitHub Projects.
- GitHub Issues.
- GitHub-hosted development environments.
- Any existing GitHub-based workflow.

Independently investigate whether GitHub is actually the best environment for this project.

You may recommend:

1. Retaining GitHub.
2. Moving to GitLab or another repository platform.
3. Hosting our own Git infrastructure on the MacBook or another server.
4. Using a hybrid local and cloud arrangement.
5. Establishing a completely different source-management and collaboration system.
6. Building custom engineering infrastructure where justified.

Evaluate alternatives based on:

- Engineering performance.
- Collaboration between five members.
- AI integration.
- Parallel development.
- Source management.
- Security and access control.
- Automation.
- Build and testing integration.
- Reliability.
- Backup and recovery.
- Cost.
- Long-term maintainability.
- Independence from individual cloud services.

Select whichever arrangement provides the strongest long-term engineering environment.

Do not retain GitHub simply because we already use it.

Do not migrate merely for the sake of replacing something familiar.

## 3.2 Existing GitHub repository as a starting point

The existing GitHub repository should initially be treated as an important source of:

- Historical source code.
- Development history.
- Existing branches.
- Previous commits.
- Engineering documentation.
- Build scripts.
- Dependencies.
- Patches.
- Experimental work.
- Previous architectural decisions.

It is not a binding architectural decision.

Investigate whether the existing repository should become:

- Our permanent primary repository.
- A read-only historical archive.
- An upstream reference.
- The starting point for a new independent fork.
- A temporary migration source.

You may recommend eventually abandoning it entirely.

## 3.3 Migration and preservation requirements

Before any migration or major restructuring:

- Preserve a complete recoverable copy.
- Preserve source history wherever possible.
- Record all relevant branches and tags.
- Preserve experimental work.
- Preserve build scripts and dependencies.
- Record existing working application builds.
- Verify source integrity.
- Establish reproducible builds where possible.
- Identify licence obligations.
- Test the replacement environment before retiring anything.

Do not destroy or abandon existing infrastructure until its replacement has been independently verified.

Present your recommendation and reasoning before carrying out a major migration.

The objective is to select the best engineering environment, not to remain loyal to an existing platform.

---

# PART 4: PRIMARY ENGINEERING OBJECTIVES

Our objective is the best practically achievable macOS experience on the Duo and M4 iPad.

Priorities:

1. Dramatically reduce unnecessary CPU consumption.
2. Reduce thermal generation and energy consumption.
3. Improve sustained performance rather than short benchmark bursts.
4. Improve dynamic binary translation and ARM64 instruction efficiency.
5. Optimise JIT compilation and code caching.
6. Improve TLB and memory translation efficiency.
7. Eliminate unnecessary CPU wake-ups, polling and synchronisation.
8. Improve interrupt and timer delivery.
9. Optimise heterogeneous CPU scheduling.
10. Improve Metal rendering and GPU resource management.
11. Improve memory efficiency.
12. Preserve Retina quality, refresh rate and responsiveness.
13. Improve macOS desktop and Safari usability.
14. Maintain stability, correctness and compatibility.

Do not achieve lower temperatures merely by reducing performance, resolution, graphics quality or functionality.

Our objective is greater useful performance per unit of energy.

Investigate fundamental improvements rather than accumulating superficial configuration changes.

---

# PART 5: FIVE-PERSON ENGINEERING ORGANISATION

Determine the best division of responsibilities across five members.

Consider:

- Chief architect and integration.
- CPU and thermal engineering.
- JIT and memory engineering.
- Graphics and rendering engineering.
- Independent verification.

This is a suggested structure, not a requirement.

You may replace it with a better organisational model.

Determine:

- Which tasks benefit from parallel investigation.
- Which tasks require sequential work.
- Which components require specialist ownership.
- How competing implementations should be evaluated.
- How agents should challenge each other's assumptions.
- How work should be reviewed and integrated.
- How to prevent overlapping modifications.

Each member uses their own authorised account and credentials.

Do not assume that five Codex sessions can simultaneously control one MacBook without conflicts. Research the actual supported capabilities.

Investigate individual macOS accounts, isolated worktrees, remote development and concurrent execution.

All members should be able to access shared engineering records and understand the project state.

---

# PART 6: THE MACBOOK: CENTRAL ENGINEERING RESOURCE

We have one physical MacBook.

Determine its optimal role rather than automatically treating it as an ordinary development laptop.

Investigate whether it should operate as:

- Central compilation and integration server.
- Shared Codex development host.
- Self-hosted CI runner.
- Repository and worktree manager.
- Device profiling station.
- IPA packaging and signing station.
- Benchmarking and regression-testing environment.
- Persistent project knowledge server.
- Agent orchestration system.
- Combination of these roles.

Consider:

- Xcode and SDK requirements.
- Memory and storage limitations.
- Concurrent compilation.
- Remote access.
- Individual user accounts.
- SSH security.
- Physical device connections.
- Signing and deployment.
- Backup and recovery.
- Resource contention.
- Power and network reliability.

Do not assume its exact hardware specifications. Identify the information needed and ask us.

## Shared MacBook access

Investigate whether all five members should access the MacBook from their own devices and ChatGPT Business accounts.

Consider:

- Individual Codex sessions.
- Remote SSH development.
- Isolated development environments.
- Git worktrees.
- Remote desktop.
- Shared build queues.
- Concurrent test execution.
- Centralised IPA compilation.

Determine the safest and most effective architecture.

The MacBook should be a shared engineering resource without becoming a source of conflicting changes or a single point of failure.

---

# PART 7: CHATGPT BUSINESS AND CODEX STRATEGY

Research the current official capabilities and limitations of:

- ChatGPT Business.
- Shared Projects.
- Work mode.
- Ordinary Chat mode.
- Codex Local.
- Codex Cloud.
- Codex Worktrees.
- Parallel coding agents.
- GitHub integration.
- Custom MCP integrations.
- Secure MCP Tunnel.
- Available automation and collaboration features.

Do not assume features exist merely because they would be useful.

Verify current availability and workspace requirements.

Determine how to allocate advanced reasoning, research and execution capabilities.

Use powerful reasoning for difficult architectural problems and more efficient models for routine tasks.

Respect individual account usage limits.

Do not depend on usage-limit circumvention or sharing credentials.

---

# PART 8: CRITICAL REQUIREMENT: CONTINUOUS DEVELOPMENT AFTER USAGE EXHAUSTION

This is one of our most important operational requirements.

We want five members to work together during the normal working period.

When all five have exhausted their available Work/Codex usage or finish their working period:

- Four members should be able to clock out completely.
- One designated MacBook operator remains.
- That operator uses their own ChatGPT Business account.
- They switch to ordinary ChatGPT Chat mode.
- They continue directing the Henge project through the MacBook.
- They do not need another member's account or Work/Codex usage.
- Their changes are recorded for the other four members to review when they return.

The remaining operator must not have to become a human command-copying service.

## 8.1 Henge Bridge

Investigate and, if technically feasible, implement a persistent engineering interface on the MacBook.

Investigate an MCP server using an appropriate secure connection, including OpenAI Secure MCP Tunnel where available.

The objective is to allow ordinary ChatGPT Chat on the web to interact with the MacBook through authorised tools.

The bridge should expose controlled operations for:

1. Inspecting repository status.
2. Reading and searching source code.
3. Inspecting branches and worktrees.
4. Applying approved source modifications.
5. Running native tests.
6. Running regression suites.
7. Compiling Henge.
8. Packaging IPAs.
9. Collecting diagnostic logs.
10. Analysing build failures.
11. Creating and retrieving checkpoints.
12. Managing background jobs.
13. Retrieving actual command outputs.
14. Producing engineering reports.

Implement strict permission controls.

Do not expose unrestricted terminal access or signing credentials.

Sensitive actions require appropriate approval.

## 8.2 Persistent execution

The MacBook should maintain a durable engineering environment independent of individual ChatGPT conversations.

Already-authorised jobs should be capable of finishing if a conversation closes.

Maintain clear job states:

- Queued.
- Running.
- Awaiting approval.
- Completed.
- Failed.
- Cancelled.

Do not assume AI decisions continue when no AI session is available.

## 8.3 Ordinary Chat operation

When Work and Codex usage is exhausted, ordinary ChatGPT should be able to:

- Research technical questions.
- Inspect source code.
- Analyse logs.
- Review changes.
- Prepare and apply approved patches through the bridge.
- Run tests.
- Retrieve compiler errors.
- Direct IPA builds.
- Analyse benchmarks.
- Update project records.
- Decide what engineering task should happen next.

Where a capability is unavailable, identify the limitation and provide the best safe alternative.

Do not claim that ordinary Chat has the same capabilities as Codex or Work without verification.

## 8.4 Reverse handover

The system must support both:

- Work/Codex to ordinary Chat.
- Ordinary Chat to Work/Codex.

Any new session must recover the same project state.

## 8.5 Mandatory acceptance test

Demonstrate this complete workflow:

1. Five members work using their own accounts.
2. Four members clock out.
3. The designated MacBook operator opens a completely new ordinary Chat conversation.
4. The operator loads the latest checkpoint.
5. ChatGPT identifies the current project stage and next task.
6. ChatGPT connects to Henge Bridge.
7. It inspects the repository.
8. It performs an approved engineering change.
9. It runs an appropriate test.
10. It retrieves the actual result.
11. It creates a new checkpoint.
12. The next morning, all five members can review the work without needing the previous conversation.

The test must use ordinary Chat mode, not Work or Codex.

Do not declare the continuity system complete until it has actually passed this test.

---

# PART 9: STAGE-AWARE ENGINEERING PLANNING

This is a mandatory capability.

The AI must continuously understand the actual development stage of Henge and decide what work should happen next.

Do not blindly follow a predetermined list of tasks.

Do not assume the next task is always coding.

## 9.1 Maintain an authoritative development stage

Track:

- Current project stage.
- Completed milestones.
- Incomplete milestones.
- Active workstreams.
- Technical uncertainties.
- Blockers.
- Dependencies.
- Testing capabilities.
- Outstanding defects.
- Next priorities.

Determine completion from actual source changes and test evidence, not documentation claims alone.

## 9.2 Stage-dependent task selection

At the beginning of every session, establish:

1. What stage is Henge currently in?
2. What has genuinely been completed?
3. What remains unfinished?
4. What is preventing further progress?
5. Which task has the greatest engineering value?
6. Which tasks can be performed safely now?
7. Which tasks require team approval?
8. What should happen next?

Maintain a prioritised, dependency-aware engineering backlog.

Reassess priorities whenever new evidence emerges.

## 9.3 Autonomous overnight planning

When the other four members clock out, the designated MacBook operator should not need to invent every engineering assignment.

After loading the latest checkpoint, ChatGPT should:

1. Reconstruct the actual project state.
2. Identify the current development stage.
3. Consult the engineering backlog.
4. Select the highest-value safe task.
5. Explain briefly why it is the correct task.
6. Execute it using available tools.
7. Test and verify its result.
8. Record all changes and outcomes.
9. Update the project state.
10. Select the next suitable task.

Depending on the stage, appropriate work may include:

- Research.
- Source investigation.
- Architecture analysis.
- Coding.
- Regression testing.
- Debugging.
- Benchmarking.
- Infrastructure development.
- Documentation.
- Preparing the next day's assignments.

Do not start work requiring unresolved team decisions or unavailable resources.

Prioritise work that can be independently completed and verified.

## 9.4 Overnight work must remain reviewable

All changes must be recorded on a dedicated overnight branch or isolated worktree.

Maintain:

- Exact files changed.
- Source revision.
- Git diffs.
- Commits.
- Commands executed.
- Actual outputs.
- Test results.
- Builds produced.
- Performance measurements.
- Outstanding uncertainties.
- Recommended review actions.

Do not merge unreviewed changes into the stable or integration branch.

## 9.5 Morning report

Generate an overnight report containing:

1. Project stage at the start.
2. Tasks selected and why.
3. Work completed.
4. Files modified.
5. Commits created.
6. Tests and actual results.
7. Builds and locations.
8. Failures and blockers.
9. Changes awaiting approval.
10. Updated project stage.
11. Recommended assignments for the five members.

The four returning members must be able to understand and review everything without access to the previous conversation.

---

# PART 10: FUNDAMENTAL TECHNICAL RESEARCH

Investigate Henge at both macro and micro levels.

Study relevant systems, including:

- QEMU.
- Other dynamic binary translators.
- ARM64 execution engines.
- Same-ISA emulation approaches.
- Virtualisation systems.
- High-performance runtime environments.

Investigate:

- ARM64 translation.
- JIT instruction generation.
- Code-cache efficiency.
- Block linking and dispatch.
- TLB design.
- Memory translation.
- CPU wake-up behaviour.
- WFE and WFI.
- Interrupt and timer delivery.
- Heterogeneous CPU scheduling.
- Memory pressure.
- Metal command submission.
- GPU resource management.
- Guest/host integration.

Investigate unconventional approaches where technically justified.

Distinguish practical opportunities from theoretical approaches requiring unavailable hardware, privileges or platform capabilities.

Do not simply compile a catalogue of known techniques. Investigate their applicability to the actual implementation.

---

# PART 11: RESEARCH AND EXPERIMENTATION

Allow independent agents to investigate competing hypotheses.

Where useful, allow two agents to develop alternative solutions to the same difficult problem.

Compare them using:

- Correctness.
- Performance.
- Energy consumption.
- Thermal behaviour.
- Complexity.
- Maintainability.
- Compatibility.
- Regression risk.

Every research proposal must identify:

- Problem.
- Supporting evidence.
- Relevant source files.
- Proposed mechanism.
- Expected benefit.
- Limitations.
- Risks.
- How the hypothesis can be disproved.
- Required tests.

Record failed experiments and rejected approaches.

---

# PART 12: PERMANENT PROJECT MEMORY

The project must survive:

- Conversation limits.
- Usage exhaustion.
- Model changes.
- Agent replacement.
- Work/Codex unavailability.
- MacBook restarts.
- Network failures.
- Interrupted builds.

Design a persistent engineering knowledge system independent of individual conversations.

Investigate the best combination of:

- Git repository documentation.
- AGENTS.md.
- Structured engineering records.
- Shared project files.
- Local MacBook storage.
- Databases where justified.
- Automated checkpoints.
- Task management.
- Handover documents.

It must preserve:

- Mission.
- Architecture.
- Current stage.
- Source revision.
- Completed work.
- Unfinished work.
- Research.
- Decisions.
- Rejected approaches.
- Logs.
- Test results.
- Build provenance.
- Active tasks.
- Dependencies.
- Exact next actions.

## 12.1 Automatic checkpointing

Checkpoint after:

- Source modifications.
- Commits.
- Test executions.
- Failed commands.
- Compilations.
- Benchmarks.
- Architectural decisions.
- Significant research discoveries.

Do not wait until a usage or context limit approaches.

## 12.2 Portable continuation packages

Every checkpoint must contain sufficient information for an entirely new AI conversation to continue.

Include:

- Project identity.
- Assigned role.
- Current stage.
- Exact source revision.
- Files modified.
- Previous actions.
- Unfinished tasks.
- Actual command outputs.
- Test results.
- Failures.
- Hypotheses.
- Pending decisions.
- Next executable action.

Provide a universal continuation prompt compatible with ordinary ChatGPT Chat, Work and Codex.

## 12.3 Continuation acceptance test

Use a fresh ordinary Chat conversation with no previous conversation history.

Give it only the universal continuation prompt and saved project state.

It must identify the exact project status and successfully continue a suitable engineering task.

Compare its understanding against the authoritative records.

Repeat until this works reliably.

---

# PART 13: TESTING AND PHYSICAL VALIDATION

Design the strongest practical testing infrastructure possible.

Investigate:

- Differential testing.
- ARM64 instruction correctness.
- MMU and memory-permission testing.
- Concurrency and race detection.
- Sanitizers.
- JIT invalidation correctness.
- Automated workload replay.
- CPU and GPU profiling.
- Thermal measurement.
- Energy measurement.
- Performance regression testing.
- Reproducible IPA builds.
- Physical installation.
- Automated diagnostic collection.

Both devices must be validated.

A successful compilation is not proof of improved performance.

A lower reported thermal state is not proof of better efficiency.

Use reproducible workloads and compare equivalent conditions.

Maintain separate Duo and M4 datasets.

---

# PART 14: IMPLEMENTATION AND INTEGRATION

Following approval of the strategic plan, transition into practical implementation.

Do not leave the project permanently at the planning stage.

Implement infrastructure and engineering changes in controlled stages.

For every change:

1. Establish the baseline.
2. Identify the relevant source.
3. Understand dependencies.
4. Form a specific hypothesis.
5. Design tests.
6. Implement one controlled change.
7. Review the diff.
8. Compile.
9. Run appropriate automated tests.
10. Perform physical validation where required.
11. Record actual results.
12. Accept, revise or roll back.

Finish and verify each implementation step before proceeding to the next dependent step.

Maintain recoverable experimental and stable versions.

Do not merge changes solely because they compile.

Do not allow an agent to be the sole verifier of its own implementation.

---

# PART 15: SECURITY AND GOVERNANCE

- Never fabricate source changes, test results or performance improvements.
- Never claim background execution that is not actually occurring.
- Never confuse hypotheses with proven findings.
- Respect software licences.
- Protect signing credentials.
- Do not expose unrestricted terminal access.
- Do not bypass operating system thermal protections.
- Preserve guest data integrity.
- Require approval for destructive changes and irreversible migrations.
- Maintain backups and rollback mechanisms.
- Attribute changes to the responsible member or agent.
- Respect normal account usage restrictions.

---

# PART 16: REQUIRED DELIVERABLES

Produce a comprehensive engineering strategy containing:

1. Recommended overall architecture.
2. Decision on retaining or replacing the current repository and build system.
3. Comparison of GitHub with alternative development platforms.
4. MacBook infrastructure design.
5. Five-person organisational structure.
6. ChatGPT Business and Codex configuration.
7. Recommended tools and services.
8. Secure shared MacBook access.
9. Henge Bridge design and implementation plan.
10. Permanent engineering knowledge system.
11. Automatic checkpointing.
12. Universal continuation prompt.
13. Stage-aware task planning.
14. Overnight single-operator workflow.
15. Independent verification methodology.
16. Testing and physical validation pipeline.
17. Reproducible IPA release process.
18. Exact prompts for each engineering workstream.
19. Step-by-step setup guide.
20. Initial engineering assignments.
21. Prioritised development roadmap.
22. Acceptance criteria for every major milestone.
23. Recovery and continuity procedures.
24. Recommended repository migration or retention strategy, with justification.

---

# PART 17: HOW TO BEGIN

This initial assignment is investigation and strategic planning.

Do not immediately modify the repository, migrate infrastructure, delete files or change MacBook configuration.

First:

1. Inventory all supplied documents and logs.
2. Inspect the actual GitHub repository as it currently exists.
3. Verify branches, commits, source manifests, patches and build workflows.
4. Investigate historical engineering decisions.
5. Identify the real state of both target devices.
6. Research current official ChatGPT, Work, Codex and MCP capabilities.
7. Investigate the MacBook's optimal role.
8. Evaluate alternative architectures.
9. Evaluate alternative repository and development platforms.
10. Design the five-person working arrangement.
11. Design the overnight single-operator arrangement.
12. Design and assess the Henge Bridge.
13. Establish a prioritised engineering strategy.

Produce the complete strategy, explain the reasoning behind major decisions and identify any information you still need from us.

Then await our approval before beginning infrastructure changes or implementation.

Once approved, proceed through the implementation stages systematically, completing and verifying each stage before moving to the next.

Do not remain in endless planning. The purpose of planning is to establish the strongest practical route to building better Henge.

---

# FINAL MISSION

We want five people and their AI-assisted engineering capabilities to operate as one coordinated development organisation.

We want one MacBook to provide persistent engineering infrastructure.

We want both the iPhone Duo and M4 iPad Pro to receive excellent, hardware-aware optimisation.

We want the other four team members to be able to clock out when their working period ends, while one designated operator continues using ordinary ChatGPT Chat and the MacBook.

We want the AI to understand Henge's actual development stage, decide what work is most valuable next, carry it out where authorised, test it and record every change.

We want a new conversation to be able to take over without losing the project's history or progress.

We are willing to reconsider the entire existing architecture, repository, development platform and engineering process if a better solution exists.

**Do not optimise for producing the most code, using the most AI agents or creating the most elaborate infrastructure. Optimise for the greatest verified engineering progress towards a genuinely better Henge.**

Think independently. Challenge us when our assumptions are weak. Research thoroughly. Execute carefully. Measure honestly. Preserve continuity.

Our objective is to make Henge substantially better, and to build an engineering operation capable of continuing to improve it indefinitely.
