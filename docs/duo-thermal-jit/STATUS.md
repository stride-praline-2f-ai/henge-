# Henge Duo Thermal & JIT mission — live continuity ledger

Updated 2026-11-30 UTC. Read with the user's Mission Plan and Handover rev 1.0. This file is authoritative for dated project progress, not evidence that any subsequent commit or device build is verified. New chats must re-read current branch HEAD, this ledger, manifest, patch, integration scripts, workflow runs and physical reports before changing code. Resume first unfinished gate; do not repeat completed work. Append a record with before/after hashes, exact changes, test results, artifacts, device measurements, rollback and next action at each checkpoint.

## Mission / invariants
Reduce CPU idle/polling and active dynamic ARM64 translation energy per useful work on iPhone Duo; preserve existing guest vCPU/RAM, Retina, refresh, graphics/Metal, guest correctness, input/audio/network/disk safety. M4 iPad Pro is secondary regression target. No forced thermal bypass, guest debloat, artificial performance cap or unverified JIT permission/cache-coherency shortcuts. Feature flags and independent rollback for experiments. Keep main, older builds and guest disks untouched.

## R0 — preliminary research complete
Historical Duo profile in embedded docs/duo-profile-optimisation.md (10 Nov, warm start, 180s, serious thermal around 62s, ended in guest halt): 69.4–80.3% busy-vCPU samples in generated code; 4,041/14,306 JIT samples at TLB metadata loads; four JIT capacity flushes. Not matched energy evidence. Previously proposed/implemented work includes idle-aware ticker, HV_SYNC_WAIT, event-based flush waits, indexed code invalidation and retirement, fastmem bootstrap reanchor, inline EL1 reads; TLB preload mixed results/off, relaxed cache publication rejected. Reconcile actual expanded source before changing any of these. Public upstream main observed 7b557301195f130f900b1b4cd105c9ecf0fbc109; exact nightly 155 source not established. Compare nightly binary separately if safe. See https://builds.hartl.co/apps/henge-ios/builds/0.3.0-155 and https://www.qemu.org/docs/master/devel/multi-thread-tcg.html and Apple Power Profiler documentation.

## G0.1 — source reference selected; build 129 thermally rejected (30 Nov)
User reports a prior physical iPhone Duo test of this same build (0.3.25 / 129): device went from warm to hot within a few minutes while macOS was merely sitting at the desktop, before Safari or another active workload. Treat as a user-reported adverse thermal result; no new measurements or logs supplied in this turn. **Do not ask the user to reinstall or retest build 129. Do not describe it as a thermally suitable baseline or candidate test IPA.** It remains a source/reference checkpoint only, because its exact code and CI results can be inspected. User's physical observation takes precedence over CI compile/regression success.

## G0.2 — source reference selection (30 Nov, physical identity pending)
Repository https://github.com/stride-praline-2f-ai/henge-
Main ce35c30131859ccda32b4a45e7fc171c7b585637 is unrelated DuoSDK development, not a Henge release baseline.
Selected **source reference only, NOT a thermal test candidate**: 0.3.25 (129), fix/build129-screen-engine @ 99de47243c6caed1dac14c784b71ce935429571c.
New isolated branch engine/duo-thermal-jit created at that exact commit. No engine or CI configuration changes. No merge into main.
Henge base 3956a9fe0a641a77e75b10cb21a0ec8faac1fb69 (commit exists, dated Nov 10); Husk afe83d45b31194c4cc9f7b3db7ec2c757db8346e.
Base patch declared SHA-256 096593cd7c172aef84de38696c2491632912e37d1a49a62a06ae52487b28f1d7; Git blob ff088840b8e5e3a0de5c4176d20e65f39e08f30e matches engine/sustained-124-pointer-measure. Do NOT treat identical base patch as identical full build: manifest, integration and followups differ.
Post-patch upstream merge 8048e4a91450e1aa40bf8e6972b76c73921e038b plus reviewed PR108 6d17b5a4f1078c544850c840e9afbbffc031d03d; CI log shows both. Eight release followup patches pinned in manifest (including screen-off-engine.patch); verify actual application order and source tree before edits. CI step and logs show verify-release-followups.py Henge, and final packaged source marker assertions. The fetched workflow text and historical job step listing differ in the visible release-followups step; reconcile exact checked-out workflow and script before reproducing, do not assume source equality. Historical CI verified base patch checksum/applicability and packaging, not a new local replay.
Native CI run https://github.com/stride-praline-2f-ai/henge-/actions/runs/45369396041 (24 Nov; job 138359429121) success; logs show four real six-vCPU JIT flush configurations passed exact guest results; event=1/ipi=0 220 flushes, 150 waits, 0 fallback timeouts; event=1/ipi=1 155 flushes, 201 waits, 0 fallback timeouts. JIT dirty-lines regression and app typechecks passed. Packaging and verification completed. Artifact 14909931365 (Henge-IPA-99de47243c6caed1dac14c784b71ce935429571c), available at inspection, artifact ZIP digest sha256:0eca0ac142ecc003c5224545e8fb756762b90a57689de975d1345aeea3583976 (NOT IPA digest). Validation artifact 14908609215. Download verification JSON when available for actual IPA digest and source identity. No physical energy measurements obtained.

## Gates
- R0 preliminary research: done.
- G0 source consolidation: OPEN. Build 129 is thermally rejected based on prior user testing; keep it as a code reference only. Branch is isolated. Reconcile exact expanded source and release followups; compare known idle/scheduler work and build 155 changes. No repeat installation of build 129.
- G1 measurements: OPEN. Cold/matched Duo and M4 idle, static Safari and active tests; baseline logs, power and thermal-state time series.
- A1 idle execution: OPEN. WFI/WFE distinct semantics; lost-wake tests, deadline correctness, targeted wake and idle A/B.
- A2 interrupts/scheduling: OPEN. Timer/GIC/CPU sync, QoS only if supported, no claimed physical affinity.
- B1 JIT memory: OPEN. Profile TLB hot path, fastmem and emitted code; preserve MMU permissions/ASIDs and exception semantics.
- B2 cache/retirement: OPEN. Profile retranslations, capacity, stalls; preserve cache publication and correct retirement.
- B3 dispatcher/advanced JIT: conditional. Only where measured benefit warrants complexity.
- G4 physical integration / G5 final release: OPEN.

## Next concrete action
Do not ask user to reinstall or repeat build 129. Next: reconstruct the exact expanded build-129 source; audit CPU idle/wait/ticker/timer/GIC/host thread code and compare against latest verified upstream changes (including build 155 where source can be obtained). Determine which changes are already present, missing, conflicting or merely claimed in notes. Then design a narrowly scoped instrumented idle-polling/wake test and implement only after native tests cover lost-wake races, timer deadlines, WFE/WFI semantics and interrupt delivery. Produce a new experimental build only after source-level/native gates pass; label it experimental and require explicit user test. Physical thermal A/B then measures idle desktop. No new IPA, native tests, or performance gains claimed by this mission yet.


## G0.3 — user-reported thermal rejection (30 Nov)
User states prior test of build 129 on iPhone Duo heated from warm to hot within a few minutes, while only at the macOS desktop. No Safari workload was running. Therefore build 129 is NOT the IPA to request for testing. Native CI and IPA packaging success do not establish acceptable host energy or thermal behaviour. Prior Duo historical profiling also showed high busy-vCPU samples and early serious thermal state; treat the idle desktop report as consistent evidence, but do not conflate separate test runs or claim identical settings. Next implementation focus is idle CPU execution / scheduler before active JIT optimisation. Obtain exact logs/settings from prior test only if accessible; do not make user repeat known-bad test.
