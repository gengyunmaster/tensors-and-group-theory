# 数学符号与 Dirac 记号对照

## 一些数学简写

| 记号 | 含义 |
|---|---|
| $\mathbb{N}$ | 自然数集（正整数） |
| $\mathbb{Z}$ | 整数集。原文写作“正整数和负整数”；按通常约定，$\mathbb{Z}$ 也包含 $0$ |
| $\mathbb{R}$ | 实数集 |
| $\mathbb{C}$ | 复数集 |
| $\in$ | “是……的元素”“属于”。例如，$2\in\mathbb{R}$ 读作“$2$ 是一个实数” |
| $\notin$ | “不是……的元素”“不属于” |
| $\forall$ | “对所有……”“任意” |
| $\subset$ | “是……的子集” |
| $\equiv$ | 表示定义，即“定义为” |
| $f:A\to B$ | 表示映射 $f$ 把集合 $A$ 中的元素映到集合 $B$ 中 |
| $f:a\mapsto b$ | 表示映射 $f$ 把元素 $a$ 映为元素 $b$ |
| $\circ$ | 表示映射的复合。若 $f:A\to B$、$g:B\to C$，则 $f\circ g:A\to C$ 定义为 $(f\circ g)(a)\equiv f(g(a))$，也就是先施加 $g$，再施加 $f$ |
| $A\times B$ | 所有满足 $a\in A$、$b\in B$ 的有序对 $(a,b)$ 所构成的集合 $\{(a,b)\}$，称为集合 $A$ 与 $B$ 的笛卡儿积。它可以按显然的方式推广为 $n$ 重积 $A_1\times\cdots\times A_n$ |
| $\mathbb{R}^n$ | $\underbrace{\mathbb{R}\times\cdots\times\mathbb{R}}_{n\text{ 个}}$ |
| $\mathbb{C}^n$ | $\underbrace{\mathbb{C}\times\cdots\times\mathbb{C}}_{n\text{ 个}}$ |
| $\{A\mid Q\}$ | 表示满足条件 $Q$ 的 $A$ 所构成的集合。例如，所有偶数构成的集合可以写成 $\{x\in\mathbb{R}\mid x/2\in\mathbb{Z}\}$ |
| $\square$ | 表示证明或例题结束 |

## Dirac 记号对照表

下面汇总正文中量子力学的 Dirac 记号与标准数学记号之间的全部对应关系。

| 标准数学记号 | Dirac 记号 |
|---|---|
| 矢量 $\psi\in\mathcal{H}$ | $\lvert\psi\rangle$ |
| 对偶矢量 $L(\psi)$ | $\langle\psi\rvert$ |
| 内积 $(\psi\mid\phi)$ | $\langle\psi\mid\phi\rangle$ |
| $A(\psi)$，其中 $A\in\mathcal{L}(\mathcal{H})$ | $A\lvert\psi\rangle$ |
| $(\psi,A\phi)$ | $\langle\psi\rvert A\lvert\phi\rangle$ |
| $T_i{}^j e^i\otimes e_j$ | $\displaystyle\sum_{i,j}T_{ij}\lvert j\rangle\langle i\rvert$ |
| $e_i\otimes e_j$ | $\lvert i\rangle\lvert j\rangle$，或 $\lvert i,j\rangle$ |

> **译者注：**原表倒数第二行左右两边的指标位置并不一致，这里按原书排印保留。学习第 2、3 章时，应结合上下文区分基矢量的上、下标以及张量分量的指标位置。
