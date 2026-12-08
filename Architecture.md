Independent module assessment of [`origin/main` at `978299b0b07a90cb9db244a827b2689bd00f8a4d`](https://github.com/Rfaering/Asrai/commit/978299b0b07a90cb9db244a827b2689bd00f8a4d) on 2026-12-07. The assessment covers the source pipeline, acceptance tooling and live review surfaces present at that revision. Scores are architectural judgments. The recorded test results measure the specified behavior.

## Dependency direction

```text
Caller → execute
Acceptance and explorer → candidate subprocess → adapter → execute

execute → static parser → canonical model + palette
execute → animation parser → static parser
execute → layout(model) → scene
execute → sample events and route → frame state
execute → renderer(model, scene, palette, optional frame state) → SVG

Factory merge gate → evaluator runner → shared evaluation engine → browser inspection
Explorer preview → shared evaluation engine
Explorer capture → factory evidence plan + passing report + preview
Reference verifier → pinned Mermaid observations in Chromium
```

Arrows show calls and data flow. Within product code, the dispatcher composes the stages. Layout and rendering have no imports, and animation uses the static parser. The trusted base owns acceptance. The candidate supplies the adapter and its source tree through the process boundary. The import check enforces the major repository layers for recognized literal imports. [Product composition](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/index.mjs#L1-L48) · [Animation import](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/animation.mjs#L1-L25) · [Dependency check](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/factory/dependencies.mjs#L3-L25) · [Evaluation ownership](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/docs/evaluation.md#L3-L23)

ADR 0001 gives the documented reasons for plain graph and scene contracts, a pinned browser and trusted evaluation. ADR 0002 explains issue intent, PR evidence and owner-controlled acceptance. The scores below assess the current implementation. The review found no recorded rationale in those ADRs for the positional scene join, which the code explicitly uses for pairing. [Foundation ADR](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/docs/decisions/0001-foundation.md#L5-L18) · [Workflow ADR](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/docs/decisions/0002-github-workflow.md#L5-L13) · [Scene pairing](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/layout.mjs#L210-L228)

## Changes after the audit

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

1. **Make model-to-scene identity explicit.** Renderer and animation rely on positional correspondence. Parallel edges make an endpoint-only join ambiguous. Start by specifying and testing the occurrence join with direct layout and render fixtures. Frame eligibility also depends on the route shape. [Layout output](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/layout.mjs#L210-L229) · [Renderer join](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/render.mjs#L75-L85) · [Frame eligibility](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/index.mjs#L25-L33)
2. **Give frame resolution one owner.** The samplers already hide timing. Keep the current timestamp behavior while moving route eligibility and its diagnostic into a well-defined frame boundary. FC018 is evidence of useful existing isolation. Its product diff touches only the animation module to add the authored-storyboard checks. [Sampling](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/animation.mjs#L55-L103) · [FC018 change](https://github.com/Rfaering/Asrai/commit/5353f0bb831f2e282ccc581ad2bba411492efc10)
3. **Keep one verdict engine as the explorer grows.** Define the case and sample result shape at the evaluator boundary. Confirm batch and explorer parity, including a failed and an unavailable case, when changing presentation or capture. [Evaluator outcomes](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/evaluation/engine.mjs#L147-L189) · [Explorer frame adaptation](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/docs/reviews/interactive/preview.mjs#L61-L78) · [Existing parity test](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/docs/reviews/interactive/verify.mjs#L91-L112)

## Verification at this revision

- Windows, Node 24.13.1 and npm 11.10.0. The dependency install and foundation check passed, with 71 of 71 root tests passing. All 18 capabilities were accepted. `factory:next` returned exit 1 with “No ready capability,” its documented empty-queue branch in code. [Test entry point](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/factory/test.mjs) · [Accepted IDs](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/specs/accepted.json) · [Selector exit behavior](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/factory/cli.mjs#L7-L16)
- A clean checkout ran `npm run evaluate -- --capability FC018 --candidate <separate checkout> --output artifacts/architecture-audit` against the same source revision. It passed **138 of 138** checks, including accepted regressions. The local report recorded candidate digest `c8880d5407180baac8295808c44c8a58ccb98e9036d6e949ca9aa43daf27c2c4` and contract digest `3dabc29b1cfafae388150933e7da15d5df77e53aabde3a68a23ba7eebe084f2c`. [Runner and report contract](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/evaluation/run.mjs#L27-L71)
- On the preceding commit [5353f0b](https://github.com/Rfaering/Asrai/commit/5353f0bb831f2e282ccc581ad2bba411492efc10), reference verification passed all 44 authored flowchart cases with Mermaid 11.17.2, Playwright 1.65.1 and Chromium 159.0.8154.6. All six reference tests passed. The explorer verifier passed its desktop, mobile, live update, trusted-input, shared-verdict and timestamp-capture checks. The audited revision adds only the website brief, with identical browser test and acceptance inputs. [Pinned reference](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/reference/package.json) · [Explorer verification](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/docs/reviews/interactive/README.md#L34-L44)

See the [Factory Workflow](https://github.com/Rfaering/Asrai/wiki/Factory-Workflow) and [manual refresh procedure](https://github.com/Rfaering/Asrai/wiki/Refresh-the-Architecture-and-Workflow).
