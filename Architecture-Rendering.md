**Cylinder nodes · [88e45e2](https://github.com/Rfaering/Asrai/commit/88e45e2f5f9db76f4a9f9a5193f232587e390e42)**

The [SVG renderer](https://github.com/Rfaering/Asrai/blob/88e45e2f5f9db76f4a9f9a5193f232587e390e42/src/render.mjs) groups a closed body path and a full-width ellipse into one shape. In the [attached example](https://github.com/Rfaering/Asrai/blob/88e45e2f5f9db76f4a9f9a5193f232587e390e42/docs/reviews/FC028/cylinder-attached-render.png) the Orders label clears the lid and curved base. The arrow runs from the middle of the right side to rectangle Y. [Instant and timed completion marks](https://github.com/Rfaering/Asrai/blob/88e45e2f5f9db76f4a9f9a5193f232587e390e42/tests/animation.test.mjs) sit inside the lid.

**Circular nodes · [149b55f](https://github.com/Rfaering/Asrai/commit/149b55fe78824642d45eb98adfb306519dbd387b)**

The [SVG renderer](https://github.com/Rfaering/Asrai/blob/149b55fe78824642d45eb98adfb306519dbd387b/src/render.mjs) draws a filled, stroked circle centered in the square layout bounds. It uses half the width as the radius and centers the text. In the [attached example](https://github.com/Rfaering/Asrai/blob/149b55fe78824642d45eb98adfb306519dbd387b/docs/reviews/FC027/circle-attached-render.png) the arrow leaves Stop at the rightmost point and meets the left edge of the ordinary rectangle Y.

**Thick links · [283d80c](https://github.com/Rfaering/Asrai/commit/283d80cb08fc7bd3e9f63435443291151f879ec1)**

The [renderer](https://github.com/Rfaering/Asrai/blob/283d80cb08fc7bd3e9f63435443291151f879ec1/src/render.mjs) paints a solid 3.5-unit stroke on the same layout points as the thin controls. Direction controls the tip. During a highlighted handoff the 2.5-unit accent takes precedence until the finish. See the [mixed paths](https://github.com/Rfaering/Asrai/blob/283d80cb08fc7bd3e9f63435443291151f879ec1/tests/flowchart-render.test.mjs) and [highlight boundaries](https://github.com/Rfaering/Asrai/blob/283d80cb08fc7bd3e9f63435443291151f879ec1/tests/animation.test.mjs).

**Dotted links · [d14f439](https://github.com/Rfaering/Asrai/commit/d14f439135d8ee71b387650e1854bd383dd5546d)**

The [SVG renderer](https://github.com/Rfaering/Asrai/blob/d14f439135d8ee71b387650e1854bd383dd5546d/src/render.mjs) reads the edge stroke from the model and adds `stroke-dasharray="2 3"` to dotted paths. Direction still controls the arrowhead. Both styles use the same layout points. [Mixed link test](https://github.com/Rfaering/Asrai/blob/d14f439135d8ee71b387650e1854bd383dd5546d/tests/flowchart-render.test.mjs)

**[Merged contracts and tooling · a38e947](https://github.com/Rfaering/Asrai/blob/a38e947669ecdb187394d0097a7028ba87dadb07/specs/flowchart-extensions.md)**

New acceptance examples inspect strokes, tips and projected groups in visible SVG. XY001 adds bar geometry relative to zero. Product rendering remains unchanged.

[Architecture index](https://github.com/Rfaering/Asrai/wiki/Architecture) · Audited [978299b](https://github.com/Rfaering/Asrai/commit/978299b0b07a90cb9db244a827b2689bd00f8a4d)

## Update for [49f061b](https://github.com/Rfaering/Asrai/commit/49f061b6b64e6bb0de11e5b299b9e1c7c077b36c) · 2026-12-16

The [guide preview](https://github.com/Rfaering/Asrai/blob/49f061b6b64e6bb0de11e5b299b9e1c7c077b36c/website/site/preview-tools.mjs) assigns each SVG marker a local ID and rewrites each edge’s reference to the corresponding marker. In the edited parcel example, the route to Home can turn green while the Locker arrow stays gray. The [homepage palette](https://github.com/Rfaering/Asrai/blob/49f061b6b64e6bb0de11e5b299b9e1c7c077b36c/website/site/style.css) brightens amber and green on the dark canvas for the line, arrowhead and ball together. The [browser checks](https://github.com/Rfaering/Asrai/blob/49f061b6b64e6bb0de11e5b299b9e1c7c077b36c/website/browser-tools.mjs) follow each edge’s marker reference and check the computed colors.

## Update for [ee28250](https://github.com/Rfaering/Asrai/commit/ee282503bd435b80d8d072c6302446fd859d47ff) · 2026-12-16

For FC024 the [SVG renderer](https://github.com/Rfaering/Asrai/blob/ee282503bd435b80d8d072c6302446fd859d47ff/src/render.mjs) draws the selected edge with a 2.5-unit stroke and a separate local arrowhead definition. The visible ball shares the accent. Other edges retain their original paint and marker references. Inline consumers that rename SVG IDs need to preserve each edge’s own marker reference. The scene and public response stay unchanged. [Green approval path](https://github.com/Rfaering/Asrai/blob/ee282503bd435b80d8d072c6302446fd859d47ff/docs/reviews/FC024/frame-authored-review-loop-7270ms-renderFrame.png) · [Regression tests](https://github.com/Rfaering/Asrai/blob/ee282503bd435b80d8d072c6302446fd859d47ff/tests/animation.test.mjs)

## Update for [4dd0b97](https://github.com/Rfaering/Asrai/commit/4dd0b97cf8204d91afaac4aae7a3890b05d085c2) · 2026-12-12

Animation supplies eased progress. The renderer turns it into fill and stroke values and a partially drawn completion check. For a handoff, the sampler supplies both the center and radius of the circle. The renderer draws that circle after the nodes, so it remains visible at the ports. [Paint and checks](https://github.com/Rfaering/Asrai/blob/4dd0b97cf8204d91afaac4aae7a3890b05d085c2/src/render.mjs#L26-L85) · [Marker and paint order](https://github.com/Rfaering/Asrai/blob/4dd0b97cf8204d91afaac4aae7a3890b05d085c2/src/render.mjs#L127-L142)

## Interface and ownership

*The assessment and scores below describe the original audit at 978299b.*

`renderFlowchart(model, scene, overrides, options)` returns an SVG string. The options carry a node-state map and an optional marker point. The module imports nothing. It owns XML text serialization, safe static SVG construction for parser-produced data, layering, palette defaults and overrides, accessible title and image role, labels, arrows and frame decorations. The dispatcher supplies consistent model and scene data, then returns the SVG alongside the scene. The trusted inspector measures drawn SVG independently. [Renderer](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/render.mjs#L1-L72) · [Assembly](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/render.mjs#L75-L104) · [Call sites](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/index.mjs#L23-L44) · [Inspection](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/evaluation/engine.mjs#L17-L49)

The renderer joins model and scene array entries by index. IDs and paint interpolate into attributes using upstream validation, while text has its own XML handling. Label sizing estimates width from UTF-16 length. Edge-label placement assumes an orthogonal middle segment. The public source entry point supplies these preconditions. [Serialization and placement](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/render.mjs#L13-L72) · [Positional join](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/render.mjs#L75-L90) · [Parser palette and IDs](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/flowchart.mjs#L1-L19)

| Criterion | Score | Evidence |
| --- | ---: | --- |
| Interface clarity | 2 | The SVG output contract is explicit. Internal argument pairing, prevalidated values and frame options are learned from call sites and implementation. [SVG contract](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/specs/protocol.md#L48-L52) · [Assembly](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/render.mjs#L75-L104) |
| Depth | 4 | One function hides the static SVG vocabulary, shape and text construction, palette, markers and decorations. [Shape and text functions](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/render.mjs#L13-L72) · [Assembly](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/render.mjs#L75-L104) |
| Change isolation | 2 | Changes to array order, route assumptions or parser guarantees can change drawing behavior without changing the function signature. [Routing and order assumptions](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/render.mjs#L49-L85) · [Layout output](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/layout.mjs#L210-L229) |
| Independent testability | 2 | A direct call is possible with a consistent model and scene. Renderer developer tests go through `execute`. Inspector tests separately supply SVG to verify the measurement boundary. [Developer render tests](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/tests/flowchart-render.test.mjs#L1-L65) · [Inspector tests](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/reference/tests/svg.test.mjs#L1-L25) |

**Observed seam.** In a local probe, render `flowchart LR\nA -->|directed| B\nA --- B`, then reverse only `scene.edges` before the direct render call. The directed label and arrow move from the route at y=34 to the route at y=46. Endpoint IDs match in both occurrences. This confirms the index precondition for alternate scene producers. [Renderer join](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/render.mjs#L67-L85) · [Layout ordering](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/layout.mjs#L210-L229)

**Open question and opportunity.** Dense-label readability and portability across host fonts are unmeasured here. First make the occurrence join and validated-input contract explicit, then use a hand-built scene to test mixed open and directed parallel routes. [Label heuristic](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/render.mjs#L20-L22) · [Host font limit](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/docs/decisions/0001-foundation.md#L7-L11)
