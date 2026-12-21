
**[Merged contracts and tooling · a38e947](https://github.com/Rfaering/Asrai/blob/a38e947669ecdb187394d0097a7028ba87dadb07/specs/protocol.md)**

The specification extends the existing JSON operations with optional flowchart fields and an XY variant. Both await feature acceptance. The adapter process is unchanged.

[Architecture index](https://github.com/Rfaering/Asrai/wiki/Architecture) · Audited [978299b](https://github.com/Rfaering/Asrai/commit/978299b0b07a90cb9db244a827b2689bd00f8a4d)

## Update for [4dd0b97](https://github.com/Rfaering/Asrai/commit/4dd0b97cf8204d91afaac4aae7a3890b05d085c2) · 2026-12-12

The frame branch lays out the graph once, asks animation to validate all routes and returns any diagnostic before sampling. The dispatcher no longer counts route points or chooses a diagnostic location. The JSON boundary stays the same. [Frame dispatch](https://github.com/Rfaering/Asrai/blob/4dd0b97cf8204d91afaac4aae7a3890b05d085c2/src/index.mjs#L17-L30) · [Route diagnostics](https://github.com/Rfaering/Asrai/blob/4dd0b97cf8204d91afaac4aae7a3890b05d085c2/src/animation.mjs#L181-L195)

## Interface and ownership

*The assessment and scores below describe the original audit at 978299b.*

The Node adapter accepts one UTF-8 JSON request on stdin. It delegates to the in-process API `execute(request)` and serializes one response to stdout on success. A decode or dispatch error goes to stderr with exit code 2. `execute` dispatches protocol v1 requests for `validate`, `parse`, `layout`, `render` and `renderFrame`. Results carry diagnostics, a model, a scene, or a scene and SVG. Diagram rejection is a normal result with `accepted: false`. An invalid source type or frame timestamp throws. Unknown operations and protocol versions return the unimplemented response. [Protocol](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/specs/protocol.md#L1-L39) · [Frame request](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/specs/protocol.md#L56-L64) · [Adapter](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/adapter.mjs#L1-L12) · [Dispatch](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/index.mjs#L6-L48)

Dependency direction runs from the candidate process runner to the adapter by JSON, then to `execute` and its product stages by imports. The harness owns fresh processes and runtime limits. The main leak is frame-specific orchestration in `execute`. It resolves a scene edge by model index and produces the diagnostic for a route with bends. Static and frame requests compose their stages in separate branches. [Process caller](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/evaluation/lib/process.mjs#L31-L64) · [Static and frame branches](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/index.mjs#L17-L44)

| Criterion | Score | Evidence |
| --- | ---: | --- |
| Interface clarity | 4 | The documented envelope, operation results and frame input are explicit. Tests distinguish diagram rejection and invalid requests and exercise dispatch by version. [Dispatch tests](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/tests/flowchart-validation.test.mjs#L94-L106) · [Frame input tests](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/tests/animation.test.mjs#L110-L139) |
| Depth | 2 | The façade hides transport and sequencing. The substantive graph, layout and drawing work lives in delegates. [Adapter](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/adapter.mjs#L1-L12) · [Dispatch](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/index.mjs#L17-L44) |
| Change isolation | 3 | UTF-8 handling and response framing are adapter-local. Marker route eligibility crosses layout, frame semantics and dispatch. [Adapter](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/adapter.mjs#L3-L11) · [Frame branch](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/index.mjs#L23-L33) |
| Independent testability | 4 | Tests spawn the real adapter with chunked input and repeat it across fresh processes. Controlled child adapters cover process limits and malformed transport on the harness side. [Adapter tests](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/tests/adapter.test.mjs#L11-L62) · [Process tests](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/evaluation/tests/process.test.mjs#L9-L15) |

**Open question.** The protocol calls this the initial factory seam. The longer-term public API and compatibility obligations remain undecided. [Protocol boundary](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/specs/protocol.md#L48-L64) · [Foundation ADR](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/docs/decisions/0001-foundation.md#L7-L12)

**Opportunity.** After making route identity explicit, move the straight-route check into frame resolution and retain the adapter subprocess tests. Check that the façade no longer knows the route point count or diagnostic position. [Current knowledge in dispatch](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/index.mjs#L23-L33)
