# 并行采样中共享选择的代价

[English](README.md)

[论文](paper.pdf) · [LaTeX 源文件](paper.tex) · [重新构建](BUILD.md) · [有限规模示例](finite.py) · [采样器](decision.py) · [Lean 核验范围](FORMAL.md) · [实验](table.txt) · 1.1 版

解码器可以只选一次风格，随后处处沿用。可当它需要在邻近位置分别作出成千上万个决定时，情况会怎样？考虑一条由 32,768 个正负号构成、相邻相关系数为 1/2 的对称马尔可夫链。若整串的正向 KL 散度预算为 0.1 nat，每批共用一个标签的三轮解码器至少有一轮需要**超过 2<sup>127</sup> 个选项**。若为每对相邻锚点各提供一个独立比特，三轮就够了。如果各位置独立采样，增加到四轮也可以。

[Wen 等人](https://arxiv.org/pdf/2608.25505v2)分析了独立采样的批次。[Ahmed 等人](https://arxiv.org/pdf/2607.27529v1)给出了混合分布的后验分解和一个关于奇偶性的下界。[Huang 等人](https://sia.mit.edu/dev_site/wp-content/uploads/2020/11/2020-huang-xu-zheng-wornell-isit.pdf)提出了一个局部公共信息目标。我们给出多轮自适应采样中有限选项集的规模界，求解了弱相关情形下主导项的权衡关系及其过渡曲线，并推导出固定网格下局部重叠的精确规律。这里统计的是支撑集大小，不能据此推断等量的参数需求或速度提升。在小规模文本比较中，简单链模型的似然表现更好。

1.1 版采用 JMLR 预印本格式排版同一批结果。章节与定理编号、假设、证明、数据和 Lean 核验范围均未改变。读者可以通过引文链接查阅来源，也可对照原始训练记录检查两张表。这是独立预印本，未声称已向期刊投稿或获录用。[初版](https://github.com/Myles-AI-Research/parallel-sampling-shared-choices/tree/v1.0)仍可获取。

## 试运行

在本目录中使用 Python 3.13 运行，勿启用优化选项。前四条命令只需要标准库。

```sh
python -B decision.py --draw
python -B finite.py
python -B coefficients.py
python -B verify.py
```

该示例使用 3 轮采样、0.5 的相关系数和 8,192 个锚点。可用 `--n`、`--rounds`、`--rho` 和 `--epsilon` 改变参数。采样采用局部规则，有多个锚点时要求网格相关系数至多为 1/4。脚本使用双精度运算，以串行循环模拟并行批次。渐近估计仅供说明。只有 [finite.py](finite.py) 使用有理数运算来给出有限规模的证书。

[coefficients.py](coefficients.py) 用精确分数在 5,456 个交错串上核验第 7.1 节的信息密度。它还用整系数多项式，对长度不超过九的每个符号前缀和从一到六的每个跨度，核验第 8.2 节中首个缺失项。对余项的一致控制仍依赖论文中的论证。

`verify.py` 检查 [SHA256SUMS](SHA256SUMS)、静态证明标记、数值示例、全部 216 次拟合和 48 次重复拟合的存档结果，以及论文表格。重新生成输出前，请先测试未经改动的文件包。

使用 NumPy 2.3.2 时，运行以下命令。

```sh
python -B verify.py --numerical
```

[check.py](check.py) 测试交替秩、精确调度、通过枚举分配方案进行的自适应独立采样优化、后验分摊、隐藏自旋采样及过渡曲线。[local.py](local.py) 重建累积量，并核验谱构造和列表构造。结果见 [results.txt](results.txt) 和 [local.txt](local.txt)。记录中的字符串由测试所用的版本生成。如果在其他平台上末几位数字不同，请直接运行这两个脚本，检查断言并比较数值。

## Lean

解读输出前请先阅读 [FORMAL.md](FORMAL.md)。目前只完成了部分形式化。若已有按 lakefile.toml 所指定的修订版本检出的 Mathlib 源码、配套的 Lean 和已编译的依赖，请在该 Mathlib 目录中运行 `lake env lean -j2 /absolute/path/to/Choices.lean`。也可以使用 elan 和 Git，在本目录的全新副本中先获取依赖。

```sh
lake update
lake exe cache get
lake env lean -j2 Choices.lean
```

将输出的 31 行公理信息与 [axioms.txt](axioms.txt) 比较，同时检查退出状态和诊断信息。使用现有环境的做法已在本地测试。这里也给出了通过网络初始化环境的方式，便于移植。

## 模型测试与数据

使用 PyTorch 2.8.0+cpu 和 Python 3.13.7，启用两个 CPU 线程，无需下载模型。下面的命令检查各输出头的似然与采样函数，并在合成数据上做一次小规模拟合。

```sh
python -B verify_heads.py
python -B bench.py --steps 100 --seeds 37 --lengths 8 --sets copy
```

作为参照的[输出头检查](heads.txt)对每种架构使用 49,152 个样本。完整研究还用到古登堡计划的纯文本文件 [2009](https://www.gutenberg.org/ebooks/2009) 和 [25852](https://www.gutenberg.org/ebooks/25852)。请按下表所列文件名将它们放入名为 data 的目录，保留包括文件头和换行符在内的原始字节。若文件版本不同，应视为一次新的实验。本项目不分发文本或权重。

| 文件名 | SHA-256 |
|---|---|
| pg2009.txt | 2b13c8524d813e706ad23336d81a142d48b44f1f96788b41494a0a83e1b82f88 |
| pg25852.txt | 1907061a30e3bff28ac16e60462b5a51f61aad090a923c09318dc57f336ea124 |

最初的八个实验组和后来增加的边模型实验组分开运行。检查重复样本时，我们重跑四个实验组，在测试评分中排除与训练样本完全相同的样本。历史记录包含步数、累计更新秒数、验证集比特数和测试集比特数。检查点只根据验证集选择。随机种子为 37、83 和 107。各项开销均与机器有关。测试预测的对象是这两个文件中经过映射的字节。训练集与留出窗口取自同一文件。实验仅用于说明，未使用预训练模型，也没有反复调用主干网络。

```sh
python -B bench.py --root data --sets copy style pg2009.txt pg25852.txt > new-runs.jsonl
python -B edge.py data > new-edges.jsonl
python -B summary.py new-runs.jsonl new-edges.jsonl
python -B novel.py data > new-novel.jsonl
```

对于存档的实验，请运行 `python -B summary.py` 和 `python -B novel_summary.py`。要把第二项分析用于新数据，请另备工作副本，将新的主要实验记录和重复实验记录分别命名为 runs.jsonl 和 novel.jsonl 放入其中。输出会报告各验证检查点上的最大分歧。[table.txt](table.txt) 包含训练预算比较，以及批量大小为 1 和 64 时以微秒计的采样时间中位数。[novel.txt](novel.txt) 报告重复样本检查结果。

## 重新构建论文

[构建说明](BUILD.md)通过提交号和 SHA-256 锁定了官方样式文件。请将 Tectonic 加入 PATH，使用 Python 3.11 或更高版本，在干净的副本中运行以下命令。如果缺少官方样式文件，首次构建时会自动获取。也可以自行提供指定版本的文件。

```sh
python -m pip install -r requirements.txt
python -B build.py --fetch-style
python -B check_pdf.py
python -B build.py --cached
```

随附的[图](frontier.pdf)可以直接使用。如需重新生成并嵌入字体，请使用 ReportLab 4.4.9 运行 `python -B figure.py`。原始 [Typst 源文件](paper.typ)保留下来供比较。当时构建所用的确切输入文件和说明见 [v1.0](https://github.com/Myles-AI-Research/parallel-sampling-shared-choices/tree/v1.0)。

## 范围与许可

本项目由人主导，OpenAI Codex 协助研究、写作、编程和核验。核验均在内部完成，未经外部同行评审。[MLD3 项目](https://mansoor181.github.io/docs/mld3/index.html)已描述了一种带路由的有限混合模型。2026 年 12 月 22 日核查时，该项目的论文链接指向项目页本身。我们未能核实是否另有独立稿件。

对于 [Dependence Cost of Independent Updates in Masked Diffusion](https://openreview.net/forum?id=qB1qJv3woK)，我们只查阅了[公开摘要](https://acceptodds.com/papers/iclr2027-46248)。摘要报告了独立的相关变量对在精确表示时需要指数规模的混合分布，并给出一种精确的两轮采样器。我们不声称最先发现了这些现象。

* 原创 Python 和 Lean 代码、可执行片段、lakefile.toml 及配置文件采用 [MIT 许可证](LICENSE-MIT)。再分发副本或实质性部分时，请保留许可声明。
* 原创论文及源文本、图、Markdown 和汇编表格采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。请注明 *The cost of a shared choice in parallel sampling*、Parallel Choices 贡献者及 [1.1 版](https://github.com/Myles-AI-Research/parallel-sampling-shared-choices/tree/v1.1)，在有来源链接时附上链接，并说明改动。同样的授权也适用于运行记录和证明日志中的原创权利。我们不对事实主张独占权利。
* 本地模板辅助工具 [build.py](build.py)、[check_pdf.py](check_pdf.py) 和 LaTeX 初始模板保留模板贡献者的 [MIT 声明](STYLE-LICENSE)。[JMLR 官方样式文件](https://github.com/JmlrOrg/jmlr-style-file/blob/f413f638b407af76074813f8f88a82a7a5a81e9d/jmlr2e.sty)需另行获取，保留上游声明。
* 依赖项、字体、上游论文和外部文本仍适用各自条款。图中嵌入了随 ReportLab 提供的 Bitstream Vera 字体子集，详见[字体声明](FONT-LICENSE)。本项目未打包语料摘录、权重或依赖项的发行包。项目的 MIT 授权仅涵盖代码。
