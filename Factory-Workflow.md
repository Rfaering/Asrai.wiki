Asrai takes a requested outcome from a GitHub issue through a specified capability, independent acceptance checks, and an owner-reviewed pull request.

```text
Issue → Discovery and specification if needed → Ready queue
Ready queue → Build → Independent review → Feature PR and CI → Owner merge → Accepted on main

Review finding → Fix → Independent review
```

## From issue to ready work

1. Track the outcome and its stage on the GitHub issue. If behavior is unclear or deferred, record discovery using public documentation and observed reference behavior. Define the scope and executable cases in a separate reviewed PR.
2. Run `npm run factory:next` and use the packet in `.factory/task.json`. The selector chooses the lowest-priority-number specified capability whose dependencies are all accepted on `main`. Deferred capabilities stay out of the implementation queue.
3. The orchestrator creates one candidate worktree and hands off the issue, task packet, worktree and trusted base revision. Keep the issue stage current as work starts, moves to review and merges. [Feature PR workflow](https://github.com/Rfaering/Asrai/blob/main/docs/github-workflow.md)

## Handoffs and acceptance

| Role | Deliverable |
| --- | --- |
| Builder | Commit changes in `src/` and focused tests in `tests/`. Run `npm run check`, `npm test` and `npm run evaluate -- --capability FCxxx`. Hand off changed interfaces, reproduction steps and known limitations. |
| Independent reviewer | Review the committed candidate and its tests. From a separate trusted base checkout, run the base-owned evaluator for the selected capability, its dependencies and all accepted regressions. Return findings, the reviewed source digest and the report path. |
| Fixer, if needed | Commit corrections and send the updated candidate back to the reviewer. Changes to candidate source or the trusted contract require fresh review and evidence. |
| Separate PR author | Use the passing report to capture the related cases and phases in the live test explorer. Add the technical explanation, worked example, related tests, independent review outcome, reproduction steps and limitations. Embed the screenshots at immutable PR-head URLs, append exactly one capability ID to `specs/accepted.json`, and open or update the feature PR with `Closes #N`. |
| Owner | Review the PR and CI checks, then decide whether to merge. The merge closes the issue, records acceptance on `main`, and makes the capability available to later work selection and regression runs. |

The trusted base owns the fixtures, policy, accepted IDs, shared evaluation engine, pinned browser and explorer. The candidate supplies its product source. Capture verifies the report's source and contract digests and waits for each related expectation to pass in the explorer. CI reruns acceptance and checks the evidence coverage, PR-head links and PNG signatures. The reviewer checks that the captures show the stated behavior. Machine reports live in ignored `artifacts/` or CI. [Evaluation and trust](https://github.com/Rfaering/Asrai/blob/main/docs/evaluation.md)

## Failures and contract changes

- Classify the failure using `factory/workflow.json` and minimize the input. Record the reference version, command, input, expected and actual behavior, source digest, and cause or correction. Fix product failures and return to independent review. Resolve infrastructure failures before evaluation can pass. After three attempts without improvement, record the blockage and select independent ready work.
- Route contract ambiguities or suspected oracle drift back through discovery with the minimal reproduction. Specification, fixture, reference, evaluator, explorer and other factory changes go through separate reviewed PRs with a linked issue and concrete evidence. Verify the pinned reference and reseal contract changes before review. [Agent instructions](https://github.com/Rfaering/Asrai/blob/main/AGENTS.md) · [Failure categories](https://github.com/Rfaering/Asrai/blob/main/factory/workflow.json) · [Development checks](https://github.com/Rfaering/Asrai/blob/main/docs/development.md)

## Occasional retrospective

Use a recent feature PR or blocked capability. Bring the managing issue, PR and CI run, plus any relevant review or failure record.

- **Wait time.** Where did the work wait longest? Check the timestamps from ready to build, build to review, review to evidence, and passing checks to owner decision where available.
- **Handoffs.** At which handoff did someone have to ask for a missing input, revision or decision? What would have let them proceed?
- **Rework.** How many review or evidence runs were repeated, and what triggered them? Which repeat could an earlier check have caught?
- **Evidence.** Which example, report or screenshot helped the owner verify the outcome? What was missing or took the most time to produce?

Pick one improvement to trial on the next comparable capability. Record the change, who will try it, the measure and the success criterion on the managing issue. For example, include the reproduction command in the builder handoff and check whether the reviewer can reproduce the behavior without a follow-up. At the end of the trial, use the result to decide whether to keep, revise or drop the change. Route any change to the checked-in workflow through a separate factory PR.

## Manual wiki refresh

The workflow was reviewed against Asrai source revision [978299b](https://github.com/Rfaering/Asrai/commit/978299b0b07a90cb9db244a827b2689bd00f8a4d) on 2026-12-07. The selector found all 18 capabilities accepted and returned no next work. Independent acceptance for the audited source passed all 138 checks. See the [architecture index](https://github.com/Rfaering/Asrai/wiki/Architecture) for provenance and the [manual refresh procedure](https://github.com/Rfaering/Asrai/wiki/Refresh-the-Architecture-and-Workflow) for updating this page and the module assessments together.

### Workflow example

FC018 ran through issue #43 and PR #65. The final PR head passed independent acceptance and the merge recorded FC018 in the accepted list. GitHub closed the issue at merge. The visible records establish those endpoints. Time spent in builder and reviewer handoffs remains unknown. [Managing issue](https://github.com/Rfaering/Asrai/issues/43) · [Feature PR](https://github.com/Rfaering/Asrai/pull/65) · [Final independent acceptance job](https://github.com/Rfaering/Asrai/actions/runs/47869348758/job/146804532254) · [Accepted list at merge](https://github.com/Rfaering/Asrai/blob/5353f0bb831f2e282ccc581ad2bba411492efc10/specs/accepted.json#L16-L20)
