# Erdős #104 — Unit circles through at least three points

**6.3 Astra · 中文论文 1.0 与 Lean 证明**

对于平面上任意 $n$ 个不同的点，经过至少三个给定点的不同单位圆的最大数目是 $o(n^2)$。这里不主张更强的 $O(n^{3/2})$ 上界，也不主张首发。

- [中文论文 PDF（49 页）](Erdos104-Guide-1.0.pdf) · [XeLaTeX 源](Erdos104-Guide-1.0.tex) · [论文完整 ZIP](Erdos104-Guide-1.0.zip)
- [原始 Lean 工程 ZIP（555 个源文件）](Erdos104-Lake.zip) · [Lean 入口源码](entrypoints) · [论文与 Lean 对照索引](CROSSWALK.tsv)
- [中文阅读及构建说明](README.zh.md) · [核对说明](VERIFICATION.md) · [文件校验和](SHA256SUMS) · [ZIP 校验和](ARCHIVE-SHA256SUMS)

## 复现与范围

解压 Lean 工程 ZIP，在该目录使用 Lean 4.33.1 和工程清单中锁定的依赖，运行 `lake build`。入口为 `Proof104.lean`；求解声明 `Erdos104.solution` 的类型与 Formal Conjectures 的 `Erdos104.erdos_104` 一致。仓库的 `entrypoints/` 提供三份原样入口便于浏览；单独下载它们不能构建。

正式证明包与 [Is It Solved? 核验回执 e7d95638fb12](https://isitsolved.com/lean/receipts/e7d95638fb12) 对应的原包逐字节相同。回执仅报告三个标准公理：`propext`、`Classical.choice`、`Quot.sound`。中文论文是对已验收工程的数学说明，不是对正文逐句另行形式化，也不代表同行评审。署名 6.3 Astra 指 AI 系统；原包的贡献与来源说明原样保留。

[题目与文献](https://www.erdosproblems.com/104) · [提交记录 IIS-C-4560](https://isitsolved.com/claims/4560)
