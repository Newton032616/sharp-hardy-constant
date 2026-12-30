# The Sharp Hardy Constant for Negative Power Means of Pairwise Arithmetic Means

**Identical** · 30 December 2026 · Mathematical preprint

**[Read in English (PDF)](./A02-Hardy-en.pdf)** · **[阅读中文版（PDF）](./A02-Hardy-zh.pdf)**

[English LaTeX source](./A02-Hardy-en.tex) · [中文 LaTeX 源文件](./A02-Hardy-zh.tex) · [中文摘要](#中文摘要) · [Build instructions](#build-instructions)

> **AI Use Disclosure**  
> ChatGPT (OpenAI) was used for literature searches, mathematical reasoning, proof generation and manuscript preparation. The manuscript has not been peer reviewed.

## Abstract

Does including pairs of equal indices change the best constant in a Hardy inequality? The diagonal accounts for only $1/n$ of the ordered pairs in a prefix of length $n$. Yet the first two prefixes alone can force a larger constant when the diagonal is omitted.

For a strictly positive summable sequence $x$, form all pairwise arithmetic means $(x_i+x_j)/2$ among the first $n$ terms. Let $C_n^{(s)}$ be their power mean of order $-s$ over distinct indices $i<j$, and let $B_n^{(s)}$ use all ordered pairs, including $i=j$. Both means equal $x_1$ when $n=1$.

**Main theorem.** For every real $s\ge 11$, the following inequality holds with the best possible constant.

$$
\sum_{n=1}^{\infty} C_n^{(s)}(x)
\le \frac{3}{2}\sum_{n=1}^{\infty} x_n .
$$

The constant is never attained in the strictly positive class. For fixed $s\ge 11$, sequences of total mass one approach equality precisely when their first coordinate tends to one.

Writing $\mathcal H$ for the best Hardy constant, the comparison with the all-pairs mean holds on a wider range.

$$
\mathcal H(B^{(s)}) < \frac{3}{2} \le \mathcal H(C^{(s)})
\qquad (s\ge 9).
$$

This gives a counterexample to the general equality proposed in [Pasteczka (2021), §4](https://doi.org/10.7153/mia-2021-24-60).

## Guide to the proof

The links below point to the corresponding lines in the English source.

| Result | Where to look |
| --- | --- |
| Sharp constant | [Theorem 1.1](./A02-Hardy-en.tex#L62-L68) and [proof in §3](./A02-Hardy-en.tex#L177-L215) |
| Strict separation of the two constants | [Corollary 1.2](./A02-Hardy-en.tex#L70-L72) and [integral comparison in §4](./A02-Hardy-en.tex#L216-L253) |
| Two-sided estimate for the deficit | [Corollary 1.3](./A02-Hardy-en.tex#L74-L81) |
| Nonattainment and characterization of extremizing sequences | [Corollary 1.4](./A02-Hardy-en.tex#L83-L92) |
| Discrete inequality for overlapping terminal blocks | [Lemma 2.3 and proof](./A02-Hardy-en.tex#L150-L175) |

**Why the boundary term matters.** After decreasing rearrangement, the first two means sum to $(3z_1+z_2)/2$. The negative boundary term in Lemma 2.3 absorbs the extra contribution from $z_2$. Tracking the gain in the first term during rearrangement then identifies the original first coordinate as the one that must carry almost all the mass.

**Open question.** [Section 4.1](./A02-Hardy-en.tex#L254-L264) locates the threshold for $\mathcal H(C^{(s)})=3/2$ in the interval $(8,11]$. The exact threshold remains undetermined. In particular, does equality hold at $s=9$ or $s=10$?

## 中文摘要

**两两算术平均的负阶幂平均及其最优 Hardy 常数**

对正项可和序列的每个前缀，先取不同下标对的算术平均，再取其 $-s$ 阶幂平均。本文证明，当 $s\ge 11$ 时，最优 Hardy 常数为 $3/2$。正项序列无法取到该常数。将总和归一化为一后，比值趋于最优常数的充要条件是首项趋于一。

当 $s\ge 9$ 时，计入对角项所得的最优常数严格小于 $3/2$，两种常数由此严格分离。去掉对角项后，常数从哪个参数值开始恒等于 $3/2$，仍有待确定。

> **人工智能使用声明**  
> 本研究使用 ChatGPT（OpenAI）进行文献检索、数学推理、证明生成及论文撰写。本文尚未经过同行评议。

[阅读中文源文件](./A02-Hardy-zh.tex)

## Build instructions

Each source is self-contained. Run XeLaTeX twice from the repository root to resolve cross-references. For the Chinese version, use a TeX distribution with xeCJK and Fandol fonts.

~~~sh
xelatex A02-Hardy-en.tex
xelatex A02-Hardy-en.tex

xelatex A02-Hardy-zh.tex
xelatex A02-Hardy-zh.tex
~~~

## Revision history and corrections

[Revision history](https://github.com/Newton032616/sharp-hardy-constant/commits/main/)

To report a proof gap, a related publication or a discrepancy between the two versions, please [open an issue](https://github.com/Newton032616/sharp-hardy-constant/issues) and identify the relevant theorem, equation or source line.
