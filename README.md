# 数学一修炼手册

**The Illustrated Handbook of Mathematics I**  ·  [中文](#内容概览)  ·  [English](#english)

目前可下载《数学一修炼手册》中文版。数学二、数学三和英文综合版均在计划中。<br>
*Mathematics I* is available in Chinese. Plans include two more Chinese volumes (*Mathematics II* and *Mathematics III*) and one English volume covering all three syllabi.

| 下载 · Downloads | 内容 · Contents | 大小 · Size |
| --- | --- | ---: |
| [数学一修炼手册.pdf](./数学一修炼手册.pdf?raw=true) | 中文全书，共 1,211 页 · Complete Chinese edition, 1,211 pages | 22.3 MB |
| [LaTeX源稿.zip](./LaTeX源稿.zip?raw=true) | 正文、封面、矢量插图与绘图脚本 · LaTeX source, cover, vector figures and plotting scripts | 27.2 MB |

## 内容概览

《数学一修炼手册》面向自学考研数学一的读者。全书共 **20 章、121 节**，包含 **488 个知识要点、818 道例题和 378 幅正文矢量插图**。其中 147 道例题给出了多种解法。

| 章节 | 主要内容 | 图解选读 |
| --- | --- | --- |
| 高等数学（第 1–9 章） | 函数、极限与连续，一元函数微积分，多元函数微分学，常微分方程，二重积分，无穷级数，空间解析几何，多元积分与场论 | 图 6.7　同一个积分区域，为什么换个方向切片就要分段？ |
| 线性代数（第 10–12 章） | 行列式与矩阵，向量与线性方程组，特征值与二次型 | 图 11.13　为什么投影点唯一，最小二乘解却可能有无穷多个？ |
| 概率论与数理统计（第 13–20 章） | 随机事件与概率，一维与多维随机变量及其分布，数字特征，大数定律与中心极限定理，数理统计的基本概念，参数估计，假设检验 | 图 20.1　固定拒绝域后，怎样从两条密度曲线下的面积读出两类错误的概率？ |

**阅读与查阅**　点击知识点标题可跳到对应的第一道例题，点击例号可返回知识点。页眉左侧回到章首，右侧回到目录。全书有 3,853 个内部链接。

**附录 A**　共 17 张速查表。表 A.17《多重积分常见区域与曲面》在一页内并列展示 25 幅图及相应方程或不等式。翻至书内第 1,201 页（PDF 第 1,210 页），点击图名即可查阅相关讲解或例题。

## 后续版本计划

| 版本 | 编写计划 |
| --- | --- |
| 《数学二修炼手册》 | 围绕高等数学与线性代数展开。通过切线、面积、截面和空间变换等图形，讲解一元微积分、多元函数微分学、二重积分、常微分方程及矩阵与方程组。 |
| 《数学三修炼手册》 | 涵盖微积分、线性代数、概率论与数理统计。结合经济与管理中的问题，用成本函数讲边际量，用需求函数讲弹性，用资源约束讲多元函数的条件极值。 |
| 英文综合版 | **一册收录数学一、数学二、数学三的全部考点**，包括各自特有的内容。全书按数学主题组织，共同内容统一讲解，不按考试类别分册。 |

本书供学习交流、免费阅读与分享。欢迎在 [Issues](https://github.com/ModricLee/calculus-linalg-probstat-handbook/issues) 反馈疏漏，附上书内页码、例号或图号，便于核对。

## English

*The Illustrated Handbook of Mathematics I* is a self-study guide for the Mathematics I paper of China’s postgraduate entrance examination. The Chinese edition has **20 chapters and 121 sections**, with **488 topics, 818 worked examples and 378 vector illustrations** in the main text. Of the worked examples, 147 include more than one solution.

| Chapters | Topics | A closer look |
| --- | --- | --- |
| Calculus (1–9) | Functions, limits and continuity, single-variable calculus, multivariable differentiation, ordinary differential equations, double integrals, infinite series, analytic geometry in three dimensions, multiple integrals and vector calculus | Fig. 6.7 · Why can changing the direction of the slices force us to split an integral? |
| Linear algebra (10–12) | Determinants and matrices, vectors and linear systems, eigenvalues and quadratic forms | Fig. 11.13 · How can a unique projection correspond to infinitely many least-squares solutions? |
| Probability and mathematical statistics (13–20) | Events and probability, univariate and multivariate distributions, moments, laws of large numbers, the central limit theorem, sampling distributions, parameter estimation and hypothesis testing | Fig. 20.1 · For a fixed rejection region, which areas under the two density curves give the probabilities of Type I and Type II errors? |

**Navigation** — Click a topic heading to jump to its first worked example. Click the example number to return. The left and right page headers take you to the chapter opening and the table of contents, respectively. The PDF contains 3,853 internal links.

**Appendix A** contains 17 reference tables. Table A.17 pairs 25 diagrams of common integration regions and surfaces with their equations or inequalities on a single page. On printed page 1,201 (PDF page 1,210), click a diagram title to go to the related discussion or example.

### Planned editions

| Edition | Scope |
| --- | --- |
| Mathematics II · Chinese | Calculus and linear algebra. Tangent lines, areas, cross sections and geometric transformations will illustrate single-variable calculus, multivariable differentiation, double integrals, ordinary differential equations, matrices and linear systems. |
| Mathematics III · Chinese | Calculus, linear algebra, probability and mathematical statistics, with applications in economics and management. Examples will connect cost functions to marginal cost, demand functions to elasticity, and resource limits to constrained optimization. |
| Comprehensive English edition | **One volume covering every topic across Mathematics I, II and III**, including material unique to each syllabus. Chapters will be organized by subject, with shared topics treated once. There will be no separate English editions for individual exam papers. |

The handbook is free to read and share for study and discussion. To report an error, please [open an issue](https://github.com/ModricLee/calculus-linalg-probstat-handbook/issues) and include the printed page, example number or figure number.

## 从源稿编译 · Building from source

完整解压 `LaTeX源稿.zip`，保留 `cover.pdf` 和 `figs/`。插图已随附，无需重绘。请安装 XeLaTeX、宋体、黑体和 Times New Roman，在 `text.tex` 所在目录至少编译两遍，直至目录页码和书签稳定。

Extract the entire archive, keeping `cover.pdf` and `figs/` in place. All figures are included. With XeLaTeX, SimSun, SimHei and Times New Roman installed, run the following commands in the directory containing `text.tex`. Repeat as needed until the contents and bookmarks stabilize.

```sh
xelatex text.tex
xelatex text.tex
```

单独打印表 A.17 时，可运行 `xelatex table17.tex`。<br>
To build Table A.17 as a printable one-page reference, run `xelatex table17.tex`.

---

> 谨以此书，纪念古往今来一切为数学的创造、发展与传承倾注心血的人们。<br>
> 他们之中，有人的名字留在了定理之中，有人的名字早已无从知晓。<br>
> 他们共同创造的智慧，已成为全人类的财富。<br>
> 愿后来者承其所学，续其未竟之业。

> To all who have devoted themselves to creating, advancing and passing on mathematics through the ages.<br>
> Some names live on in theorems. Others have been lost to history.<br>
> Together they have given us a body of knowledge that belongs to all humanity.<br>
> May those who come after learn from their work and carry it forward.

*Mofan Li · 2026 年冬 · 于武汉理工大学著*<br>
*Mofan Li · Winter 2026 · Wuhan University of Technology*
