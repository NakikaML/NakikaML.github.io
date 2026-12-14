---
title: 概率论与数理统计-5 随机变量的数字特征
description: 从数学期望与中位数出发，讲方差与切比雪夫不等式、协方差与相关系数，最后用大数定律与中心极限定理收束。
category: 数学
subject: 数学
subfield: 概率论与数理统计
topic: 随机变量的数字特征
difficulty: 中等
date: "2026-12-14"
tags: [概率论与数理统计, 数字特征]
draft: false
featured: false
---

## 数学期望与中位数

### 数学期望

#### 离散型随机变量的数学期望

设离散型随机变量 $X$ 的分布律为

| $X$ | $x_1$ | $x_2$ | $\cdots$ | $x_k$ | $\cdots$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 概率 | $p_1$ | $p_2$ | $\cdots$ | $p_k$ | $\cdots$ |

其中 $p_k = P(X = x_k)$（$k = 1, 2, \cdots$）。若级数 $\sum\limits_{k=1}^{+\infty}x_kp_k$ **绝对收敛**，则称该级数为 $X$ 的**数学期望**，记为 $E(X)$，即

$$
E(X) = \sum_{k=1}^{+\infty}x_kp_k
$$

否则称 $X$ 的数学期望**不存在**。

> **注意**：若 $X$ 只取**有限个**值，则求和是有限和，$E(X)$ 一定存在

:::example 例 1 · 离散型

**题目**： 设随机变量 $X$ 的分布律为
$$
X \sim \begin{pmatrix} -2 & 0 & 2 \\[4pt] \dfrac{2}{5} & \dfrac{3}{10} & \dfrac{3}{10} \end{pmatrix}
$$
求 $E(X)$ 与 $E(3X^2 + 5)$。

**思路**： 第一问按定义"取值 × 概率"求和即可；第二问有两条路——**先求 $3X^2+5$ 的分布律再按定义算**，或**直接套函数期望公式** $E(g(X)) = \sum g(x_k)p_k$（见第 3 点）。后者一步到位，两法答案必然相同，正好互验。合并同值概率时别把 $X = \pm 2$ 两处的概率丢掉。

**解**： 按定义
$$
E(X) = (-2)\times\frac{2}{5} + 0\times\frac{3}{10} + 2\times\frac{3}{10} = -\frac{4}{5} + \frac{3}{5} = -\frac{1}{5}
$$
**（法一·先求分布）** $X$ 取 $-2, 0, 2$ 时 $3X^2 + 5$ 分别取 $17, 5, 17$，把同值的概率相加：
$$
3X^2 + 5 \sim \begin{pmatrix} 5 & 17 \\[4pt] \dfrac{3}{10} & \dfrac{7}{10} \end{pmatrix} \qquad \left(\frac{7}{10} = \frac{2}{5} + \frac{3}{10}\right)
$$
故
$$
E(3X^2 + 5) = 5\times\frac{3}{10} + 17\times\frac{7}{10} = \frac{3}{2} + \frac{119}{10} = \frac{67}{5}
$$
**（法二·函数期望公式）** 先算 $E(X^2) = 4\times\frac{2}{5} + 0\times\frac{3}{10} + 4\times\frac{3}{10} = \frac{8}{5} + \frac{6}{5} = \frac{14}{5}$，再由线性性
$$
E(3X^2 + 5) = 3E(X^2) + 5 = 3\times\frac{14}{5} + 5 = \frac{42}{5} + \frac{25}{5} = \frac{67}{5}
$$
两法一致 ✓
:::

#### 连续型随机变量的数学期望

设连续型随机变量 $X$ 的密度函数为 $f(x)$，若 $\int_{-\infty}^{+\infty}\lvert x\rvert f(x)\,dx < +\infty$，则称

$$
E(X) = \int_{-\infty}^{+\infty}xf(x)\,dx
$$

为 $X$ 的数学期望，否则称 $X$ 的数学期望不存在，例如**柯西分布**：

$$
f(x) = \frac{1}{\pi(1 + x^2)} \qquad (-\infty < x < +\infty)
$$

则有：

$$
\int_{-\infty}^{+\infty}\lvert x\rvert f(x)\,dx = \frac{2}{\pi}\int_0^{+\infty}\frac{x}{1 + x^2}\,dx = \frac{1}{\pi}\ln(1 + x^2)\Big|_0^{+\infty} = +\infty
$$

故该分布的期望不存在。

| 对比维度      | 离散型                                            | 连续型                                                                      |
| :-------- | :--------------------------------------------- | :----------------------------------------------------------------------- |
| **描述工具**  | 分布律 $p_k = P(X = x_k)$                         | 密度函数 $f(x)$                                                              |
| **期望定义**  | $E(X) = \sum\limits_k x_kp_k$                  | $E(X) = \displaystyle\int_{-\infty}^{+\infty}xf(x)\,dx$                  |
| **概率的化身** | 权重 $p_k$（一个数）                                  | 概率微元 $f(x)\,dx$                                                          |
| **存在条件**  | $\sum\limits_k \lvert x_k\rvert p_k < +\infty$ | $\displaystyle\int_{-\infty}^{+\infty}\lvert x\rvert f(x)\,dx < +\infty$ |

:::example 例 2 · 连续型

**题目**： 设随机变量 $X$ 的概率密度为
$$
f(x) = \begin{cases} e^{-x}, & x > 0 \\[4pt] 0, & x \le 0 \end{cases}
$$
求：（1）$E(X)$；（2）$Y = e^{-2X}$ 的数学期望 $E(Y)$；（3）$Z = \max\{X, 1\}$ 的数学期望 $E(Z)$。

**思路**： （1）按连续型定义积 $\int_0^{+\infty}xe^{-x}dx$，分部积分一次即可；（2）**不必先求 $Y$ 的密度**，直接用函数期望公式 $\int g(x)f(x)dx$，指数合并成 $e^{-3x}$；（3）$\max\{X, 1\}$ 是分段函数，**转折点是 $x = 1$**：$x \in (0,1)$ 时取 $1$，$x > 1$ 时取 $x$，于是把积分拆成两段。

**解**：
**（1）** 分部积分（$xe^{-x}dx = -x\,d(e^{-x})$）：
$$
E(X) = \int_0^{+\infty}xe^{-x}\,dx = \Big[-xe^{-x}\Big]_0^{+\infty} + \int_0^{+\infty}e^{-x}\,dx = 0 + 1 = 1
$$
**（2）** 由函数期望公式，$g(x) = e^{-2x}$：
$$
E(Y) = \int_0^{+\infty}e^{-2x}\cdot e^{-x}\,dx = \int_0^{+\infty}e^{-3x}\,dx = \frac{1}{3}
$$
**（3）** 按 $x = 1$ 分段：
$$
E(Z) = \int_0^1 1\cdot e^{-x}\,dx + \int_1^{+\infty}xe^{-x}\,dx = \left(1 - e^{-1}\right) + 2e^{-1} = 1 + e^{-1}
$$
末项用了 $\displaystyle\int_1^{+\infty}xe^{-x}dx = \Big[-(x+1)e^{-x}\Big]_1^{+\infty} = 2e^{-1}$。
:::

#### 随机变量函数的数学期望

设 $g(x)$ 为已知函数，$Y = g(X)$，则

| 类型 | 公式 | 存在条件 |
| :--- | :--- | :--- |
| **一维离散型** | $E\big(g(X)\big) = \sum\limits_k g(x_k)p_k$ | $\sum\limits_k \lvert g(x_k)\rvert p_k < +\infty$ |
| **一维连续型** | $E\big(g(X)\big) = \displaystyle\int_{-\infty}^{+\infty}g(x)f(x)\,dx$ | $\displaystyle\int_{-\infty}^{+\infty}\lvert g(x)\rvert f(x)\,dx < +\infty$ |
| **二维离散型** | $E\big(g(X, Y)\big) = \sum\limits_j\sum\limits_i g(x_i, y_j)p_{ij}$ | $\sum\limits_j\sum\limits_i \lvert g(x_i, y_j)\rvert p_{ij} < +\infty$ |
| **二维连续型** | $E\big(g(X, Y)\big) = \displaystyle\int_{-\infty}^{+\infty}\int_{-\infty}^{+\infty}g(x, y)f(x, y)\,dx\,dy$ | 右端积分绝对收敛 |

其中 $p_{ij} = P(X = x_i, Y = y_j)$ 为联合分布律、$f(x, y)$ 为联合密度函数。

:::example 例 3 · 二维离散型 · Z = (Y - X)² 的期望

**题目**： 设随机变量 $(X, Y)$ 的分布律为

| $X \backslash Y$ | $-1$ | $0$ | $1$ |
| :---: | :---: | :---: | :---: |
| $1$ | $0.2$ | $0.1$ | $0.1$ |
| $2$ | $0.1$ | $0.0$ | $0.1$ |
| $3$ | $0.0$ | $0.3$ | $0.1$ |

设 $Z = (Y - X)^2$，求 $E(Z)$。

**思路**： 两条路。**先把 $Z$ 的分布律求出来**（把九格按 $Z$ 的取值归并），再按定义算；或**直接用二维函数期望公式**逐格乘 $g(x_i, y_j) = (y_j - x_i)^2$ 再求和。前者能顺带看清 $Z$ 的取值范围，后者更快，两法可互验。

**解**： $X$ 与 $Y$ 的取值组合给出的 $Z$ 值是 $0, 1, 4, 9, 16$。按格归并（注意 $P(X = 3, Y = -1) = 0$，$Z = 16$ 那一格概率为零）：
$$
P\{Z = 0\} = P\{X = 1, Y = 1\} = 0.1
$$
$$
P\{Z = 1\} = P\{X = 1, Y = 0\} + P\{X = 2, Y = 1\} = 0.1 + 0.1 = 0.2
$$
$$
P\{Z = 4\} = P\{X = 1, Y = -1\} + P\{X = 2, Y = 0\} + P\{X = 3, Y = 1\} = 0.2 + 0.0 + 0.1 = 0.3
$$
$$
P\{Z = 9\} = P\{X = 2, Y = -1\} + P\{X = 3, Y = 0\} = 0.1 + 0.3 = 0.4
$$
即
$$
Z \sim \begin{pmatrix} 0 & 1 & 4 & 9 \\[4pt] 0.1 & 0.2 & 0.3 & 0.4 \end{pmatrix}
$$
由定义
$$
E(Z) = 0\times 0.1 + 1\times 0.2 + 4\times 0.3 + 9\times 0.4 = 0.2 + 1.2 + 3.6 = 5
$$
**（函数期望公式复核）** 逐格乘权重再求和，结果同样是 $5$ ✓
:::

:::example 例 4 · 二维连续型 · E(1/(XY))

**题目**： 设随机变量 $(X, Y)$ 的概率密度为
$$
f(x, y) = \begin{cases} \dfrac{3}{2x^3y^2}, & \dfrac{1}{x} < y < x,\ x > 1 \\[8pt] 0, & \text{其他} \end{cases}
$$
求数学期望 $E\!\left(\dfrac{1}{XY}\right)$。

**思路**： 先看清区域：由 $y > \frac1x$、$y < x$ 且 $x > 1$ 得 $x > 1$、$\frac1x < y < x$——这是被双曲线 $y = \frac1x$ 与直线 $y = x$ 夹住、向右无限延伸的尖角区域（见下图）。被积函数是 $g(x, y) = \frac{1}{xy}$，与密度相乘后关于 $y$ 是幂函数，先对 $y$ 积分再对 $x$ 积分最简单。

![例 4 的密度非零区域：x > 1 时夹在双曲线 y = 1/x 与直线 y = x 之间的尖角区域](/notes-assets/ptms5-01-continuous-example-4.svg)

**解**： 先验规范性（后面正好要用）：对固定的 $x > 1$，
$$
\int_{1/x}^{x}\frac{3}{2x^3y^2}\,dy = \frac{3}{2x^3}\left(x - \frac{1}{x}\right) = \frac{3}{2x^2} - \frac{3}{2x^4}
$$
再对 $x$ 从 $1$ 积到 $+\infty$，得 $\dfrac{3}{2} - \dfrac{1}{2} = 1$ ✓，确是密度函数。于是
$$
E\!\left(\frac{1}{XY}\right) = \int_1^{+\infty}dx\int_{1/x}^{x}\frac{1}{xy}\cdot\frac{3}{2x^3y^2}\,dy = \frac{3}{2}\int_1^{+\infty}\frac{1}{x^4}\left[\int_{1/x}^{x}y^{-3}\,dy\right]dx
$$
内层积分
$$
\int_{1/x}^{x}y^{-3}\,dy = \left[-\frac{1}{2y^2}\right]_{1/x}^{x} = \frac{1}{2}\left(x^2 - \frac{1}{x^2}\right)
$$
故
$$
E\!\left(\frac{1}{XY}\right) = \frac{3}{4}\int_1^{+\infty}\left(\frac{1}{x^2} - \frac{1}{x^6}\right)dx = \frac{3}{4}\left(1 - \frac{1}{5}\right) = \frac{3}{4}\cdot\frac{4}{5} = \frac{3}{5}
$$
:::

#### 数学期望的性质

**（1）常数的期望：** 设 $c$ 为常数，则

$$
E(c) = c
$$

**（2）线性性：** 设 $a$、$b$ 为常数，则

$$
E(aX \pm bY) = aE(X) \pm bE(Y)
$$

**（3）独立时的乘积：** 若 $X$ 与 $Y$ **相互独立**，则

$$
E(XY) = E(X)E(Y)
$$

**推论 1（线性性推广）** $E\left(\sum\limits_{i=1}^{n}c_iX_i\right) = \sum\limits_{i=1}^{n}c_iE(X_i)$，其中 $c_i$ 均为常数——**无条件成立**，不需要任何独立性假设。

**推论 2（乘积推广）** 若 $X_1, X_2, \cdots, X_n$ 相互独立，则 $E\left(\prod\limits_{i=1}^{n}X_i\right) = \prod\limits_{i=1}^{n}E(X_i)$。

**常用补充**
- **中心化**：$E\big(X - E(X)\big) = 0$，即离差的期望为零
- **独立 + 函数**：若 $X$ 与 $Y$ 独立，则对任意函数 $g$、$h$ 有 $E\big(g(X)h(Y)\big) = E\big(g(X)\big)E\big(h(Y)\big)$（$g(X)$ 与 $h(Y)$ 仍独立）。

> **记忆**：**"和的期望"随便拆，"积的期望"要独立，"函数的期望"不能穿过函数。**

### 中位数与分位数

#### 中位数

设 $X$ 是一个**连续型**随机变量，分布函数为 $F(x)$。若实数 $\mu_{0.5}$ 满足

$$
P\{X \le \mu_{0.5}\} = F(\mu_{0.5}) = \frac{1}{2}
$$

则称 $\mu_{0.5}$ 为 $X$（或 $X$ 的分布 $F$）的**中位数**。

由于 $X$ 是连续型随机变量，单点概率为零，故 $\{X \le \mu_{0.5}\}$ 与 $\{X \ge \mu_{0.5}\}$ 可以随意切换等号：

$$
P\{X \le \mu_{0.5}\} = P\{X \ge \mu_{0.5}\} = \frac{1}{2}
$$

求法：从 $F(\mu_{0.5}) = \frac12$ 里反解出 $\mu_{0.5}$。连续型的中位数一定存在（$F$ 连续、从 $0$ 爬到 $1$，中间必取到 $\frac12$），$F$ 严格递增时唯一。

中位数与期望同为随机变量的**位置特征**，其区别如下：

| 对比维度 | 数学期望 $E(X)$ | 中位数 $\mu_{0.5}$ |
| :--- | :--- | :--- |
| **定位口径** | 加权（取值大小 × 概率）求和 | 把概率面积对半分：$F = \frac12$ |
| **物理直观** | 质点系 / 细杆的**重心** | 概率面积的**对半分界点** |
| **抗极端值** | ✗ 敏感（尾越长拉得越狠） | ✓ 免疫（只看概率多少，不看大小） |
| **存在性** | 可能不存在（柯西分布） | 连续型一定存在，$F$ 严格增时唯一 |
| **离散型情形** | 加权平均，含义明确 | 退化，往往不再是"中间位置" |
| **典型场合** | 风险定价、期望收益、重复试验的平均 | 收入、房价、寿命这类**严重偏态**的统计 |

> **注意**：中位数在**社会资料统计里用得非常广**（居民收入、房价）——这类数据右偏严重，少数极端值会把平均值抬得远高于"大多数人的水平"，此时报中位数才不失真。

> **注意**：对**离散型**随机变量，虽然也可以定义中位数（取使 $F(x) \ge \frac12$ 的最小的 $x$），但它**往往不再具备"中间位置"这种含义**

:::example 例 1 · 中位数 · 指数分布

**题目**： 设随机变量 $X \sim E(\lambda)$，求 $X$ 的中位数。

**思路**： 直接解 $F(\mu_{0.5}) = \frac12$。指数分布的分布函数 $F(x) = 1 - e^{-\lambda x}$（$x > 0$）是 §3.3.2 的现成结论，代入后是关于 $\mu_{0.5}$ 的一元方程，取对数即解。

**解**： 当 $x > 0$ 时 $F(x) = 1 - e^{-\lambda x}$，令
$$
1 - e^{-\lambda\mu_{0.5}} = \frac12 \Longrightarrow e^{-\lambda\mu_{0.5}} = \frac12 \Longrightarrow -\lambda\mu_{0.5} = -\ln 2
$$
故
$$
\mu_{0.5} = \frac{\ln 2}{\lambda} \approx \frac{0.693}{\lambda}
$$
与期望 $E(X) = \frac1\lambda$ 相比 $\mu_{0.5} < E(X)$，正是右偏分布"众数 < 中位数 < 期望"的典型次序。
:::

:::example 例 2 · 定常数 → 期望 → 中位数

**题目**： 设随机变量 $X$ 的密度函数为 $f(x) = cx$，$0 < x < 2$，求：（1）常数 $c$；（2）$E(X)$；（3）$X$ 的中位数。

**思路**： 三问是"**规范性定常数 → 按定义算期望 → 解 $F = \frac12$**"的标准三连，每步只用一个一元积分。

**解**：
**（1）** 由 $\int_{-\infty}^{+\infty}f(x)dx = 1$：
$$
\int_0^2 cx\,dx = \frac{c}{2}\cdot 4 = 2c = 1 \Longrightarrow c = \frac12
$$
即 $f(x) = \dfrac{x}{2}$（$0 < x < 2$）。
**（2）**
$$
E(X) = \int_0^2 x\cdot\frac{x}{2}\,dx = \frac{1}{2}\cdot\frac{x^3}{3}\Big|_0^2 = \frac{4}{3}
$$
**（3）** 当 $0 \le x \le 2$ 时 $F(x) = \displaystyle\int_0^x\frac{t}{2}dt = \frac{x^2}{4}$。令 $\dfrac{\mu_{0.5}^2}{4} = \dfrac12$，得 $\mu_{0.5}^2 = 2$，取正根
$$
\mu_{0.5} = \sqrt 2 \approx 1.414
$$
注意这里的 $F$ 是二次式，**中位数必带平方根**，写成 $\frac{2}{3}$ 之类的有理数一定是把 $\frac12$ 与 $\frac13$ 约掉了。
:::

#### 分位数

设 $X$ 为**连续型**随机变量，对给定的 $0 < \alpha < 1$，若有实数 $x_\alpha$ 使得

$$
P\{X \le x_\alpha\} = \alpha \qquad \text{即} \qquad F(x_\alpha) = \alpha
$$

则称 $x_\alpha$ 为随机变量 $X$（或 $X$ 对应的分布 $F$）的 **$\alpha$ 分位数**（下 $\alpha$ 分位数）。

$\alpha = \frac12$ 时回到中位数 $\mu_{0.5}$；$\alpha = \frac14$ 叫下四分位数；$\alpha = 0.05$ 与 $0.95$ 是两端最常用的尾部切点。

同理，还有**上 $\alpha$ 分位数 $u_\alpha$ 满足 $P\{X > u_\alpha\} = \alpha$**，即 $u_\alpha = x_{1-\alpha}$

| 对比维度 | 中位数 $\mu_{0.5}$ | $\alpha$ 分位数 $x_\alpha$ |
| :--- | :--- | :--- |
| **定义式** | $F(\mu_{0.5}) = \frac12$ | $F(x_\alpha) = \alpha$ |
| **位置含义** | 左右各占一半（唯一） | 左侧占 $\alpha$、右侧占 $1 - \alpha$ |
| **数量** | 只有一个 | 对每个 $\alpha \in (0,1)$ 都有一个 |
| **相互关系** | 是 $x_{0.5}$ 的别名 | $\alpha$ 取遍 $(0,1)$ 即得**整个分布** |
| **主要用途** | 稳健的位置替代（收入、房价） | 取临界值、区间估计、置信水平 |

:::example 例 3 · 分位数

**题目**： 设 $X \sim E(\lambda)$，求 $X$ 的 $\alpha$ 分位数，并写出四分位数与中位数。

**思路**： 与例1 完全同构——把方程右边的 $\frac12$ 换成 $\alpha$ 即可，不必重做。

**解**： 由 $1 - e^{-\lambda x_\alpha} = \alpha$ 得 $e^{-\lambda x_\alpha} = 1 - \alpha$，故
$$
x_\alpha = -\frac{\ln(1 - \alpha)}{\lambda} \qquad (0 < \alpha < 1)
$$
于是
$$
x_{0.25} = \frac{\ln\frac43}{\lambda} \approx \frac{0.2877}{\lambda}, \qquad x_{0.5} = \frac{\ln 2}{\lambda} \approx \frac{0.693}{\lambda}, \qquad x_{0.75} = \frac{\ln 4}{\lambda} \approx \frac{1.386}{\lambda}
$$
:::

## 方差与标准差

### 方差的定义与性质

#### 方差与标准差的定义

描述"偏离中心"的第一反应是离差 $X - E(X)$，可惜它的期望恒为 $0$，正负一抵消就量不出远近。取绝对值 $\lvert X - E(X)\rvert$ 可以去除符号，但求导、求和都不方便。因此主要采用取平方 $(X - E(X))^2$ 的方法。但平方后的 $(X - E(X))^2$ 仍是个随机变量，还要再求一次期望，才能得到一个确定的数，由此可以的得到方差的定义：

设 $X$ 是一个随机变量，若 $E\big[(X - E(X))^2\big]$ 存在，则称它为 $X$ 的**方差**，记为 $D(X)$ 或 $\operatorname{Var}(X)$，即

$$
D(X) = E\Big[\big(X - E(X)\big)^2\Big]
$$

称 $\sigma(X) = \sqrt{D(X)}$ 为 $X$ 的**标准差**，显然有 $D(X) \ge 0$。

方差按分布类型具体写出来是

$$
D(X) = \sum_{k=1}^{+\infty}\big(x_k - E(X)\big)^2p_k \qquad (\text{离散型，要求右端级数绝对收敛})
$$

$$
D(X) = \int_{-\infty}^{+\infty}\big(x - E(X)\big)^2f(x)\,dx \qquad (\text{连续型，要求右端积分绝对收敛})
$$

方差作为分散程度的指标有个**缺陷**：**单位是 $X$ 单位的平方**（身高以米计，方差就是"米的平方"），没法与 $X$ 本身比较。取算术平方根得到标准差 $\sigma(X)$，它与 $X$ **同量纲**。所以**推导用方差，报告用标准差**。

> **注意**：柯西分布的期望不存在，方差自然无从谈起；而有的分布期望存在、$E(X^2)$ 却是无穷大（重尾），此时只能说它"极端分散"

:::example 例 1 · 分段密度

**题目**： 某商店经销商品的利润率 $X$ 的密度函数为
$$
f(x) = \begin{cases} 2(1 - x), & 0 < x < 1 \\[4pt] 0, & \text{其他} \end{cases}
$$
求 $D(X)$。

**思路**： 没有现成结论可用，老老实实算 $E(X)$ 与 $E(X^2)$，再代 $D(X) = E(X^2) - [E(X)]^2$。$f$ 只在 $(0,1)$ 上非零，两个积分都是"多项式 × 多项式"的有限区间积分。

**解**：
$$
E(X) = \int_0^1 x\cdot 2(1 - x)\,dx = 2\int_0^1(x - x^2)\,dx = 2\left(\frac12 - \frac13\right) = \frac13
$$
$$
E(X^2) = \int_0^1 x^2\cdot 2(1 - x)\,dx = 2\int_0^1(x^2 - x^3)\,dx = 2\left(\frac13 - \frac14\right) = \frac16
$$
故
$$
D(X) = \frac16 - \left(\frac13\right)^2 = \frac16 - \frac19 = \frac{1}{18}
$$
:::

#### 方差的计算公式

$$
D(X) = E(X^2) - \big[E(X)\big]^2 \qquad (\text{平方的期望} - \text{期望的平方})
$$

> **推导**：把平方展开，再用期望的线性性（**无条件成立**，不需要独立性）：
$$
D(X) = E\Big(X^2 - 2X\,E(X) + \big[E(X)\big]^2\Big) = E(X^2) - 2E(X)\cdot E(X) + \big[E(X)\big]^2 = E(X^2) - \big[E(X)\big]^2
$$
> **$E(X)$ 是常数**（不是随机变量），所以 $E\big(2X\,E(X)\big) = 2[E(X)]^2$、$E\big([E(X)]^2\big) = [E(X)]^2$，两条都只是"常数可以提出期望号"。

> **注意**：**"期望的平方"与"平方的期望"只差一个字，记反就全错**。自检办法：任何非退化分布都有 $E(X^2) \ge [E(X)]^2$，所以**减号后面挂平方的那个必须是期望**；若算出负方差，一定是记反或算错了。

> **技巧**：求 $E(X^2)$ 时优先用对称性。密度为偶函数时 $E(X) = 0$、$E(X^2)$ 可只算右半再乘 $2$；密度关于 $\mu$ 对称时先作平移 $X - \mu$，能省掉大量奇次项。

:::example 例 2 · 分段线性密度

**题目**： 设随机变量 $X$ 的概率密度为
$$
f(x) = \begin{cases} 1 + x, & -1 < x \le 0 \\[4pt] 1 - x, & 0 < x < 1 \\[4pt] 0, & \text{其他} \end{cases}
$$
求 $D(X)$。

**思路**： 先看规范性（$\int_{-1}^0(1+x)dx + \int_0^1(1-x)dx = \frac12 + \frac12 = 1$ ✓），再看对称性：$f$ 是偶函数（关于 $y$ 轴对称）。于是 $xf(x)$ 为奇函数，$E(X) = 0$ 不用算；$x^2f(x)$ 仍为偶函数，$E(X^2)$ 只算右半再乘 $2$。

**解**： $f$ 为偶函数 $\Rightarrow$ $xf(x)$ 为奇函数，在对称区间上积分得
$$
E(X) = \int_{-1}^{1}xf(x)\,dx = 0
$$
又由偶性
$$
E(X^2) = \int_{-1}^{1}x^2f(x)\,dx = 2\int_0^1x^2(1 - x)\,dx = 2\left(\frac13 - \frac14\right) = \frac{1}{6}
$$
故
$$
D(X) = E(X^2) - \big[E(X)\big]^2 = \frac16 - 0 = \frac{1}{6}
$$
:::

:::example 例 3 · 符号函数

**题目**： 设随机变量 $X \sim R(-3, 2)$，$Y = \begin{cases}1, & X \ge 0\\ -1, & X < 0\end{cases}$，则 $D(Y) = （\quad）$
A. $\dfrac15$ 　B. $\dfrac{1}{25}$ 　C. $\dfrac{24}{25}$ 　D. $1$

**思路**： $Y$ 只取 $\pm 1$，先把 $Y$ 的**分布律**从 $X$ 的密度里"翻译"出来：$R(-3,2)$ 的密度是 $\frac15$，区间总长 $5$，故 $P(X \ge 0) = \frac{0-(-3)}{5} = \frac35$、$P(X < 0) = \frac{2-0}{5} = \frac25$。之后就是"$E(Y)$、$E(Y^2)$ 两连"。

**解**： 由均匀分布的长度比
$$
P\{Y = 1\} = P\{X \ge 0\} = \frac{2}{5}, \qquad P\{Y = -1\} = P\{X < 0\} = \frac{3}{5}
$$
即 $Y \sim \begin{pmatrix}1 & -1\\ \frac25 & \frac35\end{pmatrix}$，故
$$
E(Y) = 1\times\frac25 + (-1)\times\frac35 = -\frac15
$$
而 $Y^2 \equiv 1$（必取 $1$），故 $E(Y^2) = 1$，于是
$$
D(Y) = E(Y^2) - \big[E(Y)\big]^2 = 1 - \left(-\frac15\right)^2 = 1 - \frac{1}{25} = \frac{24}{25}
$$
**答案**：C
:::

#### 方差的性质

**（1）** $D(c) = 0$（其中 $c$ 为常数）

**（2）** $D(X + c) = D(X)$

**（3）** $D(cX) = c^2D(X)$

**（4）** 设 $X$ 与 $Y$ **相互独立**，则

$$
D(X \pm Y) = D(X) + D(Y)
$$

**（5）** $D(X) = 0$ 的充要条件是 $P\{X = E(X)\} = 1$（可由切比雪夫不等式证明）

**推论**：若 $X_1, X_2, \cdots, X_n$ 相互独立，则

$$
D\left(\sum_{i=1}^{n}c_iX_i + b\right) = \sum_{i=1}^{n}c_i^2D(X_i)
$$

由这条推论可以得到**样本均值 $\bar X$** 的期望与方差：$\bar X = \frac1n\sum\limits_{i=1}^{n}X_i$ 时

$$
E(\bar X) = \frac1n\sum_{i=1}^{n}E(X_i), \qquad D(\bar X) = \frac{1}{n^2}\sum_{i=1}^{n}D(X_i) \ \xrightarrow{\text{同分布}}\ \frac{\sigma^2}{n}
$$

> **注意**：**未说独立时不能写 $D(X + Y) = D(X) + D(Y)$**

> **记忆**：期望里 $E(X \pm Y) = E(X) \pm E(Y)$ **原样保留符号**，方差里 $D(X \pm Y) = D(X) + D(Y)$ **全部变正**

:::example 例 4 · 线性组合的期望与方差

**题目**： 设 $E(X) = 1$、$D(X) = 4$、$E(Y) = 1$、$D(Y) = 1$，且 $X$ 与 $Y$ 相互独立，则 $E(XY + 1 - Y) = \underline{\qquad}$，$D(2Y - X + 1) = \underline{\qquad}$。

**思路**： 第一问靠"和"的线性性（无条件）＋"积"的期望（**独立才能拆**）；第二问要把每一项都化到 $D(X)$、$D(Y)$ 上：系数平方提出、常数不影响方差、独立则方差直接相加。

**解**： 由独立，$E(XY) = E(X)E(Y) = 1$，故
$$
E(XY + 1 - Y) = E(X)E(Y) + 1 - E(Y) = 1\times 1 + 1 - 1 = 1
$$
方差方面，逐项用性质（2）（3）（4）：
$$
D(2Y - X + 1) = D(2Y) + D(-X) = 4D(Y) + D(X) = 4\times 1 + 4 = 8
$$
注意 $D(-X) = (-1)^2D(X) = D(X)$，且常数 $1$ 平移不影响方差。
:::

### 常见分布的期望与方差

#### 常见分布的期望与方差总表

| 分布                  | 记号                        | 分布律或概率密度                                                                                       | $E(X)$           | $D(X)$                           |
| :------------------ | :------------------------ | :--------------------------------------------------------------------------------------------- | :--------------- | :------------------------------- |
| 0-1 分布              | $X \sim B(1, p)$          | $p_k = P\{X = k\} = p^k(1-p)^{1-k}$（$k = 0, 1$）                                                | $p$              | $p(1-p)$                         |
| 二项分布                | $X \sim B(n, p)$          | $p_k = C_n^kp^k(1-p)^{n-k}$（$k = 0, \cdots, n$）                                                | $np$             | $np(1-p)$                        |
| 泊松分布                | $X \sim P(\lambda)$       | $p_k = \dfrac{\lambda^k}{k!}e^{-\lambda}$（$k = 0, 1, \cdots$）                                  | $\lambda$        | $\lambda$                        |
| 几何分布                | $X \sim G_e(p)$           | $p_k = (1-p)^{k-1}p$（$k = 1, 2, \cdots$）                                                       | $\dfrac1p$       | $\dfrac{1-p}{p^2}$               |
| 超几何分布               | $X \sim H(N, M, n)$       | $p_k = \dfrac{C_M^kC_{N-M}^{n-k}}{C_N^n}$                                                      | $\dfrac{nM}{N}$  | $\dfrac{nM(N-M)(N-n)}{N^2(N-1)}$ |
| 均匀分布                | $X \sim R(a, b)$          | $f(x) = \dfrac{1}{b-a}$（$a < x < b$）                                                           | $\dfrac{a+b}{2}$ | $\dfrac{(b-a)^2}{12}$            |
| 指数分布                | $X \sim E(\lambda)$       | $f(x) = \lambda e^{-\lambda x}$（$x > 0$）                                                       | $\dfrac1\lambda$ | $\dfrac{1}{\lambda^2}$           |
| 正态分布                | $X \sim N(\mu, \sigma^2)$ | $f(x) = \dfrac{1}{\sqrt{2\pi}\sigma}e^{-\frac{(x-\mu)^2}{2\sigma^2}}$（$-\infty < x < +\infty$） | $\mu$            | $\sigma^2$                       |
| \*$\chi^2$ 分布（见第6章） | $X \sim \chi^2(n)$        | $\chi^2 = X_1^2 + X_2^2 + \cdots + X_n^2$（$X_i$ 独立同服从 $N(0,1)$）                                | $n$              | $2n$                             |

> **注意**：两个 $\lambda$ **同名不同义**：$P(\lambda)$ 的期望是 $\lambda$，$E(\lambda)$ 的期望是 $\frac1\lambda$；指数分布的均值与标准差相等（都是 $\frac1\lambda$），泊松的均值与方差相等（都是 $\lambda$）

#### 参数反求与最值

:::example 例 1

**题目**： 设一次试验成功的概率为 $p$，进行 $100$ 次独立重复试验，当 $p = \underline{\qquad}$ 时成功次数的标准差最大，其最大值为 $\underline{\qquad}$。

**思路**： 成功次数 $X \sim B(100, p)$，标准差是 $\sqrt{D(X)} = \sqrt{100p(1-p)}$。**先让方差最大、再开根**：由均值不等式 $p(1-p) \le \left(\frac{p + (1-p)}{2}\right)^2 = \frac14$（等号当且仅当 $p = 1-p$）。

**解**： $X \sim B(100, p)$，故
$$
D(X) = 100p(1-p) \le 100\times\frac{1}{4} = 25
$$
等号当且仅当 $p = \frac12$，于是
$$
p = \frac12, \qquad \sigma_{\max}(X) = \sqrt{25} = 5
$$
**易错**：$25$ 是**方差**的上界，标准差要开根号得 $5$——别把 $25$ 直接当标准差填上去。
:::

:::example 例 2

**题目**： 已知随机变量 $X \sim B(n, p)$，且 $E(X) = 2.4$、$D(X) = 1.44$，则二项分布的参数为（$\quad$）
A. $n = 4,\ p = 0.6$ 　B. $n = 6,\ p = 0.4$ 　C. $n = 8,\ p = 0.3$ 　D. $n = 24,\ p = 0.1$

**思路**： 二项分布的两个矩正好给出两个方程：$E(X) = np$、$D(X) = np(1-p)$。**先相除**可一次消掉 $n$：$\frac{D(X)}{E(X)} = 1 - p$。

**解**： 由 $E(X) = np = 2.4$、$D(X) = np(1-p) = 1.44$，
$$
1 - p = \frac{D(X)}{E(X)} = \frac{1.44}{2.4} = 0.6 \Longrightarrow p = 0.4, \qquad n = \frac{2.4}{0.4} = 6
$$
**答案**：B
:::

:::example 例 3

**题目**： 设 $X$ 服从参数为 $\lambda$ 的泊松分布，且 $E(X^2) = 6$，则 $\lambda = \underline{\qquad}$。

**思路**： 泊松分布有 $E(X) = D(X) = \lambda$，而 $D(X) = E(X^2) - [E(X)]^2$，把两个等式并起来就得到关于 $\lambda$ 的一元二次方程。

**解**： 由 $E(X) = \lambda$、$D(X) = \lambda$ 与 $D(X) = E(X^2) - [E(X)]^2$，
$$
\lambda = 6 - \lambda^2 \Longrightarrow \lambda^2 + \lambda - 6 = 0 \Longrightarrow (\lambda - 2)(\lambda + 3) = 0
$$
因 $\lambda > 0$，取
$$
\lambda = 2
$$
代回验算：$E(X) = 2$、$E(X^2) = \lambda^2 + \lambda = 6$ ✓
:::

:::example 例 4

**题目**： 设随机变量 $X$ 服从区间 $[a, b]$ 上的均匀分布，且 $E(X) = 3$、$D(X) = 3$，则区间 $[a, b]$ 为 $\underline{\qquad}$。

**思路**： 均匀分布的两个矩直接给出两个方程：中点 $\frac{a+b}{2} = 3$、长度平方 $\frac{(b-a)^2}{12} = 3$。解出的是一对对称解，**按 $a < b$ 定序**即可。

**解**： 由
$$
\frac{a + b}{2} = 3 \Longrightarrow a + b = 6, \qquad \frac{(b - a)^2}{12} = 3 \Longrightarrow (b - a)^2 = 36
$$
取 $b > a$ 得 $b - a = 6$，与 $a + b = 6$ 联立：
$$
a = 0, \qquad b = 6
$$
即 $[a, b] = [0, 6]$。验算：$\frac{0+6}{2} = 3$ ✓、$\frac{(6-0)^2}{12} = 3$ ✓
:::

### 切比雪夫不等式

**切比雪夫不等式** 设随机变量 $X$ 具有数学期望 $E(X) = \mu$、方差 $D(X) = \sigma^2$，则对任意正数 $\varepsilon$，有

$$
P\big\{\lvert X - \mu\rvert \ge \varepsilon\big\} \le \frac{\sigma^2}{\varepsilon^2}
$$

等价地（取对立事件）

$$
P\big\{\lvert X - \mu\rvert < \varepsilon\big\} \ge 1 - \frac{\sigma^2}{\varepsilon^2}
$$

**证明**（只证连续型，设密度为 $f(x)$；离散型把 $\int f\,dx$ 换成 $\sum p_k$ 即可）：被积函数非负，把积分区域缩小到 $\{\lvert x - \mu\rvert \ge \varepsilon\}$ 只会让积分变小，而在该区域上 $\frac{(x-\mu)^2}{\varepsilon^2} \ge 1$，故

$$
P\big\{\lvert X - \mu\rvert \ge \varepsilon\big\} = \int_{\lvert x - \mu\rvert \ge \varepsilon}f(x)\,dx \le \int_{\lvert x - \mu\rvert \ge \varepsilon}\frac{(x - \mu)^2}{\varepsilon^2}f(x)\,dx \le \frac{1}{\varepsilon^2}\int_{-\infty}^{+\infty}(x - \mu)^2f(x)\,dx = \frac{\sigma^2}{\varepsilon^2}
$$

这条不等式的价值在于**只用期望和方差、不问分布形状**就能给出偏离概率的上界

> **注意**：$\varepsilon$ 与 $\ge$ 的写法可以互换——$\{\lvert X-\mu\rvert > \varepsilon\}$ 与 $\{\lvert X-\mu\rvert \ge \varepsilon\}$ 的差别只在边界点上，连续型下边界点概率为零，离散型按 $\ge$ 证明同样成立。

:::example 例 1

**题目**： 设随机变量 $X$ 的方差为 $2$，则根据切比雪夫不等式有估计 $P\big\{\lvert X - \mu\rvert \ge 2\big\} \le \underline{\qquad}$。

**思路**： 题给 $\sigma^2 = D(X) = 2$ 与阈值 $\varepsilon = 2$，直接对照原式，一步代入。

**解**： 取 $\varepsilon = 2$、$\sigma^2 = 2$：
$$
P\big\{\lvert X - \mu\rvert \ge 2\big\} \le \frac{2}{2^2} = \frac{1}{2}
$$
:::

:::example 例 2

**题目**： 设随机变量 $X$、$Y$ 的数学期望都是 $2$，方差分别为 $1$ 和 $4$，且 $X$ 与 $Y$ 相互独立，则根据切比雪夫不等式有 $P\big\{\lvert X - Y\rvert \ge 6\big\} \le \underline{\qquad}$。

**思路**： 不等式的对象必须是**一个**随机变量，所以先令 $Z = X - Y$，把 $E(Z)$、$D(Z)$ 备齐（独立则方差相加），再把 $\lvert X - Y\rvert \ge 6$ 读成 $\lvert Z - E(Z)\rvert \ge 6$。

**解**： 令 $Z = X - Y$，则
$$
E(Z) = E(X) - E(Y) = 2 - 2 = 0, \qquad D(Z) = D(X) + D(Y) = 1 + 4 = 5
$$
由切比雪夫不等式（$\varepsilon = 6$）
$$
P\big\{\lvert X - Y\rvert \ge 6\big\} = P\big\{\lvert Z - 0\rvert \ge 6\big\} \le \frac{5}{6^2} = \frac{5}{36}
$$
:::

:::example 例 3

**题目**： 设随机变量 $X$ 的方差为 $D(X) = 2.5$，利用切比雪夫不等式估计 $P\big(\lvert X - E(X)\rvert \ge 7.5\big)$ 的值。

**思路**： 题给 $D(X)$ 与一个具体阈值，直接对照原式，$\varepsilon = 7.5$。

**解**：
$$
P\big(\lvert X - E(X)\rvert \ge 7.5\big) \le \frac{D(X)}{7.5^2} = \frac{2.5}{56.25} = \frac{1}{22.5} = \frac{2}{45} \approx 0.0444
$$
取对立形式即得下界 $P\big(\lvert X - E(X)\rvert < 7.5\big) \ge 1 - \frac{2}{45} = \frac{43}{45}$。
:::

:::example 例 4

**题目**： 设随机变量 $X_1, X_2, \cdots, X_9$ 相互独立，且 $E(X_i) = 0$、$D(X_i) = 1$。记 $\bar X = \frac19\sum\limits_{i=1}^{9}X_i$，根据切比雪夫不等式估计 $P\big(\lvert\bar X\rvert \ge 1\big)$ 的值。

**思路**： **切比雪夫的对象是 $\bar X$，不是 $X_i$**——阈值 $\lvert\bar X\rvert \ge 1$ 是拿 $\bar X$ 自己的期望去比的，所以先把 $E(\bar X)$ 与 $D(\bar X)$ 算出来：提出 $\frac19$ 要平方，独立则方差可加。

**解**： 由线性性与独立时方差可加，
$$
E(\bar X) = \frac19\times 9\times 0 = 0, \qquad D(\bar X) = \frac{1}{9^2}\times 9\times 1 = \frac{1}{9}
$$
于是 $E(\bar X) = 0$ 使 $\lvert\bar X - E(\bar X)\rvert = \lvert\bar X\rvert$，取 $\varepsilon = 1$：
$$
P\big(\lvert\bar X\rvert \ge 1\big) \le \frac{D(\bar X)}{1^2} = \frac{1}{9}
$$
**易错**：直接拿 $D(X_i) = 1$ 或 $\sum D(X_i) = 9$ 代进去，前者得 $1$、后者得 $9$，都是错的。
:::

## 协方差与相关系数

### 协方差

#### 协方差的定义与计算公式

独立的必要条件是

$$
E\Big(\big(X - E(X)\big)\big(Y - E(Y)\big)\Big) = E\big(X - E(X)\big)\cdot E\big(Y - E(Y)\big) = 0
$$

独立时这个量必为 $0$；反过来它不为 $0$，$X$ 与 $Y$ 就一定不独立。而对于上式，它本身极富信息，两个离差相乘，同向偏离（都高于均值或都低于均值）时为正、反向偏离时为负，于是它的期望就刻画了"偏离是否同向"，称为 $X$ 与 $Y$ 的**协方差**，记作 $\operatorname{cov}(X, Y)$：

$$
\operatorname{cov}(X, Y) = E\Big[\big(X - E(X)\big)\big(Y - E(Y)\big)\Big]
$$

一般使用如下的**计算公式**：

$$
\operatorname{cov}(X, Y) = E(XY) - E(X)E(Y) \qquad (\text{乘积的期望} - \text{期望的乘积})
$$

> **推导**：把乘积展开，再用期望的线性性（注意 $E(X)$、$E(Y)$ 都是常数）：
$$
\operatorname{cov}(X,Y) = E\big[XY - X\,E(Y) - Y\,E(X) + E(X)E(Y)\big] = E(XY) - E(X)E(Y) - E(Y)E(X) + E(X)E(Y)
$$
> 即得 $\operatorname{cov}(X, Y) = E(XY) - E(X)E(Y)$。

协方差的正负性质：

- $\operatorname{cov}(X, Y) > 0$：$X$ 偏大时 $Y$ 有随之偏大的趋势——**同向共变**（身高与体重）
- $\operatorname{cov}(X, Y) < 0$：$X$ 偏大时 $Y$ 有偏小的趋势——**反向共变**（车速与到达时间）
- $\operatorname{cov}(X, Y) = 0$：没有**线性**意义上的共同变化趋势。

:::example 例 1

**题目**： 已知 $X_1, X_2, X_3$ 独立同分布，$X_i \sim N(0, 9)$，求 $\operatorname{cov}(X_1 + 2X_2 - 3X_3,\ 2X_3 + 5)$。

**思路**： 协方差对**每个变元都是线性**的（性质 5 与性质 3）：把第一个变元拆成三项、常数项 $5$ 按性质 2 直接归零，再靠**独立**把 $\operatorname{cov}(X_i, X_j)$（$i \ne j$）全部划掉——最后只剩 $X_3$ 与自己的协方差，也就是 $D(X_3)$。

**解**： 由协方差的双线性与 $\operatorname{cov}(X_i, X_3) = 0$（$i = 1, 2$，独立），
$$
\operatorname{cov}(X_1 + 2X_2 - 3X_3,\ 2X_3 + 5) = -3\times 2\times\operatorname{cov}(X_3, X_3) = -6D(X_3)
$$
由 $X_3 \sim N(0, 9)$ 得 $D(X_3) = 9$，故
$$
\operatorname{cov}(X_1 + 2X_2 - 3X_3,\ 2X_3 + 5) = -6\times 9 = -54
$$
**易错**：$N(0, 9)$ 的第二个参数**就是方差** $9$，不要再开根号当 $\sigma^2 = 3$ 用；另外常数 $5$ 不产生任何协方差。
:::

#### 协方差的性质

设 $a, b, c, d$ 均为常数，则

**（1）对称性：** $\operatorname{cov}(X, Y) = \operatorname{cov}(Y, X)$。

**（2）** $\operatorname{cov}(X, C) = 0$（$C$ 为常数）。

**（3）伸缩与平移：** $\operatorname{cov}(aX + b,\ cY + d) = ac\operatorname{cov}(X, Y)$。

**（4）** $\operatorname{cov}(X, X) = D(X)$

**（5）可加性：** $\operatorname{cov}(X \pm Y,\ Z) = \operatorname{cov}(X, Z) \pm \operatorname{cov}(Y, Z)$（**无条件**成立）。

**（6）** 设 $X$、$Y$ 相互独立，则 $\operatorname{cov}(X, Y) = 0$（反之不成立）

**（7）** $D(X \pm Y) = D(X) + D(Y) \pm 2\operatorname{cov}(X, Y)$。

> **推导**（性质 7）：由方差的定义与期望的线性性（$E(X \pm Y) = E(X) \pm E(Y)$），
$$
D(X \pm Y) = E\Big[\big((X \pm Y) - E(X \pm Y)\big)^2\Big] = E\Big[\big((X - E(X)) \pm (Y - E(Y))\big)^2\Big]
$$
$$
= E\big[(X - E(X))^2\big] + E\big[(Y - E(Y))^2\big] \pm 2E\big[(X - E(X))(Y - E(Y))\big] = D(X) + D(Y) \pm 2\operatorname{cov}(X, Y)
$$

:::example 例 2

**题目**： 设随机变量 $X$ 和 $Y$ 的联合概率分布为

| $X \backslash Y$ | $-1$ | $0$ | $1$ |
| :---: | :---: | :---: | :---: |
| $0$ | $0.07$ | $0.18$ | $0.15$ |
| $1$ | $0.08$ | $0.32$ | $0.20$ |

则 $X^2$ 和 $Y^2$ 的协方差 $\operatorname{cov}(X^2, Y^2) = \underline{\qquad}$。

**思路**： 按公式 $\operatorname{cov}(X^2, Y^2) = E(X^2Y^2) - E(X^2)E(Y^2)$ 三块备料：$X$、$Y$ 的边缘分布给出 $E(X^2)$、$E(Y^2)$（$X^2$、$Y^2$ 只取 $0, 1$，直接读概率），$E(X^2Y^2)$ 只需数清"两格都非零"的格子的概率。

**解**： 边缘分布：$X \sim \begin{pmatrix}0 & 1\\ 0.4 & 0.6\end{pmatrix}$、$Y \sim \begin{pmatrix}-1 & 0 & 1\\ 0.15 & 0.5 & 0.35\end{pmatrix}$，故
$$
E(X^2) = 0^2\times 0.4 + 1^2\times 0.6 = 0.6, \qquad E(Y^2) = (-1)^2\times 0.15 + 0^2\times 0.5 + 1^2\times 0.35 = 0.5
$$
又 $X^2Y^2$ 只取 $0$ 或 $1$（即 $Z = X^2Y^2 \sim B(1, p)$），且 $X^2Y^2 = 1$ 当且仅当 $X = 1$ 且 $Y = \pm 1$：
$$
E(X^2Y^2) = P\{X^2Y^2 = 1\} = P\{X = 1, Y = 1\} + P\{X = 1, Y = -1\} = 0.20 + 0.08 = 0.28
$$
于是
$$
\operatorname{cov}(X^2, Y^2) = 0.28 - 0.6\times 0.5 = -0.02
$$
:::

:::example 例 3

**题目**： 设随机变量 $(X, Y)$ 的密度函数为
$$
f(x, y) = \begin{cases} 3, & (x, y) \in G \\[4pt] 0, & \text{其他} \end{cases}
$$
其中区域 $G$ 由曲线 $y = x^2$ 与 $x = y^2$ 围成，求 $\operatorname{cov}(X, Y)$。

**思路**： 两块曲线在 $x > 0$ 时交于 $(1,1)$，区域是单位正方形内、$y = x^2$（上边）与 $y = \sqrt x$（下边）之间的部分，密度 $3$ 是常数为"面积 $= \frac13$"。按 $\operatorname{cov} = E(XY) - E(X)E(Y)$ 算三个二重积分；$E(Y)$ 不必重算，**区域关于 $y = x$ 对称**，故 $E(Y) = E(X)$。

![例 3 的区域 G：单位正方形内夹在 y = x² 与 y = √x 之间的部分](/notes-assets/ptms5-02-continuous-example-3.svg)

**解**： 先验规范性（顺带定限）：$0 < x < 1$ 时 $x^2 < y < \sqrt x$，
$$
\int_0^1 dx\int_{x^2}^{\sqrt x}3\,dy = 3\int_0^1\left(\sqrt x - x^2\right)dx = 3\left(\frac23 - \frac13\right) = 1 ✓
$$
**（1）$E(XY)$：**
$$
E(XY) = \int_0^1 dx\int_{x^2}^{\sqrt x}3xy\,dy = \int_0^1 3x\cdot\frac{(\sqrt x)^2 - x^4}{2}\,dx
$$
注意 $(\sqrt x)^2 = x$，故上式 $= \frac32\int_0^1(x^2 - x^5)dx = \frac32\left(\frac13 - \frac16\right) = \frac14$。
**（2）$E(X)$：**
$$
E(X) = \int_0^1 dx\int_{x^2}^{\sqrt x}3x\,dy = \int_0^1 3x\left(\sqrt x - x^2\right)dx = 3\left(\frac25 - \frac14\right) = \frac{9}{20}
$$
由对称性 $E(Y) = \frac{9}{20}$。
**（3）**
$$
\operatorname{cov}(X, Y) = E(XY) - E(X)E(Y) = \frac14 - \left(\frac{9}{20}\right)^2 = \frac{100}{400} - \frac{81}{400} = \frac{19}{400}
$$
:::

:::example 例 4

**题目**： 设 $X_1, X_2, \cdots, X_n$（$n > 2$）独立同分布，其方差 $\sigma^2 > 0$，令 $\bar X = \frac1n\sum\limits_{i=1}^{n}X_i$，则下列选项正确的是（$\quad$）
A. $\operatorname{cov}(X_1, \bar X) = \dfrac{\sigma^2}{n}$ 　B. $\operatorname{cov}(X_n, \bar X) = \sigma^2$ 　C. $D(X_1 + \bar X) = \dfrac{n+1}{n}\sigma^2$ 　D. $D(X_1 - \bar X) = \dfrac{n+1}{n}\sigma^2$

**思路**： 四个选项其实只考两件事：$\operatorname{cov}(X_i, \bar X)$ 怎么拆（只有 $i$ 自己那一项留下），以及 $D(X_1 \pm \bar X)$ 怎么组装（性质 7 加 $\pm 2\operatorname{cov}$）。先把 $D(\bar X) = \frac{\sigma^2}{n}$ 与 $\operatorname{cov}(X_i, \bar X) = \frac{\sigma^2}{n}$ 两个"零件"算准，四个选项逐个回代即可。

**解**： 由 $X_i$ 与 $X_j$（$i \ne j$）独立，$\operatorname{cov}(X_i, X_j) = 0$，故
$$
\operatorname{cov}(X_i, \bar X) = \operatorname{cov}\left(X_i,\ \frac1n\sum_{j=1}^{n}X_j\right) = \frac1n\operatorname{cov}(X_i, X_i) = \frac{1}{n}D(X_i) = \frac{\sigma^2}{n}
$$
即 **A 正确**、B 错（应为 $\frac{\sigma^2}{n}$ 而非 $\sigma^2$）。又
$$
D(\bar X) = \frac{1}{n^2}\sum_{j=1}^{n}D(X_j) = \frac{\sigma^2}{n}
$$
于是
$$
D(X_1 - \bar X) = D(X_1) + D(\bar X) - 2\operatorname{cov}(X_1, \bar X) = \sigma^2 + \frac{\sigma^2}{n} - \frac{2\sigma^2}{n} = \frac{n - 1}{n}\sigma^2
$$
$$
D(X_1 + \bar X) = \sigma^2 + \frac{\sigma^2}{n} + \frac{2\sigma^2}{n} = \frac{n + 3}{n}\sigma^2
$$
故 C、D 均错。
**答案**：A
:::

### 相关系数

#### 相关系数的定义

协方差的单位是 $X$ 与 $Y$ **单位的乘积**，但例如"米 × 千克"这类单位常常无意义，量纲一换数值就变，更没法比较"哪一对变量相关得更强"。这时可以使用**标准化**的方法，即：令 $X' = \dfrac{X}{\sigma(X)}$、$Y' = \dfrac{Y}{\sigma(Y)}$，它们都为无量纲的变量。由协方差的伸缩性质，

$$
\operatorname{cov}(X', Y') = \frac{\operatorname{cov}(X, Y)}{\sigma(X)\sigma(Y)}
$$

这个无量纲的量就是**相关系数**：

$$
\rho_{XY} = \frac{\operatorname{cov}(X, Y)}{\sigma(X)\sigma(Y)} = \frac{\operatorname{cov}(X, Y)}{\sqrt{D(X)D(Y)}}
$$

它刻画 $X$ 与 $Y$ 的**线性相关程度**；若 $\rho_{XY} = 0$，则称 $X$ 与 $Y$ **不相关**。

:::example 例 1 · 相关系数

**题目**： 将长度为 $1$ m 的木棒随机截成两段，则两段长度的相关系数为（$\quad$）
A. $1$ 　B. $\dfrac12$ 　C. $-\dfrac12$ 　D. $-1$

**思路**： 关键是把"两段长度"之间的关系写出来——两段之和恒为 $1$，即 $Y = -X + 1$，这是**严格的线性关系**（斜率 $-1 < 0$），故 $|\rho| = 1$ 且取负号。

**解**： 设两段长度分别为 $X$ 与 $Y$，则 $Y = -X + 1$ 以概率 $1$ 成立。由 §5.1.1 性质 2 与 §5.2.1 性质 3，
$$
\operatorname{cov}(X, Y) = \operatorname{cov}(X, -X + 1) = -D(X), \qquad D(Y) = (-1)^2D(X) = D(X)
$$
故
$$
\rho_{XY} = \frac{-D(X)}{\sqrt{D(X)}\cdot\sqrt{D(X)}} = -1
$$
**答案**：D
:::

#### 相关系数的性质

**（1）有界性与对称性：** $\lvert\rho_{XY}\rvert \le 1$，$\rho_{XY} = \rho_{YX}$，$\rho_{XX} = 1$。

**（2）完全相关：** $\lvert\rho_{XY}\rvert = 1$ 的充要条件是 $X$ 与 $Y$ **以概率 $1$ 线性相关**，即存在常数 $a \ne 0$ 与 $b$，使

$$
P\{Y = aX + b\} = 1
$$

此时

$$
\rho_{XY} = \begin{cases} 1, & a > 0 \\[4px] -1, & a < 0 \end{cases}
$$

**（3）强弱刻度：** $\lvert\rho_{XY}\rvert$ 越接近于 $1$，$X$ 与 $Y$ 的**线性相关程度越大**；$\rho$ 的正负号就是斜率的正负号。

> **证明**（性质 2 的充分性）：若 $P\{Y = aX + b\} = 1$，则由协方差的伸缩平移性质 $\operatorname{cov}(X, aX + b) = aD(X)$、$D(aX + b) = a^2D(X)$，故
$$
\rho_{XY} = \frac{aD(X)}{\sqrt{D(X)}\cdot\sqrt{a^2D(X)}} = \frac{a}{\lvert a\rvert} = \begin{cases}1, & a > 0\\ -1, & a < 0\end{cases}
$$
> 性质 1 的证明走二次型判别式：对任意 $t$，$E\big[\big((Y - E(Y)) - t(X - E(X))\big)^2\big] = D(Y) - 2t\operatorname{cov}(X,Y) + t^2D(X) \ge 0$ 恒成立，判别式 $\le 0$ 即 $\operatorname{cov}^2 \le D(X)D(Y)$。

| $\rho_{XY}$ 的取值 | 名称 | 含义 |
| :--- | :--- | :--- |
| $\rho = 1$ | 完全正相关 | $P\{Y = aX + b\} = 1$ 且 $a > 0$（严格递增的线性关系） |
| $0 < \rho < 1$ | 正相关 | 同向共变，但不成严格直线 |
| $\rho = 0$ | （线性）不相关 | 没有线性相关趋势（**不等于独立**） |
| $-1 < \rho < 0$ | 负相关 | 反向共变 |
| $\rho = -1$ | 完全负相关 | $P\{Y = aX + b\} = 1$ 且 $a < 0$（严格递减的线性关系） |

:::example 例 2 · 离散型求相关系数

**题目**： 已知 $X_1$ 和 $X_2$ 的联合分布律为

| $X_1 \backslash X_2$ | $0$ | $1$ |
| :---: | :---: | :---: |
| $0$ | $0.1$ | $0.1$ |
| $1$ | $0.8$ | $0$ |

求 $X_1$ 与 $X_2$ 的相关系数。

**思路**： 按 $\rho = \dfrac{E(X_1X_2) - E(X_1)E(X_2)}{\sqrt{D(X_1)}\sqrt{D(X_2)}}$ 备料：先由边缘分布求四个矩，再由 $P\{X_1X_2 = 1\}$ 读出 $E(X_1X_2)$——本例 $(1,1)$ 格概率为 $0$，故乘积的期望直接是 $0$。

**解**： 边缘分布为 $X_1 \sim \begin{pmatrix}0 & 1\\ \frac15 & \frac45\end{pmatrix}$、$X_2 \sim \begin{pmatrix}0 & 1\\ \frac{9}{10} & \frac{1}{10}\end{pmatrix}$，故
$$
E(X_1) = \frac45, \quad D(X_1) = \frac45\times\frac15 = \frac{4}{25}; \qquad E(X_2) = \frac{1}{10}, \quad D(X_2) = \frac{1}{10}\times\frac{9}{10} = \frac{9}{100}
$$
又 $X_1X_2 = 1$ 当且仅当 $(X_1, X_2) = (1, 1)$，其概率为 $0$，故 $E(X_1X_2) = 0$。于是
$$
\rho_{X_1X_2} = \frac{0 - \frac45\times\frac{1}{10}}{\frac25\times\frac{3}{10}} = \frac{-\frac{2}{25}}{\frac{3}{25}} = -\frac23
$$
**易错**：$D(X_1) = \frac{4}{25}$ 要开根得 $\sigma = \frac25$，**分母是标准差之积、不是方差之积**。
:::

#### 不相关与独立的关系

**（1）独立 $\Rightarrow$ 不相关，反之不然。** 即"**相互独立是互不相关的充分不必要条件**"

**（2）对随机变量 $X$、$Y$，下列命题等价：**

$$
\rho_{XY} = 0 \iff \operatorname{cov}(X, Y) = 0 \iff E(XY) = E(X)E(Y) \iff D(X \pm Y) = D(X) + D(Y)
$$

**（3）若 $(X, Y)$ 服从二维正态分布**，则下列命题等价：

$$
X \text{ 与 } Y \text{ 独立} \iff \rho_{XY} = 0 \iff \operatorname{cov}(X, Y) = 0 \iff E(XY) = E(X)E(Y) \iff D(X \pm Y) = D(X) + D(Y)
$$

| 对比维度      | 相互独立                                   | 不相关（$\rho = 0$）                                                   |
| :-------- | :------------------------------------- | :---------------------------------------------------------------- |
| **要求的强度** | 联合分布 = 边缘之积（**所有**依赖都没有）               | 只有**线性**趋势消失                                                      |
| **数学刻画**  | $F(x,y) = F_X(x)F_Y(y)$，或 $f = f_Xf_Y$ | $\operatorname{cov}(X, Y) = 0$，即 $E(XY) = E(X)E(Y)$               |
| **推导方向**  | $\Rightarrow$ 不相关（**单向**）              | $\nRightarrow$ 独立                                                 |
| **反例**    | —                                      | $Y = X^2$、$X \sim R(-1, 1)$：$E(XY) = E(X^3) = 0 = E(X)E(Y)$，但完全依赖 |
| **二维正态下** | $\rho = 0 \iff$ 独立（特例）                 | 与左边等价                                                             |

:::example 例 3

**题目**： 设随机变量 $X$ 与 $Y$ 的期望和方差存在，且 $D(X - Y) = D(X) + D(Y)$，则下列选项错误的是（$\quad$）
A. $D(X + Y) = D(X) + D(Y)$ 　B. $E(XY) = E(X)E(Y)$ 　C. $X$ 与 $Y$ 不相关 　D. $X$ 与 $Y$ 相互独立

**思路**： $D(X - Y) = D(X) + D(Y) - 2\operatorname{cov}(X, Y)$，题设等于 $D(X) + D(Y)$，故交叉项为零，即 $\operatorname{cov}(X, Y) = 0$。这是"不相关"的定义，顺着等价命题链可以一格一格往右推；**但"独立"不在链条里**，它比不相关强得多。

**解**： 由题设有
$$
D(X - Y) = D(X) + D(Y) - 2\operatorname{cov}(X, Y) = D(X) + D(Y) \Longrightarrow \operatorname{cov}(X, Y) = 0
$$
于是 $\rho_{XY} = 0$，C 正确；由 $\operatorname{cov}$ 的计算公式得 $E(XY) = E(X)E(Y)$，B 正确；又
$$
D(X + Y) = D(X) + D(Y) + 2\operatorname{cov}(X, Y) = D(X) + D(Y)
$$
A 正确。而"不相关"推不出"独立"（反例见上表），D 把充分条件当成了结论，故错误。
**答案**：D
:::

:::example 例 4

**题目**： 设随机变量 $X$、$Y$ 不相关，其概率分布分别为
$$
X \sim \begin{pmatrix}0 & 3\\ 0.6 & 0.4\end{pmatrix}, \qquad Y \sim \begin{pmatrix}-1 & 0\\ 0.7 & 0.3\end{pmatrix}
$$
则随机事件 $\{X = 0\}$ 与 $\{Y = 0\}$（$\quad$）
A. 互不相容 　B. 相互独立 　C. 相互对立 　D. 不独立

**思路**： 题给"不相关"，等价于 $E(XY) = E(X)E(Y)$——**先用它把联合分布律反解出来**（$P\{XY = -3\} = P\{X = 3, Y = -1\}$ 是唯一非零的乘积取值），再由联合分布逐格检查独立。

**解**： $E(X) = 0\times 0.6 + 3\times 0.4 = 1.2$、$E(Y) = -1\times 0.7 + 0\times 0.3 = -0.7$，由不相关
$$
E(XY) = E(X)E(Y) = 1.2\times(-0.7) = -0.84
$$
而 $XY$ 只取 $0$ 与 $-3$，故
$$
E(XY) = -3P\{XY = -3\} = -0.84 \Longrightarrow P\{X = 3, Y = -1\} = 0.28
$$
由边缘分布补齐四格：$P\{X = 0, Y = -1\} = 0.7 - 0.28 = 0.42$、$P\{X = 3, Y = 0\} = 0.4 - 0.28 = 0.12$、$P\{X = 0, Y = 0\} = 0.6 - 0.42 = 0.18$。于是
$$
P\{X = 0, Y = 0\} = 0.18 = 0.6\times 0.3 = P\{X = 0\}P\{Y = 0\}
$$
四格逐一验证也都等于边缘之积，故 $\{X = 0\}$ 与 $\{Y = 0\}$ 相互独立。
**答案**：B
一般结论：若 $X \sim \begin{pmatrix}0 & a\\ 1-p_1 & p_1\end{pmatrix}$、$Y \sim \begin{pmatrix}0 & b\\ 1-p_2 & p_2\end{pmatrix}$ 且 $ab \ne 0$，则 **$X$ 与 $Y$ 不相关 $\iff$ $X$ 与 $Y$ 独立**（两点分布这个特例里，不相关就够用了）。
:::

## 大数定律

### 依概率收敛

#### 依概率收敛的定义

设 $\{X_n\}$ 是一随机变量序列，$a$ 是常数。若对任意 $\varepsilon > 0$，有

$$
\lim_{n \to \infty}P\big\{\lvert X_n - a\rvert \ge \varepsilon\big\} = 0
$$

或等价地

$$
\lim_{n \to \infty}P\big\{\lvert X_n - a\rvert < \varepsilon\big\} = 1
$$

则称随机变量序列 $\{X_n\}$ **依概率收敛**于 $a$，记作

$$
X_n \xrightarrow{P} a
$$

#### 依概率收敛的性质

**（1）连续映射（一元）：** 若 $X_n \xrightarrow{P} a$，且 $g(x)$ 在点 $a$ 处连续，则

$$
g(X_n) \xrightarrow{P} g(a)
$$

**（2）连续映射（二元）：** 若 $X_n \xrightarrow{P} a$、$Y_n \xrightarrow{P} b$，且 $g(x, y)$ 在点 $(a, b)$ 处连续，则

$$
g(X_n, Y_n) \xrightarrow{P} g(a, b)
$$

:::example 例 1

**题目**： 设 $X_n \sim P\left(\dfrac1n\right)$（$n = 1, 2, \cdots$），证明 $X_n \xrightarrow{P} 0$。

**思路**： 泊松分布的两个矩都是参数本身：$E(X_n) = D(X_n) = \frac1n$。期望已经趋于目标 $0$，方差也趋于 $0$，把这两个数代进切比雪夫不等式即可。

**解**： 由 $X_n \sim P\left(\frac1n\right)$ 得 $E(X_n) = D(X_n) = \frac1n$。对任意 $\varepsilon > 0$，由切比雪夫不等式
$$
P\big\{\lvert X_n - 0\rvert \ge \varepsilon\big\} = P\big\{\lvert X_n - E(X_n)\rvert \ge \varepsilon\big\} \le \frac{D(X_n)}{\varepsilon^2} = \frac{1}{n\varepsilon^2} \longrightarrow 0 \quad (n \to \infty)
$$
故 $X_n \xrightarrow{P} 0$ ✓
:::

:::example 例 2

**题目**： 设随机变量 $X \sim B(n, p)$，利用切比雪夫不等式估计 $P\left(\left\lvert\dfrac{X}{n} - p\right\rvert \ge 0.01\right)$ 的值，并求 $P\left(\left\lvert\dfrac{X}{n} - p\right\rvert < 0.01\right)$ 的下界。

**思路**： $\frac Xn$ 是 $n$ 重伯努利试验中的**频率**，估的是"频率偏离真实概率超过 $0.01$"的概率。第一原则仍是**先对准随机变量**：$E\left(\frac Xn\right) = p$，$D\left(\frac Xn\right) = \frac{np(1-p)}{n^2} = \frac{p(1-p)}{n}$；$p$ 未知时再用 $p(1-p) \le \frac14$ 消掉它（"最坏情形"估法）。

**解**： 取 $\varepsilon = 0.01 = 10^{-2}$，由切比雪夫不等式
$$
P\left(\left\lvert\frac{X}{n} - p\right\rvert \ge 10^{-2}\right) \le \frac{p(1-p)/n}{10^{-4}} = \frac{10^4p(1-p)}{n} \le \frac{10^4}{4n} = \frac{2500}{n}
$$
取对立事件得
$$
P\left(\left\lvert\frac{X}{n} - p\right\rvert < 10^{-2}\right) \ge 1 - \frac{2500}{n}
$$
这正是"频率依概率收敛于概率"的定量版本：$n$ 越大，偏离 $0.01$ 以上越不可能。
:::

:::example 例 3

**题目**： 一颗骰子连掷 $n$ 次，问 $n$ 至少要多大，才能使 $n$ 次中出现一点（点数为 $1$）的**比例**与真概率 $\frac16$ 相差不超过 $0.01$ 的概率不小于 $0.99$？

**思路**： 记 $X$ 为"一点"出现的次数，则 $X \sim B\left(n, \frac16\right)$，所求为 $P\left(\left\lvert\frac Xn - \frac16\right\rvert \le 0.01\right) \ge 0.99$。频率的方差是 $\frac{p(1-p)}{n} = \frac{5}{36n}$，代入切比雪夫**对立形式**后反解 $n$。

**解**： 由 $E\left(\frac Xn\right) = \frac16$、$D\left(\frac Xn\right) = \frac{5}{36n}$，
$$
P\left(\left\lvert\frac{X}{n} - \frac16\right\rvert \le 0.01\right) \ge 1 - \frac{5/(36n)}{0.01^2} = 1 - \frac{5}{36n \times 10^{-4}} = 1 - \frac{12500}{9n}
$$
要求右端 $\ge 0.99$，即 $\dfrac{12500}{9n} \le 0.01$，得
$$
n \ge \frac{12500}{9\times 0.01} = \frac{12500}{0.09} \approx 138889
$$
故 $n$ 至少取 $138889$（取整上靠）。
**易错**：$0.01^2 = 10^{-4}$ 别写成 $0.01$；漏掉平方会让 $n$ 偏小 $100$ 倍。
:::

### 大数定律

#### 切比雪夫大数定律

设 $X_1, X_2, \cdots, X_n, \cdots$ 是一列**两两不相关**的随机变量序列，期望与方差都存在，且方差**一致有界**，即存在常数 $c$ 使

$$
D(X_i) \le c \qquad (i = 1, 2, \cdots)
$$

则对任意 $\varepsilon > 0$，有

$$
\lim_{n \to \infty}P\left\{\left\lvert\frac1n\sum_{i=1}^{n}X_i - \frac1n\sum_{i=1}^{n}E(X_i)\right\rvert < \varepsilon\right\} = 1
$$

即

$$
\frac1n\sum_{i=1}^{n}X_i \xrightarrow{P} E\left(\frac1n\sum_{i=1}^{n}X_i\right)（算术平均依概率收敛于它自己的期望）
$$

特别地，若还**有相同的期望** $E(X_i) = \mu$，则

$$
\lim_{n \to \infty}P\left\{\left\lvert\frac1n\sum_{i=1}^{n}X_i - \mu\right\rvert < \varepsilon\right\} = 1
$$

> **证明**：由 $X_1, \cdots, X_n$ 两两不相关，$D\left(\frac1n\sum X_i\right) = \frac{1}{n^2}\sum D(X_i) \le \frac{nc}{n^2} = \frac{c}{n}$。又由切比雪夫不等式，对任意 $\varepsilon > 0$，
$$
P\left\{\left\lvert\frac1n\sum X_i - \frac1n\sum E(X_i)\right\rvert < \varepsilon\right\} \ge 1 - \frac{D\left(\frac1n\sum X_i\right)}{\varepsilon^2} \ge 1 - \frac{c}{n\varepsilon^2} \longrightarrow 1
$$
> 即得结论。

#### 辛钦大数定律

设 $X_1, X_2, \cdots, X_n, \cdots$ 为**独立同分布**的随机变量序列，且数学期望存在，$E(X_i) = \mu$，则对任意 $\varepsilon > 0$，都有

$$
\lim_{n \to \infty}P\left\{\left\lvert\frac1n\sum_{i=1}^{n}X_i - \mu\right\rvert < \varepsilon\right\} = 1
$$

即

$$
\frac1n\sum_{i=1}^{n}X_i \xrightarrow{P} \mu（算术平均值依概率收敛于它的期望）
$$

:::example 例 1

**题目**： 设随机变量 $X_1, X_2, \cdots, X_n$ 相互独立，且都服从参数为 $2$ 的指数分布，则当 $n \to \infty$ 时，$Y_n = \frac1n\sum\limits_{i=1}^{n}X_i^2$ 依概率收敛于 $\underline{\qquad}$。

**思路**： $X_i$ 独立同分布 $\Rightarrow$ $X_i^2$ 也独立同分布，于是 $Y_n$ 是"$X_i^2$ 的算术平均"。由辛钦大数定律它收敛于 $E(X_i^2)$，而 $E(X_i^2) = D(X_i) + [E(X_i)]^2$——**不要直接写 $E(X) = \frac12$ 了事**，收敛目标是**二阶矩**。

**解**： 由 $X_i \sim E(2)$ 得 $E(X_i) = \frac12$、$D(X_i) = \frac{1}{4}$，故
$$
E(X_i^2) = D(X_i) + \big[E(X_i)\big]^2 = \frac{1}{4} + \frac{1}{4} = \frac{1}{2}
$$
又 $X_1^2, X_2^2, \cdots, X_n^2$ 独立同分布且该期望存在，由辛钦大数定律
$$
Y_n = \frac1n\sum_{i=1}^{n}X_i^2 \xrightarrow{P} E(X_i^2) = \frac{1}{2}
$$
:::

:::example 例 2

**题目**： 设 $X_1, X_2, \cdots, X_n, \cdots$ 为独立同分布的随机变量序列，且概率密度为
$$
f_i(x) = \begin{cases} xe^{-\frac{x^2}{2}}, & x \ge 0 \\[4pt] 0, & x < 0 \end{cases} \qquad (i = 1, 2, \cdots)
$$
问是否存在常数 $a$，使得对任意 $\varepsilon > 0$ 都有 $\lim\limits_{n\to\infty}P\left\{\left\lvert\frac1n\sum\limits_{i=1}^{n}X_i^2 - a\right\rvert < \varepsilon\right\} = 1$？若存在，求 $a$；若不存在，说明理由。

**思路**： 这正是辛钦大数定律的格式：$X_i^2$ 独立同分布，只要 $E(X_i^2)$ 存在，$a$ 就是它。所以全题变成**一个积分是否收敛**的计算：$E(X_i^2) = \int_0^{+\infty}x^2\cdot xe^{-x^2/2}dx$，令 $u = \frac{x^2}{2}$ 就能积出来。

**解**： $X_1, X_2, \cdots$ 独立同分布 $\Rightarrow$ $X_1^2, X_2^2, \cdots$ 独立同分布。先验密度规范性（顺带确认 $x e^{-x^2/2}$ 是密度）：
$$
\int_0^{+\infty}xe^{-\frac{x^2}{2}}dx = \Big[-e^{-\frac{x^2}{2}}\Big]_0^{+\infty} = 1 ✓
$$
再算二阶矩（令 $u = \frac{x^2}{2}$，则 $x\,dx = du$、$x^2 = 2u$）：
$$
E(X_i^2) = \int_0^{+\infty}x^2\cdot xe^{-\frac{x^2}{2}}dx = \int_0^{+\infty}2u\,e^{-u}\,du = 2\int_0^{+\infty}ue^{-u}du = 2
$$
该期望存在，故由辛钦大数定律
$$
\frac1n\sum_{i=1}^{n}X_i^2 \xrightarrow{P} E(X_i^2) = 2
$$
即对任意 $\varepsilon > 0$ 都有 $\lim\limits_{n\to\infty}P\left\{\left\lvert\frac1n\sum\limits_{i=1}^{n}X_i^2 - 2\right\rvert < \varepsilon\right\} = 1$，因此**存在**，且
$$
a = 2
$$
:::

:::example 例 3

**题目**： 设 $X_1, X_2, \cdots, X_n$ 独立同分布，$E(X_i) = \mu$、$D(X_i) = \sigma^2$，令 $Y_n = \frac1n\sum\limits_{i=1}^{n}(X_i - \mu)^2$，求 $Y_n$ 依概率收敛于什么。

**思路**： 把 $(X_i - \mu)^2$ 整体看成新的随机变量 $Z_i$——它独立同分布，且 $E(Z_i) = D(X_i) = \sigma^2$ 存在，于是辛钦大数定律直接给出答案，**不需要假设 $X_i$ 服从什么分布**。

**解**： 令 $Z_i = (X_i - \mu)^2$，则 $Z_1, \cdots, Z_n$ 独立同分布，且
$$
E(Z_i) = E\big[(X_i - \mu)^2\big] = D(X_i) = \sigma^2 < +\infty
$$
由辛钦大数定律
$$
Y_n = \frac1n\sum_{i=1}^{n}Z_i \xrightarrow{P} E(Z_i) = \sigma^2
$$
这正是数理统计里"用样本二阶中心矩估计总体方差"的理论依据。
:::

#### 伯努利大数定律

设 $f_A$ 是 $n$ 重伯努利试验中事件 $A$ 发生的次数，$p$ 是 $A$ 在每次试验中发生的概率，则对任意 $\varepsilon > 0$，都有

$$
\lim_{n \to \infty}P\left\{\left\lvert\frac{f_A}{n} - p\right\rvert < \varepsilon\right\} = 1
$$

即

$$
\frac{f_A}{n} \xrightarrow{P} p（频率依概率收敛于概率）
$$

> **证明**：令 $X_i = 1$（第 $i$ 次 $A$ 发生）、$X_i = 0$（不发生），则 $X_i$ 独立同服从 $B(1, p)$，$f_A = \sum\limits_{i=1}^{n}X_i$、$E(X_i) = p$、$D(X_i) = p(1-p)$。于是
$$
E\left(\frac{f_A}{n}\right) = p, \qquad D\left(\frac{f_A}{n}\right) = \frac{1}{n^2}\cdot np(1-p) = \frac{p(1-p)}{n}
$$
> 由切比雪夫不等式，$P\left\{\left\lvert\frac{f_A}{n} - p\right\rvert > \varepsilon\right\} \le \frac{p(1-p)}{n\varepsilon^2} \to 0$（$n \to \infty$），取对立事件即得结论。

**历史背景**：这条定律出自雅可布·伯努利（Jacob Bernoulli，1655–1705）的遗著《猜度术》（*Ars Conjectandi*，1713 年出版）。它把"频率稳定于概率"从**经验观察**升级为**可以证明的定理**——**"大数"二字指的就是"试验次数 $n$ 足够大"**。它是辛钦大数定律在 0-1 变量上的特例（$E(X_i) = p$），但历史上先于辛钦版本两百多年。

## 中心极限定理

### 列维—林德伯格中心极限定理

#### 定理与推论

**列维—林德伯格中心极限定理 / 独立同分布的中心极限定理** 设 $X_1, X_2, \cdots$ 是一列**独立同分布**的随机变量，且

$$
E(X_k) = \mu, \qquad D(X_k) = \sigma^2 > 0 \qquad (k = 1, 2, \cdots)
$$

则对任意实数 $x \in \mathbb{R}$，有

$$
\lim_{n \to \infty}P\left\{\frac{\sum\limits_{k=1}^{n}X_k - n\mu}{\sqrt n\,\sigma} \le x\right\} = \varPhi(x) = \frac{1}{\sqrt{2\pi}}\int_{-\infty}^{x}e^{-\frac{t^2}{2}}\,dt
$$

即：若 $X_1, X_2, \cdots$ 独立同分布、$E(X_k) = \mu$、$D(X_k) = \sigma^2$，则当 $n$ 充分大时

$$
\sum_{k=1}^{n}X_k \ \text{近似服从}\ N\big(n\mu,\ n\sigma^2\big)
$$

**推论**：样本均值

$$
\bar X = \frac1n\sum_{k=1}^{n}X_k \ \text{近似服从}\ N\left(\mu,\ \frac{\sigma^2}{n}\right)
$$

:::example 例 1

**题目**： 某地区运进一批棉花 $1500$ 包，已知这批棉花每包期望重量为 $100$ 公斤、标准差为 $5$ 公斤，现独立重复抽样 $100$ 包，求这批样本平均重量小于 $99.5$ 公斤的概率。

**思路**： 抽样 $n = 100$ 包，问的是**样本均值** $\bar X$ 落在 $99.5$ 以下（**左尾**）。单包重量 $X_i$ 的分布形状未知，但 $n = 100$ 够大，用推论：$\bar X$ 近似 $N\left(\mu, \frac{\sigma^2}{n}\right) = N\left(100, \frac{25}{100}\right)$，标准差是 $\frac{5}{10} = 0.5$。

**解**： 设第 $i$ 包重量为 $X_i$ 公斤（$i = 1, \cdots, 100$），独立同分布，$E(X_i) = 100$、$D(X_i) = 5^2 = 25$。由中心极限定理，$\bar X$ 近似服从 $N\left(100, \frac{25}{100}\right)$，即
$$
P\{\bar X < 99.5\} = P\left\{\frac{\bar X - 100}{0.5} < \frac{99.5 - 100}{0.5}\right\} = P\left\{\frac{\bar X - 100}{0.5} < -1\right\} \approx \varPhi(-1) = 1 - \varPhi(1) = 0.1587
$$
**易错**：标准差是 $\frac{\sigma}{\sqrt n} = \frac{5}{10} = 0.5$，不是 $\frac{\sigma}{n} = 0.05$，也不是 $\sigma = 5$。
:::

:::example 例 2

**题目**： 据以往经验，某种电子设备的寿命服从均值为 $100$ 小时的指数分布。现随机抽取 $16$ 台，设它们的寿命相互独立，试用中心极限定理求这 $16$ 台设备的寿命总和大于 $1920$ 小时的概率。

**思路**： 问的是**和** $\sum X_i$（不是均值），所以用定理本身：$\sum X_i$ 近似 $N(n\mu, n\sigma^2)$。指数分布的方差是 $\frac{1}{\lambda^2}$，均值 $\frac1\lambda = 100$，故 $\sigma^2 = 100^2 = 10000$。$n = 16$ 偏小，只能用 CLT 近似（题目要求）。

**解**： 设第 $i$ 台设备的寿命为 $X_i$ 小时（$i = 1, \cdots, 16$），独立同分布，$E(X_i) = 100$、$D(X_i) = 100^2 = 10000$。由中心极限定理
$$
\sum_{i=1}^{16}X_i \ \text{近似服从}\ N\left(16\times 100,\ 16\times 100^2\right) = N(1600,\ 160000)
$$
即标准差 $\sqrt{160000} = 400$，于是
$$
P\left\{\sum_{i=1}^{16}X_i \ge 1920\right\} = P\left\{\frac{\sum X_i - 1600}{400} \ge \frac{1920 - 1600}{400}\right\} \approx 1 - \varPhi(0.8) = 0.2119
$$
:::

#### 近似计算的套路

用中心极限定理求解应用题的步骤固定为五步：

1. **设变量**：把题目的量写成 $X_1, X_2, \cdots, X_n$，确认独立同分布，算出 $\mu$ 与 $\sigma^2$；
2. **辨对象**：问的是**和** $\sum X_i$（用 $N(n\mu, n\sigma^2)$）还是**均值** $\bar X$（用 $N\left(\mu, \frac{\sigma^2}{n}\right)$）；
3. **翻译问句**：把"不少于 $m$ 个"这类话翻成"前 $m$ 件的总耗时 $\le$ 总预算"（落在正态的**左尾**）
4. **标准化**：$\frac{\text{阈值} - \text{中心}}{\text{标准差}}$；
5. **查表**

:::example 例 3

**题目**： 为了测定一台机床的质量，把它分解成 $75$ 个部件来称量。假定每个部件称量误差（单位：kg）服从区间 $(-1, 1)$ 上的均匀分布，且各部件的称量误差相互独立，试求机床质量的总误差的绝对值不超过 $10$ 的概率。

**思路**： 总误差 $Y = \sum\limits_{i=1}^{75}X_i$，每个 $X_i \sim R(-1, 1)$——**注意区间长度是 $2$**，故 $\sigma^2 = \frac{(1-(-1))^2}{12} = \frac13$。问的是 $P\{\lvert Y\rvert \le 10\}$，标准化为双侧区间后用 $2\varPhi - 1$。

**解**： $n = 75$、$\mu = \frac{-1+1}{2} = 0$、$\sigma^2 = \frac13$，故
$$
E(Y) = 0, \qquad D(Y) = 75\times\frac13 = 25, \qquad \sqrt{D(Y)} = 5
$$
由中心极限定理
$$
P\{\lvert Y\rvert \le 10\} = P\left\{\left\lvert\frac{Y - 0}{5}\right\rvert \le \frac{10}{5}\right\} \approx P\{\lvert Z\rvert \le 2\} = 2\varPhi(2) - 1 = 2\times 0.9772 - 1 = 0.9544
$$
**易错**：$2\varPhi(z) - 1$ 的 $-1$ 不能漏，否则会得到大于 $1$ 的"概率"。
:::

:::example 例 4

**题目**： 某检验员逐个检验产品，检验一个产品所需的时间 $X$（单位：s）是随机变量，且 $P\{X = 10\} = \frac23$、$P\{X = 20\} = \frac13$。若检验员一天的有效工作时间为 $6.7$ h，求他在一天内能检验的产品数量不少于 $1800$ 个的概率的近似值。

**思路**： "能检验 $1800$ 个" $\iff$ "**前 $1800$ 个的总耗时不超过 $6.7$ h**"。于是令 $T = \sum\limits_{i=1}^{1800}X_i$，题目化为 $P\{T \le 24120\}$（$6.7 \times 3600 = 24120$）。先算单件的 $\mu$ 与 $\sigma^2$（两点分布，用定义算），再套 $N(n\mu, n\sigma^2)$。

**解**： 单件的两个矩：
$$
E(X) = 10\times\frac23 + 20\times\frac13 = \frac{40}{3}, \qquad E(X^2) = 100\times\frac23 + 400\times\frac13 = 200
$$
$$
D(X) = 200 - \left(\frac{40}{3}\right)^2 = \frac{1800 - 1600}{9} = \frac{200}{9}
$$
于是 $n = 1800$ 时
$$
E(T) = 1800\times\frac{40}{3} = 24000, \qquad D(T) = 1800\times\frac{200}{9} = 40000, \qquad \sqrt{D(T)} = 200
$$
标准化并查表：
$$
P\{T \le 24120\} = P\left\{\frac{T - 24000}{200} \le \frac{24120 - 24000}{200}\right\} \approx P\{Z \le 0.6\} = \varPhi(0.6) \approx 0.7257
$$
:::

### 棣莫弗—拉普拉斯中心极限定理

#### 定理

**定理（棣莫弗—拉普拉斯中心极限定理）** 在 $n$ 重伯努利试验中，事件 $A$ 在每次试验中发生的概率为 $p$（$0 < p < 1$），$X_n$ 为 $n$ 次试验中 $A$ 发生的次数，则对任意实数 $x$，有

$$
\lim_{n \to \infty}P\left\{\frac{X_n - np}{\sqrt{np(1-p)}} \le x\right\} = \varPhi(x) = \frac{1}{\sqrt{2\pi}}\int_{-\infty}^{x}e^{-\frac{t^2}{2}}\,dt
$$

**等价形式**：设随机变量序列 $X_1, X_2, \cdots, X_n, \cdots$ 独立同分布于 0-1 分布（$P\{X_i = 1\} = p$），则对任意实数 $x$，有

$$
\lim_{n \to \infty}P\left\{\frac{\sum\limits_{k=1}^{n}X_k - np}{\sqrt{np(1-p)}} \le x\right\} = \varPhi(x)
$$

棣莫弗 1733 年对 $p = \frac12$ 证出、拉普拉斯随后推广到一般 $p$），这是列维—林德伯格定理取 $X_i \sim B(1, p)$ 时的特例：$n\mu = np$、$\sqrt n\sigma = \sqrt{np(1-p)}$

#### 二项分布的正态近似

由定理立得：当 $n$ 充分大时

$$
X_n \sim B(n, p) \ \text{近似服从}\ N\big(np,\ np(1-p)\big)
$$

也就是说，**二项分布这族离散分布，在 $n$ 大时可以用同中心、同方差的正态分布来算概率**

:::example 例 1

**题目**： 某公司有 $200$ 名员工参加一种资格证书考试，据往年经验考试通过率为 $0.8$。试计算这 $200$ 名员工中至少有 $150$ 人考试通过的概率（用 $\varPhi(x)$ 表示）。

**思路**： 通过人数 $X \sim B(200, 0.8)$，$np = 160$、$np(1-p) = 32$、$\sqrt{32} = 4\sqrt2$。问的是右尾 $P\{X \ge 150\}$：$150$ 在中心 $160$ 的**左边**，标准化后是**负数**，取对立事件后要把负号翻成正号。

**解**： 设通过人数为 $X$，则 $X \sim B(200, 0.8)$，
$$
E(X) = 200\times 0.8 = 160, \qquad D(X) = 200\times 0.8\times 0.2 = 32
$$
由棣莫弗—拉普拉斯定理，$X$ 近似服从 $N(160, 32)$，于是
$$
P\{X \ge 150\} = P\left\{\frac{X - 160}{\sqrt{32}} \ge \frac{150 - 160}{\sqrt{32}}\right\} = P\left\{\frac{X - 160}{\sqrt{32}} \ge -\frac{10}{\sqrt{32}}\right\}
$$
$$
= 1 - \varPhi\left(-\frac{10}{\sqrt{32}}\right) = \varPhi\left(\frac{10}{\sqrt{32}}\right) = \varPhi\left(\frac{5\sqrt2}{4}\right)
$$
**易错**：$\varPhi(-z) = 1 - \varPhi(z)$ 这一步别丢；把 $1 - \varPhi(-z)$ 直接写成 $\varPhi(z)$ 是对的，写成 $1 - \varPhi(z)$ 就错了方向。
:::

:::example 例 2

**题目**： 设随机变量 $X \sim B(100, 0.5)$，用棣莫弗—拉普拉斯定理求 $P\{X \le 60\}$ 的近似值（已知 $\varPhi(2) = 0.9772$）。

**思路**： $np = 50$、$np(1-p) = 25$、$\sqrt{25} = 5$，标准化后 $z = \frac{60 - 50}{5} = 2$，落在**左尾**，直接查 $\varPhi(2)$。

**解**： 由 $X \sim B(100, 0.5)$ 得
$$
E(X) = 100\times 0.5 = 50, \qquad D(X) = 100\times 0.5\times 0.5 = 25
$$
故 $X$ 近似服从 $N(50, 25)$（标准差 $5$），于是
$$
P\{X \le 60\} = P\left\{\frac{X - 50}{5} \le \frac{60 - 50}{5}\right\} \approx \varPhi(2) = 0.9772
$$
顺带得到双侧结果：$P\{40 \le X \le 60\} \approx 2\varPhi(2) - 1 = 0.9544$。
:::

:::example 例 3

**题目**： 连续抛一枚均匀硬币 $100$ 次，记 $X$ 为正面出现的次数。分别用切比雪夫不等式与棣莫弗—拉普拉斯定理估计 $P\left\{\left\lvert\frac{X}{100} - 0.5\right\rvert \le 0.1\right\}$，并比较两者。

**思路**： 同一件事、两种工具。切比雪夫只用期望与方差，给出的是下界（"至少"）；中心极限定理用了二项分布的具体形状，给出的是近似值。频率的方差是 $\frac{p(1-p)}{n} = \frac{0.25}{100} = 0.0025$，阈值 $\varepsilon = 0.1$。

**解**：
**（法一·切比雪夫）** $X \sim B(100, 0.5)$，$E\left(\frac{X}{100}\right) = 0.5$、$D\left(\frac{X}{100}\right) = \frac{0.25}{100} = 0.0025$，取 $\varepsilon = 0.1$：
$$
P\left\{\left\lvert\frac{X}{100} - 0.5\right\rvert \le 0.1\right\} \ge 1 - \frac{0.0025}{0.01} = 1 - 0.25 = 0.75
$$
**（法二·棣莫弗—拉普拉斯）** $\sqrt{0.0025} = 0.05$，标准化：
$$
P\left\{\left\lvert X - 50\right\rvert \le 10\right\} = P\left\{\left\lvert\frac{X - 50}{5}\right\rvert \le 2\right\} \approx 2\varPhi(2) - 1 = 0.9544
$$
两者一比就看出切比雪夫有多"保守"：真实概率约 $0.954$，切比雪夫只敢保证 $\ge 0.75$。
**易错**：法一用的是 $\frac{D(X/100)}{\varepsilon^2}$ 而不是 $\frac{D(X)}{\varepsilon^2}$；法二用的是和的标准差 $5$（$= \sqrt{100 \times 0.25}$），不是频率的标准差 $0.05$。
:::

## 小结

1. **数学期望**是「取值 × 概率」的加权平均：离散型 $E(X) = \sum x_k p_k$、连续型 $E(X) = \int_{-\infty}^{+\infty} x f(x)\,\mathrm{d}x$，级数或积分**绝对收敛**才算存在——柯西分布的期望就不存在；它是**位置特征**，不一定存在。
2. 期望的三条性质：$E(c) = c$、**线性性** $E(aX \pm bY) = aE(X) \pm bE(Y)$ **无条件成立**、**乘积** $E(XY) = E(X)E(Y)$ 要**独立**；而 $E(g(X))$ 只能按 $g(x_k)$ 加权算，函数不能穿过期望号（除非 $g$ 是线性的）。
3. **中位数** $\mu_{0.5}$ 与 **$\alpha$ 分位数** $x_\alpha$ 都是位置特征：$F(\mu_{0.5}) = \frac12$、$F(x_\alpha) = \alpha$，中位数就是 $\alpha = \frac12$ 的分位数；中位数**不怕极端值**（收入、房价这类偏态数据），连续型一定存在，离散型的「中间位置」含义会退化。
4. **方差** $D(X) = E\big[(X - E(X))^2\big]$ 量的是**分散程度**，常用**计算公式** $D(X) = E(X^2) - [E(X)]^2$（平方的期望 − 期望的平方，别记反）；开方得**标准差** $\sigma(X)$，与 $X$ 同量纲——**推导用方差、报告用标准差**。
5. 方差的五条性质：$D(c) = 0$、$D(X + c) = D(X)$、$D(cX) = c^2D(X)$、**独立**时 $D(X \pm Y) = D(X) + D(Y)$（没说独立就不能拆）、$D(X) = 0 \iff P\{X = E(X)\} = 1$；同分布时 $D(\bar X) = \frac{\sigma^2}{n}$。
6. **切比雪夫不等式** $P\big\{\lvert X - E(X)\rvert \ge \varepsilon\big\} \le \frac{D(X)}{\varepsilon^2}$ 只用到期望与方差，给的是上界；用之前先对准**要估的那个随机变量**——常要新造 $Z = X - Y$，或取 $\bar X$、频率 $\frac{X}{n}$。
7. **常见分布的 $E$ 与 $D$ 要背熟**：$B(n,p)$ 是 $np$ 与 $np(1-p)$，$P(\lambda)$ 都是 $\lambda$，$E(\lambda)$ 是 $\frac1\lambda$ 与 $\frac1{\lambda^2}$，$R(a,b)$ 是 $\frac{a+b}{2}$ 与 $\frac{(b-a)^2}{12}$，$N(\mu,\sigma^2)$ 是 $\mu$ 与 $\sigma^2$；忘了就回 $E(X^2) = D(X) + [E(X)]^2$ 反推。
8. **协方差** $\operatorname{cov}(X,Y) = E(XY) - E(X)E(Y)$ 刻画「偏离是否同向」，可正可负；有 $\operatorname{cov}(X,X) = D(X)$、**双线性**、平移不变。**相关系数** $\rho = \frac{\operatorname{cov}(X,Y)}{\sqrt{D(X)D(Y)}}$，$\lvert\rho\rvert \le 1$，且 $\lvert\rho\rvert = 1 \iff P\{Y = aX + b\} = 1$（完全线性相关）。
9. **不相关 $\ne$ 独立**：独立一定不相关（$\rho = 0$），反之不成立——$Y = X^2$、$X \sim R(-1,1)$ 就是反例；**只有二维正态**时「$\rho = 0 \iff$ 独立」才对；两点分布也是个特例。
10. **依概率收敛** $X_n \xrightarrow{P} a$ 指 $\lim_{n \to \infty}P\big\{\lvert X_n - a\rvert \ge \varepsilon\big\} = 0$。三条大数定律：**切比雪夫**（两两不相关 + 方差一致有界）、**辛钦**（独立同分布 + 期望存在）、**伯努利**（频率收敛到概率）——本质都是「算术平均收敛到期望」。
11. **中心极限定理**：独立同分布、$E(X) = \mu$、$D(X) = \sigma^2$ 时，$n$ 充分大后 $\sum X_i$ 近似 $N(n\mu, n\sigma^2)$、$\bar X$ 近似 $N\big(\mu, \frac{\sigma^2}{n}\big)$，标准化后用 $\varPhi$ 查表；**棣莫弗—拉普拉斯**是其二项特例；应用题五步：设变量 → 辨对象（和 / 均值）→ 翻译问句 → 标准化 → 查表。
