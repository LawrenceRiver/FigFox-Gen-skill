# V4 workflow and stage contracts

Read [the drawing insights](v4-insights.md) for the judgment behind each visual decision. This workflow follows the demonstrated interaction rather than carrying over every older constraint. A new scientific-figure request without a narrower stage uses the complete route through editable SVG: contribution/reuse analysis, dedicated image–framework composition design, initial text-free generation, conversion, annotation, final imagination, conversion and scoped final cleanup. Initial and final imagination are distinct planned stages, not error-triggered retries. A single candidate is the current source; no generic approval gate is needed to continue the already requested complete route. Explicit user source selection or stage limits override this default. Do not recreate earlier research or force the full sequence onto a request for an existing artifact.

## Method and scientific abstraction

Find the sections that actually define the method; do not assume the paper has a section literally called Methodology. Extract the source passage before explaining it. Explain in ordinary language for a general-domain reviewer, preserving fixed technical terms and the input → operation → output dependencies. Identify the contribution, then select the largest meaningful named region that still makes that contribution visible. Expand contribution-bearing internals; keep mature supporting components coarse.

Separate **component type**, **task role**, and **data**. For example, a “Designer VLM” may be a VLM assigned a design role, not a new architecture. Search relevant top-conference papers for established components and drawing conventions. A venue label alone is not evidence that a decorative construction has scientific value. Do not force all blocks to the same number of internal operators: match their scientific granularity.

For a blind paper exercise, do not inspect the target architecture figure or its caption, including copies found on the web. Identify the target region from PDF object bounds and caption metadata without rendering it; remove the figure and caption, not the entire page. Preserve the original PDF separately. If the target was already seen, disclose that and do not claim blindness. This condition does not prohibit textual verification of the model's real architecture.

## Peer figures, canvas and logic

Find actual same-track peer figures whose detail level matches the intended overview. Published diagrams may be PNG, PDF vectors or SVG; retain the real source and format. An SVG containing photographs alongside native diagram elements is different from one raster wrapped in SVG. No requirement to retrieve an SVG for every peer.

Measure the **figure canvas**, excluding unrelated screenshot/browser chrome. Record width/height and bounds of the peer-ratio interval; choose a canvas inside it. Do not hard-code the Qwen exercise's dimensions, aspect ratio or component counts for other papers. Compare representative frame W/H, token size, net gaps, arrow widths and arrowhead sizes. Normalize measurements by a named visual unit, such as token width, before reusing them.

Mermaid encodes the supported dependencies first. Its automatic renderer does not guarantee the chosen image canvas ratio. Serial means output feeds the next component; parallel means branches have no serial dependency. A shared input, later assembly, concatenation and addition are distinct relations. Aligning two objects creates no scientific edge.

## Representation choices before the first draft

This is a dedicated design step before PNG1, not a permission to add pictures later. First classify the method's contribution-bearing parts and reused components. Before choosing images or composing the figure, infer the authors' intended visual emphasis from the permitted prose: stated problem and contributions, mechanism explanations, explicit design rationale and relevant ablation discussion. Name the primary focus, any secondary focus and supporting context; explain which source passages support that judgment and how certain it is. This is a reasoned inference about author emphasis, not a claim to know private intent or a substitute for establishing novelty. In a blind reconstruction, the hidden figure/caption and previous runs cannot supply this judgment.

Translate that inference into concrete composition decisions: which region to enlarge or show in a close-up, which internal relationships or image details to expose, and which supporting regions to compress. Give related parts prominence as a meaningful group when that explains the featured mechanism. Do not allocate equal area to all modules by default or equate parameter count, architectural complexity or attractive imagery with importance. When evidence is weak or shared across contributions, record a provisional emphasis or coherent group rather than inventing a dominant component. Do not hard-code a particular component, component count or paper-specific example into this judgment.

Then design how images and framework together explain the method. **Text-free means no lettering, not no imagery**: the first generated draft already contains the planned scene images and image–geometry constructions.

Produce a compact region plan before composition or the image prompt. Cover input, output, contribution-bearing intermediate processes, reused modules, and any acquisition/experimental process needed to understand the method. For each applicable region specify:

| Region / scientific role | Contribution or reused component; author-emphasis evidence and confidence | Visual priority; enlargement/close-up and detail allocation | Representation and depicted content | Image role/source or generation brief | Native geometry, connections and region replaced |
|---|---|---|---|---|---|

A region may be a whole model block, geometric/data construction, realistic image example, or image–geometry hybrid. The plan names concrete visual content and how it conveys the operation, rather than listing permitted media. It is part of normal autonomous execution and needs no approval pause. If the method has no image-bearing quantities, say so briefly and choose meaningful geometry; do not force photographs into every task.

Let the contribution determine detail. Architecture-led contributions merit expanded model internals. A process, representation or geometric contribution may be better explained through successive scene images, crops, correspondences, camera frusta, point positions and trajectories. A borrowed/pretrained supporting model normally stays one named block with relevant inputs/outputs, without enumerating its layers or familiar attention/MLP internals. Expand a classic reused mechanism only when the paper specifically features that mechanism and its detail explains the contribution. Preserve dependencies through this abstraction.

Where the represented input, output or intermediate state is a real-world scene, plan an appropriate realistic image example at generation time rather than defaulting to empty frames or token grids. For a street-scene method this can be a generated street view; for vegetation segmentation, a realistic grass/shrub scene paired with an illustrative mask; for 3D reconstruction, a scene or textured reconstruction with surrounding camera poses, scan paths and viewing geometry. Keep related stages visually consistent so the change is understandable. These examples are choices, not a fixed scene template. A suitable user-provided, available sourced, or generated illustrative image can fill the planned region. Record it as an illustrative example rather than a paper input or measured result. Reserve a placeholder for a specifically required unavailable asset. In a blind reconstruction, use a different appropriate example and keep the target framework hidden.

Images can replace the corresponding input/output/process boxes and become the visual structure of the explanation; do not require every image to sit inside an extra generic module frame. Image–geometry hybrids (数形结合) are encouraged when they explain the science: an illustrative moving object can carry editable point markers, motion curves, time indicators and camera geometry. Match the overlays to the supported method and keep them distinguishable from the image. Give generation room to imagine a coherent whole-process scene or sequence within these scientific constraints; neither every region being a box nor every region containing a picture is a requirement.

## Initial visual and pre-generation thumbnail

The initial image is text-free: chosen scene examples, image–geometry hybrids, actual logical connections and data constructions carry the explanation. Use matching shapes for matching component types. Avoid generic brains, gears and gratuitous illustrations. Keep example imagery distinct from paper evidence in the working record; do not invent experimental results. Working-document source/status notes stay outside the text-free generated draft.

Plan alignment, centering, grouping, equal distances and equal divisions where feasible. Let the middle feel full and the outline taper rather than forcing a filled rectangle; a rounded overall mass is a composition principle, not permission to alter topology or draw an enclosing oval. Preserve whitespace as separation.

**Before each requested image call**, inspect a text-free coarse plan at a very small resolution (180 × 150 is an example, adjusted to the chosen ratio). The reader should still sense the main transmission, branches and output. Typography and micro-detail cannot rescue an unreadable silhouette. Revise this plan if necessary. This is a planning action; never shrink the generated image into a new acceptance test or use it to trigger retries.

Generate once for this stage. Retain the actual prompt and reference identities without requiring a large schema package. Do not claim that every prompt constraint was satisfied just because it was included.

## SVG conversion

The final product is editable SVG. PNGs remain intermediate image-model outputs/previews; do not stop a complete V4 run at PNG or add another image-generation stage after the selected image has been converted.

Use the user's selected image, not the latest image by default. Direct conversion preserves visible objects, counts, labels and connections; it is not scientific correction. Produce native text, shapes, grouped data and editable paths. Photo and illustrative image regions remain independent SVG `<image>` elements; crop/extract the selected region, embed it, and use `clipPath` or masking where needed. Rebuild surrounding or overlaid arrows, geometry and labels as native editable elements; use the clean underlying image where available, and avoid baking duplicate arrow/label remnants into the image crop. Do not replace a selected scene image with a blank frame or approximate it with token grids merely to make everything vector. Raster image texture is compatible with an editable hybrid SVG.

Typeset mathematical indices during conversion: source spellings such as `t_src`, `t_tgt`, `t_cam` and `x_i^2` become true subscripts/superscripts, with no visible `_`, `^` or LaTeX commands. For example, use editable `t<tspan baseline-shift="sub" font-size="70%">src</tspan>` and restore the baseline for following characters. Do not depend on incomplete Unicode subscript alphabets. This is semantic typography normalization, not a change in variable identity or permission to redesign the selected image. Apply it to formulas as well as standalone labels; literal filenames/code identifiers retain their actual spelling. Check the rendered baseline, size and legibility as part of the ordinary conversion render, without adding an acceptance/regeneration stage. Preserve any original SVG before editing; do not silently overwrite an earlier chosen version with a later candidate.

Basic XML/resource checks and a render for delivery are allowed. They are not a visual acceptance gate, independent review, or evidence of scientific correctness. If the user says “no acceptance, directly convert,” finish the conversion without another image call, thumbnail test or forced repair. A standalone FigFox reconstruction skill may help if installed, but its optional audit/repair stages do not override the user's narrower request; V4 remains usable without it.

## SVG annotation

This is a separate diagnostic artifact, not an edited deliverable. Keep the unannotated SVG unchanged. Add black module/region names to identify each block or unframed image–geometry region; use stable callout targets so the proposal can be understood without guessing which line or object is meant.

| Category | Annotation and evidence |
|---|---|
| 1. Spacing | Red circles around problematic gaps/crowding; compare frame, arrow and spacing proportions with peers. |
| 2. Scientific geometry and quantities | Check native geometry, model names, count semantics and omitted repetitions against paper prose and released code/config. Distinguish literal quantities from schematic sequence samples; reconcile conflicting versions rather than inventing counts. |
| 3. Names and granularity | Black labels on frames or unframed regions; distinguish model type, role and intermediate representation. Propose concise standard names. |
| 4. Alignment and balance | Mark feasible common centers/edges, equal divisions, spacing and symmetry across main objects and contribution regions. Do not create scientific symmetry that the method lacks. |
| 5. Arrow logic | Trace source, destination, direction, split, join and feedback. Distinguish grouping/concatenation from mathematical addition and next-step recurrence from a combinational cycle. Suggest simpler valid routes. |
| 6. Colour | Inspect a complete genuine paper figure in the intended colour families. Let Director choose adjacency, emphasis and whitespace rather than independent HEX swaps. |
| 7. Illustrations | Check whether each region should be an example image, geometric construction, hybrid or whole module. Propose appropriate illustrative images for useful scene explanations; reserve placeholders for specifically missing assets. Do not present illustrative examples or another paper's results as our measurements. |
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
