---
name: FigFox-Gen-skill
description: Use when creating scientific methodology or architecture figures from method text, developing figure layouts with scholarly references, or continuing a FigFox figure through SVG annotation, image generation and editable delivery. Explicit research-poster requests use the bundled poster branch.
metadata:
  short-description: V4 methodology-to-figure with modular Creative Director
---

# FigFox-Gen-skill · V4

Follow the user's current stage and selected artifact. A later correction replaces the earlier choice; it does not restart the whole workflow. The Creative Director owns visual decisions through callable modules, not extra mandatory stages.

## Artifact and scope

**Default final deliverable: editable SVG.** Generated PNGs are intermediate images/previews, not the final product. Deliver the chosen native SVG directly; include a PNG preview or research/run bundle only when useful or requested, not as another acceptance gate.

- Explicit scientific/research-poster requests use [the poster branch](skills/posfox-gen/SKILL.md). A PDF or poster-shaped reference alone does not request a poster.
- Ordinary paper figures use V4 below. “Only annotate” means an overlay, not repairs. “Use the first image; directly convert to SVG” means convert that image and stop. “Only symbols and colours” limits edits to those attributes.
- One generated image per requested generation stage. No automatic retry, post-generation thumbnail acceptance, arrow correction, or regeneration loop. Do not delay a selected-image SVG conversion with visual acceptance tests. Basic file validity and requested rendering do not authorize repairs.

## Drawing judgments

Read [the drawing insights](references/v4-insights.md) once when planning a new figure; apply only relevant sections to a narrow edit. These are operational judgments, not an optional archive: reader order differs from prose order, abstraction differs from role naming, visual alignment differs from scientific dependency, and matching colour families differs from copying a palette. Reference roles and measurement-based proportions guide actual Director decisions.

## Workflow

An unqualified new scientific-figure request uses the complete V4 route below, ending with editable SVG: initial text-free image → native SVG → annotation sheet → annotation-informed final image → native SVG → scoped final cleanup. These are two distinct planned generation stages, not retries. With a single candidate, use it as the current source without an approval pause; a user-selected candidate always overrides it. A stage-specific request enters and ends at that stage.

Read [the V4 workflow](references/v4-workflow.md) for the current stage, handoff and safe parallelism; read only the applicable section.

1. **Lock the method.** Identify and extract the actual methodology passages. Explain them for a general-domain reviewer while retaining established technical terms and basic logic. Identify the contribution and the coarsest useful unit that still explains it. For a blind reconstruction exercise, keep the target framework figure and its caption hidden; redact only their regions, preserving surrounding text.
2. **Ground the modules and references.** Separate actual model types, assigned roles and data representations; replace invented module names with supported, recognised components. Find same-track peer figures with comparable detail. Inspect their geometry, connections, box proportions and spacing; choose a canvas ratio between measured peer ratios. Never borrow their scientific topology.
3. **Sketch the logic and composition.** Use Mermaid for serial, parallel, branching, joining and feedback dependencies. Plan a text-free first image with meaningful blocks, tokens and input representations. Apply alignment, centering, equal spacing/division, containment and repetition where the science permits. Seek a full visual middle and a gently tapered, possibly irregular flattened-oval mass; do not draw a decorative enclosing ellipse.
4. **Plan at thumbnail scale, then generate.** Creative Director integrates the evidence and calls the relevant [design modules](references/v4-director.md). Before the image call, inspect a very small text-free layout: can the basic transmission be followed without reading? Fix the plan, not a generated image. Then generate the initial image (PNG1). Thumbnail observation belongs **only before generation**.
5. **Convert the selected image to editable SVG.** Text, boxes, tokens and arrows are native SVG elements; genuine input images may remain independent image elements. Preserve the selected image, including visible omissions, unless a correction was requested. Do not wrap the whole raster in SVG. Open Markdown/SVG in the app's side panel when available and requested, rather than launching an external editor.
6. **Annotate the initial SVG in the complete route, or on a standalone annotation request.** Use black module names, red circles for spacing issues and a different coloured annotation frame for each of the nine [review categories](references/v4-workflow.md#svg-annotation). Verify scientific detail and quantities against primary prose/code without exposing a hidden target figure. State findings and proposed changes on an overlay; leave the source unchanged.
7. **Imagine the final image in the complete route, or when separately requested.** Supply the annotation sheet **and** the selected unannotated image to the image model. The sheet is a prompt specification: settle each applicable point through Creative Director decisions. Perform the text-free thumbnail check on the plan before this call, then generate once. Convert the user's selected result directly to SVG, even if it is the first candidate rather than the newest one.
8. **Finish only the requested local edits.** Check symbols for necessity and meaning; simplify labels without losing fixed terms; apply Creative Director colour decisions. In complete-route final cleanup, identify only an arrow mixing rounded turns and unrounded hard corners, then repair only those corners with consistent arcs and centrally symmetric paired curvature. Preserve endpoints, direction, branching and obstacles; leave every already compliant arrow unchanged. A straight shaft joined tangentially to a curve is not a defect.

## Creative Director modules

[Colour and whitespace; type and stroke calibration; geometry and flow; symbols and local repair](references/v4-director.md) are callable modules. In particular, **font weight and border/arrow widths must follow one inspected reference**: compare at a common scale, stay between its thinnest and thickest eligible strokes, preserve the relative hierarchy, and modestly narrow that interval so thin lines do not disappear. This is not a new sequential workflow step.

## Parallel work and historical tools

Parallelise only independent reads/analyses of a fixed shared input; return separate observations to one integrator. Reference searches can run together, and review categories can inspect the same immutable SVG in parallel. Content decisions precede Mermaid; peer measurements precede canvas choice; all references needed for the current stage precede Director integration. Serialize decisions, image calls, annotation composition and all edits to a shared SVG. [Details](references/v4-workflow.md#parallel-work).

V1–V3 implementations and examples are accessible through [historical Git references](references/versions.md), not bundled in V4. No legacy compiler, reference-image pack, test suite or release asset is required to use V4. The small [palette library](references/palette-library.json) remains available for initial exploration. V4 does not require Contexts1–3, a fixed word quota, SVG-only peer images, a single-port rule or a filled rectangle. [Accepted/discarded decisions](references/v4-decisions.md).
