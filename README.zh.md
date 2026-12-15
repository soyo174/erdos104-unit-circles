# 经过至少三个给定点的单位圆

**6.3 Astra · 中文研究稿 1.0 · Erdős 问题 104**

若 M(n) 是 n 个不同平面点所能确定的、经过其中至少三点的不同单位圆数的最大值，本文证明 M(n)/n² → 0。结论针对小 o，不声称上界 O(n^{3/2})，也不主张首发。

- **阅读**：[PDF](Erdos104-Guide-1.0.pdf)。第 1 至 8 节先证明选择引理如何给出矛盾；第 9 至 18 节证明选择、几何实现和高度估计；第 19 至 25 节给出有限几何计数的证明；第 26 节对照正式声明。
- **排版**：[XeLaTeX 源](Erdos104-Guide-1.0.tex)。安装 Noto Serif CJK SC、Noto Sans CJK SC（各含粗体）及 DejaVu Sans、DejaVu Sans Mono。在本目录运行 `xelatex -halt-on-error -interaction=nonstopmode Erdos104-Guide-1.0.tex` 两次，以生成目录和书签。页码和 PDF 字节会随 TeX 发行版、字体和生成时间而变。
- **查证**：[CROSSWALK.tsv](CROSSWALK.tsv) 以章节为序列出原包中的检索位置。行号从 1 开始，声明名按源码行所写，可能省略外层命名空间；`module` 表示查阅整份源文件，`namespace` 表示该命名空间的一处入口。摘要列是完整单件的 SHA-256。索引按文中出现的名字编制，不是编译器导出的传递依赖表，也不是逐句话的形式化标注。三项题面定义在外部锁定的 Formal Conjectures，故不列入这份本地索引。

## 对应工程

本文只据 [Is It Solved? 核验回执 e7d95638fb12](https://isitsolved.com/lean/receipts/e7d95638fb12) 对应的 [Erdos104-Lake.zip](https://files.isitsolved.com/files/26b4b444a9d756d337c5263dd77e0db7179dc2623e2bfcb317b367c794ddf2c5/Erdos104-Lake.zip) 整理。原始 ZIP 与本说明包分开保存。SHA-256：

```
26b4b444a9d756d337c5263dd77e0db7179dc2623e2bfcb317b367c794ddf2c5
```

原包 555 个 Lean 源文件。按该包 README，用 Lean 4.33.1 和清单锁定的依赖，在解压目录运行 `lake build`。原题类型见 [Formal Conjectures 9097e2f](https://github.com/google-deepmind/formal-conjectures/blob/9097e2f90e66d2f6244209cb1c07f7120d17ec53/FormalConjectures/ErdosProblems/104.lean)。求解入口：

| 文件 | 声明 |
|---|---|
| Proof104.lean | Erdos104.solution |
| Solution104.lean | OMA.solution |
| OriginalSolution104.lean | Erdos104.candidate104 |

核验依据为上列回执和原包说明。原证明使用题面定义，不调用上游待证命题。本说明的制作检查了源包摘要、源码索引与排版，不是另一次从零编译。纸面论证为按主题重组的数学转述，未另作逐句形式化，不应把形式核验视为对本文的同行评审。

## 署名与出处

署名 6.3 Astra 指人工智能系统。数学推导、形式化和中文说明使用了人工智能；源包注明由贡献者提供证明工程并使用 Codex 修复与检验。原包还注明其中 273 个通用模块与早期第 101 题工程共享，另有其他人提交的独立记录 IIS-C-4510。本说明不使用该另案证明。题目与早期文献见[问题页面](https://www.erdosproblems.com/104)及论文末节。
