# D4RT method figure — independent run
Source: CVPR 2026 paper, section 2.1–2.3, pages 2–4. No other chat or historical run accessed.
Boundary incident: first text extraction inadvertently emitted internal text labels from the framework on page 2. No target figure image or caption was inspected. Cannot claim full textual blindness. Page 2 top region subsequently redacted through y=260.76 PDF points. Original PDF retained separately.

## Method lock
Video V is encoded once into fixed global representation F. Encoder is a ViT with interleaved local framewise and global self-attention and an aspect-ratio token. Independent queries q=(u,v,t_src,t_tgt,t_cam) combine Fourier spatial features, learned discrete time embeddings and local 9×9 RGB patch embedding. Small cross-attention Transformer reads F and linear projection gives 3D P. No query-to-query self-attention. Source, target and camera times are independent. Point clouds, tracks, depths and camera recovery use different queries, not separate learned task decoders. Pose uses rigid alignment; focal length uses median pinhole estimates. Dense tracking initiates tracks only at unvisited pixels and marks visibly traversed pixels visited. Training includes primary normalized signed-log L1 3D loss, auxiliary 2D/normal/visibility/motion losses and confidence; omitted from inference-focused main figure.

## Region plan
|Region / role|Contribution or reused|Representation / image role|Native construction|
|---|---|---|---|
|Video input|data|Generated illustrative cyclist on park path, successive moments, not paper data|Three separate scene crops; native frames|
|Encoder|supporting ViT mechanism, whole block|Pale model block, no invented layer count|Native frame and label; interleaved attention stated concisely|
|Fixed global representation|central representation|Tile stack to distinguish memory from model|Native repeated tiles, schematic count|
|Independent query|contribution interface, expanded|Source pixel and local crop; selectors separate source time, target time and reference camera|Native chips, point, arrows, true mathematical subscripts|
|Decoder|lightweight cross-attention Transformer|Single warm block, memory and query inputs distinct|Native block and two input arrows; linear projection in output label|
|Output|3D point data|Illustrative matching cyclist reconstruction, path, cameras|Independent raster scene crop plus editable point and geometric trajectory|
|Dense tracking|contribution algorithm|Occupancy grid and tracked pixels across time; no acquisition protocol required|Native grid, choose/decode/mark sequence, rounded loop|

## References and Director decisions
DUSt3R CVPR2024 Figure 2 (page 4), crop [45,32,550,194] PDF points: ratio 3.117. MegaSaM CVPR2025 Figure 2 (page 3), crop [315,32,556,181]: ratio 1.617, scene/geometry reference. Chosen target 2.2 within interval. References only guide visual syntax, never method topology.
DUSt3R complete architecture used for line/type estimation: normal sans regular with moderate title emphasis, frames gray, arrows gray, geometric rays fine; at 22px ordinary label equivalent eligible widths estimated 1.0–2.5px, target supports 1.3, frames 1.6, primary arrows 2.2, interval modestly compressed. Raster estimates, not exact vector measurements. Reference model block W/H roughly 0.9–1.1, sequence tiles narrow with small gaps; target whole encoder W/H ~0.8. White separates diagrams and natural imagery. MegaSaM complete scene panel informs teal/green camera geometry against natural colors; teal memory and restrained warm sand query/decoder keep data roles distinguishable. Palette does not claim to reproduce exact source paint.
Thumbnail inspected before PNG1: coherent left-to-right transmission, clear upper query input, no ambiguous model recurrence. Secondary occupancy loop shown separately at bottom. No generated-image thumbnail acceptance or retries.

## Annotation decisions and final handoff
1. Spacing: reserve separate cells for all three temporal selectors; no cramped patch-to-token gap.
2. Scientific detail: add true subscripts for independent source/target/camera times; preserve 9×9 local RGB patch and coordinate Fourier features. Explain camera-relative point output without asserting metric scale.
3. Names: ViT encoder; Global scene representation F; Pointwise decoder / Cross-attention; 3D position P.
4. Alignment: common main-arrow axis, shared selector baseline, clear secondary workflow row.
5. Arrows: memory and query enter decoder separately; no query-query links; only the coverage algorithm loops.
6. Colour: sage support, teal representation, warm cream query/decoder, restrained orange point identity, white separators.
7. Images: keep cyclist examples; request clean output point-cloud texture and separate camera/trajectory overlays.
8. Repetitions: memory sheets and tracks schematic; do not print invented depth or total count.
9. Typography/strokes: reference-calibrated regular sans, moderate emphasis; target 1.3/1.6/2.2px at 22px ordinary label scale, raster-estimated calibration.
Second text-free coarse plan inspected before final generation. Same coherent transmission with separated coverage loop. One final generation only; no retry or generated-thumbnail acceptance gate.

## Limitations
The figure is an inference-focused method overview, not a full training-loss diagram. Cyclist images are generated examples. Framework/caption image was never viewed; the text-layer contamination described above prevents a strict textual-blindness claim. Target method correctness is grounded in the explicit source prose, not peers.

## Final conversion and scoped cleanup
Final selected image was converted directly, without another image call or post-generation thumbnail gate. Native text, computation blocks, selector chips, memory sheets, grids, camera geometry, motion/track paths and arrows were reconstructed; six photographic/point-cloud regions remain independently embedded images. Image crops and a silhouette clip prevent background camera/query-arrow remnants from duplicating native geometry.
Final label/symbol correction: the image model inserted concatenation bars into the query equation despite a sum specified in the prompt. During the requested symbols cleanup these were replaced with addition, grounded in §2.2. Mathematical time indices use explicit native tspan offsets for renderer-compatible subscripts. Computational fills are flat. Primary query and coverage paths use consistently rounded turns; no additional mixed-corner defect required a repair. No topology/layout redesign or regeneration was performed after final generation.

## Deliverable checks
XML parsed; all six image resources embedded; native text/shapes/paths present; no visible underscore/caret notation; PNG rendered from the final SVG. These checks establish file validity and portability, not an independent scientific or visual acceptance certification.

## Primary reference URLs
- Method source: https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_Efficiently_Reconstructing_Dynamic_Scenes_One_D4RT_at_a_Time_CVPR_2026_paper.pdf
- DUSt3R visual proportions/type-line reference: https://openaccess.thecvf.com/content/CVPR2024/papers/Wang_DUSt3R_Geometric_3D_Vision_Made_Easy_CVPR_2024_paper.pdf
- MegaSaM scene/geometry-colour reference: https://openaccess.thecvf.com/content/CVPR2025/papers/Li_MegaSaM_Accurate_Fast_and_Robust_Structure_and_Motion_from_Casual_CVPR_2025_paper.pdf
