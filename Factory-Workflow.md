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

[Ready issues](https://github.com/Rfaering/Asrai/issues?q=is%3Aissue%20is%3Aopen%20label%3Astage%3Aready) can include work outside the engine. On the merged workflow at [c3934e8](https://github.com/Rfaering/Asrai/commit/c3934e80203eb8d68c5306c3628f7efd20a5ba15), request that work directly by issue number in chat. The engine queue can be empty while support work is ready.

**Proposed in [PR #80](https://github.com/Rfaering/Asrai/pull/80)** · In a checkout containing this change, `/asrai-next #63` checks the homepage editor issue and its prerequisites. If ready, it uses website browser tests and independent review. `/asrai-next #41` uses the explorer checks. An issue in discovery returns to exploration or specification. A named engine request must still be next in the registry. Bare `/asrai-next` checks for work before setup.

The [proposed guide](https://github.com/Rfaering/Asrai/blob/818f51a1af1258608844ed745f845b4a90780f0e/docs/github-workflow.md#named-issues) also keeps quick exploration free of maintenance. Specification and implementation reconcile the issue stages and wiki. Support PRs report outcome, architecture impact and evidence. Engine PRs retain the worked example, related tests, independent review and verification instructions.

## Workflow example

The [handoff prototype](https://github.com/Rfaering/Asrai/pull/68) showed a ball emerging from Issue and settling inside Review. [Spec PR #72](https://github.com/Rfaering/Asrai/pull/72) split that motion into two capabilities. [FC019](https://github.com/Rfaering/Asrai/pull/73) introduced timed node states. Its merge unlocked [FC020](https://github.com/Rfaering/Asrai/pull/76), which added eased marker travel. The [final checks](https://github.com/Rfaering/Asrai/actions/runs/48832372150) passed.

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

At [c3934e8](https://github.com/Rfaering/Asrai/commit/c3934e80203eb8d68c5306c3628f7efd20a5ba15), each of the three commands compares the published wiki with merged main. It updates affected pages and resolved findings even if there is no ready capability. A merge observed during a run gets the same check. [PR #80](https://github.com/Rfaering/Asrai/pull/80) proposes doing this during specification and implementation. A merge between runs waits for the next eligible command.

See [routine updates and full audits](https://github.com/Rfaering/Asrai/wiki/Refresh-the-Architecture-and-Workflow) for the evidence and scoring rules.
