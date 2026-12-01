# V4 validation record

Date: 2026-12-01. Checks were read-only scenario simulations plus local packaging/tool checks; no scientific image was generated or accepted as part of this skill-development validation.

## Baseline

A fresh agent using the existing installed entry defaulted to mandatory genuine SVG references for every peer, the legacy Context/plan/compiler path, PNG delivery and generated-pixel inspection. These differ from V4's retained interaction. The same agent correctly respected explicit direct-conversion and annotation-only followups, so V4 retains those boundaries rather than adding approval gates.

## Behavioral scenarios

Two fresh agents exercised the V4 files, without the parent conversation or proposed answers:

- Peer PNGs are valid provenance-bearing evidence; do not force SVG substitution for every peer.
- Selected first image converts directly; a visible missing arrow is preserved rather than silently repaired.
- Annotation-only writes an overlay, not a corrected companion, even with an obvious count error.
- “Start modifying” after a symbols/colours check edits only that scope.
- Correct rounded arrows and tangent straight/curve paths stay untouched; only an identified mixed hard/rounded turn is repaired.
- Type/stroke calibration is callable, compares a common scale, stays within the reference interval and preserves normal/emphasis weights.
- Independent fixed-input reference searches and reviews can run concurrently; dependency barriers and shared writes stay serial.
- A generated thumbnail is not an acceptance or retry trigger.

The first V4 sample exposed a default-entry ambiguity: it stopped at PNG because no source selection was explicit. The entry was clarified: a normal new figure request completes the V4 route to SVG, using a sole current candidate without an approval pause; narrower stage instructions override this. Re-execution followed the complete route and stopped correctly on both “only annotate” and “first image directly to SVG”.

Final cleanup wording was also clarified: complete-route cleanup includes narrowly identified mixed-corner repair, while an explicit symbols/colours-only request excludes it.

## Deterministic checks

The retained Python suite passed 170 tests before and after the V4 change. Installation validation includes the three new runtime references. Existing compiler semantics remain historical rather than being relabelled V4.

The generic skill-creator validator flags the repository's **pre-existing uppercase skill identity `FigFox-Gen-skill`** because its current naming rule requires lowercase. V4 preserves that published invocation and installer identity instead of silently renaming the skill. This is a known compatibility diagnostic, not a passing validator result. YAML structure, local reference links, invocation metadata and the remaining frontmatter rules are checked separately. No test result proves visual quality or perfect arrow recognition.
