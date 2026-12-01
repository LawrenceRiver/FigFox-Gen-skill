# Versions and installation

`main` provides **V4 (4.0.0)**. It uses a modular Creative Director, pre-generation-only tiny-view planning, editable SVG, annotation-as-proposal, and selected-image conversion. See [V4 workflow](v4-workflow.md), [Director modules](v4-director.md), and [accepted/discarded decisions](v4-decisions.md).

| Version | Source | Scope |
|---|---|---|
| V4 | `main` | Current default; same `FigFox-Gen-skill` invocation, user-directed stages |
| V3 | `v3.1.0` | Historical SVG-reference workflow; [archived entry](v3-skill.md) |
| V2 | `v2.1.0` | Historical visual planning workflow |
| V1 | `v1.0.0` | Original `figfox-gen-v1` workflow |

Earlier published tags/commits are not rewritten. Old examples retain their actual version identities.

```bash
# Current V4
npx skills@latest add LawrenceRiver/FigFox-Gen-skill --skill FigFox-Gen-skill

# Historical V3
npx skills@latest add https://github.com/LawrenceRiver/FigFox-Gen-skill/tree/v3.1.0 --skill FigFox-Gen-skill
```

V2–V4 share the same skill name; install the intended version before invoking it. Add `-a codex` or `-g` as needed. Repository updates do not automatically replace local installations; preserve local customizations before updating.

## Migration

V4 uses direct assistant orchestration. `scripts/figure_workflow.py`, `scientific_figure_workflow/`, their schemas and tests keep the V1–V3 replay behavior; they are not a V4 execution engine. V4 runs do not require the historical `svg-reference-v1` policy, Contexts1–3, SVG-only peer references, fixed word limits, or route-preflight artifacts.

For explicit V3 replay, read [the archived V3 instructions](v3-skill.md) and [its schemas](svg-reference-workflow.md). The poster branch is unchanged and requires positive explicit poster intent.
