---
title: 概率论与数理统计-4 二维随机变量及其分布
description: 从联合分布函数与边缘分布出发，讲二维离散型与连续型的条件分布、独立性判据，最后讲二维随机变量函数的分布与可加性。
category: 数学
subject: 数学
subfield: 概率论与数理统计
topic: 二维随机变量及其分布
difficulty: 中等
date: "2026-12-02"
tags: [概率论与数理统计, 二维随机变量, 联合分布, 边缘分布, 条件分布, 独立性, 卷积公式]
draft: false
featured: false
---

## 二维随机变量及其分布函数

#### 多维随机变量

将随机试验 $E$ 的样本空间 $\Omega = \{\omega\}$ 上的 $n$ 个随机变量 $X_1(\omega), X_2(\omega), \cdots, X_n(\omega)$ 作为一个整体，构成一个 $n$ 维向量 $(X_1, X_2, \cdots, X_n)$，称为**$n$ 维随机变量**（**$n$ 维随机向量**）。它也可以看作 $\mathbb{R}^n$ 空间上的**随机点**的坐标。

二维随机变量就是 $n = 2$ 的情形：设 $X = X(\omega)$、$Y = Y(\omega)$ 是定义在样本空间 $\Omega = \{\omega\}$ 上的两个随机变量，则称向量 $(X, Y)$ 为**二维随机变量**（**二维随机向量**）。

> **注意**：$(X, Y)$ 是一个**整体**，不是两个各管各的随机变量的拼盘。$(X, Y)$ 落在平面上某个区域内是一个事件，因而有概率可言——这正是"联合分布"能成立的前提。

#### 二维随机变量及其概率分布

设 $(X, Y)$ 为二维随机变量，对任意实数 $x$、$y$，二元函数

$$
F(x, y) = P\{X \le x,\ Y \le y\}
$$

称为二维随机变量 $(X, Y)$ 的**分布函数**，或称为随机变量 $X$ 和 $Y$ 的**联合分布函数**。它表示随机事件 $\{X \le x\}$ 与 $\{Y \le y\}$ 同时发生的概率。这里逗号读作"且"，即 $\{X \le x,\ Y \le y\} = \{X \le x\} \cap \{Y \le y\}$。

**（1）几何意义。** 把 $(X, Y)$ 看成平面上随机点的坐标，则 $F(x, y)$ 在点 $(x, y)$ 处的函数值，就是随机点 $(X, Y)$ 落在以点 $(x, y)$ 为右上顶点的无穷矩形（左下方无限延伸的矩形）内的概率：

$$
F(x, y) = P\big((X, Y) \in (-\infty, x] \times (-\infty, y]\big)
$$

![二维分布函数的几何含义：随机点落在左下角无穷矩形内的概率](/notes-assets/ptms4-01-joint-distribution-function.svg)

**（2）矩形区域上的概率。** 若将随机点 $(X, Y)$ 落在矩形区域 $D = \{(x, y) \mid x_1 < x \le x_2,\ y_1 < y \le y_2\}$ 内记为事件，则其概率为

$$
P\{x_1 < X \le x_2,\ y_1 < Y \le y_2\} = F(x_2, y_2) - F(x_2, y_1) - F(x_1, y_2) + F(x_1, y_1)
$$

四项按"**右上 + 左下 − 左上 − 右下**"取值，也可记成"两条对角线上的两项相减"。

> **注意**：$F(x, y)$ 一般**不等于** $F_X(x)\cdot F_Y(y)$（$F_X$、$F_Y$ 是 $X$、$Y$ 各自的一维分布函数）。等号成立有严格条件——$X$ 与 $Y$ **相互独立**（§4.1 第 5 点）。把联合分布函数随手拆成两个一元分布函数的乘积，是本章最典型的错误。

#### 分布函数的性质

联合分布函数 $F(x, y)$ 具有以下五条性质：

**（1）非负性：** 对任意实数 $x$、$y$，有 $0 \le F(x, y) \le 1$。

**（2）规范性：** 对任意固定的 $y$，

$$
F(-\infty, y) = \lim_{x \to -\infty}F(x, y) = 0, \qquad F(x, -\infty) = \lim_{y \to -\infty}F(x, y) = 0
$$

且

$$
F(-\infty, -\infty) = 0, \qquad F(+\infty, +\infty) = 1
$$

> **记忆**：只要 $x$、$y$ 中**有一个**取 $-\infty$，$F(x, y)$ 一定为 $0$，例如 $F(-\infty, +\infty) = 0$。

**（3）单调不减性：** $F(x, y)$ 关于变量 $x$ 和 $y$ 分别单调不减。即对任意固定的 $y$，当 $x_2 > x_1$ 时 $F(x_2, y) \ge F(x_1, y)$；对任意固定的 $x$，当 $y_2 > y_1$ 时 $F(x, y_2) \ge F(x, y_1)$。

**（4）右连续性：** $F(x, y)$ 关于变量 $x$ 右连续，关于 $y$ 也右连续，即

$$
F(x + 0,\ y) = F(x, y), \qquad F(x,\ y + 0) = F(x, y)
$$

**（5）矩形非负性：** 对任意 $x_1 < x_2$、$y_1 < y_2$，下列不等式成立：

$$
P\{x_1 < X \le x_2,\ y_1 < Y \le y_2\} = F(x_2, y_2) - F(x_2, y_1) - F(x_1, y_2) + F(x_1, y_1) \ge 0
$$

即

$$
F(x_2, y_2) + F(x_1, y_1) \ge F(x_1, y_2) + F(x_2, y_1)
$$

**这五条性质是构成分布函数 $F(x, y)$ 的充要条件。**

:::tip 证明 · 五条性质是充要条件中的"必要性"
五条的必要性都来自事件关系：单调不减对应事件包含 $\{X \le x_1, Y \le y\} \subset \{X \le x_2, Y \le y\}$；右连续、下极限为 $0$、上极限为 $1$ 由概率的连续性（§1.5）得到；矩形非负性是矩形概率公式的左边本身为概率。**充分性**（满足五条即可作分布函数）本课只要求会用（见下面的反例），不必证明。
:::

:::example 例：满足前四条却不是分布函数的函数
取
$$
F(x, y) = \begin{cases}

1, & x + y \ge 0 \\[4pt]

0, & x + y < 0

\end{cases}
$$
它满足前四条性质（非负、规范性、单调不减、右连续），但不是分布函数。验证：取 $x_1 = y_1 = -1$、$x_2 = y_2 = 1$，则 $F(1, 1) = 1$、$F(-1, 1) = F(1, -1) = 1$（因 $x + y = 0 \ge 0$）、$F(-1, -1) = 0$，于是
$$
P\{-1 < X \le 1,\ -1 < Y \le 1\} = F(1, 1) - F(-1, 1) - F(1, -1) + F(-1, -1) = 1 - 1 - 1 + 0 = -1 < 0
$$
概率为负，矛盾。**矩形概率公式因此兼任"验伪器"：只要某个二元函数在某个矩形上算出负概率，它就不可能是联合分布函数。**
:::

以一句话对照一维与二维的分布函数：

| 对比维度 | 一维 $F(x) = P(X \le x)$ | 二维 $F(x, y) = P(X \le x,\ Y \le y)$ |
| :--- | :--- | :--- |
| **定义域** | 数轴 | 整个 $xOy$ 平面 |
| **单调性** | 单调不减 | 关于 $x$、关于 $y$ **分别**单调不减 |
| **连续性** | 右连续 | 关于 $x$、关于 $y$ **分别**右连续 |
| **下极限** | $F(-\infty) = 0$ | $F(x, -\infty) = F(-\infty, y) = F(-\infty, -\infty) = 0$ |
| **上极限** | $F(+\infty) = 1$ | $F(+\infty, +\infty) = 1$ |
| **区间概率** | $P(a < X \le b) = F(b) - F(a)$（两项） | 矩形公式（四项加减） |
| **几何图像** | 半直线 $(-\infty, x]$ | 无穷矩形 $(-\infty, x] \times (-\infty, y]$ |

> **学习提示**：$X$、$Y$ 各自的分布合起来**不足以**确定联合分布。设 $X$ 与 $Y$ 都只取 $0, 1$ 且 $P(X = 0) = P(X = 1) = \frac12$：若两者独立，四格概率都是 $\frac14$；若 $Y = X$（完全相依），则 $P(X = 0, Y = 0) = P(X = 1, Y = 1) = \frac12$、另两格为 $0$。两种情形的边缘分布**完全相同**，联合分布却截然不同——**联合分布多出来的那部分信息正是变量之间的关联**。

#### 二维随机变量的边缘分布函数

记 $X$ 和 $Y$ 的分布函数为 $F_X(x)$ 和 $F_Y(y)$，分别称它们为二维随机变量 $(X, Y)$ 关于 $X$ 和关于 $Y$ 的**边缘分布函数**。其中

$$
F_X(x) = P\{X \le x\} = P\{X \le x,\ Y < +\infty\} = F(x, +\infty)
$$

同理

$$
F_Y(y) = P\{Y \le y\} = F(+\infty, y)
$$

即边缘分布函数就是把另一个变量"放跑"到 $+\infty$ 之后剩下的结果：

$$
F_X(x) = \lim_{y \to +\infty}F(x, y), \qquad F_Y(y) = \lim_{x \to +\infty}F(x, y)
$$

> **注意**（三个极限别混）：$F(x, +\infty)$ 是 $X$ 的边缘分布函数，$F(+\infty, y)$ 是 $Y$ 的边缘分布函数，而 $F(+\infty, +\infty) = 1$ 只是规范性，什么信息也给不出。**只有让一个变量单独跑向 $+\infty$ 才取得到边缘。**

> **注意**：$+\infty$ 是**取极限**而不是把 $+\infty$ 当数代入。遇到分段函数必须按 $x$ 落在哪一段分开讨论（见 §4.1 例1），不能拿原式囫囵代一遍。

:::example 例 1 · 分段联合分布函数求边缘分布函数
**题目**： 设随机变量 $(X, Y)$ 具有分布函数
$$
F(x, y) = \begin{cases}

1 - 2e^{-y} + e^{-2y}, & 0 \le y < x \\[4pt]

1 - 2e^{-y} - e^{-2x} + 2e^{-(x + y)}, & 0 \le x < y \\[4pt]

0, & x < 0 \ \text{或}\ y < 0

\end{cases}
$$
求边缘分布函数 $F_X(x)$ 和 $F_Y(y)$。

**思路**： 仍用 $F_X(x) = F(x, +\infty)$，但要选"$y$ 能跑向 $+\infty$"的那一支：固定 $x \ge 0$ 后，只要 $y$ 足够大就有 $0 \le x < y$，故用第二支；同理 $F_Y(y)$ 固定 $y \ge 0$，让 $x \to +\infty$ 后落进 $x \ge y$ 那一支。

**解**： 当 $x \ge 0$ 时，取 $y > x$ 后令 $y \to +\infty$，用第二支：
$$
F_X(x) = F(x, +\infty) = 1 - 0 - e^{-2x} + 0 = 1 - e^{-2x}
$$
当 $x < 0$ 时 $F(x, y) \equiv 0$，故
$$
F_X(x) = \begin{cases}

1 - e^{-2x}, & x \ge 0 \\[4pt]

0, & x < 0

\end{cases}
$$
当 $y \ge 0$ 时，取 $x > y$ 后令 $x \to +\infty$，用第一支：
$$
F_Y(y) = F(+\infty, y) = 1 - 2e^{-y} + e^{-2y} = (1 - e^{-y})^2
$$
当 $y < 0$ 时 $F_Y(y) = 0$。于是
$$
F_Y(y) = \begin{cases}

1 - 2e^{-y} + e^{-2y}, & y \ge 0 \\[4pt]

0, & y < 0

\end{cases}
$$
:::

#### 二维随机变量的独立性

设 $X, Y$ 是两个随机变量，如果对于任意的实数 $x, y$，有

$$
P\{X \le x,\ Y \le y\} = P\{X \le x\}\cdot P\{Y \le y\}
$$

即

$$
F(x, y) = F_X(x)\cdot F_Y(y)
$$

则称随机变量 $X$ 和 $Y$ **相互独立**。

推广到 $n$ 维：设 $X_1, X_2, \cdots, X_n$ 为 $n$ 个随机变量，如果对于任意实数 $x_1, x_2, \cdots, x_n$ 都有

$$
F(x_1, x_2, \cdots, x_n) = F_{X_1}(x_1)F_{X_2}(x_2)\cdots F_{X_n}(x_n)
$$

则称 $X_1, X_2, \cdots, X_n$ **相互独立**。

**性质：** 设 $X_1, X_2, \cdots, X_n$ 相互独立，且 $g_1(x), g_2(x), \cdots, g_n(x)$ 均为连续函数，则 $g_1(X_1), g_2(X_2), \cdots, g_n(X_n)$ 也相互独立。

> **注意**（判定的方向性）：独立性是**全称命题**，必须对**一切** $x, y$ 验证；反之，否定独立性只需找到一个点使等号不成立。**判"独立"要算遍，判"不独立"找一个点就够。**

> **注意**（独立 ≠ 互斥）：概率皆正时，互斥的两事件恰**不独立**（知道一个发生就排除另一个）；"凑函数不破坏独立"是单向的，$g(X)$ 与 $h(Y)$ 独立推不出 $X$ 与 $Y$ 独立。

> **注意**（$n \ge 3$ 时的坑）：$n$ 个变量**两两独立**推不出**相互独立**——后者要求整体 $F = \prod F_{X_i}$，核对对象是全体 $n$ 元组而非 $C_n^2$ 个二元组；反过来"相互独立 $\Rightarrow$ 两两独立"成立。

> **记忆**：$F(x, y) = F_X(x)F_Y(y)$ 与 $f(x, y) = f_X(x)f_Y(y)$、$p_{ij} = p_{i\cdot}p_{\cdot j}$ 是同一件事的三种写法，分别对应"一般 / 连续型 / 离散型"。

:::example 例 2 · 二维指数分布 · 边缘与独立性
**题目**： 设随机变量 $(X, Y)$ 具有分布函数
$$
F(x, y) = \begin{cases}

1 - e^{-\lambda x} - e^{-\lambda y} + e^{-\lambda(x + y)}, & x \ge 0,\ y \ge 0 \\[4pt]

0, & \text{其他}

\end{cases}
$$
这个分布被称为**二维指数分布**，其中参数 $\lambda > 0$。（1）求边缘分布函数 $F_X(x)$ 和 $F_Y(y)$；（2）判断 $X$ 和 $Y$ 的独立性。

**思路**： 第（1）问套 $F_X(x) = F(x, +\infty)$，注意 $x < 0$ 那一支要单独讨论。第（2）问把两个边缘分布函数相乘，与原联合分布函数逐段比对——若处处相等即独立。

**解**：

（1）当 $x \ge 0$ 时，令 $y \to +\infty$，得
$$
F_X(x) = F(x, +\infty) = 1 - e^{-\lambda x} - 0 + 0 = 1 - e^{-\lambda x}
$$
当 $x < 0$ 时 $F(x, y) \equiv 0$，故 $F_X(x) = 0$。合起来
$$
F_X(x) = \begin{cases}

1 - e^{-\lambda x}, & x \ge 0 \\[4pt]

0, & x < 0

\end{cases}
$$
由 $x$、$y$ 的对称性同理
$$
F_Y(y) = \begin{cases}

1 - e^{-\lambda y}, & y \ge 0 \\[4pt]

0, & y < 0

\end{cases}
$$
（2）当 $x \ge 0$、$y \ge 0$ 时，
$$
F_X(x)F_Y(y) = (1 - e^{-\lambda x})(1 - e^{-\lambda y}) = 1 - e^{-\lambda x} - e^{-\lambda y} + e^{-\lambda(x + y)} = F(x, y)
$$
而当 $x < 0$ 或 $y < 0$ 时两边同为 $0$。故对一切 $x, y$ 有 $F(x, y) = F_X(x)F_Y(y)$，即 $X$ 与 $Y$ **相互独立**。
:::

## 二维离散型随机变量

#### 定义

如果二维随机变量 $(X, Y)$ 可能取的值（有序数对）为有限对或可列无限对，则称 $(X, Y)$ 为**二维离散型随机变量**。

显然，$(X, Y)$ 为二维离散型随机变量，当且仅当 $X$ 和 $Y$ 均为离散型随机变量。

#### 联合分布律

设二维离散型随机变量 $(X, Y)$ 所有可能的取值为 $(x_i, y_j)$（$i, j = 1, 2, \cdots$），记

$$
p_{ij} = P\{X = x_i,\ Y = y_j\} \qquad (i, j = 1, 2, \cdots)
$$

则称上式为二维随机变量 $(X, Y)$ 的**分布律**，或 $X$ 和 $Y$ 的**联合分布律**。

由概率的定义有

$$
p_{ij} \ge 0, \qquad \sum_{i}\sum_{j}p_{ij} = 1
$$

我们也能用表格来表示 $X$ 和 $Y$ 的联合分布律：

| $X \backslash Y$ | $y_1$ | $y_2$ | $\cdots$ | $y_j$ | $\cdots$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $x_1$ | $p_{11}$ | $p_{12}$ | $\cdots$ | $p_{1j}$ | $\cdots$ |
| $x_2$ | $p_{21}$ | $p_{22}$ | $\cdots$ | $p_{2j}$ | $\cdots$ |
| $\vdots$ | $\vdots$ | $\vdots$ | | $\vdots$ | |
| $x_i$ | $p_{i1}$ | $p_{i2}$ | $\cdots$ | $p_{ij}$ | $\cdots$ |
| $\vdots$ | $\vdots$ | $\vdots$ | | $\vdots$ | |

> **注意**：① $p_{ij}$ 的双下标顺序固定为"**先 $X$ 后 $Y$**"，写反了整张表就转置；② 规范性 $\sum\limits_i\sum\limits_j p_{ij} = 1$ 与一维的 $\sum_i p_i = 1$ 地位相同：**分布律里带未知常数时，第一步永远是用规范性把它定出来，算完再回代验算**。

#### 联合分布函数

离散型随机变量 $(X, Y)$ 的联合分布函数为

$$
F(x, y) = P\{X \le x,\ Y \le y\} = \sum_{x_i \le x}\sum_{y_j \le y}p_{ij}
$$

即对一切满足不等式 $x_i \le x$、$y_j \le y$ 的 $p_{ij}$ 求和。它是平面上的**阶梯函数**，只在各格点 $(x_i, y_j)$ 处跳跃。

于是任一事件 $\{(X, Y) \in D\}$ 的概率就是把落在 $D$ 内的格点概率相加：

$$
P\big((X, Y) \in D\big) = \sum_{(x_i, y_j) \in D}p_{ij}
$$

> **技巧**："求概率"这一步实际退化为"**在表上圈格子**"——先把 $D$ 在表格上画出来，再把圈中的 $p_{ij}$ 加总。目标区域较大时优先走对立事件（§3.2）。

:::example 例 1 · 三球不放回 · 联合分布律与 P(X ≥ Y)
**题目**： 一口袋中有三个球，它们依次标有数字 $1, 2, 2$。从这口袋中任取一球后不放回，再从袋中任取一球。设每次取球时袋中各个球被取到的可能性相同，$X$、$Y$ 分别记第一次、第二次取得的球上标有的数字。（1）求 $(X, Y)$ 的联合分布律；（2）求 $P\{X \ge Y\}$。

**思路**： 两次取球是**不放回**抽样，把两个标 $2$ 的球看作不同的球（记为 $2_a$、$2_b$），样本空间就有 $3 \times 2 = 6$ 个等可能的样本点（古典概型，§1.3）。把 6 个样本点按 $(X, Y)$ 的取值归并成四格，即得联合分布律。

**解**： 记三个球为 $1$、$2_a$、$2_b$，则
$$
\Omega = \{(1, 2_a), (1, 2_b), (2_a, 1), (2_a, 2_b), (2_b, 1), (2_b, 2_a)\}
$$
含 $6$ 个等可能样本点，每个的概率为 $\frac{1}{6}$。按 $(X, Y)$ 的取值归并：
$$
P\{X = 1, Y = 2\} = \frac{2}{6} = \frac{1}{3}, \quad P\{X = 2, Y = 1\} = \frac{1}{3}, \quad P\{X = 2, Y = 2\} = \frac{2}{6} = \frac{1}{3}, \quad P\{X = 1, Y = 1\} = 0
$$

| $X \backslash Y$ | $1$ | $2$ | 行和 |
| :---: | :---: | :---: | :---: |
| $1$ | $0$ | $\frac{1}{3}$ | $\frac{1}{3}$ |
| $2$ | $\frac{1}{3}$ | $\frac{1}{3}$ | $\frac{2}{3}$ |
| 列和 | $\frac{1}{3}$ | $\frac{2}{3}$ | $1$ |

（2）满足 $X \ge Y$ 的格点为 $(1,1)$、$(2,1)$、$(2,2)$：
$$
P\{X \ge Y\} = 0 + \frac{1}{3} + \frac{1}{3} = \frac{2}{3}
$$
:::

#### 边缘分布律

设 $(X, Y)$ 是二维离散型随机变量，其概率分布为 $P\{X = x_i,\ Y = y_j\} = p_{ij}$（$i, j = 1, 2, \cdots$），则 $X$ 的边缘分布律为

$$
P\{X = x_i\} = P\{X = x_i,\ Y < +\infty\} = \sum_{j = 1}^{\infty}P\{X = x_i,\ Y = y_j\} = \sum_{j = 1}^{\infty}p_{ij} = p_{i\cdot} \qquad (i = 1, 2, \cdots)
$$

同理，$Y$ 的边缘分布律为

$$
P\{Y = y_j\} = \sum_{i = 1}^{\infty}P\{X = x_i,\ Y = y_j\} = \sum_{i = 1}^{\infty}p_{ij} = p_{\cdot j} \qquad (j = 1, 2, \cdots)
$$

$X$ 的边缘分布函数为

$$
F_X(x) = P\{X \le x\} = \sum_{x_i \le x}P\{X = x_i\} = \sum_{x_i \le x}p_{i\cdot}
$$

$Y$ 的边缘分布函数为

$$
F_Y(y) = P\{Y \le y\} = \sum_{y_j \le y}p_{\cdot j}
$$

读表的口诀是：**扫掉谁，就得到另一个**——横向把一行加起来，被扫掉的是 $Y$，剩下的是 $X$ 的分布律。

> **注意**：**行和给的是 $X$ 的分布律，不是 $Y$ 的**。稳妥的记法是从求和号看：$p_{i\cdot} = \sum_j p_{ij}$ 里 $i$ 固定、对 $j$ 求和，而 $i$ 是 $X$ 的下标，固定下来的自然是 $X$ 的取值。

:::example 例 2 · 由条件反求联合分布律
**题目**： 已知随机变量 $X$ 和 $Y$ 的概率分布为
$$
X \sim \begin{pmatrix} -1 & 0 & 1 \\ \frac{1}{4} & \frac{1}{2} & \frac{1}{4} \end{pmatrix}, \qquad Y \sim \begin{pmatrix} 0 & 1 \\ \frac{1}{2} & \frac{1}{2} \end{pmatrix}
$$
且 $P\{XY = 0\} = 1$，求 $X$ 和 $Y$ 的联合分布律。

**思路**： $P\{XY = 0\} = 1$ 是**一整条约束**，它等价于 $P\{XY \ne 0\} = 0$，即所有使 $XY \ne 0$ 的格点概率为零。再把每行、每列的概率按已知的边缘概率"扣减"出来。

**解**： 由 $P\{XY = 0\} = 1$ 得
$$
P\{XY \ne 0\} = P\{X = -1, Y = 1\} + P\{X = 1, Y = 1\} = 0
$$
即 $P\{X = -1, Y = 1\} = P\{X = 1, Y = 1\} = 0$。再由边缘概率逐格扣减：
$$
P\{X = -1, Y = 0\} = \frac{1}{4} - 0 = \frac{1}{4}, \qquad P\{X = 1, Y = 0\} = \frac{1}{4} - 0 = \frac{1}{4}
$$
$$
P\{X = 0, Y = 0\} = \frac{1}{2} - \frac{1}{4} - \frac{1}{4} = 0, \qquad P\{X = 0, Y = 1\} = \frac{1}{2} - 0 = \frac{1}{2}
$$
故 $X, Y$ 的联合分布律为

| $X \backslash Y$ | $0$ | $1$ | 行和 |
| :---: | :---: | :---: | :---: |
| $-1$ | $\frac{1}{4}$ | $0$ | $\frac{1}{4}$ |
| $0$ | $0$ | $\frac{1}{2}$ | $\frac{1}{2}$ |
| $1$ | $\frac{1}{4}$ | $0$ | $\frac{1}{4}$ |
| 列和 | $\frac{1}{2}$ | $\frac{1}{2}$ | $1$ |
:::

#### 条件分布律

设 $(X, Y)$ 是二维离散型随机变量。对于固定的 $j$，若 $P\{Y = y_j\} > 0$，则称

$$
P\{X = x_i \mid Y = y_j\} = \frac{P\{X = x_i,\ Y = y_j\}}{P\{Y = y_j\}} = \frac{p_{ij}}{p_{\cdot j}} \qquad (i = 1, 2, \cdots)
$$

为在 $Y = y_j$ 条件下随机变量 $X$ 的**条件分布律**。

对于固定的 $i$，若 $P\{X = x_i\} > 0$，则称

$$
P\{Y = y_j \mid X = x_i\} = \frac{P\{X = x_i,\ Y = y_j\}}{P\{X = x_i\}} = \frac{p_{ij}}{p_{i\cdot}} \qquad (j = 1, 2, \cdots)
$$

为在 $X = x_i$ 条件下随机变量 $Y$ 的**条件分布律**。

> **注意**：条件分布律仍是分布律，对固定的 $j$ 有 $\sum\limits_i \dfrac{p_{ij}}{p_{\cdot j}} = \dfrac{p_{\cdot j}}{p_{\cdot j}} = 1$——**这个"逐行归一"的验算最省事**；另外条件分布只在分母非零时有定义，$p_{\cdot j} = 0$ 时该条件分布不存在。

#### 独立性

对于二维离散型随机变量 $(X, Y)$，$X$ 与 $Y$ 相互独立的**充要条件**为

$$
P\{X = x_i,\ Y = y_j\} = P\{X = x_i\}\cdot P\{Y = y_j\} \qquad (i, j = 1, 2, \cdots)
$$

即

$$
p_{ij} = p_{i\cdot}\cdot p_{\cdot j}
$$

也就是说：联合分布律表里**每一个格子都等于它所在那一行的行和乘所在那一列的列和**

> **注意**：核对时**必须逐个格子算，包括 $p_{ij} = 0$ 的格子**。只有当某格 $p_{ij} = 0$ 而它所在的行和、列和都大于零时，才能断言"$0 \ne p_{i\cdot}p_{\cdot j}$，故不独立"；若该格的行和或列和本来就为 $0$（这个取值根本取不到），它并不构成反例。只查非零格子、或见 $0$ 就下结论，都是常见的失分点。

> **技巧**（判独立性的两个小技巧）：
> ① **查零格**：找到"格子为 $0$ 而行和、列和皆正"的格子，一步否定独立性；
> ② **看秩**：把分布律写成概率矩阵 $A = (p_{ij})$，则 $X$ 与 $Y$ 独立 $\iff \operatorname{rank}(A) = 1$（各行、各列成比例）。此招只在选择题里用，大题必须写出完整的等式验证。

> **记忆**：$p_{ij} = p_{i\cdot}p_{\cdot j}$ 的直观含义是"**行和 × 列和还原格子**"；反之，两张边缘表相同绝不意味着独立——边缘表里根本没有"配对"信息。

:::example 例 3 · 摸球模型 · 联合分布律与条件分布律
**题目**： 盒子里有 2 个黑球、2 个红球、2 个白球，从中随机任取 2 个球，以 $X$ 表示取得的黑球个数，以 $Y$ 表示取得的红球个数。（1）试写出 $X$ 和 $Y$ 的联合分布律；（2）求概率 $P\{X + Y \le 1\}$；（3）求 $X$ 的边缘分布律；（4）求条件概率 $P\{Y = 1 \mid X = 0\}$；（5）判断 $X$ 和 $Y$ 的独立性。

**思路**： 这是**不放回、无顺序**的抽样，样本点用组合数计：从 6 个球中取 2 个共 $C_6^2 = 15$ 种等可能取法。取到 $i$ 黑、$j$ 红时必取 $2 - i - j$ 个白球，概率为 $\dfrac{C_2^i C_2^j C_2^{2-i-j}}{C_6^2}$（$i + j \le 2$，否则为 $0$）。表格做好后，第（2）（3）（4）（5）问都是"读表"。

**解**：

（1）$X, Y$ 都取值 $0, 1, 2$，且 $i + j \le 2$：
$$
P\{X = 0, Y = 0\} = \frac{C_2^2}{C_6^2} = \frac{1}{15}
$$
$$
P\{X = 0, Y = 1\} = \frac{C_2^0 C_2^1 C_2^1}{C_6^2} = \frac{4}{15} = P\{X = 1, Y = 0\} = P\{X = 1, Y = 1\}
$$
$$
P\{X = 0, Y = 2\} = \frac{C_2^2}{C_6^2} = \frac{1}{15} = P\{X = 2, Y = 0\}
$$
$$
P\{X = 1, Y = 2\} = 0 = P\{X = 2, Y = 1\} = P\{X = 2, Y = 2\}
$$
故联合分布律为

| $X \backslash Y$ | $0$ | $1$ | $2$ | 行和 |
| :---: | :---: | :---: | :---: | :---: |
| $0$ | $\frac{1}{15}$ | $\frac{4}{15}$ | $\frac{1}{15}$ | $\frac{2}{5}$ |
| $1$ | $\frac{4}{15}$ | $\frac{4}{15}$ | $0$ | $\frac{8}{15}$ |
| $2$ | $\frac{1}{15}$ | $0$ | $0$ | $\frac{1}{15}$ |
| 列和 | $\frac{2}{5}$ | $\frac{8}{15}$ | $\frac{1}{15}$ | $1$ |

（2）满足 $X + Y \le 1$ 的格点为 $(0,0)$、$(0,1)$、$(1,0)$：
$$
P\{X + Y \le 1\} = \frac{1}{15} + \frac{4}{15} + \frac{4}{15} = \frac{9}{15} = \frac{3}{5}
$$
（3）由行和得
$$
P\{X = 0\} = \frac{1}{15} + \frac{4}{15} + \frac{1}{15} = \frac{2}{5}, \quad P\{X = 1\} = \frac{4}{15} + \frac{4}{15} = \frac{8}{15}, \quad P\{X = 2\} = \frac{1}{15}
$$
即
$$
X \sim \begin{pmatrix} 0 & 1 & 2 \\ \frac{2}{5} & \frac{8}{15} & \frac{1}{15} \end{pmatrix}
$$
（4）由条件分布律
$$
P\{Y = 1 \mid X = 0\} = \frac{P\{Y = 1,\ X = 0\}}{P\{X = 0\}} = \frac{4/15}{2/5} = \frac{2}{3}
$$
（5）取格点 $(2, 2)$：$P\{X = 2,\ Y = 2\} = 0$，而 $P\{X = 2\} = P\{Y = 2\} = \dfrac{1}{15}$，故 $P\{X = 2, Y = 2\} \ne P\{X = 2\}P\{Y = 2\}$，所以 $X$ 与 $Y$ **不独立**。
:::

:::example 例 4 · 指示变量 · 联合分布律与独立性
**题目**： 某箱装有 100 件产品，其中一、二、三等品分别为 80、10、10 件。现从中随机抽取一件，记
$$
X_i = \begin{cases} 1, & \text{抽到 } i \text{ 等品} \\ 0, & \text{其他} \end{cases} \qquad (i = 1, 2, 3)
$$
求：（1）随机变量 $X_1$ 与 $X_2$ 的联合分布律和边缘分布律；（2）判断 $X_1$ 与 $X_2$ 的独立性。

**思路**： 关键是把四个格子翻译成"抽到几等品"：$\{X_1 = 0, X_2 = 0\} = \{X_3 = 1\}$、$\{X_1 = 0, X_2 = 1\} = \{X_2 = 1\}$、$\{X_1 = 1, X_2 = 0\} = \{X_1 = 1\}$，而 $\{X_1 = 1, X_2 = 1\}$ 是**不可能事件**（一件产品不能既是一等品又是二等品）。

**解**： （1）$X_1, X_2$ 都取值 $0, 1$，且
$$
P\{X_1 = 0, X_2 = 0\} = P\{X_3 = 1\} = \frac{10}{100} = \frac{1}{10}
$$
$$
P\{X_1 = 0, X_2 = 1\} = P\{X_2 = 1\} = \frac{1}{10}, \qquad P\{X_1 = 1, X_2 = 0\} = P\{X_1 = 1\} = \frac{8}{10} = \frac{4}{5}
$$
$$
P\{X_1 = 1, X_2 = 1\} = 0
$$
故联合分布律为

| $X_1 \backslash X_2$ | $0$ | $1$ | 行和 |
| :---: | :---: | :---: | :---: |
| $0$ | $\frac{1}{10}$ | $\frac{1}{10}$ | $\frac{1}{5}$ |
| $1$ | $\frac{4}{5}$ | $0$ | $\frac{4}{5}$ |
| 列和 | $\frac{9}{10}$ | $\frac{1}{10}$ | $1$ |

边缘分布律为
$$
X_1 \sim \begin{pmatrix} 0 & 1 \\ \frac{1}{5} & \frac{4}{5} \end{pmatrix}, \qquad X_2 \sim \begin{pmatrix} 0 & 1 \\ \frac{9}{10} & \frac{1}{10} \end{pmatrix}
$$
（2）$P\{X_1 = 1, X_2 = 1\} = 0$，而 $P\{X_1 = 1\}P\{X_2 = 1\} = \dfrac{4}{5} \times \dfrac{1}{10} = \dfrac{2}{25} \ne 0$，故 $X_1$ 与 $X_2$ **不独立**。
:::

> 其余 $1$ 道同类例题（利用秩判独立·反求参数）见 概率论与数理统计-4 习题（含解答），需要练手时去那里取。

## 二维连续型随机变量

### 二维连续型随机变量及其分布

#### 定义

设二维随机变量 $(X, Y)$ 的分布函数为 $F(x, y)$。如果存在非负可积的二元函数 $f(x, y)$，使得对任意实数 $x$、$y$ 有

$$
F(x, y) = P\{X \le x,\ Y \le y\} = \int_{-\infty}^{x}\int_{-\infty}^{y}f(u, v)\,du\,dv
$$

则称 $(X, Y)$ 为**二维连续型随机变量**，函数 $f(x, y)$ 为二维随机变量 $(X, Y)$ 的**概率密度**，或称为随机变量 $X$ 和 $Y$ 的**联合密度函数**。

> **注意**：若 $(X, Y)$ 为二维连续型随机变量，则 $X$ 和 $Y$ 都是连续型随机变量；反之，若 $X$ 或 $Y$ 有一个是非连续型随机变量，则 $X$ 和 $Y$ 不可能有联合密度函数 $f(x, y)$。

#### 联合密度函数的性质

**（1）非负性：** $f(x, y) \ge 0$；

**（2）规范性：**

$$
\int_{-\infty}^{+\infty}\int_{-\infty}^{+\infty}f(x, y)\,dx\,dy = 1
$$

**上述两条是构成联合密度函数的充要条件。**

**（3）** 设 $G$ 是 $xOy$ 平面上任一区域，则点 $(X, Y)$ 落在 $G$ 内的概率为

$$
P\{(X, Y) \in G\} = \iint_G f(x, y)\,dx\,dy
$$

**（4）** 若 $f(x, y)$ 在点 $(x, y)$ 处连续，则

$$
f(x, y) = \frac{\partial^2 F(x, y)}{\partial x\,\partial y}
$$

性质（2）的几何含义是"密度曲面与 $xOy$ 平面之间的总体积为 $1$"；性质（3）说明区域概率等于 $G$ 上方、密度曲面下方的**体积**。

| 对比维度 | 二维离散型 | 二维连续型 |
| :--- | :--- | :--- |
| **描述工具** | 联合分布律 $p_{ij}$（一张表） | 联合密度 $f(x, y)$（一张曲面） |
| **规范性** | $\sum\limits_i\sum\limits_j p_{ij} = 1$ | $\displaystyle\iint_{\mathbb{R}^2}f\,dx\,dy = 1$ |
| **分布函数** | $\sum\limits_{x_i \le x}\sum\limits_{y_j \le y}p_{ij}$ | $\displaystyle\int_{-\infty}^{x}\int_{-\infty}^{y}f(u, v)\,du\,dv$ |
| **区域概率** | 格点求和（圈格子） | 二重积分 |
| **与工具的关系** | $p_{ij} = F$ 在 $(x_i, y_j)$ 处的跳跃量 | $f = \dfrac{\partial^2 F}{\partial x\,\partial y}$ |
| **单点概率** | 一般 $> 0$ | 恒为 $0$，边界与端点不相干 |

> **解题套路**（两步走）：
> ① **定常数**——把 $f$ 在其非零区域上做二重积分并令其为 $1$，解出未知常数；
> ② **算概率**——画出 $D$ 的图形，与"$f$ 非零的区域"求交（**交集之外 $f = 0$，积分限只看交集**），再用 X 型或 Y 型定限做二重积分。
>
> 若 $f$ 在某区域上为**常数**，则第 ② 步可直接用**面积之比**：概率 $= \dfrac{D \cap \{\text{非零区域}\}\text{ 的面积}}{\{\text{非零区域}\}\text{ 的面积}}$——这是 §1.4 几何概型在二维的推广。

:::example 例 1 · 矩形区域上的密度 · 定常数、算概率、求分布函数
**题目**： 设二维随机变量 $(X, Y)$ 的密度函数为
$$
f(x, y) = \begin{cases}

Cxy, & 0 \le x \le 1,\ 0 \le y \le 1 \\[4pt]

0, & \text{其他}

\end{cases}
$$
求：（1）常数 $C$；（2）$P\{X + Y < 1\}$；（3）联合分布函数 $F(x, y)$。

**思路**： 非零区域是单位正方形（矩形型），故第（1）问的二重积分可拆成两个一元积分之积。第（2）问把事件翻译成"直线 $x + y = 1$ 左下方与正方形的交"，按 X 型定限。第（3）问的关键是**以 $(x, y)$ 为顶点的窗口矩形在正方形上滑动**，看它覆盖了正方形的哪一块——有几种覆盖方式就分几段。

**解**： （1）由规范性
$$
1 = \int_{-\infty}^{+\infty}\int_{-\infty}^{+\infty}f(x, y)\,dx\,dy = \int_0^1\int_0^1 Cxy\,dx\,dy = C\int_0^1x\,dx\cdot\int_0^1y\,dy = C\cdot\frac12\cdot\frac12 = \frac{C}{4}
$$
故 $C = 4$，即 $f(x, y) = 4xy$（$0 \le x, y \le 1$）。

（2）$f$ 的非零区域与半平面 $x + y < 1$ 的交是三角形 $0 \le y \le 1 - x$、$0 \le x \le 1$：
$$
P\{X + Y < 1\} = \int_0^1dx\int_0^{1 - x}4xy\,dy = \int_0^1 2x\Big[y^2\Big]_0^{1 - x}dx = \int_0^1 2x(1 - x)^2dx = \frac{1}{6}
$$
（末一步：$\displaystyle\int_0^1(2x - 4x^2 + 2x^3)dx = 1 - \frac43 + \frac12 = \frac16$ ✓）

（3）$F(x, y) = \displaystyle\int_{-\infty}^{x}\int_{-\infty}^{y}f(u, v)\,dv\,du$，按窗口矩形与单位正方形的交叠方式分五种情形：
- ① 当 $x < 0$ 或 $y < 0$ 时，窗口与正方形无交，$F(x, y) = 0$；
- ② 当 $0 \le x < 1$、$0 \le y < 1$ 时，交为 $[0, x] \times [0, y]$，$F = \displaystyle\int_0^x\int_0^y 4uv\,dv\,du = x^2y^2$；
- ③ 当 $0 \le x < 1$、$y \ge 1$ 时，$y$ 方向已被正方形"截断"，$F = \displaystyle\int_0^x\int_0^1 4uv\,dv\,du = x^2$；
- ④ 当 $x \ge 1$、$0 \le y < 1$ 时，同理 $F = \displaystyle\int_0^1\int_0^y 4uv\,dv\,du = y^2$；
- ⑤ 当 $x \ge 1$、$y \ge 1$ 时，窗口盖住整个正方形，$F = 1$。

综上
$$
F(x, y) = \begin{cases}

0, & x < 0\ \text{或}\ y < 0 \\[4pt]

x^2y^2, & 0 \le x < 1,\ 0 \le y < 1 \\[4pt]

x^2, & 0 \le x < 1,\ y \ge 1 \\[4pt]

y^2, & x \ge 1,\ 0 \le y < 1 \\[4pt]

1, & x \ge 1,\ y \ge 1

\end{cases}
$$

![例 1 的密度非零区域：矩形上的二重积分](/notes-assets/ptms4-02-continuous-example-1.svg)
:::

#### 边缘概率密度

设 $(X, Y)$ 是二维连续型随机变量，它的概率密度函数为 $f(x, y)$，则由 $X$ 的边缘分布函数

$$
F_X(x) = F(x, +\infty) = \int_{-\infty}^{x}\left[\int_{-\infty}^{+\infty}f(x, y)\,dy\right]dx
$$

求导得 $X$ 的边缘密度函数

$$
f_X(x) = F_X'(x) = \int_{-\infty}^{+\infty}f(x, y)\,dy
$$

同理，$Y$ 的边缘分布函数为

$$
F_Y(y) = F(+\infty, y) = \int_{-\infty}^{y}\left[\int_{-\infty}^{+\infty}f(x, y)\,dx\right]dy
$$

其密度函数为

$$
f_Y(y) = F_Y'(y) = \int_{-\infty}^{+\infty}f(x, y)\,dx
$$

分别称 $f_X(x)$ 和 $f_Y(y)$ 为 $(X, Y)$ 关于 $X$ 和关于 $Y$ 的**边缘概率密度**。

| 要点 | 具体做法 | 常见错误 |
| :--- | :--- | :--- |
| **积掉谁** | 求 $f_X(x)$ 就对 $y$ 积分（$x$ 当常数）；求 $f_Y(y)$ 就对 $x$ 积分 | 积错变量、或把积分变量与被积函数里的字母混用 |
| **定限靠画图** | $f$ 只在非零区域 $G$ 上非零，内层上下限由"固定一个变量后直线穿过 $G$ 的进出点"给出 | 直接写 $-\infty$ 到 $+\infty$，或凭空抄区间 |
| **必须写分段** | 结果是**一元分段函数**，写清"在哪个区间用这个式子、其余为 $0$" | 只写表达式不写范围，或漏"其他"分支 |

> **注意**：$f_X(x) = \displaystyle\int_{-\infty}^{+\infty}f(x, y)\,dy$ 里 $y$ 是**积分变量**，积完必须消失，**绝不能写成 $\int f(x, x)dx$**；若嫌 $y$ 与上下限混淆，可换中性字母写成 $\int f(x, t)\,dt$。

:::example 例 2 · 三角形均匀分布 · 边缘密度
**题目**： 设二维随机变量 $(X, Y)$ 服从 $G$ 上的均匀分布，其中 $G$ 是由 $x - y = 0$、$x + y = 2$ 与 $y = 0$ 围成的三角形区域。求边缘概率密度 $f_X(x)$。

**思路**： 先把 $G$ 画出来：三条直线交于 $(0,0)$、$(2,0)$、$(1,1)$，是底边为 $2$、高为 $1$ 的三角形，$S_G = 1$，故 $f \equiv 1$。再由"固定 $x$ 的竖线穿 $G$"分段：$x \le 1$ 时上边界是 $y = x$，$x > 1$ 时上边界是 $y = 2 - x$。

**解**： $G$ 的顶点为 $(0,0)$、$(2,0)$、$(1,1)$，$S_G = \dfrac12 \times 2 \times 1 = 1$，故
$$
f(x, y) = \begin{cases}1, & (x, y) \in G \\[4pt] 0, & \text{其他}\end{cases}
$$
当 $0 < x \le 1$ 时，竖线从 $y = 0$ 穿到 $y = x$；当 $1 < x < 2$ 时，从 $y = 0$ 穿到 $y = 2 - x$。故
$$
f_X(x) = \int_{-\infty}^{+\infty}f(x, y)\,dy = \begin{cases}

\displaystyle\int_0^x 1\,dy = x, & 0 < x \le 1 \\[8pt]

\displaystyle\int_0^{2 - x}1\,dy = 2 - x, & 1 < x < 2 \\[8pt]

0, & \text{其他}

\end{cases}
$$

![例 2 的密度非零区域：三角形区域](/notes-assets/ptms4-03-continuous-example-2.svg)
:::

#### 条件概率密度

设二维随机变量 $(X, Y)$ 的概率密度为 $f(x, y)$。若对于固定的 $y$，$f_Y(y) > 0$，则称

$$
f_{X \mid Y}(x \mid y) = \frac{f(x, y)}{f_Y(y)}
$$

为在 $Y = y$ 的条件下 $X$ 的**条件概率密度**。若对于固定的 $x$，$f_X(x) > 0$，则称

$$
f_{Y \mid X}(y \mid x) = \frac{f(x, y)}{f_X(x)}
$$

为在 $X = x$ 的条件下 $Y$ 的**条件概率密度**。

:::tip 证明 · 条件密度的来历
把 $P\{X \le x \mid Y = y\}$ 看成 $h \to 0$ 时 $P\{X \le x \mid y \le Y \le y + h\}$ 的极限，即
$$
P\{X \le x \mid Y = y\} = \lim_{h \to 0}P\{X \le x \mid y \le Y \le y + h\} = \lim_{h \to 0}\frac{P\{X \le x,\ y \le Y \le y + h\}}{P\{y \le Y \le y + h\}}
$$
$$
= \lim_{h \to 0}\frac{\displaystyle\int_{-\infty}^{x}\int_{y}^{y + h}f(u, v)\,dv\,du}{\displaystyle\int_{y}^{y + h}f_Y(v)\,dv} = \lim_{h \to 0}\frac{h\displaystyle\int_{-\infty}^{x}f(u, y + \theta h)\,du}{h\,f_Y(y + \theta h)} \qquad (0 < \theta < 1,\ \text{积分中值定理})
$$
$$
= \frac{\displaystyle\int_{-\infty}^{x}f(u, y)\,du}{f_Y(y)} = \int_{-\infty}^{x}\frac{f(u, y)}{f_Y(y)}\,du \triangleq \int_{-\infty}^{x}f_{X \mid Y}(u \mid y)\,du
$$
最后一式说明：条件密度 $f_{X \mid Y}(\cdot \mid y)$ 的变上限积分正是条件分布函数 $P\{X \le x \mid Y = y\}$。
:::

> **注意**：条件密度的两个易错处：① 分母是**边缘**密度，不是联合密度；② 条件 $Y = y$ 必须落在 $f_Y(y) > 0$ 的范围内，否则条件密度无意义（连续型下 $P\{Y = y\} = 0$，条件概率只能靠"$h \to 0$"的极限来定义）。

:::example 例 3 · 抛物线型区域 · 条件密度与条件概率
**题目**： 已知二维随机变量 $(X, Y)$ 的概率密度为
$$
f(x, y) = \begin{cases}

6, & 0 < x^2 < y < x < 1 \\[4pt]

0, & \text{其他}

\end{cases}
$$
求：（1）$f_{Y \mid X}(y \mid x)$；（2）$P\left\{Y \le \dfrac13 \mid X = \dfrac12\right\}$；（3）$P\left\{Y \le \dfrac13 \mid X > \dfrac12\right\}$。

**思路**： 非零区域夹在抛物线 $y = x^2$ 与直线 $y = x$ 之间（$0 < x < 1$），面积 $= \displaystyle\int_0^1(x - x^2)dx = \frac16$，故 $f \equiv 6$ 恰使总积分为 $1$。第（1）问先求 $f_X$（固定 $x$、$y$ 从 $x^2$ 到 $x$），再作商。第（2）问把 $x = \frac12$ 代入条件密度后积分。第（3）问的**条件不是"$X = \cdots$"而是"$X > \frac12$"**，此时条件密度用不上，必须回到条件概率公式。

**解**： （1）当 $0 < x < 1$ 时，
$$
f_X(x) = \int_{x^2}^{x}6\,dy = 6(x - x^2)
$$
其余处 $f_X(x) = 0$。于是在 $X = x$（$0 < x < 1$）条件下
$$
f_{Y \mid X}(y \mid x) = \frac{f(x, y)}{f_X(x)} = \begin{cases}

\dfrac{6}{6(x - x^2)} = \dfrac{1}{x - x^2}, & x^2 < y < x \\[8pt]

0, & \text{其他}

\end{cases}
$$

（2）取 $x = \dfrac12$，则 $f_{Y \mid X}\left(y \mid \dfrac12\right) = \dfrac{1}{1/4} = 4$（$\frac14 < y < \frac12$），故
$$
P\left\{Y \le \frac13 \mid X = \frac12\right\} = \int_{-\infty}^{1/3}f_{Y \mid X}\left(y \mid \frac12\right)dy = \int_{1/4}^{1/3}4\,dy = 4\left(\frac13 - \frac14\right) = \frac13
$$

（3）条件为 $X > \dfrac12$，不能用条件密度，改用条件概率公式：
$$
P\left\{Y \le \frac13 \mid X > \frac12\right\} = \frac{P\left\{X > \frac12,\ Y \le \frac13\right\}}{P\left\{X > \frac12\right\}}
$$
分母：$\displaystyle P\left\{X > \frac12\right\} = \int_{1/2}^{1}6(x - x^2)dx = 6\left(\frac12 - \frac13\right) - 6\left(\frac18 - \frac{1}{24}\right) = 1 - \frac12 = \frac12$；

分子：区域为 $\frac12 < x < \frac{1}{\sqrt3}$、$x^2 < y \le \frac13$，故
$$
P\left\{X > \frac12,\ Y \le \frac13\right\} = \int_{1/2}^{1/\sqrt3}dx\int_{x^2}^{1/3}6\,dy = 6\int_{1/2}^{1/\sqrt3}\left(\frac13 - x^2\right)dx = 2\Big[x - x^3\Big]_{1/2}^{1/\sqrt3} = 2\left(\frac{2}{3\sqrt3} - \frac38\right) = \frac{4\sqrt3}{9} - \frac34
$$
于是
$$
P\left\{Y \le \frac13 \mid X > \frac12\right\} = \frac{\frac{4\sqrt3}{9} - \frac34}{\frac12} = \frac{8\sqrt3}{9} - \frac32 \approx 0.0396
$$

![例 3 的密度非零区域：抛物线型区域](/notes-assets/ptms4-04-continuous-example-3.svg)
:::

#### 独立性

对于二维连续型随机变量 $(X, Y)$，则 $X$ 与 $Y$ 相互独立的**充要条件**是

$$
f(x, y) = f_X(x)\cdot f_Y(y)
$$

在 $\mathbb{R}^2$ 平面上**几乎处处**成立（除一个面积为零的集合外处处成立）。

$X, Y$ 独立时 $f(x, y)$ 有一个极好用的特点：**变量可分离**，即 $f(x, y)$ 可化为 $g(x)\cdot h(y)$，且 $x$、$y$ 的**取值范围互不牵连**（非零区域是"矩形型"）。

> **技巧**（快手判据，两条都满足才独立）：
> ① **区域**：非零区域是否为两个一维区间之积 $I \times J$（矩形型）；② **表达式**：区域内 $f$ 能否写成 $g(x)\cdot h(y)$。
> 三角形、圆盘、菱形、条带等非矩形区域，**直接判不独立**，连边缘都不用求。

> **注意**：两条缺一不可——"可分离 + 三角形区域"不独立（如 $8xy$ 在 $0 < x < y < 1$ 上）；"矩形区域 + 含交叉项"也不独立（如 $\frac{1}{2\pi}e^{-\frac{x^2 + y^2}{2}}(1 + \sin x\sin y)$）。

:::example 例 4 · 0 < x < y 上的指数型密度 · 五问综合
**题目**： 设二维随机变量 $(X, Y)$ 具有概率密度
$$
f(x, y) = \begin{cases}Ae^{-(x + y)}, & 0 < x < y \\[4pt] 0, & \text{其他}\end{cases}
$$
求：（1）常数 $A$；（2）$P\left\{X + Y > 1,\ X < \frac12\right\}$；（3）$X$、$Y$ 的边缘概率密度 $f_X(x)$、$f_Y(y)$；（4）条件概率密度 $f_{Y \mid X}(y \mid x)$；（5）$X$ 与 $Y$ 是否独立？

**思路**： 非零区域是角域 $0 < x < y$（第一象限里直线 $y = x$ 的上方）。五个小问依次覆盖本章全部动作：规范性、区域概率、边缘、条件、独立。

**解**： （1）由规范性
$$
1 = \int_0^{+\infty}dx\int_x^{+\infty}Ae^{-(x + y)}dy = A\int_0^{+\infty}e^{-x}\Big[-e^{-y}\Big]_x^{+\infty}dx = A\int_0^{+\infty}e^{-2x}dx = \frac{A}{2}
$$
故 $A = 2$。

（2）区域 $0 < x < \frac12$、$y > \max\{x, 1 - x\} = 1 - x$：
$$
P\left\{X + Y > 1,\ X < \frac12\right\} = \int_0^{1/2}dx\int_{1 - x}^{+\infty}2e^{-(x + y)}dy = 2\int_0^{1/2}e^{-x}\Big[-e^{-y}\Big]_{1 - x}^{+\infty}dx = 2\int_0^{1/2}e^{-x}\cdot e^{-(1 - x)}dx = 2\int_0^{1/2}e^{-1}dx = e^{-1}
$$

（3）当 $x > 0$ 时，
$$
f_X(x) = \int_x^{+\infty}2e^{-(x + y)}dy = 2e^{-x}\cdot e^{-x} = 2e^{-2x}
$$
当 $y > 0$ 时，
$$
f_Y(y) = \int_0^{y}2e^{-(x + y)}dx = 2e^{-y}\left(1 - e^{-y}\right)
$$
其余处为 $0$。

（4）在 $X = x$（$x > 0$）条件下，
$$
f_{Y \mid X}(y \mid x) = \frac{f(x, y)}{f_X(x)} = \begin{cases}\dfrac{2e^{-(x + y)}}{2e^{-2x}} = e^{-(y - x)}, & y > x \\[8pt] 0, & y \le x\end{cases}
$$

（5）当 $0 < x < y$ 时 $f_X(x)f_Y(y) = 2e^{-2x}\cdot 2e^{-y}(1 - e^{-y}) \ne 2e^{-(x + y)} = f(x, y)$，故 $X$ 与 $Y$ **不独立**。

![例 4：斜线是密度非零区域 0 < x < y，红色是第 (2) 问要算的区域 X < 1/2 且 X + Y > 1](/notes-assets/ptms4-05-continuous-example-4.svg)
:::

> 其余 $10$ 道同类例题（由分布函数求密度、$kxy$ 三角形定常数与边缘、条件密度反求联合、二次方程实根、$3e^{-(x+3y)}$ 填空、密度判定选择、$ce^{-(2x+4y)}$、圆盘均匀、$\frac{1}{4\sqrt{xy}}$、$k(1-x)y$）见 概率论与数理统计-4 习题（含解答），需要练手时去那里取。

### 常见二维连续型随机变量的分布

#### 二维均匀分布

设 $D$ 是平面上的有界区域，其面积为 $S_D$。若二维随机变量 $(X, Y)$ 具有概率密度

$$
f(x, y) = \begin{cases}

\dfrac{1}{S_D}, & (x, y) \in D \\[8pt]

0, & \text{其他}

\end{cases}
$$

则称 $(X, Y)$ 在 $D$ 上服从**二维均匀分布**。

**性质（1）：** 若 $(X, Y)$ 在 $D$ 上服从二维均匀分布，则对 $D$ 内的任一子区域 $G$ 有

$$
P\{(X, Y) \in G\} = \frac{S_G}{S_D}
$$

其中 $S_G$、$S_D$ 分别表示区域 $G$ 和 $D$ 的面积（几何概型背景）。

> **注意**：若二维连续型随机变量 $(X, Y)$ **不服从均匀分布**，则**不可用面积之比**求概率，只能通过计算二重积分。面积比是均匀分布"专享"的捷径。

**性质（2）：** $(X, Y)$ 在各边平行于坐标轴的矩形区域 $D = \{(x, y) \mid a \le x \le b,\ c \le y \le d\}$ 上服从二维均匀分布 $\iff$

$$
X \sim R(a, b), \quad Y \sim R(c, d), \quad \text{且 } X \text{ 与 } Y \text{ 相互独立}
$$

> **注意**：若 $(X, Y)$ 服从二维均匀分布，则 $X$ 和 $Y$ **不一定**服从一维均匀分布——只有当 $D$ 是矩形型区域时才成立。

边缘密度的几何算法：设 $G$ 上密度为 $\dfrac{1}{S_G}$，固定 $x$ 后竖线穿过 $G$ 的长度记为 $l(x)$，则

$$
f_X(x) = \frac{l(x)}{S_G}
$$

$l(x)$ 一般随 $x$ 变化，故边缘**不是**均匀分布。例如 $G$ 为三角形 $0 < y < x < 1$（$S_G = \frac12$）：固定 $x \in (0,1)$ 时竖线长为 $x$，故 $f_X(x) = \dfrac{x}{1/2} = 2x$（$0 < x < 1$）——三角形左窄右宽，$x$ 大的地方摊到的概率多。

:::example 例 1 · 二维均匀分布 · 面积比
**题目**： 设随机变量 $X$ 与 $Y$ 相互独立，且都在区间 $(0, 1)$ 上随机取值，则 $P\{X^2 + Y^2 \le 1\} =$（　　）

A. $\dfrac14$　　B. $\dfrac12$　　C. $\dfrac{\pi}{8}$　　D. $\dfrac{\pi}{4}$

**思路**： 两个一维均匀分布 + 相互独立，意味着 $(X, Y)$ 在单位正方形上服从二维均匀分布，密度 $f \equiv 1$。所求区域是单位圆盘，与正方形的交是**四分之一圆**——直接算面积，不必积分。

**解**： $X \sim R(0, 1)$、$Y \sim R(0, 1)$ 且相互独立，故
$$
f(x, y) = \begin{cases}1, & 0 \le x \le 1,\ 0 \le y \le 1 \\[4pt] 0, & \text{其他}\end{cases}
$$
目标区域与正方形的交为第一象限内的四分之一圆盘，面积为 $\dfrac{\pi\cdot1^2}{4} = \dfrac{\pi}{4}$，故
$$
P\{X^2 + Y^2 \le 1\} = \frac{\pi/4}{1} = \frac{\pi}{4}
$$
故选 **D**。

![例 1 的几何概率：正方形内单位圆占的面积比](/notes-assets/ptms4-06-uniform-example-1.svg)
:::

:::example 例 2 · 菱形区域上的均匀分布 · 边缘、区域概率与独立性
**题目**： 设二维随机变量 $(X, Y)$ 在区域 $D$ 上服从均匀分布，其中 $D$ 是由直线 $x + y = 1$、$x + y = -1$、$x - y = 1$、$x - y = -1$ 所围成的区域。（1）求边缘密度 $f_X(x)$、$f_Y(y)$；（2）求 $P\{\lvert X \rvert \le Y\}$；（3）$X$ 与 $Y$ 是否独立？为什么？

**思路**： 先画图：四条直线斜率分别为 $-1$ 与 $1$、互相垂直，围出中心在原点、旋转 $45^\circ$ 的正方形，即 $\lvert x \rvert + \lvert y \rvert \le 1$，两条对角线长都是 $2$，故 $S_D = \frac12\times2\times2 = 2$、$f \equiv \frac12$。第（2）问密度为常数，用**面积比**；第（3）问走"看区域"的捷径。

**解**： $D = \{(x, y) : \lvert x \rvert + \lvert y \rvert \le 1\}$，$S_D = 2$，故 $f = \frac12$（在 $D$ 上）。

（1）当 $\lvert x \rvert \le 1$ 时，竖线与 $D$ 的交为 $-\left(1 - \lvert x \rvert\right) \le y \le 1 - \lvert x \rvert$，长度为 $2\left(1 - \lvert x \rvert\right)$，故
$$
f_X(x) = \frac12 \times 2\left(1 - \lvert x \rvert\right) = 1 - \lvert x \rvert \qquad (\lvert x \rvert \le 1)
$$
其余处为 $0$；由对称性 $f_Y(y) = 1 - \lvert y \rvert$（$\lvert y \rvert \le 1$）。验算：$\displaystyle\int_{-1}^{1}\left(1 - \lvert x \rvert\right)dx = 2\times\frac12 = 1$ ✓

（2）$\{\lvert X \rvert \le Y\}$ 要求 $Y \ge \lvert X \rvert \ge 0$，与 $\lvert x \rvert + \lvert y \rvert \le 1$ 联立得 $\lvert x \rvert \le y \le 1 - \lvert x \rvert$，故须 $\lvert x \rvert \le \frac12$。该区域是以 $(0,0)$、$\left(\frac12, \frac12\right)$、$(0,1)$、$\left(-\frac12, \frac12\right)$ 为顶点的菱形，两条对角线长都是 $1$，面积 $S = \frac12$，故
$$
P\{\lvert X \rvert \le Y\} = \frac{S}{S_D} = \frac{1/2}{2} = \frac14
$$

（3）$X$ 与 $Y$ **不独立**。① 看区域：$f$ 的非零区域是菱形，不是矩形型区域，而独立要求非零区域为两个一维区间之积；② 取点 $(0,0)$：$f(0,0) = \frac12 \ne f_X(0)f_Y(0) = 1\times1 = 1$，等式不成立，独立性被否定。
:::

> 其余 $1$ 道同类例题（圆域上均匀分布求边缘与判独立）见 概率论与数理统计-4 习题（含解答），需要练手时去那里取。

#### 二维正态分布

若二维随机变量 $(X, Y)$ 的概率密度为

$$
f(x, y) = \frac{1}{2\pi\sigma_1\sigma_2\sqrt{1 - \rho^2}}\exp\left\{-\frac{1}{2(1 - \rho^2)}\left[\frac{(x - \mu_1)^2}{\sigma_1^2} - 2\rho\frac{x - \mu_1}{\sigma_1}\cdot\frac{y - \mu_2}{\sigma_2} + \frac{(y - \mu_2)^2}{\sigma_2^2}\right]\right\}
$$

其中 $\mu_1$、$\mu_2$、$\sigma_1$、$\sigma_2$、$\rho$ 均为常数，且 $\sigma_1 > 0$、$\sigma_2 > 0$、$\lvert \rho \rvert < 1$，则称 $(X, Y)$ 服从参数为 $\mu_1$、$\mu_2$、$\sigma_1$、$\sigma_2$ 和 $\rho$ 的**二维正态分布**，记作

$$
(X, Y) \sim N(\mu_1, \mu_2; \sigma_1^2, \sigma_2^2; \rho)
$$

| 参数 | 含义 | 取值范围 |
| :--- | :--- | :--- |
| $\mu_1$ | $X$ 的分布中心（即 $X$ 的数学期望） | 任意实数 |
| $\mu_2$ | $Y$ 的分布中心（即 $Y$ 的数学期望） | 任意实数 |
| $\sigma_1^2$ | $X$ 的分散程度（即 $X$ 的方差） | $\sigma_1 > 0$ |
| $\sigma_2^2$ | $Y$ 的分散程度（即 $Y$ 的方差） | $\sigma_2 > 0$ |
| $\rho$ | $X$ 与 $Y$ 的**关联方向与强弱**（即相关系数） | $\lvert \rho \rvert < 1$ |

> **记忆**（记密度式的四个要点）：系数 $\dfrac{1}{2\pi\sigma_1\sigma_2\sqrt{1 - \rho^2}}$（两个 $\sigma$ 相乘、分母含根号）；指数三项、中间项带 $2\rho$ 取**减号**；$\mu$ 的下标与配对变量一致；记法中后两参数写**方差** $\sigma_1^2$、$\sigma_2^2$。

**性质：** 由 $(X, Y) \sim N(\mu_1, \mu_2; \sigma_1^2, \sigma_2^2; \rho)$ 可得

**（1）** 边缘分布是正态分布，即 $X \sim N(\mu_1, \sigma_1^2)$、$Y \sim N(\mu_2, \sigma_2^2)$（且边缘分布与 $\rho$ 无关）。

**（2）** $X$ 与 $Y$ 相互独立的**充要条件**为 $\rho = 0$。

**（3）** $X$ 与 $Y$ 的非零线性组合 $aX + bY$ 仍服从正态分布，且

$$
aX + bY \sim N\left(a\mu_1 + b\mu_2,\ a^2\sigma_1^2 + b^2\sigma_2^2 + 2ab\rho\sigma_1\sigma_2\right)
$$

**（4）** $(aX + bY,\ cX + dY)$ 也服从二维正态分布，其中 $\begin{vmatrix} a & b \\ c & d \end{vmatrix} \ne 0$。

**（5）** 条件分布是正态分布（条件密度 $f_{Y \mid X}(y \mid x)$ 仍为正态密度，其均值关于 $x$ 线性变化）。

**结论：** 有限个相互独立且均服从正态分布的随机变量，其任何非零线性组合均服从正态分布。即如果 $X_i \sim N(\mu_i, \sigma_i^2)$（$i = 1, 2, \cdots, n$）且 $X_1, \cdots, X_n$ 相互独立，常数 $a_1, a_2, \cdots, a_n$ 不全为零，则

$$
\sum_{i=1}^{n}a_iX_i \sim N\left(\sum_{i=1}^{n}a_i\mu_i,\ \sum_{i=1}^{n}a_i^2\sigma_i^2\right)
$$

> **注意**：若 $X \sim N(\mu_1, \sigma_1^2)$、$Y \sim N(\mu_2, \sigma_2^2)$ 且 $X$ 与 $Y$ **相互独立**，则 $(X, Y) \sim N(\mu_1, \mu_2; \sigma_1^2, \sigma_2^2; 0)$；若 $X$ 与 $Y$ **不独立**，则 $(X, Y)$ **不一定**服从二维正态分布。

:::tip 证明 · 边缘正态推不出联合正态（反例）
令
$$
f(x, y) = \frac{1}{2\pi}e^{-\frac{x^2 + y^2}{2}}\left(1 + \sin x\sin y\right)
$$
因 $1 + \sin x\sin y \in [0, 2]$ 故 $f \ge 0$；又 $\displaystyle\int_{-\infty}^{+\infty}e^{-\frac{t^2}{2}}\sin t\,dt = 0$（奇函数在对称区间上积分），可验 $\iint_{\mathbb{R}^2}f = \dfrac{1}{2\pi}\cdot 2\pi = 1$，故 $f$ 是合法的联合密度。求关于 $X$ 的边缘密度：
$$
f_X(x) = \frac{1}{2\pi}e^{-\frac{x^2}{2}}\underbrace{\int_{-\infty}^{+\infty}e^{-\frac{y^2}{2}}dy}_{=\,\sqrt{2\pi}} + \frac{\sin x}{2\pi}e^{-\frac{x^2}{2}}\underbrace{\int_{-\infty}^{+\infty}e^{-\frac{y^2}{2}}\sin y\,dy}_{=\,0} = \frac{1}{\sqrt{2\pi}}e^{-\frac{x^2}{2}}
$$
即 $X \sim N(0, 1)$，同法 $Y \sim N(0, 1)$。但 $f$ 含 $\sin x\sin y$ 这一交叉项，根本不是二维正态的密度式。**结论：两个边缘都是正态，联合却可以不是二维正态——边缘正态只是必要条件，不是充分条件。**
:::

:::example 例 3 · 二维正态 · 比值大于零的概率
**题目**： 设二维随机变量 $(X, Y) \sim N(0, 0; 1, 1; 0)$，则 $P\left\{\dfrac{X}{Y} > 0\right\} = \underline{\qquad}$。

**思路**： $\rho = 0$ 是总开关：它同时给出 $X \sim N(0,1)$、$Y \sim N(0,1)$ 且 $X$ 与 $Y$ 独立。$\dfrac{X}{Y} > 0$ 等价于"$X$、$Y$ 同号"，于是化成一象限与三象限两个概率之和，再由独立性拆开。

**解**： 由 $(X, Y) \sim N(0, 0; 1, 1; 0)$ 得 $X \sim N(0, 1)$、$Y \sim N(0, 1)$，且 $\rho = 0 \Longrightarrow X$ 与 $Y$ 相互独立。于是
$$
P\left\{\frac{X}{Y} > 0\right\} = P\{X > 0,\ Y > 0\} + P\{X < 0,\ Y < 0\} = P\{X > 0\}P\{Y > 0\} + P\{X < 0\}P\{Y < 0\} = \frac12\cdot\frac12 + \frac12\cdot\frac12 = \frac12
$$
:::

:::example 例 4 · 正态线性组合 · 木塞与瓶口
**题目**： 设木塞直径 $X \sim N(22.40, 0.03^2)$，玻璃瓶口直径 $Y \sim N(22.50, 0.04^2)$，$X$ 与 $Y$ 相互独立。任取一只木塞、任取一只玻璃瓶，求木塞能装入玻璃瓶的概率（已知 $\Phi(2) = 0.9772$，单位：mm）。

**思路**： "能装入"即 $X < Y$，等价于 $X - Y < 0$。由正态的可加性，$X - Y$ 仍服从正态分布，参数按"均值相减、方差相加"（注意 $Y$ 前系数为 $-1$，方差按 $(-1)^2 = 1$ 计）；再标准化查表。

**解**： 由独立性及性质（3），取 $a = 1$、$b = -1$、$\rho = 0$：
$$
Z = X - Y \sim N\left(22.40 - 22.50,\ 0.03^2 + 0.04^2\right) = N\left(-0.10,\ 0.05^2\right)
$$
于是
$$
P\{X < Y\} = P\{X - Y < 0\} = P\{Z < 0\} = P\left\{\frac{Z + 0.10}{0.05} < \frac{0 + 0.10}{0.05}\right\} = \Phi(2) = 0.9772
$$
:::

## 二维随机变量函数的分布

一维随机变量的函数及其分布已并入 概率论与数理统计-3 随机变量及其分布，本节只处理 $Z = g(X, Y)$。

#### 二维离散型随机变量函数的分布

设二维离散型随机变量 $(X, Y)$ 的概率分布为

$$
P\{X = x_i,\ Y = y_j\} = p_{ij} \qquad (i, j = 1, 2, \cdots)
$$

求随机变量函数 $Z = g(X, Y)$ 的概率分布，步骤如下：

**（1）** 计算 $Z$ 所有可能取到的值，即求出 $g(x_i, y_j)$ 的全部值，有重复的只取其一，记为 $z_1, z_2, \cdots, z_k$；

**（2）** 依次计算取到 $z_1, z_2, \cdots, z_k$ 的概率，得到 $Z = g(X, Y)$ 的概率分布：

$$
P\{Z = z_k\} = \sum_{g(x_i, y_j) = z_k}p_{ij}
$$

> **技巧**：求 $Z = X + Y$ 的分布律，就是在表上沿**反对角线**（满足 $x_i + y_j = z_k$ 的格子）把概率归并；求 $Z = \min(X, Y)$ 则是把"两个坐标都取大"的格子归并。**圈一片是求事件概率，圈一条线是求函数分布。**

> **注意**：与一维一样，$g(x_i, y_j)$ 相同的格子必须**把概率相加合并**，最后验一遍 $\sum P\{Z = z_k\} = 1$。

> 本节型的 $2$ 道例题（$U = X + Y$ 与 $V = \min\{X, Y\}$ 的分布、两个同分布两点变量之和）见 概率论与数理统计-4 习题（含解答），需要练手时去那里取。

#### 二维连续型随机变量函数的分布

设二维连续型随机变量 $(X, Y)$ 的概率密度函数为 $f(x, y)$，则求二维随机变量函数 $Z = g(X, Y)$ 的分布，有如下两法。

**（1）法一：分布函数法。**

$$
F_Z(z) = P\{Z \le z\} = P\{g(X, Y) \le z\} = \iint_{g(x, y) \le z}f(x, y)\,dx\,dy
$$

将 $z$ 取遍 $(-\infty, +\infty)$，计算二重积分即得 $F_Z(z)$ 的最终表达式，再求导得 $f_Z(z) = F_Z'(z)$。

> **解题套路**（三步）：
> ① **画图定区域**：画出 $D_z = \{(x, y) : g(x, y) \le z\}$，它与"$f$ 非零区域"的交集才是积分区域；$D_z$ 的形状随 $z$ 改变，一般要**按 $z$ 分档**；
> ② **算二重积分**得 $F_Z(z)$；若 $f$ 在交集上为常数，直接用**面积比**；
> ③ **对 $z$ 求导**得 $f_Z(z)$，并在外面补 $0$。
>
> **分档点**由 $g$ 在"$f$ 非零区域"上的最小值与最大值确定——这是 $F_Z$ 从 $0$ 变到 $1$ 的两端。

**（2）法二：卷积公式法。**

设 $(X, Y)$ 的概率密度为 $f(x, y)$，若 $Z = g(X, Y)$ 可反解得 $Y = h(X, Z)$，则

$$
f_Z(z) = \int_{-\infty}^{+\infty}\left\lvert\frac{\partial h(x, z)}{\partial z}\right\rvert f\big(x, h(x, z)\big)dx
$$

同理，若 $Z = g(X, Y)$ 可反解得 $X = \varphi(Y, Z)$，则

$$
f_Z(z) = \int_{-\infty}^{+\infty}\left\lvert\frac{\partial \varphi(y, z)}{\partial z}\right\rvert f\big(\varphi(y, z), y\big)dy
$$

**特殊情况**（这四组是必背的）：

| 函数 | 密度公式（一般情形） | 独立时（卷积形式） |
| :--- | :--- | :--- |
| **和** $Z = X + Y$ | $f_Z(z) = \displaystyle\int_{-\infty}^{+\infty}f(z - y, y)\,dy = \int_{-\infty}^{+\infty}f(x, z - x)\,dx$ | $f_Z(z) = \displaystyle\int_{-\infty}^{+\infty}f_X(z - y)f_Y(y)\,dy = \int_{-\infty}^{+\infty}f_X(x)f_Y(z - x)\,dx$ |
| **线性组合** $Z = aX + bY$（$ab \ne 0$） | $f_Z(z) = \dfrac{1}{\lvert a\rvert}\displaystyle\int_{-\infty}^{+\infty}f\left(\frac{z - by}{a}, y\right)dy = \dfrac{1}{\lvert b\rvert}\int_{-\infty}^{+\infty}f\left(x, \frac{z - ax}{b}\right)dx$ | 同上，把 $f$ 换成 $f_Xf_Y$ |
| **商** $Z = \dfrac{Y}{X}$ | $f_Z(z) = \displaystyle\int_{-\infty}^{+\infty}\lvert x\rvert f(x, xz)\,dx$ | $f_Z(z) = \displaystyle\int_{-\infty}^{+\infty}\lvert x\rvert f_X(x)f_Y(xz)\,dx$ |
| **积** $Z = XY$ | $f_Z(z) = \displaystyle\int_{-\infty}^{+\infty}\frac{1}{\lvert x\rvert}f\left(x, \frac{z}{x}\right)dx$ | $f_Z(z) = \displaystyle\int_{-\infty}^{+\infty}\frac{1}{\lvert x\rvert}f_X(x)f_Y\left(\frac{z}{x}\right)dx$ |

> **记忆**：和的公式是"**一个不动、另一个换成 $z$ 减去它**"；积、商的公式各带一个雅可比因子 $\dfrac{1}{\lvert x\rvert}$、$\lvert x\rvert$——**这是代数换元留下的痕迹，漏掉它结果就不对**。

:::tip 证明 · 和的密度与卷积公式
取 $g(x, y) = x + y$，则 $D_z = \{(x, y) : x + y \le z\}$，于是
$$
F_Z(z) = \iint_{x + y \le z}f(x, y)\,dx\,dy = \int_{-\infty}^{+\infty}dx\int_{-\infty}^{z - x}f(x, y)\,dy
$$
令 $u = x + y$（固定 $x$，则 $y = u - x$、$dy = du$），内层积分化为 $\displaystyle\int_{-\infty}^{z}f(x, u - x)\,du$，于是
$$
F_Z(z) = \int_{-\infty}^{+\infty}dx\int_{-\infty}^{z}f(x, u - x)\,du = \int_{-\infty}^{z}du\int_{-\infty}^{+\infty}f(x, u - x)\,dx
$$
由变上限积分求导
$$
f_Z(z) = \frac{dF_Z(z)}{dz} = \int_{-\infty}^{+\infty}f(x, z - x)\,dx
$$
由 $x$、$y$ 的地位对称，也可写成 $f_Z(z) = \displaystyle\int_{-\infty}^{+\infty}f(z - y, y)\,dy$。当 $X$ 与 $Y$ 相互独立时 $f(x, y) = f_X(x)f_Y(y)$，即得**卷积公式**
$$
f_Z(z) = \int_{-\infty}^{+\infty}f_X(x)f_Y(z - x)\,dx
$$
若 $X$、$Y$ 又都只在非负值上取值，则 $x > 0$ 与 $z - x > 0$ 把积分限缩成 $[0, z]$：$f_Z(z) = \displaystyle\int_0^{z}f_X(x)f_Y(z - x)\,dx$（$z > 0$）。
:::

> **注意**：推导中换元的对象必须是**积分变量**，参数 $z$ 要留在积分号外——写成"令 $z - x = v$、则 $x = z - v$"会把上限 $z$ 也换掉，出现 $d(z - v)$ 这类无意义的记号。

> **技巧**（选法一还是法二）：能顺利反解出 $y = h(x, z)$ 且只求密度 ⟹ **法二**（快，但别漏雅可比）；区域形状复杂、或要求 $P\{g(X, Y) \le z\}$ 一类概率 ⟹ **法一**（稳，分档清楚）；"最值、平方和"等不能反解的情形只能用法一。

:::example 例 1 · Z = 2X + Y · 两种方法对照
**题目**： 设二维随机变量 $(X, Y)$ 的概率密度为
$$
f(x, y) = \begin{cases}e^{-y}, & 0 < x < 1,\ y > 0 \\[4pt] 0, & \text{其他}\end{cases}
$$
求 $Z = 2X + Y$ 的概率密度 $f_Z(z)$。

**思路**： 非零区域是"竖条" $0 < x < 1$、$y > 0$。$Z$ 的取值范围是 $(0, +\infty)$，但直线 $y = z - 2x$ 在 $z = 2$ 前后与竖条的截法不同，故分 $z \le 0$、$0 < z < 2$、$z \ge 2$ 三档。两种方法都走一遍。

**解**： **（法一·分布函数法）** $F_Z(z) = P\{2X + Y \le z\}$。
- ① 当 $z \le 0$ 时，$D_z$ 与竖条无交，$F_Z(z) = 0$；
- ② 当 $0 < z < 2$ 时，直线 $y = z - 2x$ 从 $y$ 轴上的 $(0, z)$ 落到 $x$ 轴上的 $\left(\frac{z}{2}, 0\right)$，
$$
F_Z(z) = \int_0^{z/2}dx\int_0^{z - 2x}e^{-y}dy = \int_0^{z/2}\left(1 - e^{-(z - 2x)}\right)dx = \frac{z}{2} - \frac{1 - e^{-z}}{2} = \frac12\left(z - 1 + e^{-z}\right)
$$
- ③ 当 $z \ge 2$ 时，直线越过 $x = 1$，$x$ 的上限被截为 $1$：
$$
F_Z(z) = \int_0^1dx\int_0^{z - 2x}e^{-y}dy = 1 - e^{-z}\cdot\frac{e^2 - 1}{2} = 1 + \frac12\left(1 - e^2\right)e^{-z}
$$
求导得
$$
f_Z(z) = F_Z'(z) = \begin{cases}

\dfrac12\left(1 - e^{-z}\right), & 0 < z < 2 \\[8pt]

\dfrac12\left(e^2 - 1\right)e^{-z}, & z \ge 2 \\[8pt]

0, & \text{其他}

\end{cases}
$$

**（法二·卷积公式法）** 由 $0 < x < 1$、$y = z - 2x > 0$ 得 $0 < x < 1$ 且 $z > 2x$，故
$$
f_Z(z) = \int_{-\infty}^{+\infty}f(x, z - 2x)\,dx = \begin{cases}

\displaystyle\int_0^{z/2}e^{-(z - 2x)}dx = \frac12\left(1 - e^{-z}\right), & 0 < z < 2 \\[10pt]

\displaystyle\int_0^1 e^{-(z - 2x)}dx = \frac12\left(e^2 - 1\right)e^{-z}, & z \ge 2 \\[10pt]

0, & \text{其他}

\end{cases}
$$
两法结果一致 ✓

![例 1：三条 y = z − 2x 对应 ①②③ 三种截法，红色 D_z 是 0 < z < 2 时的积分区域](/notes-assets/ptms4-07-function-example-1.svg)
:::

:::example 例 2 · Z = Y/X · 两个独立指数变量之商
**题目**： 设随机变量 $X$ 与 $Y$ 相互独立，且都服从参数为 $1$ 的指数分布，求随机变量 $Z = \dfrac{Y}{X}$ 的概率密度。

**思路**： $X, Y > 0$ 故 $Z > 0$。法一：$F_Z(z) = P\{Y \le zX\}$，区域是原点出发的楔形；法二：商的公式 $f_Z(z) = \displaystyle\int_0^{+\infty}\lvert x\rvert f_X(x)f_Y(xz)\,dx$。

**解**： 由 $X, Y \sim E(1)$ 且独立，
$$
f_X(x) = \begin{cases}e^{-x}, & x > 0 \\[4pt] 0, & x \le 0\end{cases}, \qquad f_Y(y) = \begin{cases}e^{-y}, & y > 0 \\[4pt] 0, & y \le 0\end{cases}
$$
$$
f(x, y) = \begin{cases}e^{-(x + y)}, & x > 0,\ y > 0 \\[4pt] 0, & \text{其他}\end{cases}
$$

**法一（分布函数法）：** ① 当 $z < 0$ 时 $F_Z(z) = 0$；② 当 $z \ge 0$ 时，
$$
F_Z(z) = P\left\{\frac{Y}{X} \le z\right\} = P\{Y \le zX\} = \int_0^{+\infty}dx\int_0^{zx}e^{-(x + y)}dy = \int_0^{+\infty}e^{-x}\left(1 - e^{-zx}\right)dx = 1 - \frac{1}{z + 1}
$$
求导得
$$
f_Z(z) = \begin{cases}\dfrac{1}{(z + 1)^2}, & z \ge 0 \\[8pt] 0, & z < 0\end{cases}
$$

**法二（卷积公式法）：** 由 $x > 0$、$xz > 0$ 得 $x > 0$、$z > 0$，故
$$
f_Z(z) = \int_0^{+\infty}x\,f(x, xz)\,dx = \int_0^{+\infty}x\,e^{-x(1 + z)}dx = \frac{1}{(1 + z)^2} \qquad (z > 0)
$$

![例 2 的积分区域：求 Z = Y/X 的分布时的换元区域](/notes-assets/ptms4-08-function-example-2.svg)
:::

:::example 例 3 · Z = XY · 两个均匀变量之积
**题目**： 设随机变量 $X$ 与 $Y$ 相互独立，且都服从 $(0, 2)$ 上的均匀分布，求随机变量 $Z = XY$ 的概率密度。

**思路**： $X, Y \in (0, 2)$，故 $Z \in (0, 4)$。用积的公式 $f_Z(z) = \displaystyle\int\frac{1}{\lvert x\rvert}f_X(x)f_Y\left(\frac{z}{x}\right)dx$，其中"两个因子都非零"要求 $0 < x < 2$ 且 $0 < \frac{z}{x} < 2$，即 $x > \frac{z}{2}$——**这个下限随 $z$ 变化**，是本题的关键。

**解**： $f_X(x) = \dfrac12$（$0 < x < 2$）、$f_Y(y) = \dfrac12$（$0 < y < 2$），其余为 $0$。条件 $0 < x < 2$ 与 $0 < \dfrac{z}{x} < 2$ 合起来是
$$
\frac{z}{2} < x < 2, \qquad 0 < z < 4
$$
故
$$
f_Z(z) = \int_{z/2}^{2}\frac{1}{x}\cdot\frac12\cdot\frac12\,dx = \frac14\Big[\ln x\Big]_{z/2}^{2} = \frac14\ln\frac{4}{z} \qquad (0 < z < 4)
$$
其余处为 $0$，即
$$
f_Z(z) = \begin{cases}\dfrac14\ln\dfrac{4}{z}, & 0 < z < 4 \\[8pt] 0, & \text{其他}\end{cases}
$$

![例 3：双曲线族 xy = z 随 z 增大外移，积分下限 x = z/2 也随之右移](/notes-assets/ptms4-09-function-example-3.svg)
:::

> 本例型另有 $1$ 道例题（$Z = X^2 + Y^2$，圆盘型区域用极坐标）见 概率论与数理统计-4 习题（含解答），需要练手时去那里取。

#### 二维正态分布的函数分布

当 $X$ 和 $Y$ 均服从正态分布且相互独立，$Z = aX + bY$，则

$$
Z \sim N\left(a\mu_X + b\mu_Y,\ a^2\sigma_X^2 + b^2\sigma_Y^2\right)
$$

> **注意**：这条结论要求"**正态 + 独立**"，两者缺一不可；且方差按系数**平方**相加，不是系数相加。若只做单变量的线性变换 $kX + b$，则不需要独立性（见 概率论与数理统计-3 随机变量及其分布）。

> 本例型的 $1$ 道例题（独立正态差 $Z = X - Y \sim N(1, 3\sigma^2)$）见 概率论与数理统计-4 习题（含解答），需要练手时去那里取。

#### 有限个相互独立随机变量的最大值与最小值的分布

设 $X_1, X_2, \cdots, X_n$ 是相互独立的随机变量，分布函数分别为 $F_{X_1}(x), F_{X_2}(x), \cdots, F_{X_n}(x)$，则

$$
U = \max\{X_1, X_2, \cdots, X_n\}
$$

的分布函数为

$$
F_{\max}(z) = F_{X_1}(z)F_{X_2}(z)\cdots F_{X_n}(z)
$$

$V = \min\{X_1, X_2, \cdots, X_n\}$ 的分布函数为

$$
F_{\min}(z) = 1 - \left[1 - F_{X_1}(z)\right]\left[1 - F_{X_2}(z)\right]\cdots\left[1 - F_{X_n}(z)\right]
$$

特别地，当 $X_1, X_2, \cdots, X_n$ 相互独立且 $X_i \sim F(x)$ 时，

$$
F_{\max}(z) = \left[F(z)\right]^n, \qquad F_{\min}(z) = 1 - \left[1 - F(z)\right]^n
$$

:::tip 证明 · 最值的分布函数
**最大值**：$\{\max \le z\}$ 等价于"每一个都不超过 $z$"，故
$$
F_U(z) = P\{\max\{X_1, \cdots, X_n\} \le z\} = P\{X_1 \le z,\ X_2 \le z,\ \cdots,\ X_n \le z\} = P\{X_1 \le z\}P\{X_2 \le z\}\cdots P\{X_n \le z\}
$$
$$
= F_{X_1}(z)F_{X_2}(z)\cdots F_{X_n}(z)
$$
**最小值**：$\{\min \le z\}$ 的对立面是"每一个都大于 $z$"，故
$$
F_V(z) = P\{\min\{X_1, \cdots, X_n\} \le z\} = 1 - P\{\min\{X_1, \cdots, X_n\} > z\} = 1 - P\{X_1 > z, X_2 > z, \cdots, X_n > z\}
$$
$$
= 1 - P\{X_1 > z\}P\{X_2 > z\}\cdots P\{X_n > z\} = 1 - \left[1 - F_{X_1}(z)\right]\left[1 - F_{X_2}(z)\right]\cdots\left[1 - F_{X_n}(z)\right]
$$
两处的关键都是**独立性**：只有独立才能把"同时"拆成"逐个相乘"。
:::

> **注意**：$\{\max \le z\}$ 与 $\{\min \le z\}$ 的翻译方向是相反的——最大值走"**全都** $\le z$"，最小值走"**全都** $> z$ 的对立"。搞反方向是本节最常见的错误。

> **记忆**：同分布时 $F_{\max} = F^n$、$F_{\min} = 1 - (1 - F)^n$；求密度就再对 $z$ 求导：$f_{\max} = nF^{n-1}f$、$f_{\min} = n(1 - F)^{n-1}f$。

:::example 例 4 · 两个独立指数变量的最小值
**题目**： 随机变量 $X$ 与 $Y$ 相互独立，且均服从参数为 $1$ 的指数分布，记 $V = \min\{X, Y\}$，求概率密度 $f_V(v)$。

**思路**： 最小值走"全都 $> v$ 的对立"。指数分布的分布函数 $F(v) = 1 - e^{-v}$（$v \ge 0$），故 $1 - F(v) = e^{-v}$；两个因子相乘后取对立，再求导。

**解**：
$$
F_V(v) = P\{V \le v\} = P\{\min\{X, Y\} \le v\} = 1 - P\{\min\{X, Y\} > v\} = 1 - P\{X > v\}P\{Y > v\} = 1 - e^{-v}\cdot e^{-v} = 1 - e^{-2v}
$$
当 $v \ge 0$ 时成立，$v < 0$ 时 $F_V(v) = 0$。求导得
$$
f_V(v) = \begin{cases}2e^{-2v}, & v \ge 0 \\[4pt] 0, & v < 0\end{cases}
$$
即 $V \sim E(2)$。
:::

> 其余 $2$ 道同类例题（$\max$ 的选择题、$P\{\max\{X, Y\} \le 1\}$ 的数值计算）见 概率论与数理统计-4 习题（含解答），需要练手时去那里取。

#### 具有可加性的分布

**（1）二项分布：** 设 $X_1, X_2, \cdots, X_k$ 是相互独立的随机变量，且 $X_i \sim B(n_i, p)$（$i = 1, 2, \cdots, k$），则

$$
X_1 + X_2 + \cdots + X_k \sim B\left(n_1 + n_2 + \cdots + n_k,\ p\right)
$$

**（2）泊松分布：** 设 $X_i \sim P(\lambda_i)$（$i = 1, 2, \cdots, k$）且相互独立，则

$$
X_1 + X_2 + \cdots + X_k \sim P\left(\lambda_1 + \lambda_2 + \cdots + \lambda_k\right)
$$

**（3）正态分布：** 设 $X_i \sim N(\mu_i, \sigma_i^2)$（$i = 1, 2, \cdots, k$）且相互独立，则

$$
a_1X_1 + a_2X_2 + \cdots + a_nX_n \sim N\left(\sum_{i=1}^{k}a_i\mu_i,\ \sum_{i=1}^{k}a_i^2\sigma_i^2\right)
$$

| 分布 | 可加性结论 | 前提与备注 |
| :--- | :--- | :--- |
| **二项分布** | $B(n_1, p) + B(n_2, p) = B(n_1 + n_2, p)$ | 必须 **$p$ 相同**；把两次独立试验"接起来"即得 |
| **泊松分布** | $P(\lambda_1) + P(\lambda_2) = P(\lambda_1 + \lambda_2)$ | 参数相加，证明见习题库 4.4-T7 |
| **正态分布** | $N(\mu_1, \sigma_1^2) + N(\mu_2, \sigma_2^2) = N(\mu_1 + \mu_2, \sigma_1^2 + \sigma_2^2)$ | **方差相加**，不是标准差相加 |
| **卡方分布** | $\chi^2(n_1) + \chi^2(n_2) = \chi^2(n_1 + n_2)$ | 数理统计章的主角 |
| **指数分布** | **没有**可加性 | 但 $\min$ 服从指数分布；$n$ 个独立同分布指数之和是 $\Gamma(n, \lambda)$ |

> **注意**：① 可加性几乎都要求**相互独立**，题目没给独立就不能用；② 正态的"**方差相加**"（$X + Y$）与线性变换的"**方差乘 $k^2$**"（$kX$）是两条不同的结论，别混；③ "指数分布没有可加性"是常考的反例——见到"两个指数之和"要想到 $\Gamma$ 分布，而不是"参数相加"。

> 其余 $3$ 道课堂原题（泊松可加性证明、三角形区域上的 $Z = X + Y$、$2X + Y \sim N(0, 5)$）见 概率论与数理统计-4 习题（含解答），需要练手时去那里取。

## 小结

1. **联合分布函数** $F(x, y) = P\{X \le x,\ Y \le y\}$，中间那个逗号读作「且」——它是**交事件**的概率。它的充要条件是五条性质：有界；对两个变元**分别**单调不减、**分别**右连续；三个下极限 $F(x,-\infty) = F(-\infty,y) = F(-\infty,-\infty) = 0$；以及 $F(+\infty,+\infty) = 1$。
2. **矩形概率**公式按「**右上 + 左下 − 左上 − 右下**」取四个端点：$P\{x_1 < X \le x_2,\ y_1 < Y \le y_2\} = F(x_2,y_2) - F(x_2,y_1) - F(x_1,y_2) + F(x_1,y_1)$。若算出来是负数，说明给定的函数根本不是分布函数。
3. **离散型**靠联合分布律 $p_{ij}$：边缘分布律就是**行和归 $X$、列和归 $Y$**；条件分布律是 $p_{ij}$ 除以对应的行和或列和。判断独立要验 $p_{ij} = p_{i\cdot}p_{\cdot j}$ 对**每一个**格子成立——某个零格要当反例，得先保证它所在的行和、列和都为正。
4. **连续型**靠联合密度 $f$：$f \ge 0$ 且 $\iint_{\mathbb{R}^2} f\,\mathrm{d}x\,\mathrm{d}y = 1$；边缘密度 $f_X(x) = \int_{-\infty}^{+\infty} f(x,y)\,\mathrm{d}y$（积分变量必须消失、结果必须分段并写上「其他为 $0$」）；条件密度 $f_{X \mid Y}(x \mid y) = \dfrac{f(x,y)}{f_Y(y)}$——**分母是边缘密度**。
5. **二维均匀分布**只在矩形型区域上两个分量才都均匀，一般情形 $f_X(x) = \dfrac{l(x)}{S_G}$，即「竖线长度 ÷ 面积」。**二维正态**的边缘只与 $\mu_i, \sigma_i$ 有关、与 $\rho$ 无关；而且**只有**对二维正态才有「$\rho = 0 \iff$ 独立」，这条等价不能往一般分布上套。
6. **独立性的三种口径**等价：$F(x,y) = F_X(x)F_Y(y)$、$p_{ij} = p_{i\cdot}p_{\cdot j}$、$f(x,y) = f_X(x)f_Y(y)$。连续型有个**快手判据**：非零区域是矩形型、且表达式能分离成 $g(x)h(y)$——只看表达式可分离而忘了看区域，是这一步最常见的错。
7. 两个方向的提醒：**边缘正态推不出联合正态**（可以造出边缘都是正态、联合却不是正态的反例）；反过来联合正态的边缘一定是正态。判断独立要「对**一切** $x, y$」成立，否证却只要一个点或一个格子。
8. **函数 $Z = g(X, Y)$ 的分布**也分两类：离散型按 $g(x_i, y_j)$ 的取值**合并同类项**、再验概率和为 $1$；连续型用**分布函数法** $F_Z(z) = \iint_{g(x,y) \le z} f(x,y)\,\mathrm{d}x\,\mathrm{d}y$——关键是**画出区域、按 $z$ 分档**，分档点由 $g$ 在非零区域上的最值决定。
9. **和**的分布有专门公式：一般情形 $f_Z(z) = \int f(x, z-x)\,\mathrm{d}x$；**独立**时才化成**卷积** $\int f_X(x)f_Y(z-x)\,\mathrm{d}x$，积分限由两个密度的非零区间共同决定，**随 $z$ 变**。求商、求积则在换元时带上**雅可比** $|x|$ 与 $\dfrac{1}{|x|}$，漏了就差一个因子。
10. **最值的分布**用「全都」句式：最大值是「全都 $\le z$」，$F_{\max}(z) = \prod F_{X_i}(z)$；最小值是「全都 $> z$」的对立，$F_{\min}(z) = 1 - \prod[1 - F_{X_i}(z)]$；密度再对 $z$ 求导即可。
11. **可加性家族**记成一串：二项（要求 $p$ **相同**）、泊松、正态（**方差**相加，不是标准差相加）都可加；**指数分布没有可加性**——但 $n$ 个独立指数变量的**最小值**仍服从指数分布，参数相加。

