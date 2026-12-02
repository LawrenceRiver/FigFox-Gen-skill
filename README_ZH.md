<h1 align="center">FigFox-Gen-skill · V4</h1>

https://github.com/user-attachments/assets/988ffad4-d89b-42d4-972c-d610d778e032

<p align="center"><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/highlight-star.svg" width="16" height="16" alt=""> <strong>先版面，后文字，像手绘一样作图　Layout first, text second</strong></p>

<p align="center"><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/highlight-star.svg" width="16" height="16" alt=""> <strong>突出创新，复用模型简化成块　Feature novelty; simplify reused models</strong></p>

<p align="center"><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/highlight-star.svg" width="16" height="16" alt=""> <strong>场景加几何，一眼看懂　Scene imagery meets geometry</strong></p>

<p align="center"><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/highlight-star.svg" width="16" height="16" alt=""> <strong>附加 SVG，质量仍待提升　Additional SVG; quality needs work</strong></p>

<p align="center"><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/highlight-star.svg" width="16" height="16" alt=""> <strong>创意师以具体依据去 AI 味　Creative Director reduces the AI look</strong></p>

<p align="center"><strong>严谨性与证据　Process evidence</strong></p>

<p align="center"><a href="https://github.com/LawrenceRiver/FigFox-Gen-skill/blob/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/d4rt-run.md#method-lock">正文依据与数量核对　Source-grounded details</a></p>

<p align="center"><a href="https://github.com/LawrenceRiver/FigFox-Gen-skill/blob/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/d4rt-run.md#references-and-director-decisions">参考图比例与线条依据　Measured visual references</a></p>

<p align="center"><a href="https://github.com/LawrenceRiver/FigFox-Gen-skill/blob/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/d4rt-run.md#annotation-decisions-and-final-handoff">九类批注与修改记录　Nine-category review trail</a></p>

<p align="center"><a href="https://github.com/LawrenceRiver/FigFox-Gen-skill/blob/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/verification.json">真实产物来源与文件核验　Artifact provenance and file checks</a></p>

<p align="center"><a href="https://github.com/LawrenceRiver/FigFox-Gen-skill/blob/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/d4rt-run.md">D4RT</a> · <a href="https://github.com/LawrenceRiver/FigFox-Gen-skill/blob/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/wholebodyvla-run.txt">WholeBodyVLA</a> · <a href="https://github.com/LawrenceRiver/FigFox-Gen-skill/blob/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/chordedit-run.md">ChordEdit</a></p>

<p align="center"><strong>1.</strong> 读方法、找重点、设计图文组合　Read, prioritise, compose</p>

<p align="center"><strong>2.</strong> 创意师设计，生成无文字初稿　Design a text-free draft</p>

<p align="center"><strong>3.</strong> 转 SVG，完成九类批注　Convert to SVG and annotate</p>

<p align="center"><strong>4.</strong> 结合原稿与批注，生成第二版 PNG　Refine into the second PNG</p>

<p align="center"><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/workflow.png" alt="FigFox V4 workflow" width="3548" height="1774"></p>

<p align="center">以 D4RT 为例的 V4 作图链路。　The V4 workflow illustrated with D4RT.</p>

<p align="center">仅安装 skill，再把论文交给它。　Install only the skill, then provide your paper.</p>

```text
npx skills@latest add LawrenceRiver/FigFox-Gen-skill --skill FigFox-Gen-skill

$FigFox-Gen-skill 请根据这篇论文的方法正文生成科研图：<PDF URL>
```

<p align="center"><a href="https://github.com/LawrenceRiver/FigFox-Gen-skill/blob/e3a32deb84c609435553e4ac67cea7711beadfb3/history/v3-zh.md"><strong>V3</strong></a> · 整体设计　Overall design</p>

<p align="center"><a href="https://github.com/LawrenceRiver/FigFox-Gen-skill/blob/e3a32deb84c609435553e4ac67cea7711beadfb3/history/v2-zh.md"><strong>V2</strong></a> · 正 C、反 C 等结构探索　C-shaped structure exploration</p>

<p align="center"><a href="https://github.com/LawrenceRiver/FigFox-Gen-skill/blob/e3a32deb84c609435553e4ac67cea7711beadfb3/history/v1-zh.md"><strong>V1</strong></a> · 极简创意师代生　Minimal Creative Director generation</p>

<p align="center"><strong>D4RT</strong> · <a href="https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_Efficiently_Reconstructing_Dynamic_Scenes_One_D4RT_at_a_Time_CVPR_2026_paper.pdf">PDF</a> · <a href="https://github.com/LawrenceRiver/FigFox-Gen-skill/blob/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/d4rt-final.svg">SVG</a></p>

<p align="center"><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/d4rt-stage2.png" alt="D4RT — second generated PNG" width="1859" height="846"></p>

<p align="center"><strong>WholeBodyVLA</strong> · <a href="https://arxiv.org/pdf/2512.11047">PDF</a> · <a href="https://github.com/LawrenceRiver/FigFox-Gen-skill/blob/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/wholebodyvla-final.svg">SVG</a></p>

<p align="center"><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/wholebodyvla-stage2.png" alt="WholeBodyVLA — second generated PNG" width="1860" height="845"></p>

<p align="center"><strong>ChordEdit</strong> · <a href="https://openaccess.thecvf.com/content/CVPR2026/papers/Lu_ChordEdit_One-Step_Low-Energy_Transport_for_Image_Editing_CVPR_2026_paper.pdf">PDF</a> · <a href="https://github.com/LawrenceRiver/FigFox-Gen-skill/blob/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/chordedit-final.svg">SVG</a></p>

<p align="center"><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/chordedit-stage2.png" alt="ChordEdit — second generated PNG" width="2071" height="759"></p>

<table>
<tr><th align="center">D4RT</th><th align="center">WholeBodyVLA</th><th align="center">ChordEdit</th></tr>
<tr>
<td align="center">无文字初稿　Text-free draft<br><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/d4rt-stage1.png" alt="D4RT — Text-free draft" width="1859" height="846"></td>
<td align="center">无文字初稿　Text-free draft<br><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/wholebodyvla-stage1.png" alt="WholeBodyVLA — Text-free draft" width="1860" height="845"></td>
<td align="center">无文字初稿　Text-free draft<br><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/chordedit-stage1.png" alt="ChordEdit — Text-free draft" width="2073" height="759"></td>
</tr>
<tr>
<td align="center">首次 SVG　Initial SVG<br><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/d4rt-stage1-svg.png" alt="D4RT — Initial SVG" width="1859" height="846"></td>
<td align="center">首次 SVG　Initial SVG<br><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/wholebodyvla-stage1-svg.png" alt="WholeBodyVLA — Initial SVG" width="1864" height="848"></td>
<td align="center">首次 SVG　Initial SVG<br><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/chordedit-stage1-svg.png" alt="ChordEdit — Initial SVG" width="2073" height="759"></td>
</tr>
<tr>
<td align="center">批注　Annotations<br><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/d4rt-annotation.png" alt="D4RT — Annotations" width="2400" height="1200"></td>
<td align="center">批注　Annotations<br><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/wholebodyvla-annotation.png" alt="WholeBodyVLA — Annotations" width="1864" height="1320"></td>
<td align="center">批注　Annotations<br><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/chordedit-annotation.png" alt="ChordEdit — Annotations" width="2073" height="1270"></td>
</tr>
<tr>
<td align="center">第二版 PNG　Second PNG<br><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/d4rt-stage2.png" alt="D4RT — Second PNG" width="1859" height="846"></td>
<td align="center">第二版 PNG　Second PNG<br><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/wholebodyvla-stage2.png" alt="WholeBodyVLA — Second PNG" width="1860" height="845"></td>
<td align="center">第二版 PNG　Second PNG<br><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/chordedit-stage2.png" alt="ChordEdit — Second PNG" width="2071" height="759"></td>
</tr>
<tr>
<td align="center">附加 SVG　Additional SVG<br><a href="https://github.com/LawrenceRiver/FigFox-Gen-skill/blob/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/d4rt-final.svg"><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/d4rt-final-svg.png" alt="D4RT — Additional SVG" width="2789" height="1269"></a></td>
<td align="center">附加 SVG　Additional SVG<br><a href="https://github.com/LawrenceRiver/FigFox-Gen-skill/blob/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/wholebodyvla-final.svg"><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/wholebodyvla-final-svg.png" alt="WholeBodyVLA — Additional SVG" width="1864" height="848"></a></td>
<td align="center">附加 SVG　Additional SVG<br><a href="https://github.com/LawrenceRiver/FigFox-Gen-skill/blob/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/chordedit-final.svg"><img src="https://raw.githubusercontent.com/LawrenceRiver/FigFox-Gen-skill/e3a32deb84c609435553e4ac67cea7711beadfb3/assets/showcase/chordedit-final-svg.png" alt="ChordEdit — Additional SVG" width="2600" height="953"></a></td>
</tr>
</table>
