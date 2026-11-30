# Continue Henge in ordinary Chat

> Historical public copy. For the latest verified result, see the [current checkpoint](checkpoints/2026-11-30-build-129-source-replay.md). For evidence handling, see [provenance](PROVENANCE.md).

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
