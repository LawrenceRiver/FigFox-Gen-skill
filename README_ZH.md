<h1 align="center">FigFox-Gen-skill · V4</h1>

<p align="center">• <strong>先生成版面，再生成文字，保留手绘式的作图过程。 / Layout first, text second, following a drawing-first process.</strong></p>

<p align="center">• <strong>突出创新点，复用模型通常简化为整块。 / Feature the contribution; usually simplify reused models into whole blocks.</strong></p>

<p align="center">• <strong>图片与几何结合，让场景和方法一眼可懂。 / Combine scene imagery and geometry to make the method clear at a glance.</strong></p>

<p align="center">• <strong>链路中结合 SVG 转换，但目前对 SVG 质量仍不够满意。 / SVG conversion is part of the workflow, though its quality is not yet satisfactory.</strong></p>

<p align="center">• <strong>保留创意师：以具体、实在的视觉依据去掉 AI 味。 / Keep the Creative Director: use concrete visual evidence to reduce the generic AI look.</strong></p>

<p align="center"><strong>1.</strong> 阅读方法，判断作者重点，设计图片与框架的组合。 / Read the method, infer the author’s focus, and design the image–framework composition.</p>

<p align="center"><strong>2.</strong> 创意师整合布局与风格，先生成含图片的无文字初稿。 / The Creative Director integrates layout and style, then generates a text-free draft with imagery.</p>

<p align="center"><strong>3.</strong> 将初稿转成 SVG，完成九类批注。 / Convert the draft to SVG and annotate it across nine categories.</p>

<p align="center"><strong>4.</strong> 结合原图与批注生成第二版 PNG，并附加 SVG。 / Generate the second PNG from the original and annotations, with SVG as an additional output.</p>

<p align="center"><img src="assets/showcase/workflow.png" alt="FigFox V4 workflow" width="100%"></p>

<p align="center">以 D4RT 为例的 V4 作图链路。 / The V4 workflow illustrated with D4RT.</p>

<p align="center"><a href="https://github.com/LawrenceRiver/FigFox-Gen-skill/tree/v3.1.0"><strong>V3</strong></a> · 以真实 SVG 参考，统筹内容、配色与整体构图。 / Use genuine SVG references to integrate content, colour and composition.</p>

<p align="center"><a href="https://github.com/LawrenceRiver/FigFox-Gen-skill/tree/v2.1.0"><strong>V2</strong></a> · 尝试加入正 C、反 C 等结构模块。 / Explore C-shaped, reverse-C and other structural modules.</p>

<p align="center"><a href="https://github.com/LawrenceRiver/FigFox-Gen-skill/tree/v1.0.0"><strong>V1</strong></a> · 极简创意师代生。 / Minimal generation led by a Creative Director.</p>

<p align="center"><strong>D4RT</strong> · <a href="https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_Efficiently_Reconstructing_Dynamic_Scenes_One_D4RT_at_a_Time_CVPR_2026_paper.pdf">PDF</a> · <a href="assets/showcase/d4rt-final.svg">SVG</a></p>

<p align="center"><img src="assets/showcase/d4rt-stage2.png" alt="D4RT — second generated PNG" width="100%"></p>

<p align="center"><strong>WholeBodyVLA</strong> · <a href="https://arxiv.org/pdf/2512.11047">PDF</a> · <a href="assets/showcase/wholebodyvla-final.svg">SVG</a></p>

<p align="center"><img src="assets/showcase/wholebodyvla-stage2.png" alt="WholeBodyVLA — second generated PNG" width="100%"></p>

<p align="center"><strong>ChordEdit</strong> · <a href="https://openaccess.thecvf.com/content/CVPR2026/papers/Lu_ChordEdit_One-Step_Low-Energy_Transport_for_Image_Editing_CVPR_2026_paper.pdf">PDF</a> · <a href="assets/showcase/chordedit-final.svg">SVG</a></p>

<p align="center"><img src="assets/showcase/chordedit-stage2.png" alt="ChordEdit — second generated PNG" width="100%"></p>

<table>
<tr><th align="center">D4RT</th><th align="center">WholeBodyVLA</th><th align="center">ChordEdit</th></tr>
<tr>
<td align="center">无文字初稿 / Text-free draft<br><img src="assets/showcase/d4rt-stage1.png" alt="D4RT — Text-free draft" width="100%"></td>
<td align="center">无文字初稿 / Text-free draft<br><img src="assets/showcase/wholebodyvla-stage1.png" alt="WholeBodyVLA — Text-free draft" width="100%"></td>
<td align="center">无文字初稿 / Text-free draft<br><img src="assets/showcase/chordedit-stage1.png" alt="ChordEdit — Text-free draft" width="100%"></td>
</tr>
<tr>
<td align="center">首次 SVG / Initial SVG<br><img src="assets/showcase/d4rt-stage1-svg.png" alt="D4RT — Initial SVG" width="100%"></td>
<td align="center">首次 SVG / Initial SVG<br><img src="assets/showcase/wholebodyvla-stage1-svg.png" alt="WholeBodyVLA — Initial SVG" width="100%"></td>
<td align="center">首次 SVG / Initial SVG<br><img src="assets/showcase/chordedit-stage1-svg.png" alt="ChordEdit — Initial SVG" width="100%"></td>
</tr>
<tr>
<td align="center">批注 / Annotations<br><img src="assets/showcase/d4rt-annotation.png" alt="D4RT — Annotations" width="100%"></td>
<td align="center">批注 / Annotations<br><img src="assets/showcase/wholebodyvla-annotation.png" alt="WholeBodyVLA — Annotations" width="100%"></td>
<td align="center">批注 / Annotations<br><img src="assets/showcase/chordedit-annotation.png" alt="ChordEdit — Annotations" width="100%"></td>
</tr>
<tr>
<td align="center">第二版 PNG / Second PNG<br><img src="assets/showcase/d4rt-stage2.png" alt="D4RT — Second PNG" width="100%"></td>
<td align="center">第二版 PNG / Second PNG<br><img src="assets/showcase/wholebodyvla-stage2.png" alt="WholeBodyVLA — Second PNG" width="100%"></td>
<td align="center">第二版 PNG / Second PNG<br><img src="assets/showcase/chordedit-stage2.png" alt="ChordEdit — Second PNG" width="100%"></td>
</tr>
<tr>
<td align="center">附加 SVG / Additional SVG<br><a href="assets/showcase/d4rt-final.svg"><img src="assets/showcase/d4rt-final-svg.png" alt="D4RT — Additional SVG" width="100%"></a></td>
<td align="center">附加 SVG / Additional SVG<br><a href="assets/showcase/wholebodyvla-final.svg"><img src="assets/showcase/wholebodyvla-final-svg.png" alt="WholeBodyVLA — Additional SVG" width="100%"></a></td>
<td align="center">附加 SVG / Additional SVG<br><a href="assets/showcase/chordedit-final.svg"><img src="assets/showcase/chordedit-final-svg.png" alt="ChordEdit — Additional SVG" width="100%"></a></td>
</tr>
</table>
