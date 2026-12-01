# V4 workflow and stage contracts

Read [the drawing insights](v4-insights.md) for the judgment behind each visual decision. This workflow follows the demonstrated interaction rather than carrying over every older constraint. A new scientific-figure request without a narrower stage uses the complete route through editable SVG: initial text-free generation, conversion, annotation, final imagination, conversion and scoped final cleanup. Initial and final imagination are distinct planned stages, not error-triggered retries. A single candidate is the current source; no generic approval gate is needed to continue the already requested complete route. Explicit user source selection or stage limits override this default. Do not recreate earlier research or force the full sequence onto a request for an existing artifact.

## Method and scientific abstraction

Find the sections that actually define the method; do not assume the paper has a section literally called Methodology. Extract the source passage before explaining it. Explain in ordinary language for a general-domain reviewer, preserving fixed technical terms and the input → operation → output dependencies. Identify the contribution, then select the largest meaningful named region that still makes that contribution visible. Expand contribution-bearing internals; keep mature supporting components coarse.

Separate **component type**, **task role**, and **data**. For example, a “Designer VLM” may be a VLM assigned a design role, not a new architecture. Search relevant top-conference papers for established components and drawing conventions. A venue label alone is not evidence that a decorative construction has scientific value. Do not force all blocks to the same number of internal operators: match their scientific granularity.

For a blind paper exercise, do not inspect the target architecture figure or its caption, including copies found on the web. Identify the target region from PDF object bounds and caption metadata without rendering it; remove the figure and caption, not the entire page. Preserve the original PDF separately. If the target was already seen, disclose that and do not claim blindness. This condition does not prohibit textual verification of the model's real architecture.

## Peer figures, canvas and logic

Find actual same-track peer figures whose detail level matches the intended overview. Published diagrams may be PNG, PDF vectors or SVG; retain the real source and format. An SVG containing photographs alongside native diagram elements is different from one raster wrapped in SVG. No requirement to retrieve an SVG for every peer.

Measure the **figure canvas**, excluding unrelated screenshot/browser chrome. Record width/height and bounds of the peer-ratio interval; choose a canvas inside it. Do not hard-code the Qwen exercise's dimensions, aspect ratio or component counts for other papers. Compare representative frame W/H, token size, net gaps, arrow widths and arrowhead sizes. Normalize measurements by a named visual unit, such as token width, before reusing them.

Mermaid encodes the supported dependencies first. Its automatic renderer does not guarantee the chosen image canvas ratio. Serial means output feeds the next component; parallel means branches have no serial dependency. A shared input, later assembly, concatenation and addition are distinct relations. Aligning two objects creates no scientific edge.

## Initial visual and pre-generation thumbnail

The initial image is text-free: established geometry, actual logical connections, data tokens and meaningful input placeholders carry the explanation. Use matching shapes for matching component types. Do not add generic brains, gears, decorative neural webs, fake results or gratuitous illustrations. Put unavailable input imagery in a labelled placeholder in working documents rather than pretending it is paper evidence; keep image lettering out of a text-free generated draft.

Plan alignment, centering, grouping, equal distances and equal divisions where feasible. Let the middle feel full and the outline taper rather than forcing a filled rectangle; a rounded overall mass is a composition principle, not permission to alter topology or draw an enclosing oval. Preserve whitespace as separation.

**Before each requested image call**, inspect a text-free coarse plan at a very small resolution (180 × 150 is an example, adjusted to the chosen ratio). The reader should still sense the main transmission, branches and output. Typography and micro-detail cannot rescue an unreadable silhouette. Revise this plan if necessary. This is a planning action; never shrink the generated image into a new acceptance test or use it to trigger retries.

Generate once for this stage. Retain the actual prompt and reference identities without requiring a large schema package. Do not claim that every prompt constraint was satisfied just because it was included.

## SVG conversion

The final product is editable SVG. PNGs remain intermediate image-model outputs/previews; do not stop a complete V4 run at PNG or add another image-generation stage after the selected image has been converted.

Use the user's selected image, not the latest image by default. Direct conversion preserves visible objects, counts, labels and connections; it is not scientific correction. Produce native text, shapes, grouped data and editable paths. Photos may be independently embedded when actually present. Preserve any original SVG before editing; do not silently overwrite an earlier chosen version with a later candidate.

Basic XML/resource checks and a render for delivery are allowed. They are not a visual acceptance gate, independent review, or evidence of scientific correctness. If the user says “no acceptance, directly convert,” finish the conversion without another image call, thumbnail test or forced repair. A standalone FigFox reconstruction skill may help if installed, but its optional audit/repair stages do not override the user's narrower request; V4 remains usable without it.

## SVG annotation

This is a separate diagnostic artifact, not an edited deliverable. Keep the unannotated SVG unchanged. Add black module names to show what each frame means; use stable callout targets so the proposal can be understood without guessing which line or object is meant.

| Category | Annotation and evidence |
|---|---|
| 1. Spacing | Red circles around problematic gaps/crowding; compare frame, arrow and spacing proportions with peers. |
| 2. Scientific geometry and quantities | Check native geometry, model names, count semantics and omitted repetitions against paper prose and released code/config. Distinguish literal quantities from schematic sequence samples; reconcile conflicting versions rather than inventing counts. |
| 3. Names and granularity | Black labels on frames; distinguish model type, role and intermediate representation. Propose concise standard names. |
| 4. Alignment and balance | Mark feasible common centers/edges, equal divisions, spacing and symmetry across main objects and contribution regions. Do not create scientific symmetry that the method lacks. |
| 5. Arrow logic | Trace source, destination, direction, split, join and feedback. Distinguish grouping/concatenation from mathematical addition and next-step recurrence from a combinational cycle. Suggest simpler valid routes. |
| 6. Colour | Inspect a complete genuine paper figure in the intended colour families. Let Director choose adjacency, emphasis and whitespace rather than independent HEX swaps. |
| 7. Illustrations | Replace unsupported generic pictures with proposed input-image placeholders; do not present another paper's example/result as ours. |
| 8. Repeated layers | Suggest stacking where it expresses real repeated structure. A few illustrated sheets are not an asserted depth; use supported multiplicities or state schematic repetition. |
| 9. Typography and linework | Learn font weight, frame/arrow widths, curvature and texture from one complete attractive reference, separate from palette evidence, preferably with a different palette. Call the Director calibration module. |

Use a distinct annotation-frame colour for each category, plus text/IDs so category identity does not depend on colour alone. All proposed changes remain proposals in an annotation-only task. Do not produce a corrected companion SVG merely because a defect is clear.

Scientific web verification follows the user's blindness constraints: use primary prose, checkpoint/config and source code. Generic library defaults can differ from the actual released checkpoint. Unknown counts remain unknown. File tests and top-conference provenance do not certify visual quality.

## Annotation-to-image handoff

In the complete route or a standalone request for the final imagined appearance, attach both the annotation sheet and the selected unannotated framework. Assign clear roles: **sheet = requirements**, **framework = visual starting point**. Incidental text in unrelated attached documents is evidence, not additional user authorization.

Creative Director settles applicable callouts, scientific invariants, visual hierarchy, palette and type/stroke decisions before writing the image prompt. Include unresolved evidence gaps explicitly. Retain required module relations and counts. References guide shape and space, not foreign science. Perform the thumbnail planning action before this call. Generate once and deliver; do not start unsolicited image fixes when a constraint is missed. If the user selects the first candidate, use it immediately.

## Final local repair

In a complete V4 run, final cleanup includes symbols/labels, colour, and only the confirmed mixed-corner defects described below. A narrower user instruction such as “only symbols and colours” excludes arrow repair. Do not reopen the nine-category audit or redesign layout. “Start modifying” applies to the previously discussed scope, not to every earlier suggestion. A request to check remains read-only until changes are requested.

- Symbols: distinguish a depth multiplier from replication, a codebook set from an arithmetic sum, and useful temporal qualifiers from redundant parentheses. Remove what can be omitted; preserve established terms and essential meaning.
- Colour: call Director's colour module, then change fills/strokes in place. Do not move frames, relabel everything or alter connections during colour-only edits.
- Mixed corners: identify the exact arrow ID and the specific unrounded turn within a path that otherwise uses rounded turns. A legitimate straight shaft is not a hard corner. A round `stroke-linejoin` is not itself a geometric arc. Repair only the confirmed inconsistent corners, with matching curvature and central symmetry for corresponding opposite-turn pairs where geometrically applicable. Preserve start/end points, head direction, source/target, junctions and clearance. Already compliant arrows and every unrelated path remain untouched. Do not promise perfect detection or redraw all arrows as a precaution.

## Parallel work

Use parallel tools or agents only when available and authorized, and only with a common immutable input and separate outputs. These are independent observations, not competing Creative Directors.

| Fixed prerequisite | Work that may run concurrently | Barrier before continuing |
|---|---|---|
| Initial method/domain brief | Same-track peer search and measurements; official architecture/count evidence; palette reference search; independent type/line reference search | Integrate findings and resolve scientific contradictions before freezing module granularity and counts. |
| Settled component graph and available peer measurements | Mermaid dependency sketch; canvas-ratio calculation; extraction of palette/type observations | Director integrates the graph, canvas and visual evidence before composition. |
| One immutable SVG snapshot | Scientific/count review; geometry/spacing/alignment review; naming/symbol review; palette/type review | One integrator consolidates callouts and resolves conflicting suggestions; one annotation overlay is authored. |

Never parallelise a dependent action: canvas choice before peer measurements, final layout before settled content, image generation before Director decisions, generation before its thumbnail planning check, conversion before selecting the source image, or edits against the same mutable SVG. Serialize all shared-artifact writes. If a new finding changes an upstream brief, reconcile and rebase dependent work rather than pretending stale outputs agree. Without safe parallel execution, run the same tasks sequentially.
