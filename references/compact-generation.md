> Historical V3 reference. Use only for explicit legacy replay; V4 defaults are in [v4-workflow.md](v4-workflow.md).

# Active SVG-reference handoff

New-run rules and schemas are in [svg-reference-workflow.md](svg-reference-workflow.md). They take precedence over the legacy library/orthogonal-only details below. Never run palette-library selection for a new SVG task.

# V2 compact generation handoff

Use this default route for new tasks. Complete the same evidence artifacts, then write `input/generation-plan.json` after Context2 is resolved. For active SVG-reference runs the Creative Director receives source-grounded content and complete reference traits before final geometry exists; it creates the plan. Prompt1 consumes its checked plan. The checklist-before-Director route below is retained for legacy replay. New runs require a V2 plan with exact grid and route geometry. Legacy compilation remains available for archived replay only; use the separately named V1 skill for intentional legacy generation.

## Circuit and retrieval stop conditions

1. Read Methodology and inspect about two same-category peer figures. In one response, ground common input/output, topology, intermediate-view and comparison needs in the actual Methodology. Record peer finest/shared detail levels and the real innovation focuses. This is the stable needs anchor, not a long paper-summary stage.
2. From that list, concurrently find useful icon/illustration constructions, extract explicitly liked main-reference traits, and match the approved palette. Do not retrieve an image per component. C/reverse-C and ordinary arrow routing are creative-layout knowledge, not another search task.
3. Each branch returns selected source/crop IDs, observed construction and unresolved need IDs. Reuse valid inspected sources/crops; stop at effective coverage. Archive rejected candidates/search transcripts instead of forwarding them. FigureBench and FigFoxBench are distinct sources.
4. Join into one need-to-drawing correspondence table. Creative Director and palette work settle a coherent system; native ordinary geometry needs no additional survey once its observed treatment is settled. Plan placement, hierarchy and continuous arrow paths together, then lock the packet.
5. Compile and generate one layout/PNG1 for this run. If selected direct-content assets are being used, keep their declared slots clean and use the optional [direct-inset placement](direct-visual-insets.md) to place the actual collected files into the inspected layout; this yields final PNG1 without another generation call. Validate replay/provenance, then inspect actual pixels. A requested new comparison or explicit connector edit is recorded separately, retaining the previous image. No automatic review/search/repair loop.

Log actual cache hits, batch starts/ends, joins and model stage times. Cached reruns are not evidence of a measured cold-search speedup. The skill schedules the calling Harness; it does not ship a network crawler or promise tool concurrency where dependencies require a join.

## Generation plan

The complete JSON has these fields (replace the two-component example with the actual complete Context2 graph):

```json
{
  "format": "figfox-generation-plan-v2",
  "routing_geometry": {
    "canvas": [600, 240], "columns": [[20, 220], [380, 580]],
    "rows": [[20, 220]], "slots": {"input": [0,0,1,1], "output": [0,1,1,1]}
  },
  "scientific_summary": "Input is encoded into Output under fixed model parameters.",
  "invariants": ["Model parameters remain fixed."],
  "layout": "Landscape; Input left, Output right, with room for labels.",
  "typography": "Arial, consistent dark text; necessary short notes Arial Italic.",
  "placements": [
    {"component_id": "input", "placement": "left"},
    {"component_id": "output", "placement": "right"}
  ],
  "routes": [
    {"source_id": "input", "target_id": "output", "label": "encodes",
     "source_port": "east", "target_port": "west", "via": "direct arrow",
     "route_kind": "mainline", "points": [[220,120],[380,120]]}
  ],
  "local_visuals": [
    {"target_component_id": "input", "meaning": "source document",
     "construction": "Native folded-page outline with PDF text, no branded logo.",
     "basis": "Rectangle, polygon, lettering; document input in Methodology."}
  ]
}
```

Exactly one placement per actual component; every Context2 relationship is routed once with the same endpoints and scientific label. No invented edge or silent omission. Ports must name the actual node/container border. Evidence edges into a planner must have independent arrowheads; outer return ends at the actual harness, not a nearby input. Repeated thumbnails are insets, not duplicated pipeline nodes. A container can represent a component directly. The validator checks the declared graph and cannot verify drawn arrowheads.

The Harness writes `scientific_summary` and `invariants` from the Methodology and checks them against source excerpts before compilation. Keep assumptions, acceptance inequalities, fixed/trainable status, data isolation and named choices explicit; do not discard these as retrieval detail. The compiler preserves all exact component labels, treatments and relationships; it cannot detect a misleading human/model-authored summary.

For each useful miniature, name its target, scientific meaning, construction and basis. Examples: PDF page glyph for document input; tiny before/after schematic artifact snapshots for iterative refinement; ordered event marks for execution traces; rubric cells for fixed evaluation; a ruled log for persistent memory. Use real targeted construction crops when needed; after an observed construction is selected, native editor primitives need no further paper search. Do not skip actual reference inspection merely because a generic icon can be drawn easily. Keep microviews readable and coherent with the main style. Do not turn schematic snapshots into fabricated results or add arbitrary particles. `local_visuals` may be empty when the science has no useful inset.

## What the image model receives

- Concise scientific meaning and invariants, one overall framework description.
- One component/placement/treatment listing and one source-port → target-port route listing.
- Semantic miniatures and explicit typography specification.
- One global style reference, then scoped local references with actual pixel dimensions/aspect context and their borrow/change contracts. Keep labels, frames, arrows and font treatment coherent.
- The approved palette, final creative construction choices and concise drawing checks.

Full Methodology, research summaries, discarded candidates, provenance rationale and repeated coverage explanations stay in run artifacts. A SHA256 fingerprint binds them to the compiled prompt for deterministic replay; it does not certify scientific truth. Prompt1 stops above 24,000 characters with a clear error instead of silently truncating science or submitting an oversized request. Shorten redundant planning prose if necessary.

```sh
python scripts/figure_workflow.py build-creative-director-prompt --run RUN
# One real ideation pass, save creative-director/brief.json.
python scripts/figure_workflow.py build-prompt1 --run RUN
# One image call using prompt-1/prompt.md and every actual manifest attachment.
python scripts/figure_workflow.py validate-run --run RUN
```

The existing permission/provenance contracts still apply. Main/reference scope is independent of permission to redistribute reference bitmaps; keep user and unresolved images local.

## Creative Director: rectangular overview, then routes

Before detailing modules, select one rectangular organizing rule: equal-width stage columns, equal-height parallel bands or balanced bilateral groups. State it in layout and the Creative Director brief; use integer-cell spans for genuine innovation detail. Keep the complete outer silhouette, peer region sizes, margins and gutters regular. Do not invent scientific symmetry or merge unrelated edges into one bus.

Arrows should be easy for a person to reproduce in an editor. Align endpoints on shared axes, use consistent stroke/arrowhead sizes, and re-trace shafts after text and icons are placed. Plan object placement and connection clearance together: prefer a straight mainline, move modules to remove avoidable intersections, and only then lock ports/routes. Keep short local branches; use a consistent few right-angle bends within the exact V2 route geometry when necessary. A long perimeter return is appropriate for an actual outer loop. Do not accept a maze of detours just because coordinates were chosen early. Revise the plan and recompile the Director prompt before generation if the proposed placement forces such a maze.

Every shaft is continuous from its real source border to its target arrowhead. No empty-space starts, isolated arrowheads, suddenly disappearing lines or broken segments hidden behind text. Put relation labels beside the line. Avoid crossings; an unavoidable crossing uses a visibly continuous bridge, never an unexplained erased gap or an ambiguous junction. Inspect each source-to-target route against these rules, not merely the presence of endpoint names in the JSON. These requirements are sent to both Creative Director and generator.


## Select references for generation, retain research locally

An optional `attached_reference_paths` list in the generation plan selects the model-visible images from the already validated attachment candidates. Keep the approved global/detail style references and any required new Creative Director construction evidence; unselected secondary FigureBench/domain geometry evidence stays in the audit artifacts. Unknown paths, duplicate paths, or dropping an approved style reference are errors. Without this list all mapped attachments remain attached. Selection is deliberate, not automatic image-count truncation. For a user-requested two-reference design, prefer a coherent global/font reference plus a construction reference whose actual pixels answer the difficult visual concept.

Use the source list in [redesign-reference-pair.json](redesign-reference-pair.json) as inspected leads, not a universal template. Recheck visual fit for the current Methodology. NoWait and Paper2Poster are this trial's complementary pair; own content replaces original tokens, paper screenshots, logos and mascots. Preserve meaningful visual miniatures rather than filling every method node with a generic icon. The image model receives only selected images and compact contracts; full paper/source inspection remains local.

## The anchor and detail hierarchy (current route)

Do one peer/Methodology synthesis before borrowing: about two actually inspected same-category figures, with source-specific observations of input/output, topology/intermediates, comparisons, and their finest/shared detail levels. Retain a visual need only when the Methodology needs that convention. Context1 records this once; copy its concise selected entries into `visual_needs` rather than asking for another summary. Then icons/illustrations, liked main-reference traits, and palette matching can proceed independently. Ordinary C/reverse-C routing is creative-layout knowledge, not an extra retrieval stage. New checklist runs accept two inspected scholarly sources; legacy runs keep their original minimum.

```json
{
  "visual_needs": [
    {"id":"v-input", "need":"source document view",
     "methodology_evidence":"The method consumes a PDF document.",
     "peer_evidence":"Inspected source A Fig1 and source B Fig2 show real input-page anatomy."}
  ],
  "local_visuals": [
    {"need_id":"v-input", "target_component_id":"input", "meaning":"paper input",
     "basis":"Observed staggered-page construction in source A Fig1",
     "construction":"Draw our own paper-page anatomy with its real input type."}
  ],
  "detail_hierarchy": {
    "peer_depth_observation":"A expands its novel local operation; B keeps the unchanged model whole.",
    "innovation_focuses":[{"claim":"Source-supported new mechanism", "component_ids":["output"],
                           "draw_to":"The actual operation and its visible intermediate/result"}],
    "common_depth":"All supporting stages remain at input/whole-model/output level.",
    "keep_whole":["input"]
  }
}
```

Defined visual-need IDs must each have a drawing correspondence; unknown or uncovered IDs fail compilation. This is coverage of needed visual concepts, not an image-search obligation per component. The generated packet contains one compact correspondence table. `detail_hierarchy` sends innovation focus, finest visible unit and common supporting depth to both Creative Director and image model; known component IDs are checked. Older archived plans without these fields remain readable.

Use a fast contribution test: (1) what new mechanism does the source actually claim? (2) what is the finest visible unit in the inspected peers? (3) at that unit, what must be drawn to explain our contribution? (4) which supporting parts should stay at a common coarser level? Usually one or two contribution themes, but do not manufacture or suppress claims to hit a count. A familiar model is a whole block unless model internals are the innovation. At the same supporting level, avoid arbitrary uneven expansion. Scientific relationships remain complete even when internal detail is collapsed. The compiler validates IDs and coverage, not whether an innovation claim is true; verify claims against Methodology.


## Reader-facing labels, notation and alignment

Before compiling, apply [text and symbol economy](text-and-symbol-economy.md). Framework/harness figures aim for about 100 English words or fewer and never exceed 160, including headings and every repeated prose label; essential mathematical symbols are inventoried separately. If 100 communicates the science, do not use 160. The Director brief records `visible_text`, `visible_word_count` and `visible_symbols` as additional fields, plus `text_budget_reason` for scientifically necessary text above 100. Name objects with precise two- or three-word phrases, explain each idea once beyond its heading, and remove arrow narration or granular category lists already covered by a short stage summary. Prioritize the framework innovation. Remove generic checks/exclamation/status badges unless each has a necessary scientific meaning. Reference typography and construction do not require copying reference verbosity or decoration. Planning counts and file validation do not guarantee pixel compliance.

`display_labels` optionally maps existing component IDs to concise scientific captions. Internal IDs and original Context2 labels remain intact for provenance; both Creative Director and the generator receive the display captions. Unknown targets and empty captions are errors. Example for FigFox:

```json
{
  "display_labels": {
    "draft": "SVG Draft S₀",
    "inspect": "Visual Inspection",
    "plan": "Repair Planning",
    "execute": "Native Editing",
    "verify": "Visual Check",
    "output": "Editable SVG S₁"
  }
}
```

Use “SVG Reconstruction” as a stage heading when it describes the actual operation. Do not turn these examples into a fixed taxonomy. G1/G2 are internal phase aliases in this workflow; use ordinary scientific terms on the image. Preserve genuine scientific model names if a term is actually a named contribution. A short caption must preserve meaning, not rename the method arbitrarily.

Typeset H with a true subscript t, and J with a subscript train; H_t/J_train are input notation, not literal image lettering. Raw code, filenames and stable SVG IDs remain unchanged internally. Visible labels and illustrative code have no underscore exception: use approved typeset aliases such as p₃₂₄, or a meaningful short scientific caption. Put short necessary mathematical conditions in readable type. Avoid prose-heavy explanations and routine captions on every connector. Optical alignment includes baselines, repeated-element centers, shared edges, margins and spacing; do not use tiny gray notes to make an overcrowded layout fit.

## Colour examples are not a default theme

Purple/blue/orange in previous examples illustrates analogous bases and a controlled emphasis. It does not require those hues on later figures. New intake leaves `palette_id` to be selected from the approved library after matching the actual reference. Do not carry the previous run's palette merely because it compiled. Evaluate each figure independently; similar colours may still be appropriate, and forced variety is unnecessary. Only explicit user colour constraints lock exact hues. Once chosen, palette validation continues to keep that run coherent.


## Strict visible notation and complete-frame layout

Creative Director checks every intended visible string, including transaction fields, object labels and code illustrations. It returns `notation_map` in `creative-director/brief.json`; the plan may also define it. Example: `{"p_324":"p₃₂₄", "t_56":"t₅₆", "g_12":"g₁₂", "H_t":"Hₜ"}`. These are source-to-display pairs, not edits to actual SVG IDs or executable files. For terms whose subscripts cannot be expressed accurately in Unicode, choose an explicit scientifically faithful display caption rather than inventing a glyph or merely deleting the underscore.

Prompt1 merges the plan/Director mappings, rejects conflicting aliases and display values containing underscores, typesets mapped tokens in labels and illustrative code, and preflights remaining underscore forms in image-facing prose. Attachment paths and declared internal routing/schema keys remain internal metadata; they are not labels to draw. Actual source records are preserved for replay. This text preflight cannot prove correct pixels: inspect the generated image and do not accept any visible underscore as successful compliance.

Plan one bounded canvas and row/column grid, including the output, before placing individual views. Sibling blocks align horizontally or vertically; common baselines, edges, sizes and gutters give a regular overall silhouette. Novel mechanisms can span more cells. When the final Visual Check → Editable SVG chain does not fit, simplify earlier content or redistribute it inside the existing frame. Do not append another protruding row merely to accommodate an unplanned output. Default stage headings are concise scientific terms without added step numbers.


## V2 grid and route preflight

New runs use `format: "figfox-generation-plan-v2"`; V1 plans remain readable only for archived replay. Both prompt builders validate V2 geometry before issuing an image packet. Failed geometry requires layout revision, never fallback to V1.

`routing_geometry` uses canvas pixels. `canvas: [width,height]`, `margin` (default 20) and `clearance` (default 8) bound all objects. `columns` and `rows` are sorted nonoverlapping `[start,end]` tracks with consistent gutters within each axis. `slots` maps every exact Context2 component ID to zero-based `[row,column,row_span,column_span]`; no occupied cells may overlap. Innovation groups may span cells. The compiler derives `node_boxes` as `[x,y,width,height]`; the image packet uses these exact boxes instead of loose placement prose.

Each existing route retains its scientific endpoints/label and port names (`north`, `east`, `south`, `west`), adding `route_kind` (`mainline`, `branch`, `reference`, `feedback`) and `points: [[x,y],...]`. Each path must touch the correct object boundaries, stay orthogonal and continuous, avoid node interiors and preserve clearance from other nodes. Redundant forward-collinear points collapse. Bend limits are 1/2/2/4 respectively; a clear direct path cannot become a detour. Independent edges cannot merge at a shared target landing. A common initial stem is allowed only for the same source.

Avoid crossings by moving modules. A scientifically unavoidable crossing requires an entry in `routing_geometry.crossings`: `{ "routes": [zeroBasedRouteA,zeroBasedRouteB], "point": [x,y], "treatment": "bridge", "reason": "source-grounded reason" }`. `distinct_ink` is also supported; no more than one crossing per route. Records must match actual intersections; duplicate/stale declarations fail. This describes a treatment to draw, not permission for a disconnected shaft.

An optional visible `caption` requires `caption_box: [x,y,width,height]`, clear of every node, other caption and shaft. The long scientific route `label` is meaning for the model, not a demand to print an explanation on each arrow. Geometry is macro-layout planning; do not fabricate numerical values or expand ordinary model internals to populate it.

The validated packet includes exact canvas, boxes, points and crossing treatments. It is a planning check, not a pixel guarantee or automatic router. Inspect PNG1 at full size: continuous shafts, attached arrowheads, consistent frame alignment and readable notation must still hold. Preserve an imperfect result as a preview rather than marking it accepted.


## Fill hierarchy, canonical model drawings and arrow style

Resolve these choices within the existing parallel construction/style work and the same Creative Director pass. They do not justify a separate survey, style-sheet image or extra model call. Reuse inspected/cached source figures; retrieve again only for an explicitly missing relevant construction.

- Fill highlights important scientific content, representations or mechanisms. Titles default to bold black/dark or theme-coloured text on the normal background, with no automatic coloured header bar or white-on-colour tab. Explicit author/reference exceptions must be deliberate.
- When the Methodology actually names an established model, borrow its source-checked recognizable architectural grammar at the correct detail level. A compact familiar model glyph can sit inside a larger mechanism. Do not substitute arbitrary mirrored polygons or expose every unchanged layer just to fill a panel.
- Arrow style is a reference trait: shaft character, width, head/body proportion, corners and palette role. Coherent heavy hand-drawn shafts or filled/rounded arrows can suit the design. Exact route points constrain centerlines and scientific endpoints; they do not prescribe thin black ink. Reserve clearance for the selected width and keep proportions consistent within each role and scale.
