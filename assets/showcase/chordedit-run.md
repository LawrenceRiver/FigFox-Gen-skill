# ChordEdit independent composition
Evidence: paper §§3.2–3.3, 4.1–4.4, Algorithm 1 and §5.1. No target PDF rendered. Limitation: combined PDF text blocks accidentally exposed stability Figure 4 caption (and refinement Figure 6 caption); strict blind condition not fully met.
Primary emphasis (high confidence): low-energy Chord control, Eq.4.5; expand two-time residuals and weighted merge. Secondary: one-step latent update, shared-noise batched observables. Supporting: pretrained generator and optional prox, each whole blocks. Do not imply one model call total with refinement: transport 1 batched NFE; default including prox 2 NFE.

| Region | Status/evidence | Priority | Representation | Image brief | Native geometry |
|---|---|---|---|---|---|
| Source | input §4.4 | medium | realistic photo | red ceramic teapot on pale wood, plant background | image + source anchor rail |
| Noisy proxies | §3.2 shared noise n=1 | medium | two small noisy image crops | same source, two noise levels | two parallel branches; shared epsilon |
| Generator | reused Q, §3.3 | compressed | single block with paired time rows | no decorative image | inputs source/target prompts, two times |
| Residuals | Bt[Qtar−Qsrc] | expanded | two vector samples | geometry only | two residual arrows |
| Chord control | contribution Eq.4.5 | dominant | enlarged geometric hybrid | two irregular fields averaged into calm displacement | weighted merge, formula |
| Prediction | Eq.Alg1 | medium | teapot blue after edit | same scene preserved | source skip + lambda u update |
| Prox | optional §4.3 | small | dashed block | no extra model internals | target-only native predict-x0, +1 NFE |

```mermaid
flowchart LR
S[Source latent] --> N[Shared-noise proxies at t and t−δ]
P[Source and target prompts] --> Q[Pretrained Q batched queries]
N --> Q
Q --> R[Two conditional residuals mapped by Bt]
R --> C[Weighted Chord control]
S --> U[Single update]
C --> U
U --> O[Prediction]
O -. optional target-only prox .-> T[Edited output]
```
Peer observations: FlowEdit Fig2 crop approx x75..662 y87..314 at rendered page scale => 587×227, ratio2.59; InfEdit Fig2 x60..669 y80..169 =>609×89 ratio6.84. Target 1800×760 ratio2.37 would fall outside, so choose 1800×660 ratio2.727. Main combined geometry/labels same scale adapted across whole canvas. FlowEdit teal source/red target palette: preserve cool source support, restrained warm focus, white gaps. InfEdit line calibration (raster estimate at ordinary font10): supporting0.6, primary1.4px; target ordinary22 =>1.32..3.08px. Target support1.6, frame1.8, arrow2.8, emphasis3.0; normal400 and emphasis600 compatible Arial substitution. Ratios estimated, not exact vector measurements.
Initial composition: left source; full central two-time query and enlarged chord region; right prediction and optional prox below. Tiny plan shows two branches meeting centrally, one strong outgoing arrow. All examples illustrative, not measured paper results.

Final Director decisions: replace ambiguous long trajectories with two residual vector rows plus a weighted average formula and geometric inset. Use exactly two times and four conditional queries packed in one shared pretrained Q block; do not invent model layers. Move plus/update onto main path before prediction; skip source latent directly into update. Optional proximal branch runs prediction → native target-only predict-x0 → final output, with no backward arrow. Keep one main prediction photo plus compact optional output photo. Retain teal ordinary supports, amber chord emphasis, dark text. Make formula and residual definitions editable. Final pre-generation tiny plan uses same main silhouette, with update on outgoing main shaft and optional one-way branch beneath right photo. No generated-image thumbnail acceptance.

Source links: https://openaccess.thecvf.com/content/CVPR2026/papers/Lu_ChordEdit_One-Step_Low-Energy_Transport_for_Image_Editing_CVPR_2026_paper.pdf ; peer FlowEdit https://openaccess.thecvf.com/content/ICCV2025/papers/Kulikov_FlowEdit_Inversion-Free_Text-Based_Editing_Using_Pre-Trained_Flow_Models_ICCV_2025_paper.pdf ; peer InfEdit https://openaccess.thecvf.com/content/CVPR2024/papers/Xu_Inversion-Free_Image_Editing_with_Language-Guided_Diffusion_Models_CVPR_2024_paper.pdf

Scientific invariants for annotation-informed final: R(xτ,s)=E[B_s(Q(z_s,s,ctar)−Q(z_s,s,csrc))]. Common anchor xτ=xsrc. Shared-noise n=1 benchmark default; two neighboring times do not mean two sequential transport steps. Four conditional evaluations can be batched in one NFE; optional prox adds one NFE and is excluded from transport energy metrics. All transport variables are VAE latents; scene pictures are explanatory representatives, not literal pixel-space computation. Q can be noise or velocity head via time-only B_s. No model-specific invented layers.

Resume: final imagination stalled on first call, terminated. User explicitly requested continuation. Resumed final image generated successfully from annotation sheet plus original PNG1. Native final SVG directly reconstructed that selected PNG2, preserving visible geometry and topology. Final palette uses flat pale teal supports, cream chord region, dark labels and restrained amber average arrow. Final cleanup retains necessary symbols and true indices; no confirmed mixed-corner paths found.
