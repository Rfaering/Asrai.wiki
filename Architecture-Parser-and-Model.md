**Cylinder nodes · [88e45e2](https://github.com/Rfaering/Asrai/commit/88e45e2f5f9db76f4a9f9a5193f232587e390e42)**

The [parser](https://github.com/Rfaering/Asrai/blob/88e45e2f5f9db76f4a9f9a5193f232587e390e42/src/flowchart.mjs) reads `A[(Orders)]` as one node with ID A, label Orders and shape `cylinder`. A later bare reference to A keeps the label and shape. Omitting the closing parenthesis in `A[(Orders]` gives a [syntax diagnostic](https://github.com/Rfaering/Asrai/blob/88e45e2f5f9db76f4a9f9a5193f232587e390e42/docs/reviews/FC028/cylinder-invalid-validate.png).

**Circular nodes · [149b55f](https://github.com/Rfaering/Asrai/commit/149b55fe78824642d45eb98adfb306519dbd387b)**

The [parser](https://github.com/Rfaering/Asrai/blob/149b55fe78824642d45eb98adfb306519dbd387b/src/flowchart.mjs) reads `A((Stop))` as one node with ID A, label Stop and shape `circle`. Single parentheses still mean rounded corners. A missing second closing parenthesis produces a [syntax diagnostic](https://github.com/Rfaering/Asrai/blob/149b55fe78824642d45eb98adfb306519dbd387b/tests/flowchart-validation.test.mjs).

**Thick links · [283d80c](https://github.com/Rfaering/Asrai/commit/283d80cb08fc7bd3e9f63435443291151f879ec1)**

The [parser](https://github.com/Rfaering/Asrai/blob/283d80cb08fc7bd3e9f63435443291151f879ec1/src/flowchart.mjs) records `stroke: "thick"` for both `A ==> B` and `A === B`. Only the first sets `directed` to true. Both require a target. [Inline labels on thick arrows](https://github.com/Rfaering/Asrai/issues/124) remain pending.

**Dotted links · [d14f439](https://github.com/Rfaering/Asrai/commit/d14f439135d8ee71b387650e1854bd383dd5546d)**

The [parser](https://github.com/Rfaering/Asrai/blob/d14f439135d8ee71b387650e1854bd383dd5546d/src/flowchart.mjs) records an optional `stroke: "dotted"` for `A -.-> B` and `A -.- B`. The existing `directed` flag distinguishes the arrow from the open link. Solid links keep their previous representation. Dotted labels remain outside FC025. [Parsing examples](https://github.com/Rfaering/Asrai/blob/d14f439135d8ee71b387650e1854bd383dd5546d/tests/flowchart-parsing.test.mjs)

**[Merged contracts and tooling · a38e947](https://github.com/Rfaering/Asrai/blob/a38e947669ecdb187394d0097a7028ba87dadb07/specs/protocol.md)**

The new contracts distinguish ordered flowchart data from a visible projection and define ordered category and value pairs for XY001. Both await implementation.

[Architecture index](https://github.com/Rfaering/Asrai/wiki/Architecture) · Audited [978299b](https://github.com/Rfaering/Asrai/commit/978299b0b07a90cb9db244a827b2689bd00f8a4d)

## Interface and ownership

`parseFlowchartDocument(source)` returns a canonical graph and a separate palette, or the shared one-based rejection shape. The graph contains direction, unique nodes, ordered edge occurrences and optional nested subgroups with direct membership. The parser normalizes TD to TB, handles quoted text and statement boundaries, folds implicit and explicit declarations into one node, and resolves deepest compatible group membership. `parseFlowchart` projects the graph and `validateFlowchart` projects acceptance. Both use the same document parser. [Model contract](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/specs/protocol.md#L19-L38) · [Palette and diagnostics](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/flowchart.mjs#L12-L81) · [Normalization and projections](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/flowchart.mjs#L218-L332)

The dispatcher and animated-document parser call this boundary. Layout uses the graph, while the renderer receives the graph and palette separately. Grammar recognition, model normalization and membership validation share the document parser. Animation rewrites its header and uses the parser's diagnostic constructor. This reuses rules but couples animated input to both the accepted static header form and its source-location conventions. [Static call site](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/index.mjs#L35-L44) · [Animated call site](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/animation.mjs#L1-L27) · [Graph construction](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/flowchart.mjs#L250-L317)

| Criterion | Score | Evidence |
| --- | ---: | --- |
| Interface clarity | 3 | The graph and error envelope are specified. The internal document return, especially the palette projection, is described operationally across code and the palette specification. [Protocol](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/specs/protocol.md#L17-L38) · [Palette contract](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/specs/flowchart-core.md#L50-L61) · [Document result](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/flowchart.mjs#L307-L332) |
| Depth | 4 | One source-to-document operation hides scanning, chained links, redeclarations and ancestry resolution. [Statement scanner](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/flowchart.mjs#L83-L126) · [Chain construction](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/flowchart.mjs#L176-L216) · [Membership](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/flowchart.mjs#L275-L317) |
| Change isolation | 3 | Palette paint stays out of graph semantics and layout. Header rewriting and diagnostic ownership still cross the animation boundary. [Palette invariance test](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/tests/flowchart-palette.test.mjs#L13-L51) · [Animated parsing](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/animation.mjs#L15-L25) |
| Independent testability | 3 | Direct public parse and validate requests exercise parser behavior without layout or the browser. The developer tests reach the internal document result through `execute`. [Parse dispatch](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/index.mjs#L8-L16) · [Parsing cases](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/tests/flowchart-parsing.test.mjs#L108-L194) |

**Open question.** The audit establishes coverage for the specified dialect. Coverage of unlisted Mermaid grammar and worst-case nesting or source size remains unknown. [Scope and resource limits](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/specs/flowchart-core.md#L5-L20) · [Evidence scope](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/specs/flowchart-core.md#L73-L77)

**Opportunity.** Document the internal model and diagnostic invariants at their producer. Add focused document-level cases when working on grammar or diagnostics, especially where static and animated coordinates meet. Keep syntax recognition and semantic folding together until an independently useful seam emerges. [Current producer](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/flowchart.mjs#L218-L245) · [Animation handoff](https://github.com/Rfaering/Asrai/blob/978299b0b07a90cb9db244a827b2689bd00f8a4d/src/animation.mjs#L15-L25)
