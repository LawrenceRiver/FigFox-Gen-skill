# FigFox-Gen-skill · V4

Editable scientific figures from Methodology. Final deliverable: native SVG.

[Skill](SKILL.md) · [流程 / Workflow](references/v4-workflow.md) · [绘图见解](references/v4-insights.md) · [创意师 / Director](references/v4-director.md) · [保留与弃用](references/v4-decisions.md) · [历史版本](references/versions.md)

```text
Methodology → contribution / recognised modules → peer geometry / canvas
  → Mermaid + text-free plan → Director + pre-generation tiny-view planning
  → initial image → native SVG → annotation sheet
  → annotation sheet + original → final imagination → native SVG
  → scoped symbols / colours / confirmed mixed-corner repair
```

普通新图请求完成全流程；指定“只批注”“第一张直接转 SVG”“只改符号配色”则严格按该范围结束。缩小观察只用于生成前，不做生成后验收或自动重生成。

创意师按需调用配色、字体线宽、几何传导、符号与局部修复模块；不是增加顺序步骤。独立取证和同版 SVG 的分析可并行，决策与共享 SVG 修改串行。

字体与线宽遵循一张真实参考的粗细范围与层级，适度收窄；最后只修确认弯折混用的转角，不改合格箭头。完整判断依据见绘图见解，不能只读流程图。

```bash
npx skills@latest add LawrenceRiver/FigFox-Gen-skill --skill FigFox-Gen-skill
```

GitHub Releases 不是 skill 运行依赖。当前版本不再携带旧编译器、旧测试、旧示例和大图包；通过 Git 历史读取它们。[配色库](references/palette-library.json)及[明确请求才调用的海报支线](skills/posfox-gen/SKILL.md)保留。
