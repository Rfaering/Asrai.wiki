**Two visual reviews · [0b3016b](https://github.com/Rfaering/Asrai/commit/0b3016b0abd53d3bc0affcac7ecd20c7f24038a6)**

Under [the new policy](https://github.com/Rfaering/Asrai/blob/0b3016b0abd53d3bc0affcac7ecd20c7f24038a6/docs/github-workflow.md#two-visual-reviews), the independent reviewer and orchestrator each inspect all final images and send the author separate findings. Recheck the digest and obtain direct visual approvals after fresh ready checks. Leave design decisions, holds and uncertain results with the owner. Review the first five automatic Medium merges for missed defects and regressions.

**Website publication · [a89dff4](https://github.com/Rfaering/Asrai/commit/a89dff4c33983e296c59368b9a237d363cde434c)**

Run [publication reconciliation](https://github.com/Rfaering/Asrai/blob/a89dff4c33983e296c59368b9a237d363cde434c/docs/github-workflow.md#reconcile-publication) on entry to specification or implementation and after observing a merge. Use `node factory/website-closeout.mjs artifacts/publications.json --publications` with an up-to-date snapshot that includes closed origins. Verify the release build and Pages deployment jobs, served engine revision and each live lesson. Record the evidence on the origin and read it back before checking the row on [#151](https://github.com/Rfaering/Asrai/issues/151).

**Planning on current main · [4f30272](https://github.com/Rfaering/Asrai/commit/4f3027284e4d927794e63b6ef5d7379ed7e9ece1)**

Verify the trusted origin and [start from current main](https://github.com/Rfaering/Asrai/blob/4f3027284e4d927794e63b6ef5d7379ed7e9ece1/docs/github-workflow.md#start-from-current-main) before specification or implementation. Use the fetched launcher for a saved checkout that predates this change. Read all four instruction files from the plan. Stop on failure and reconcile a changed revision before acting. Recheck the same request before setup and publication.

**Engine screenshot checks · [9eedfa0](https://github.com/Rfaering/Asrai/commit/9eedfa0a879418adfb1cbb1dcf1f49e4c21798e1)**

When an engine PR head or base changes, [repeat independent verification](https://github.com/Rfaering/Asrai/blob/9eedfa0a879418adfb1cbb1dcf1f49e4c21798e1/docs/github-workflow.md#refresh-screenshot-links). For unchanged source and approved images, the PR author can [preview all link updates](https://github.com/Rfaering/Asrai/blob/9eedfa0a879418adfb1cbb1dcf1f49e4c21798e1/factory/refresh-evidence.mjs) locally and check the proposed diff before editing the body. Changed or uncertain evidence requires fresh review and capture. Wait for all five checks on the final revision.

**Choose work from current main · [d14f439](https://github.com/Rfaering/Asrai/commit/d14f439135d8ee71b387650e1854bd383dd5546d)**

Use the [queue run](https://github.com/Rfaering/Asrai/actions/workflows/queue.yml) for the current main SHA or reproduce it with `npm run --silent factory:queue` in a clean checkout. [FC026 was next](https://github.com/Rfaering/Asrai/actions/runs/50989894813) after FC025 merged. Check for holds and existing work before selection. Mapped engine readiness comes from [specifications and accepted dependencies](https://github.com/Rfaering/Asrai/blob/d14f439135d8ee71b387650e1854bd383dd5546d/docs/github-workflow.md#engine-queue). Keep progress labels on engine issues and readiness labels on support work.

**[Merged contracts and tooling · a38e947](https://github.com/Rfaering/Asrai/blob/a38e947669ecdb187394d0097a7028ba87dadb07/docs/github-workflow.md#prose-only-ci)**

Trusted review can shorten CI for regular additions and edits to the README and eligible discovery and failure notes. Foundation checks remain mandatory. Pushes and missing or failed classification keep full checks.

Type `/` in Codex from a current Asrai checkout. Choose the stage that fits your question. The owner reviews each result and decides whether to proceed. The three commands shipped in [PR #78](https://github.com/Rfaering/Asrai/pull/78).

## General exploration

> /asrai-explore How could a viewer tell when a handoff has arrived?

A conversation, issue or sketch is enough to start. Try a small example and show the result. A quick answer can stay in chat. Save reusable prototypes and observations as discoveries. The owner can iterate, park the idea or choose a direction.

## Spec and breakdown

> /asrai-spec Use the handoff study in #68 to define two sequential transfers.

Start here if the direction is already clear. The example above is a completed study. Running it today will find [spec PR #72](https://github.com/Rfaering/Asrai/pull/72) and report both capabilities as accepted.

For new engine work, one draft specification PR ties the goal to worked examples, executable checks and the implementation issues. Each issue describes a separately testable capability. The reviewer checks that the examples distinguish correct behavior from a plausible failure. The owner reviews the scope and merges the specification.

## Implementation

> /asrai-next

The factory reads the [capability registry](https://github.com/Rfaering/Asrai/blob/main/specs/capabilities.json) and [accepted IDs](https://github.com/Rfaering/Asrai/blob/main/specs/accepted.json) on `main`. Among specified capabilities with accepted prerequisites, it picks the lowest priority number. An empty queue means no engine capability is ready. Ideas, website tasks and factory work can still be open in [GitHub issues](https://github.com/Rfaering/Asrai/issues).

The builder commits source and focused tests. An independent reviewer checks the candidate from a separate trusted checkout, including all accepted regressions. Corrections return to the reviewer. A separate PR author uses the passing report to capture the live explorer and opens or updates the feature PR. The owner reviews the worked result, screenshots and CI before merging. Each engine feature merge accepts one capability.

## Named issues

[PR #80](https://github.com/Rfaering/Asrai/pull/80) added planning before setup. Bare `/asrai-next` checks the engine queue. A named engine request must still be next. A number outside the engine map prompts a live check of that exact issue, its dependencies and any open PR.

For example, `/asrai-next #63` checks the homepage editor prerequisites. Once ready, it uses website browser tests and independent review. `/asrai-next #41` uses the explorer checks. Discovery, deferred and blocked issues stop before implementation.

For work outside the engine, [specification](https://github.com/Rfaering/Asrai/blob/85c5c19fee1ab4b7f31158dfc42ab4a50dcb8b27/docs/github-workflow.md#specify-and-break-down-the-work) can finish with independently reviewed issues alone. [Named issues](https://github.com/Rfaering/Asrai/blob/85c5c19fee1ab4b7f31158dfc42ab4a50dcb8b27/docs/github-workflow.md#named-issues) follow checks by scope. Support PRs report outcome, architecture impact and evidence. Engine PRs also include a worked example, related tests, independent review and verification instructions.

## Risk and handoff

Every PR needs a visible `## Risk` section with Rating, Reason, Behavior, Failure and Verification on separate lines. The independent reviewer confirms or raises the proposed rating after checking the final diff, issue, discussion and evidence. A public editor change requires at least Medium. Protected workflow changes require High.

Follow the [trusted handoff procedure](https://github.com/Rfaering/Asrai/blob/b0f694fefc96f4704badb19e49b69cf40e2dc4a7/docs/github-workflow.md#risk-and-handoff) from a clean checkout of current main. Respect holds and explicit draft requests. After marking verified drafts ready, wait for fresh factory checks. The owner merges Medium and High work, including all engine features. Only authorized, independently confirmed Minor editorial changes can use the immediate protected squash path. [PR #96](https://github.com/Rfaering/Asrai/pull/96) leaves native auto-merge disabled.

## Website examples

For [website changes](https://github.com/Rfaering/Asrai/blob/133b7d21273e1df7ed5351d498f8896186b44cf4/docs/github-workflow.md#website-demos), record the built site with Capture and put the GitHub video attachment and a description under Demo before Evidence. Keep browser tests and screenshots. The independent reviewer plays the video from the PR against the current build before readiness. Leave the PR in draft if playback cannot be verified. Changes confined to website documentation, tests, test helpers, saved evidence or ignore rules are exempt.

Record [website impact](https://github.com/Rfaering/Asrai/blob/1fa392059d00cd4daf71a321a20a942380421937/docs/github-workflow.md#website-impact) in the specification, issue and PR. Extend a guide, add an example, link existing coverage or explain why the work is internal. Independent review checks the decision. For new work on the site, link one delivery issue back to its origin. Recheck the guide, pinned engine, preview and authorized deployment on subsequent runs. Only a verified live example completes delivery. [PR #95](https://github.com/Rfaering/Asrai/pull/95) left engine acceptance, deployment and merge permissions unchanged.

## Workflow example

The [handoff prototype](https://github.com/Rfaering/Asrai/pull/68) showed a ball emerging from Issue and settling inside Review. [Spec PR #72](https://github.com/Rfaering/Asrai/pull/72) split that motion into two capabilities. [FC019](https://github.com/Rfaering/Asrai/pull/73) introduced timed node states. Its merge unlocked [FC020](https://github.com/Rfaering/Asrai/pull/76), which added eased marker travel. The [final checks](https://github.com/Rfaering/Asrai/actions/runs/48832372150) passed.

The [review loop specification](https://github.com/Rfaering/Asrai/blob/eed71dac78c96a112144c45101822fe173686843/specs/animation-review-loop.md) illustrates independent dependencies. At its merge, the [registry](https://github.com/Rfaering/Asrai/blob/eed71dac78c96a112144c45101822fe173686843/specs/capabilities.json) allowed FC021 and FC023 to start. FC021 had higher priority. FC022 requires FC021, and FC024 joins FC022 and FC023.

## Picking up existing work

Keep the existing issue, study or PR. If an example is still uncertain, explore it. If the behavior is chosen, specify the missing pieces. If the capability is ready, resume the matching feature PR. A disputed requirement returns to specification with a minimal example.

The [three-stage workflow guide](https://github.com/Rfaering/Asrai/blob/main/docs/github-workflow.md) covers the handoffs and [evaluation and trust](https://github.com/Rfaering/Asrai/blob/main/docs/evaluation.md) covers verification. The [architecture index](https://github.com/Rfaering/Asrai/wiki/Architecture) records the source revision of each audit.

## Occasional retrospective

Use a recent feature PR or blocked capability. Bring the managing issue, PR and CI run, plus any relevant review or failure record.

- **Wait time.** Where did the work wait longest? Check the timestamps from ready to build, build to review, review to evidence, and passing checks to owner decision where available.
- **Handoffs.** At which handoff did someone have to ask for a missing input, revision or decision? What would have let them proceed?
- **Rework.** How many review or evidence runs were repeated, and what triggered them? Which repeat could an earlier check have caught?
- **Evidence.** Which example, report or screenshot helped the owner verify the outcome? What was missing or took the most time to produce?

Pick one improvement to trial on the next comparable capability. Record the change, who will try it, the measure and the success criterion on the managing issue. For example, include the reproduction command in the builder handoff and check whether the reviewer can reproduce the behavior without a follow-up. At the end of the trial, use the result to decide whether to keep, revise or drop the change. Route any change to the checked-in workflow through a separate factory PR.

## How the architecture wiki stays current

Each PR names the affected [Architecture](https://github.com/Rfaering/Asrai/wiki/Architecture) pages and explains what changes, or why the boundaries stay the same. The reviewer checks that explanation.

At specification and implementation entry and after an observed merge, the orchestrator [reconciles issues and the wiki](https://github.com/Rfaering/Asrai/blob/85c5c19fee1ab4b7f31158dfc42ab4a50dcb8b27/docs/github-workflow.md#keep-issues-and-the-wiki-current) against fetched main. This includes runs with an empty engine queue. Exploration skips upkeep. A merge between runs waits for the next eligible entry.

See [routine updates and full audits](https://github.com/Rfaering/Asrai/wiki/Refresh-the-Architecture-and-Workflow) for the evidence and scoring rules.
