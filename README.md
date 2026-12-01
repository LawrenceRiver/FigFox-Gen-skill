# FigFox-Gen-skill

An agent skill for turning research methodology into scientific figures with editable SVG text, shapes, geometry and connections, alongside embedded scene imagery where useful.

[中文](README_ZH.md) · [Skill instructions](SKILL.md) · [Workflow](references/v4-workflow.md) · [Drawing judgments](references/v4-insights.md) · [Creative Director](references/v4-director.md)

## How it works

1. Read the methodology and infer which parts the authors want readers to notice, with evidence from the prose. Distinguish those priorities from independently established novelty.
2. Design the image–framework composition before generating: give important regions room and detail, keep reused supporting models whole, and choose concrete images, geometry or blocks for inputs, outputs and intermediate processes. Images can replace diagram regions and combine with editable geometric overlays.
3. Plan the scientific dependencies and layout, then generate a text-free first draft that already includes the chosen imagery.
4. Convert the draft to native SVG, annotate it, and use the annotation sheet with the original image for the planned final generation. Convert that result to SVG and finish scoped local edits.

Mathematical indices are typeset as real subscripts and superscripts. Scene images can be embedded as independent cropped elements; arrows, geometry and labels remain editable. Illustrative examples are distinguished from measured paper results. Blind reconstruction keeps the target framework and its caption hidden.

A complete new-figure request follows the full workflow. Requests limited to annotation, conversion of a selected image, or particular local edits end at that scope. Small-layout inspection happens before generation; there is no automatic post-generation acceptance or retry loop.

## Install and use

```bash
npx skills@latest add LawrenceRiver/FigFox-Gen-skill --skill FigFox-Gen-skill
```

Invoke `$FigFox-Gen-skill` with methodology text or a paper and the figure you need. Installation follows the current instructions on `main`; this skill is maintained directly in Git without numbered GitHub Releases.

The [palette library](references/palette-library.json) supports initial exploration. The self-contained [poster branch](skills/posfox-gen/SKILL.md) is used only for explicit research-poster requests. Older implementations remain available through [Git history](references/versions.md).
