<!-- asrai-reviewed-main: 88e45e2f5f9db76f4a9f9a5193f232587e390e42 -->

**Cylinder nodes · [88e45e2](https://github.com/Rfaering/Asrai/commit/88e45e2f5f9db76f4a9f9a5193f232587e390e42)**

[FC028](https://github.com/Rfaering/Asrai/pull/165) adds [cylinder syntax](Architecture-Parser-and-Model) and shares rim geometry between [layout](Architecture-Layout) and [SVG rendering](Architecture-Rendering). The [ready run](https://github.com/Rfaering/Asrai/actions/runs/51969849952) passed 335 acceptance checks. This was the second automatic Medium merge under the [two-review policy](Factory-Workflow). [Main checks](https://github.com/Rfaering/Asrai/actions/runs/51970662343)

**Circular nodes · [149b55f](https://github.com/Rfaering/Asrai/commit/149b55fe78824642d45eb98adfb306519dbd387b)**

[FC027](https://github.com/Rfaering/Asrai/pull/163) adds [circle syntax](Architecture-Parser-and-Model), [boundary routing](Architecture-Layout) and a [circular SVG outline](Architecture-Rendering). The [ready run](https://github.com/Rfaering/Asrai/actions/runs/51908817380) passed all 326 acceptance checks. This was the first automatic Medium merge under the [two-review policy](Factory-Workflow). [Main checks](https://github.com/Rfaering/Asrai/actions/runs/51909503510)

**Two visual reviews · [0b3016b](https://github.com/Rfaering/Asrai/commit/0b3016b0abd53d3bc0affcac7ecd20c7f24038a6)**

[PR #161](https://github.com/Rfaering/Asrai/pull/161) authorizes [eligible Medium engine merges](Architecture-Factory) after [two visual reviews](Factory-Workflow) and fresh ready checks. The owner retains all other Medium and High merges. [Main checks](https://github.com/Rfaering/Asrai/actions/runs/51906955585)

**Thick links · [283d80c](https://github.com/Rfaering/Asrai/commit/283d80cb08fc7bd3e9f63435443291151f879ec1)**

[FC026](https://github.com/Rfaering/Asrai/pull/159) adds thick arrows and open lines to the [edge model](Architecture-Parser-and-Model) and [SVG renderer](Architecture-Rendering). The [317 passing checks](https://github.com/Rfaering/Asrai/actions/runs/51534395847) cover the feature and accepted regressions. [Main checks](https://github.com/Rfaering/Asrai/actions/runs/51535249429)

**Website publication · [a89dff4](https://github.com/Rfaering/Asrai/commit/a89dff4c33983e296c59368b9a237d363cde434c)**

[PR #157](https://github.com/Rfaering/Asrai/pull/157) added [publication checks](Architecture-Factory) to [website upkeep](Factory-Workflow). [Checklist #151](https://github.com/Rfaering/Asrai/issues/151) keeps merged examples visible through publication, including those with closed engine issues. Engine acceptance is unchanged. [Main checks](https://github.com/Rfaering/Asrai/actions/runs/51277153657)

**Planning on current main · [4f30272](https://github.com/Rfaering/Asrai/commit/4f3027284e4d927794e63b6ef5d7379ed7e9ece1)**

[PR #156](https://github.com/Rfaering/Asrai/pull/156) ties [planning](Architecture-Factory) and [agent instructions](Factory-Workflow) to one fetched revision. Drafts now link to the registered specification. Product code and engine acceptance are unchanged. [Main checks](https://github.com/Rfaering/Asrai/actions/runs/51273004169)

**Engine screenshot checks · [9eedfa0](https://github.com/Rfaering/Asrai/commit/9eedfa0a879418adfb1cbb1dcf1f49e4c21798e1)**

[PR #155](https://github.com/Rfaering/Asrai/pull/155) added early screenshot checks to [factory review](Architecture-Factory) and a [local preview](Factory-Workflow) for reviewed link changes. Independent acceptance still checks the evaluated paths and committed PNGs. [Main checks](https://github.com/Rfaering/Asrai/actions/runs/51267467356)

**Engine queue and dotted links · [d14f439](https://github.com/Rfaering/Asrai/commit/d14f439135d8ee71b387650e1854bd383dd5546d)**

[FC025 is accepted](https://github.com/Rfaering/Asrai/blob/d14f439135d8ee71b387650e1854bd383dd5546d/specs/accepted.json). The [parser](Architecture-Parser-and-Model) and [SVG renderer](Architecture-Rendering) support dotted links with or without an arrowhead. The [factory](Architecture-Factory) publishes a read-only queue on main. The website still [pins FC024](https://github.com/Rfaering/Asrai/blob/d14f439135d8ee71b387650e1854bd383dd5546d/website/engine.json). [Queue change checks](https://github.com/Rfaering/Asrai/actions/runs/50987520795) · [Dotted link checks](https://github.com/Rfaering/Asrai/actions/runs/50989894675) · [Independent acceptance](https://github.com/Rfaering/Asrai/actions/runs/50988933519)

**[Merged contracts and tooling · a38e947](https://github.com/Rfaering/Asrai/blob/a38e947669ecdb187394d0097a7028ba87dadb07/specs/capabilities.json)**

The factory now specifies 26 flowchart extensions and a first vertical bar series. These additions define examples and evaluation rules. Accepted product behavior still ends at FC024. Trusted CI also recognizes eligible prose changes. [CI checks](https://github.com/Rfaering/Asrai/actions/runs/50831536527) · [Flowchart checks](https://github.com/Rfaering/Asrai/actions/runs/50835855402) · [XY checks](https://github.com/Rfaering/Asrai/actions/runs/50838346010)


**Factory update · 2026-12-17 · [133b7d2](https://github.com/Rfaering/Asrai/commit/133b7d21273e1df7ed5351d498f8896186b44cf4)**

[PR #109](https://github.com/Rfaering/Asrai/pull/109) added a [website demo check](Architecture-Factory) to PR validation and readiness. The [reviewer](Factory-Workflow#website-examples) verifies playback. The engine and website build are unchanged.

**Latest architecture update · 2026-12-16 · [49f061b](https://github.com/Rfaering/Asrai/commit/49f061b6b64e6bb0de11e5b299b9e1c7c077b36c)**

[PR #105](https://github.com/Rfaering/Asrai/pull/105) moved the homepage and guides to the same [FC024 release](https://github.com/Rfaering/Asrai/blob/49f061b6b64e6bb0de11e5b299b9e1c7c077b36c/website/engine.json). The [Animation guide](https://rfaering.github.io/Asrai/#guides/animation) can now preview edits with bent routes, highlights and deactivation. The [browser presentation layer](Architecture-Rendering) preserves each arrowhead’s color. All 23 website tests passed before [publication](https://github.com/Rfaering/Asrai/actions/runs/49735187558). [Merged checks](https://github.com/Rfaering/Asrai/actions/runs/49735087529)

[PR #103](https://github.com/Rfaering/Asrai/pull/103) completed the [authored review loop](https://github.com/Rfaering/Asrai/blob/ee282503bd435b80d8d072c6302446fd859d47ff/specs/animation-review-loop.md). The [animation sampler](Architecture-Animation) selects a route independently of ball visibility. The [renderer](Architecture-Rendering) highlights only that route. [FC024 is accepted](https://github.com/Rfaering/Asrai/blob/ee282503bd435b80d8d072c6302446fd859d47ff/specs/accepted.json) and at that point the [website still pinned FC020](https://github.com/Rfaering/Asrai/blob/ee282503bd435b80d8d072c6302446fd859d47ff/website/engine.json).

[PR #101](https://github.com/Rfaering/Asrai/pull/101) added `deactivate` to the [animation engine](Architecture-Animation). It clears a node’s check immediately and can ease its colors back to idle. The [accepted capabilities](https://github.com/Rfaering/Asrai/blob/8fa749df31f24871bbedc9a5c2fb42a69c4caf06/specs/accepted.json) now include FC023.

[PR #99](https://github.com/Rfaering/Asrai/pull/99) added bent handoffs to the [animation engine](Architecture-Animation). Layout supplies the path. Animation measures distance along its segments so the marker travels through turns without restarting its easing curve. The website then [pinned FC020](https://github.com/Rfaering/Asrai/blob/41be315e1ffa3f2a0d647d485b5e8831c5da0728/website/engine.json).

[PR #97](https://github.com/Rfaering/Asrai/pull/97) added four [flowchart guides](https://github.com/Rfaering/Asrai/blob/58a7db56a8a20b107af46ceeb52b951d20c09a30/website/README.md#flowchart-guides). The website initially kept drafts in memory and called the same [pinned FC020 engine](https://github.com/Rfaering/Asrai/blob/58a7db56a8a20b107af46ceeb52b951d20c09a30/website/engine.json) as the homepage. The [guide presentation code](https://github.com/Rfaering/Asrai/blob/58a7db56a8a20b107af46ceeb52b951d20c09a30/website/site/guide-diagram.mjs) adjusts static labels, decision diamonds and return arrows in the browser. The engine scene stays unchanged. [Passing website checks](https://github.com/Rfaering/Asrai/actions/runs/49628246528/job/152841902476)

[PR #96](https://github.com/Rfaering/Asrai/pull/96) added a required risk record to every PR. The [factory](Architecture-Factory) checks the rating against changed paths. The [handoff policy](Factory-Workflow#risk-and-handoff) reserves Medium and High merges for the owner. Engine acceptance and deployment are unchanged.

The [factory](Architecture-Factory) now validates website impact in engine PRs. The [workflow](Factory-Workflow#website-examples) tracks examples through live verification separately from engine acceptance.

The [engine](https://github.com/Rfaering/Asrai/blob/bdd0ee272cff42cce48a081f4c8211fc4274a9be/specs/accepted.json) now supports reverse and offset straight handoffs. The [website](https://github.com/Rfaering/Asrai/blob/bdd0ee272cff42cce48a081f4c8211fc4274a9be/website/engine.json) at that revision used the earlier release with centered handoffs.

Animation now owns movement validation. The dispatcher hands it the graph and scene, and the renderer draws the sampled result. This resolves the route ownership finding below. The remaining risk is that animation and rendering both rely on the same ordering of graph and scene entries.

The [original audit](https://github.com/Rfaering/Asrai/commit/978299b0b07a90cb9db244a827b2689bd00f8a4d) dates from 2026-12-07. The scores and original test results are still tied to that revision. Each affected module page opens with the changes since then.

## Dependency direction

```text
Caller → execute
Homepage and guides → pinned browser engine → execute
Acceptance and explorer → candidate subprocess → adapter → execute

execute → static parser → canonical model + palette
execute → animation parser → static parser
execute → layout(model) → scene
execute → animation validates routes and samples timelines → frame state
execute → renderer(model, scene, palette, optional frame state) → SVG

Factory merge gate → evaluator runner → shared evaluation engine → browser inspection
Explorer preview → shared evaluation engine
Explorer capture → factory evidence plan + passing report + preview
Reference verifier → pinned Mermaid observations in Chromium
```

Arrows show calls and data flow. Within product code, the dispatcher composes the stages. Layout and rendering have no imports, and animation uses the static parser. The trusted base owns acceptance. The candidate supplies the adapter and its source tree through the process boundary. The import check enforces the major repository layers for recognized literal imports. [Product composition](https://github.com/Rfaering/Asrai/blob/4dd0b97cf8204d91afaac4aae7a3890b05d085c2/src/index.mjs#L1-L45) · [Animation import](https://github.com/Rfaering/Asrai/blob/4dd0b97cf8204d91afaac4aae7a3890b05d085c2/src/animation.mjs#L1-L25) · [Dependency check](https://github.com/Rfaering/Asrai/blob/4dd0b97cf8204d91afaac4aae7a3890b05d085c2/factory/dependencies.mjs#L3-L25) · [Evaluation ownership](https://github.com/Rfaering/Asrai/blob/4dd0b97cf8204d91afaac4aae7a3890b05d085c2/docs/evaluation.md#L3-L23)

ADR 0001 gives the documented reasons for plain graph and scene contracts, a pinned browser and trusted evaluation. ADR 0002 explains issue intent, PR evidence and owner-controlled acceptance. The scores below assess the implementation at the original audit revision. The review found no recorded rationale in those ADRs for the positional scene join, which the code explicitly uses for pairing. [Foundation ADR](https://github.com/Rfaering/Asrai/blob/4dd0b97cf8204d91afaac4aae7a3890b05d085c2/docs/decisions/0001-foundation.md#L5-L18) · [Workflow ADR](https://github.com/Rfaering/Asrai/blob/4dd0b97cf8204d91afaac4aae7a3890b05d085c2/docs/decisions/0002-github-workflow.md#L5-L13) · [Scene pairing](https://github.com/Rfaering/Asrai/blob/4dd0b97cf8204d91afaac4aae7a3890b05d085c2/src/layout.mjs#L210-L228)

## Changes after the audit

### Reverse and offset handoffs · 2026-12-14

[PR #91](https://github.com/Rfaering/Asrai/pull/91) implements the first part of the [review loop specification](https://github.com/Rfaering/Asrai/blob/bdd0ee272cff42cce48a081f4c8211fc4274a9be/specs/animation-review-loop.md). Only [animation](https://github.com/Rfaering/Asrai/blob/bdd0ee272cff42cce48a081f4c8211fc4274a9be/src/animation.mjs) changes in the engine. The [passing checks](https://github.com/Rfaering/Asrai/actions/runs/49335467914) cover the feature and accepted regressions. Bent movement, node deactivation and route highlights remain specified.

### Review loop specification · 2026-12-13

[PR #90](https://github.com/Rfaering/Asrai/pull/90) adds 19 authored cases for straight and bent handoffs, node deactivation and route highlights. The [evaluator](https://github.com/Rfaering/Asrai/blob/eed71dac78c96a112144c45101822fe173686843/evaluation/lib/frame-motion.mjs) measures actual path geometry and paint against those expectations. The [explorer](https://github.com/Rfaering/Asrai/blob/eed71dac78c96a112144c45101822fe173686843/docs/reviews/interactive/review.mjs) shows the expected marker and route. The [passing checks](https://github.com/Rfaering/Asrai/actions/runs/49152299154) used controlled drawings for the new cases. The engine and website did not change.

### Editing a homepage example · 2026-12-13

[PR #84](https://github.com/Rfaering/Asrai/pull/84) adds a [local editor](https://github.com/Rfaering/Asrai/blob/cff8cf669c247e97e8545d39bb85c19c56a44aef/website/site/editor.mjs) to the website. Drafts and diagnostics stay in the browser. [Playback](https://github.com/Rfaering/Asrai/blob/cff8cf669c247e97e8545d39bb85c19c56a44aef/website/site/playback.mjs) keeps the example’s time window and uses the existing [release pin](https://github.com/Rfaering/Asrai/blob/cff8cf669c247e97e8545d39bb85c19c56a44aef/website/engine.json). The engine protocol, evaluator and factory workflow are unchanged.

### Playback on the homepage and in the explorer · 2026-12-13

[PR #82](https://github.com/Rfaering/Asrai/pull/82) pinned the homepage to FC020. Its two authored examples have separate time windows. [PR #83](https://github.com/Rfaering/Asrai/pull/83) added explorer playback and bounded previews between checked samples. Both changes leave product source and the accepted list unchanged. [Homepage playback](https://github.com/Rfaering/Asrai/blob/4329abdb32589aaeec4efeb034a65bd06bed92d3/website/site/playback.mjs) · [Explorer controls](https://github.com/Rfaering/Asrai/blob/4329abdb32589aaeec4efeb034a65bd06bed92d3/docs/reviews/interactive/review.mjs) · [Shared engine](https://github.com/Rfaering/Asrai/blob/4329abdb32589aaeec4efeb034a65bd06bed92d3/evaluation/engine.mjs) · [Merged checks](https://github.com/Rfaering/Asrai/actions/runs/49124759720) · [Website deployment](https://github.com/Rfaering/Asrai/actions/runs/49124921498)

### Planning before setup · 2026-12-12

[PR #80](https://github.com/Rfaering/Asrai/pull/80) added a [read-only planner](https://github.com/Rfaering/Asrai/blob/85c5c19fee1ab4b7f31158dfc42ab4a50dcb8b27/factory/plan.mjs). The orchestrator checks live issues for readiness and uses [checks by scope](https://github.com/Rfaering/Asrai/blob/85c5c19fee1ab4b7f31158dfc42ab4a50dcb8b27/docs/github-workflow.md#named-issues). Engine work still requires trusted selection. [Checks on merged main](https://github.com/Rfaering/Asrai/actions/runs/48960590526)

### Three entry points · 2026-12-12

[PR #78](https://github.com/Rfaering/Asrai/pull/78) put the three [workflow stages](https://github.com/Rfaering/Asrai/wiki/Factory-Workflow) in the repository. An empty engine queue now clears stale task data. Each PR records architecture impact, and the orchestrator checks for merged changes since the last published review. [Stage definitions](https://github.com/Rfaering/Asrai/blob/c3934e80203eb8d68c5306c3628f7efd20a5ba15/factory/workflow.json#L1-L20) · [Selection](https://github.com/Rfaering/Asrai/blob/c3934e80203eb8d68c5306c3628f7efd20a5ba15/factory/cli.mjs#L11-L26) · [Checks on merged main](https://github.com/Rfaering/Asrai/actions/runs/48958053823)

### Timed transitions and handoffs · 2026-12-12

[FC019](https://github.com/Rfaering/Asrai/pull/73) added eased node transitions. [FC020](https://github.com/Rfaering/Asrai/pull/76) added sequential handoffs. At 3,600 ms in the composed storyboard, the Issue check is fully drawn while the marker is 15.625% of the way from Review to Merged. That one frame crosses three boundaries.

1. [Animation](https://github.com/Rfaering/Asrai/wiki/Architecture-Animation) checks the route and samples the timeline. [Rendering](https://github.com/Rfaering/Asrai/wiki/Architecture-Rendering) turns progress into paint, strokes and a marker. [Frame call](https://github.com/Rfaering/Asrai/blob/4dd0b97cf8204d91afaac4aae7a3890b05d085c2/src/index.mjs#L23-L30)
2. [Browser inspection](https://github.com/Rfaering/Asrai/wiki/Architecture-Reference-Tools) measures the SVG. The [evaluator](https://github.com/Rfaering/Asrai/wiki/Architecture-Evaluator) compares those measurements with the authored sample. [Motion comparisons](https://github.com/Rfaering/Asrai/blob/4dd0b97cf8204d91afaac4aae7a3890b05d085c2/evaluation/lib/frame-motion.mjs#L9-L53)
3. The [explorer](https://github.com/Rfaering/Asrai/wiki/Architecture-Test-Explorer) displays the same verdict alongside the expected motion. [3,600 ms example](https://github.com/Rfaering/Asrai/blob/4dd0b97cf8204d91afaac4aae7a3890b05d085c2/docs/reviews/interactive/verify-frames.mjs#L94-L98)

**Verification at [4dd0b97](https://github.com/Rfaering/Asrai/actions/runs/48868249307).** On Windows with Node 24.13.1, the foundation check, all 79 root tests, reference verification, seven reference tests and the explorer checks passed. All 20 capabilities were accepted and the queue was empty. Running `npm run evaluate -- --capability FC020 --candidate <separate checkout> --output artifacts/architecture-audit` from clean main against identical product source passed **213 of 213** checks. The local report recorded source digest `7f09a6a0128701446497376d604824c1fac4600122b83d2dee06bba96d86403f` and contract digest `7058f393625261b2c99dd4cc37b7f97a456b118b210b096576f9c51cb10f9861`.

### Homepage · 2026-12-08

At publication on 2026-12-08, `origin/main` had advanced to [`f23c038`](https://github.com/Rfaering/Asrai/commit/f23c03856a7b36c191dff68d44b8ecc2c2228e8c). That revision adds the homepage as a new browser consumer of `execute(request)`. It exports the pinned FC018 engine into the static build, schedules playback itself and relies on SVG metadata and active paint. The website CI workflow also enters the sealed acceptance manifest. The nine assessments and test results remain pinned to `978299b`. The website is outside that baseline and has no score in this review. [Revision comparison](https://github.com/Rfaering/Asrai/compare/978299b0b07a90cb9db244a827b2689bd00f8a4d...f23c03856a7b36c191dff68d44b8ecc2c2228e8c) · [Website engine interface](https://github.com/Rfaering/Asrai/blob/f23c03856a7b36c191dff68d44b8ecc2c2228e8c/website/README.md#L17-L30) · [Acceptance manifest](https://github.com/Rfaering/Asrai/blob/f23c03856a7b36c191dff68d44b8ecc2c2228e8c/specs/acceptance-manifest.json#L9-L16)

## Module assessments

| Boundary | Clarity | Depth | Isolation | Testability |
| --- | ---: | ---: | ---: | ---: |
| [Engine and process adapter](https://github.com/Rfaering/Asrai/wiki/Architecture-Engine-Adapter) | 4 | 2 | 3 | 4 |
| [Parser and canonical model](https://github.com/Rfaering/Asrai/wiki/Architecture-Parser-and-Model) | 3 | 4 | 3 | 3 |
| [Layout and scene](https://github.com/Rfaering/Asrai/wiki/Architecture-Layout) | 3 | 4 | 2 | 2 |
| [SVG rendering](https://github.com/Rfaering/Asrai/wiki/Architecture-Rendering) | 2 | 4 | 2 | 2 |
| [Animation parsing and sampling](https://github.com/Rfaering/Asrai/wiki/Architecture-Animation) | 3 | 3 | 2 | 2 |
| [Shared evaluator](https://github.com/Rfaering/Asrai/wiki/Architecture-Evaluator) | 3 | 4 | 3 | 4 |
| [Reference tools and browser inspection](https://github.com/Rfaering/Asrai/wiki/Architecture-Reference-Tools) | 3 | 4 | 3 | 3 |
| [Factory](https://github.com/Rfaering/Asrai/wiki/Architecture-Factory) | 3 | 3 | 3 | 4 |
| [Test explorer and capture](https://github.com/Rfaering/Asrai/wiki/Architecture-Test-Explorer) | 3 | 3 | 2 | 3 |

Use the highest supported anchor per criterion. Record unknowns where the evidence cannot establish a score. A deliberately thin adapter can earn a low depth score and still be the right design.

| Criterion | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| Interface clarity | Callers discover behavior through internals | Inputs and outputs are identifiable and important preconditions are implicit | Main contract is explicit and some internal assumptions remain | Caller-facing inputs, outputs, errors and key invariants are explicit and exercised |
| Depth | Mostly forwards calls | Hides transport or sequencing | Hides substantive decisions and callers still perform part of the work | A small interface hides a cohesive set of substantial decisions |
| Change isolation | Routine changes spread across owners | A common representation or policy change reaches several adjacent boundaries | Most changes stay local and named couplings remain | Implementation can change behind the interface with focused regression checks |
| Independent testability | Behavior needs the whole system and uncontrolled inputs | Existing coverage mainly exercises the larger pipeline | Controlled inputs exercise the boundary directly or in a focused harness | Both normal behavior and major failures are exercised at the boundary with controlled inputs |

## Findings and priorities

1. **Make model-to-scene identity explicit.** Renderer and animation rely on positional correspondence. Parallel edges make an endpoint-only join ambiguous. Start by specifying and testing the occurrence join with direct layout and render fixtures. Frame eligibility also depends on the route shape. [Layout output](https://github.com/Rfaering/Asrai/blob/4dd0b97cf8204d91afaac4aae7a3890b05d085c2/src/layout.mjs#L210-L229) · [Renderer join](https://github.com/Rfaering/Asrai/blob/4dd0b97cf8204d91afaac4aae7a3890b05d085c2/src/render.mjs#L114-L121) · [Frame eligibility](https://github.com/Rfaering/Asrai/blob/4dd0b97cf8204d91afaac4aae7a3890b05d085c2/src/animation.mjs#L170-L195)
2. **Resolved in FC020 · Give frame resolution one owner.** The dispatcher calls `validateMovementRoutes` before sampling. The animation module now checks straight routes and handoff geometry and reports the source location of any rejection. [Dispatch](https://github.com/Rfaering/Asrai/blob/4dd0b97cf8204d91afaac4aae7a3890b05d085c2/src/index.mjs#L23-L30) · [Route checks](https://github.com/Rfaering/Asrai/blob/4dd0b97cf8204d91afaac4aae7a3890b05d085c2/src/animation.mjs#L170-L195)
3. **Keep one verdict engine as the explorer grows.** Define the case and sample result shape at the evaluator boundary. Confirm batch and explorer parity, including a failed and an unavailable case, when changing presentation or capture. [Evaluator outcomes](https://github.com/Rfaering/Asrai/blob/4dd0b97cf8204d91afaac4aae7a3890b05d085c2/evaluation/engine.mjs#L169-L192) · [Explorer frame adaptation](https://github.com/Rfaering/Asrai/blob/4dd0b97cf8204d91afaac4aae7a3890b05d085c2/docs/reviews/interactive/preview.mjs#L64-L90) · [Existing parity test](https://github.com/Rfaering/Asrai/blob/4dd0b97cf8204d91afaac4aae7a3890b05d085c2/docs/reviews/interactive/verify.mjs#L91-L112)

## Verification at the original audit revision

- Windows, Node 24.13.1 and npm 11.10.0. The dependency install and foundation check passed, with 71 of 71 root tests passing. All 18 capabilities were accepted. `factory:next` returned exit 1 with “No ready capability,” its documented empty-queue branch in code. [Test entry point](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/factory/test.mjs) · [Accepted IDs](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/specs/accepted.json) · [Selector exit behavior](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/factory/cli.mjs#L7-L16)
- A clean checkout ran `npm run evaluate -- --capability FC018 --candidate <separate checkout> --output artifacts/architecture-audit` against the same source revision. It passed **138 of 138** checks, including accepted regressions. The local report recorded candidate digest `c8880d5407180baac8295808c44c8a58ccb98e9036d6e949ca9aa43daf27c2c4` and contract digest `3dabc29b1cfafae388150933e7da15d5df77e53aabde3a68a23ba7eebe084f2c`. [Runner and report contract](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/evaluation/run.mjs#L27-L71)
- On the preceding commit [5353f0b](https://github.com/Rfaering/Asrai/commit/5353f0bb831f2e282ccc581ad2bba411492efc10), reference verification passed all 44 authored flowchart cases with Mermaid 11.17.2, Playwright 1.65.1 and Chromium 159.0.8154.6. All six reference tests passed. The explorer verifier passed its desktop, mobile, live update, trusted-input, shared-verdict and timestamp-capture checks. The audited revision adds only the website brief, with identical browser test and acceptance inputs. [Pinned reference](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/reference/package.json) · [Explorer verification](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/docs/reviews/interactive/README.md#L34-L44)

See [Factory Workflow](https://github.com/Rfaering/Asrai/wiki/Factory-Workflow) and [how the wiki stays current](https://github.com/Rfaering/Asrai/wiki/Refresh-the-Architecture-and-Workflow).
