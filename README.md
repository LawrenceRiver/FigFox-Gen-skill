# FigFox-Gen-skill · V4

Create scientific methodology figures through a modular Creative Director, editable SVG and explicit annotation handoffs. **Current version: 4.0.0.**

[中文](README_ZH.md) · [Active skill](SKILL.md) · [V4 workflow](references/v4-workflow.md) · [Creative Director modules](references/v4-director.md) · [Version guide](references/versions.md)

## Workflow

```text
Methodology → plain-language method / contribution / recognised modules
  → comparable peer figures + measured canvas interval
  → Mermaid logic + text-free visual planning
  → Creative Director + tiny-view planning BEFORE generation → initial image (PNG1)
  → selected-image editable SVG → nine-category annotation overlay
  → annotation sheet + original framework → Director / requested final image
  → selected-image SVG → scoped symbols / colours / confirmed mixed-corner repair
```

A new figure request uses the complete V4 route through editable SVG by default; a stage-specific request enters and stops at that stage. The default final deliverable is editable SVG; generated PNGs are intermediate images/previews. Continue from the requested stage. Annotation proposes changes; it does not apply them. The user can choose the first image and go straight to SVG. No after-generation thumbnail acceptance, automatic image repairs, or regeneration loop.

- **Scientific abstraction:** explain the method for a general-domain reviewer, retain professional terms, distinguish actual model types from assigned roles and data. Expand the contribution selectively.
- **Reference-led composition:** inspect same-track diagrams at comparable detail; choose an aspect ratio between measured peer figures. Use familiar dependencies, alignment, equal divisions and a full visual middle. Peer drawings do not define our scientific topology.
- **Creative Director modules:** colour/whitespace, geometry/flow, symbols and type/stroke calibration are callable capabilities, not extra numbered stages. Font weight and frame/arrow widths follow one real reference, within its normalized min/max range and with a modestly narrowed, consistent hierarchy.
- **Parallel reads, serial decisions:** independent reference searches and reviews of one immutable SVG can run concurrently. One integrator resolves findings; all shared SVG edits and dependent stages are serial.
- **Nine-category annotation:** spacing, scientific geometry/counts, names, alignment, arrow logic, colour, image placeholders, repeated layers, and typography/linework. Use red spacing circles, black module labels and different category-frame colours.
- **Narrow final repair:** remove unnecessary symbols and settle colour without redesign. Repair only confirmed arrows mixing rounded and hard turns; preserve endpoints and already compliant arrows.

A paper PDF does not automatically authorize viewing its target framework. In a requested blind exercise, hide the target figure and caption while preserving surrounding text. Consult source prose/config/code for quantities without exposing that figure.

## Install and use

```bash
npx skills@latest add LawrenceRiver/FigFox-Gen-skill --skill FigFox-Gen-skill
```

Add `-a codex` to select Codex, or `-g` for user-wide installation. Invoke `$FigFox-Gen-skill`. Existing installations need an explicit update; preserve local customizations before replacing files. The V4 instructions can be used directly with the host's image generator, file tools and SVG renderer; the older Python compiler is not a prerequisite.

Examples of scope:

- “Create a text-free methodology framework from these passages.”
- “Only annotate this SVG; do not modify it.”
- “Use this annotation sheet and original framework to imagine the final figure.”
- “The first image is fine; convert it directly to editable SVG, no acceptance.”
- “Only check symbols and colours; modify those when I ask.”

## Historical versions and assets

V1–V3 remain available in published history. [V3 v3.1.0](https://github.com/LawrenceRiver/FigFox-Gen-skill/tree/v3.1.0) and [its archived instructions](references/v3-skill.md) describe the previous SVG-reference / PNG delivery workflow. The existing [V3 examples](examples/v3.1/README.md) retain their original provenance; they are not V4 outputs.

The installed legacy pack contains **exactly 30 complete**, indexed FigureBench development images and a palette library; **ordinary users do not download FigureBench**. It is available as reference material, not a mandatory V4 image-retrieval step. [Attributions](assets/figurebench-references/index.json). Dataset membership does not establish permission to republish third-party images.

`scripts/figure_workflow.py` and its schemas retain their historical behavior for explicit legacy replay. Do not use them to impose the old Contexts1–3, fixed-word, SVG-only-peer or geometry-preflight requirements on V4. See [accepted/discarded decisions](references/v4-decisions.md).

## Explicit research-poster branch

Only an explicit scientific/research-poster request uses [the bundled poster skill](skills/posfox-gen/SKILL.md). Its PNG-only workflow is unchanged; supplying a PDF or poster-shaped reference does not switch ordinary figure tasks into that branch.

## Maintainer checks

```bash
python scripts/check_installation.py
python -m unittest discover -s tests -q
```

These check packaging and the retained tools; they do not certify a generated figure or activate a visual acceptance loop. Behavioral checks of V4 are recorded in [the validation note](references/v4-validation.md).
