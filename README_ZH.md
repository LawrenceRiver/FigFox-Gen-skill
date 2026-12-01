# FigFox-Gen-skill

将论文方法转成科研图的 agent skill，交付可编辑的 SVG 文字、形状、几何和连线，并在需要时结合场景图片。

[English](README.md) · [Skill 指令](SKILL.md) · [完整流程](references/v4-workflow.md) · [绘图判断](references/v4-insights.md) · [创意师](references/v4-director.md)

## 如何绘图

1. 阅读方法正文，依据文本推断作者最希望读者注意哪里，并区分作者的强调重点与独立核实的原创性。
2. 在生成前单独设计图片与框架的组合：重点区域放大和展开，复用的支撑模型通常保留整块；逐区决定输入、输出和中间过程使用什么具体图片、几何或模块。图片可以取代相应流程区域，也可以叠加可编辑的几何表达。
3. 规划科学依赖和布局，再生成已经包含所选图片的无文字初稿。
4. 将初稿转为原生 SVG 并批注，把批注图和原图一起用于计划中的最终生成；再转为 SVG，完成限定范围的局部整理。

数学索引使用真正的上下标。场景图片可裁切为独立嵌入元素，箭头、几何和标签保持可编辑。示例图片与论文实测结果明确区分；盲重建时不查看目标框架图及图注。

普通新图请求完成全流程；只批注、选定图直接转 SVG、指定局部修改等请求按对应范围结束。缩小布局观察用于生成前，不做生成后的自动验收或重试循环。

## 安装与使用

```bash
npx skills@latest add LawrenceRiver/FigFox-Gen-skill --skill FigFox-Gen-skill
```

调用 `$FigFox-Gen-skill`，提供方法文字或论文及所需图的任务。以 `main` 上的当前指令为准，通过 Git 直接维护，不使用编号 GitHub Releases 发布。

[配色库](references/palette-library.json)用于初步探索。[海报支线](skills/posfox-gen/SKILL.md)仅在明确要求科研海报时使用。旧实现可从 [Git 历史](references/versions.md)读取。
