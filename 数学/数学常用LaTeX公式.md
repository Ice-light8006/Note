这篇笔记整理了初等数学与高等数学中的常用 LaTeX 符号。在 Obsidian 中，复制带 `$` 的完整代码即可使用。若已在公式中，只需插入命令或两个 `$` 之间的内容。

## 1. 基本运算符号

| 符号    | 常用命令          | LaTeX 代码        | 示例效果          |
| ----- | ------------- | --------------- | ------------- |
| 加号    | `+`           | `$a+b$`         | $a+b$         |
| 减号    | `-`           | `$a-b$`         | $a-b$         |
| 乘号（点） | `\cdot`       | `$a\cdot b$`    | $a\cdot b$    |
| 乘号（叉） | `\times`      | `$a\times b$`   | $a\times b$   |
| 除号    | `\div`        | `$a\div b$`     | $a\div b$     |
| 分数    | `\frac{a}{b}` | `$\frac{a}{b}$` | $\frac{a}{b}$ |
| 正负号   | `\pm`         | `$\pm a$`       | $\pm a$       |
| 负正号   | `\mp`         | `$\mp a$`       | $\mp a$       |
| 根号    | `\sqrt{x}`    | `$\sqrt{x}$`    | $\sqrt{x}$    |
| n 次根号 | `\sqrt[n]{x}` | `$\sqrt[n]{x}$` | $\sqrt[n]{x}$ |

## 2. 关系运算符

| 符号 | 常用命令 | LaTeX 代码 | 示例效果 |
| --- | --- | --- | --- |
| 等于 | `=` | `$a=b$` | $a=b$ |
| 不等于 | `\ne` 或 `\neq` | `$a\neq b$` | $a\neq b$ |
| 约等于 | `\approx` | `$a\approx b$` | $a\approx b$ |
| 相似 | `\sim` | `$\triangle ABC\sim\triangle DEF$` | $\triangle ABC\sim\triangle DEF$ |
| 全等 | `\cong` | `$\triangle ABC\cong\triangle DEF$` | $\triangle ABC\cong\triangle DEF$ |
| 恒等于 | `\equiv` | `$a\equiv b$` | $a\equiv b$ |
| 小于等于 | `\le` 或 `\leq` | `$a\leq b$` | $a\leq b$ |
| 大于等于 | `\ge` 或 `\geq` | `$a\geq b$` | $a\geq b$ |
| 远小于 | `\ll` | `$a\ll b$` | $a\ll b$ |
| 远大于 | `\gg` | `$a\gg b$` | $a\gg b$ |

## 3. 希腊字母（小写）

| LaTeX 代码 | 符号 | LaTeX 代码 | 符号 |
| --- | --- | --- | --- |
| `$\alpha$` | $\alpha$ | `$\beta$` | $\beta$ |
| `$\gamma$` | $\gamma$ | `$\delta$` | $\delta$ |
| `$\epsilon$` | $\epsilon$ | `$\zeta$` | $\zeta$ |
| `$\eta$` | $\eta$ | `$\theta$` | $\theta$ |
| `$\iota$` | $\iota$ | `$\kappa$` | $\kappa$ |
| `$\lambda$` | $\lambda$ | `$\mu$` | $\mu$ |
| `$\nu$` | $\nu$ | `$\xi$` | $\xi$ |
| `$\omicron$` | $\omicron$ | `$\pi$` | $\pi$ |
| `$\rho$` | $\rho$ | `$\sigma$` | $\sigma$ |
| `$\tau$` | $\tau$ | `$\upsilon$` | $\upsilon$ |
| `$\phi$` | $\phi$ | `$\chi$` | $\chi$ |
| `$\psi$` | $\psi$ | `$\omega$` | $\omega$ |

> 常用大写字母有 `$\Gamma$` $\Gamma$、`$\Delta$` $\Delta$、`$\Omega$` $\Omega$。与拉丁字母同形的大写字母可直接输入，如 `$A$` $A$。

## 4. 初等函数

| 符号 | 常用命令 | LaTeX 代码 | 示例效果 |
| --- | --- | --- | --- |
| 正弦 | `\sin` | `$\sin x$` | $\sin x$ |
| 余弦 | `\cos` | `$\cos x$` | $\cos x$ |
| 正切 | `\tan` | `$\tan x$` | $\tan x$ |
| 自然对数 | `\ln` | `$\ln x$` | $\ln x$ |
| 常用对数 | `\log` | `$\log_{10}x$` | $\log_{10}x$ |
| 指数函数 | `\exp` | `$\exp(x)$` | $\exp(x)$ |
| 最大值 | `\max` | `$\max_{1\leq i\leq n}a_i$` | $\max_{1\leq i\leq n}a_i$ |
| 最小值 | `\min` | `$\min_{1\leq i\leq n}a_i$` | $\min_{1\leq i\leq n}a_i$ |
| 极限 | `\lim` | `$\lim_{x\to 0}\frac{\sin x}{x}$` | $\lim_{x\to 0}\frac{\sin x}{x}$ |

## 5. 求和、积分、乘积

| 符号 | 常用命令 | LaTeX 代码 | 示例效果 |
| --- | --- | --- | --- |
| 求和 | `\sum` | `$\sum_{i=1}^{n} a_i$` | $\sum_{i=1}^{n} a_i$ |
| 积分 | `\int` | `$\int_a^b f(x)\,\mathrm{d}x$` | $\int_a^b f(x)\,\mathrm{d}x$ |
| 二重积分 | `\iint` | `$\iint_D f(x,y)\,\mathrm{d}A$` | $\iint_D f(x,y)\,\mathrm{d}A$ |
| 三重积分 | `\iiint` | `$\iiint_V f(x,y,z)\,\mathrm{d}V$` | $\iiint_V f(x,y,z)\,\mathrm{d}V$ |
| 环路积分 | `\oint` | `$\oint_C f(z)\,\mathrm{d}z$` | $\oint_C f(z)\,\mathrm{d}z$ |
| 乘积 | `\prod` | `$\prod_{i=1}^{n} x_i$` | $\prod_{i=1}^{n} x_i$ |
| 并集 | `\bigcup` | `$\bigcup_{i=1}^{n} A_i$` | $\bigcup_{i=1}^{n} A_i$ |
| 交集 | `\bigcap` | `$\bigcap_{i=1}^{n} A_i$` | $\bigcap_{i=1}^{n} A_i$ |

## 6. 微分与导数

| 符号 | 常用命令 | LaTeX 代码 | 示例效果 |
| --- | --- | --- | --- |
| 微分算子 d | `\mathrm{d}` | `$\int f(x)\,\mathrm{d}x$` | $\int f(x)\,\mathrm{d}x$ |
| 偏微分 | `\partial` | `$\frac{\partial f}{\partial x}$` | $\frac{\partial f}{\partial x}$ |
| 梯度 | `\nabla` | `$\nabla f$` | $\nabla f$ |
| 一阶导数（点） | `\dot{y}` | `$\dot{y}$` | $\dot{y}$ |
| 二阶导数（点） | `\ddot{y}` | `$\ddot{y}$` | $\ddot{y}$ |
| 向量箭头 | `\vec{v}` | `$\vec{v}$` | $\vec{v}$ |
| 估计值（帽号） | `\hat{a}` | `$\hat{a}$` | $\hat{a}$ |
| 平均值（横线） | `\bar{z}` | `$\bar{z}$` | $\bar{z}$ |

## 7. 集合论与逻辑符号

| 符号 | 常用命令 | LaTeX 代码 | 示例效果 |
| --- | --- | --- | --- |
| 属于 | `\in` | `$a\in A$` | $a\in A$ |
| 不属于 | `\notin` | `$a\notin A$` | $a\notin A$ |
| 包含于 | `\subset` 或 `\subseteq` | `$A\subseteq B$` | $A\subseteq B$ |
| 包含 | `\supset` 或 `\supseteq` | `$A\supseteq B$` | $A\supseteq B$ |
| 并 | `\cup` | `$A\cup B$` | $A\cup B$ |
| 交 | `\cap` | `$A\cap B$` | $A\cap B$ |
| 空集 | `\emptyset` 或 `\varnothing` | `$\emptyset,\quad\varnothing$` | $\emptyset,\quad\varnothing$ |
| 任意 | `\forall` | `$\forall x\in A$` | $\forall x\in A$ |
| 存在 | `\exists` | `$\exists x\in A$` | $\exists x\in A$ |
| 非 | `\neg` 或 `\lnot` | `$\neg P$` | $\neg P$ |
| 蕴含 | `\implies` | `$P\implies Q$` | $P\implies Q$ |
| 等价 | `\iff` | `$P\iff Q$` | $P\iff Q$ |

## 8. 常用数集（黑板粗体）

| 含义 | LaTeX 代码 | 示例效果 |
| --- | --- | --- |
| 实数集 | `$\mathbb{R}$` | $\mathbb{R}$ |
| 自然数集 | `$\mathbb{N}$` | $\mathbb{N}$ |
| 整数集 | `$\mathbb{Z}$` | $\mathbb{Z}$ |
| 有理数集 | `$\mathbb{Q}$` | $\mathbb{Q}$ |
| 复数集 | `$\mathbb{C}$` | $\mathbb{C}$ |

## 9. 矩阵与行列式

用 `&` 分隔列，用 `\\` 换行。

**圆括号矩阵**　$\begin{pmatrix}a & b \\ c & d\end{pmatrix}$

`$\begin{pmatrix}a & b \\ c & d\end{pmatrix}$`

**方括号矩阵**　$\begin{bmatrix}a & b \\ c & d\end{bmatrix}$

`$\begin{bmatrix}a & b \\ c & d\end{bmatrix}$`

**行列式**　$\begin{vmatrix}a & b \\ c & d\end{vmatrix}$

`$\begin{vmatrix}a & b \\ c & d\end{vmatrix}$`

## 10. 其他常用符号

| 符号 | 常用命令 | LaTeX 代码 | 示例效果 |
| --- | --- | --- | --- |
| 无穷大 | `\infty` | `$\infty$` | $\infty$ |
| 省略号（水平） | `\cdots` | `$a_1,a_2,\cdots,a_n$` | $a_1,a_2,\cdots,a_n$ |
| 省略号（竖直） | `\vdots` | `$\vdots$` | $\vdots$ |
| 省略号（对角线） | `\ddots` | `$\ddots$` | $\ddots$ |
| 二项式系数 | `\binom{n}{k}` | `$\binom{n}{k}$` | $\binom{n}{k}$ |
| 上花括号 | `\overbrace` | `$\overbrace{a+b}^{\text{注}}$` | $\overbrace{a+b}^{\text{注}}$ |
| 下花括号 | `\underbrace` | `$\underbrace{a+b}_{\text{注}}$` | $\underbrace{a+b}_{\text{注}}$ |
| 可伸缩括号 | `\left( … \right)` | `$\left(\frac{a}{b}\right)$` | $\left(\frac{a}{b}\right)$ |

## 11. 平面几何中的几何关系

### 11.1 点、线与位置关系

| 几何含义                    | LaTeX 代码                          | 示例效果                            |
| ----------------------- | --------------------------------- | ------------------------------- |
| 两直线平行                   | `$AB\parallel CD$`                | $AB\parallel CD$                |
| 两直线不平行                  | `$AB\nparallel CD$`               | $AB\nparallel CD$               |
| 两直线垂直                   | `$AB\perp CD$`                    | $AB\perp CD$                    |
| 直线                      | `$\overleftrightarrow{AB}$`       | $\overleftrightarrow{AB}$       |
| 射线（起点为 A）               | `$\overrightarrow{AB}$`           | $\overrightarrow{AB}$           |
| 线段                      | `$\overline{AB}$`                 | $\overline{AB}$                 |
| 线段长度相等                  | `$AB=CD$`                         | $AB=CD$                         |
| 点在直线上                   | `$P\in\ell$`                      | $P\in\ell$                      |
| 点在直线外                   | `$P\notin\ell$`                   | $P\notin\ell$                   |
| 两直线相交于 P                | `$\ell_1\cap\ell_2=\{P\}$`        | $\ell_1\cap\ell_2=\{P\}$        |
| A、B、C 三点共线              | `$C\in\overleftrightarrow{AB}$`   | $C\in\overleftrightarrow{AB}$   |
| M 是线段 AB 的中点            | `$M\in\overline{AB},\quad AM=MB$` | $M\in\overline{AB},\quad AM=MB$ |
| H 是 A 到直线 ℓ 的垂足         | `$H\in\ell,\quad AH\perp\ell$`    | $H\in\ell,\quad AH\perp\ell$    |
| 直线 ℓ 垂直平分 AB（M 为 AB 中点） | `$M\in\ell,\quad\ell\perp AB$`    | $M\in\ell,\quad\ell\perp AB$    |

这里用 $\overline{AB}$ 表示线段，用 $AB$ 表示长度。写平行、垂直关系时，常用 $AB$ 简写直线 $\overleftrightarrow{AB}$。

### 11.2 角与角度

| 几何含义 | LaTeX 代码 | 示例效果 |
| --- | --- | --- |
| 角（顶点为 B） | `$\angle ABC$` | $\angle ABC$ |
| 角的度数 | `$\angle ABC=60^\circ$` | $\angle ABC=60^\circ$ |
| 直角 | `$\angle ABC=90^\circ$` | $\angle ABC=90^\circ$ |
| 两角相等 | `$\angle ABC=\angle DEF$` | $\angle ABC=\angle DEF$ |
| 两角互余 | `$\alpha+\beta=90^\circ$` | $\alpha+\beta=90^\circ$ |
| 两角互补 | `$\alpha+\beta=180^\circ$` | $\alpha+\beta=180^\circ$ |
| BD 平分角 ABC（D 在角内） | `$\angle ABD=\angle DBC=\frac{1}{2}\angle ABC$` | $\angle ABD=\angle DBC=\frac{1}{2}\angle ABC$ |

### 11.3 三角形与四边形

| 几何含义 | LaTeX 代码 | 示例效果 |
| --- | --- | --- |
| 三角形 | `$\triangle ABC$` | $\triangle ABC$ |
| 三角形全等 | `$\triangle ABC\cong\triangle DEF$` | $\triangle ABC\cong\triangle DEF$ |
| 三角形相似 | `$\triangle ABC\sim\triangle DEF$` | $\triangle ABC\sim\triangle DEF$ |
| 相似三角形的对应边成比例 | `$\frac{AB}{DE}=\frac{BC}{EF}=\frac{AC}{DF}$` | $\frac{AB}{DE}=\frac{BC}{EF}=\frac{AC}{DF}$ |
| 三角形内角和 | `$\angle A+\angle B+\angle C=180^\circ$` | $\angle A+\angle B+\angle C=180^\circ$ |
| 等腰三角形的底角相等 | `$AB=AC\Rightarrow\angle ABC=\angle ACB$` | $AB=AC\Rightarrow\angle ABC=\angle ACB$ |
| 勾股定理 | `$\angle C=90^\circ\Rightarrow AC^2+BC^2=AB^2$` | $\angle C=90^\circ\Rightarrow AC^2+BC^2=AB^2$ |
| 三角形的面积记号 | `$S_{\triangle ABC}$` | $S_{\triangle ABC}$ |
| 平行四边形的两组对边分别平行 | `$AB\parallel CD,\quad AD\parallel BC$` | $AB\parallel CD,\quad AD\parallel BC$ |
| 矩形的两条对角线相等 | `$AC=BD$` | $AC=BD$ |
| 菱形的两条对角线垂直 | `$AC\perp BD$` | $AC\perp BD$ |

写全等或相似时，顶点顺序要一一对应。例如 $\triangle ABC\sim\triangle DEF$ 中，$A$ 对应 $D$，$B$ 对应 $E$，$C$ 对应 $F$。

### 11.4 圆、弧与切线

| 几何含义 | LaTeX 代码 | 示例效果 |
| --- | --- | --- |
| 以 O 为圆心的圆 | `$\odot O$` | $\odot O$ |
| 点 A 在圆上 | `$A\in\odot O$` | $A\in\odot O$ |
| 点 P 在圆内（半径为 r） | `$OP<r$` | $OP<r$ |
| 点 P 在圆外（半径为 r） | `$OP>r$` | $OP>r$ |
| 弧 AB | `$\overset{\frown}{AB}$` | $\overset{\frown}{AB}$ |
| 从 A 经过 C 到 B 的弧 | `$\overset{\frown}{ACB}$` | $\overset{\frown}{ACB}$ |
| 同圆中两弦等长 | `$AB=CD$` | $AB=CD$ |
| 圆心角 | `$\angle AOB$` | $\angle AOB$ |
| A、B、C、D 四点共圆 | `$A,B,C,D\in\odot O$` | $A,B,C,D\in\odot O$ |
| 直线 ℓ 与圆 O 相切于 T | `$\ell\cap\odot O=\{T\}$` | $\ell\cap\odot O=\{T\}$ |
| 切线垂直于过切点的半径 | `$OT\perp\ell$` | $OT\perp\ell$ |

### 11.5 几何证明常用写法

| 几何含义 | LaTeX 代码 | 示例效果 |
| --- | --- | --- |
| 因为 | `$\because AB=AC$` | $\because AB=AC$ |
| 所以 | `$\therefore\angle ABC=\angle ACB$` | $\therefore\angle ABC=\angle ACB$ |
| 由条件推出结论 | `$AB\perp BC\Rightarrow\angle ABC=90^\circ$` | $AB\perp BC\Rightarrow\angle ABC=90^\circ$ |
| 当且仅当 | `$P\in\odot O\iff OP=r$` | $P\in\odot O\iff OP=r$ |
| 全等判定（边角边） | `$\triangle ABC\cong\triangle DEF\;(\mathrm{SAS})$` | $\triangle ABC\cong\triangle DEF\;(\mathrm{SAS})$ |
