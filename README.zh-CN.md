# 数学研究

**Xiru An** · [English](README.md) · [孙宇晨奖投稿](https://github.com/TheJustinSunPrize/awards/pulls?q=is%3Apr+author%3Adawncx0825)

**18 道数学问题** · **7 个研究领域** · **17 道附 Lean 证明** · **7 道通过 Palomar 机械验证**

点击项目名称进入 GitHub 仓库，点击 Erdős 题号查看原题。

[数论](#数论) · [图论](#图论) · [加性组合学](#加性组合学) · [极值集合论](#极值集合论) · [随机多项式](#随机多项式) · [离散几何](#离散几何) · [算术几何](#算术几何)

## 数论

| 项目仓库 | 结论与贡献范围 | 材料 | 孙宇晨奖投稿 |
| --- | --- | --- | --- |
| **[连续正整数的乘积](https://github.com/dawncx0825/jsp-000141-erdos-137)**<br>[Erdős #137](https://www.erdosproblems.com/137) | 至少三个连续正整数相乘，必有一个素因子恰好出现一次。 | [论文](https://github.com/dawncx0825/jsp-000141-erdos-137/blob/fa8a96390240e6954f7cbcb3d6704800e3310b6e/Erdos-137.pdf)<br>[补充稿](https://github.com/dawncx0825/jsp-000141-erdos-137/blob/8503677c251b82f2405a250deede49ae3e8b813a/Lean/Erdos-137-Lean.pdf)<br>[Lean](https://github.com/dawncx0825/jsp-000141-erdos-137/blob/440bfff66c97b0fa8dfd8b6299a359ba4e201a54/Lean/src/UpFinalSolution.lean) | JSP-000141<br>[#5850](https://github.com/TheJustinSunPrize/awards/pull/5850) |
| **[无平方因子数的间隔](https://github.com/dawncx0825/jsp-000146-lean)**<br>[Erdős #145](https://www.erdosproblems.com/145) | 对每个实数 α ≥ 0，形式化证明相邻无平方因子数间隔的 α 阶矩极限存在。 | [证明](https://github.com/dawncx0825/jsp-000146-lean/blob/1d8dfeb93fc4b2135e1076cdbef748bf826623bb/PROOF.md)<br>[Lean](https://github.com/dawncx0825/jsp-000146-lean/blob/1d8dfeb93fc4b2135e1076cdbef748bf826623bb/Erdos145/Main.lean) | JSP-000146<br>[#5801](https://github.com/TheJustinSunPrize/awards/pull/5801) 已关闭 |
| **[斐波那契数倒数和](https://github.com/dawncx0825/jsp-000230-erdos-267)**<br>[Erdős #267](https://www.erdosproblems.com/267) | 当相邻下标之比有统一下界 c > 1 时，用两素数筛另证倒数和无理。论文还刻画了和属于 ℚ(√5) 的情形。 | [论文](https://github.com/dawncx0825/jsp-000230-erdos-267/blob/9d132a24bbcba79abcd94dad715edd1ee8cae14c/paper/Erdos267.pdf)<br>[Lean](https://github.com/dawncx0825/jsp-000230-erdos-267/blob/6191fbdde64e0ac722a6505a7454d3a26bc1bdb6/JSP230.lean)<br>[Palomar](https://github.com/PalomarRegistry/PalomarSubmission/actions/runs/50740425215) | JSP-000230<br>[#5854](https://github.com/TheJustinSunPrize/awards/pull/5854) |
| **[三个连续强数](https://github.com/dawncx0825/JSP-000300-Lean)**<br>[Erdős #364](https://www.erdosproblems.com/364) | 沿用 OpenAI 的数学证明，在 Lean 中排除三个连续正整数都是强数的情形。 | [Lean](https://github.com/dawncx0825/JSP-000300-Lean/blob/d1344db5b7ea267daa381975388b9969ba17aa5e/relative/Solution.lean) | JSP-000300<br>[#5883](https://github.com/TheJustinSunPrize/awards/pull/5883) |
| **[强数的后一个数](https://github.com/dawncx0825/JSP000302-Erdos366)**<br>[Erdős #366](https://www.erdosproblems.com/366) | 用带权三频估计和穷举排除 n 为强数且 n+1 为三次幂满数的情形。投稿为计算机辅助数学证明。 | [论文](https://github.com/dawncx0825/JSP000302-Erdos366/blob/8f76fe9ea60687d07f1788cf11fd544d833c522a/paper/Erdos-366.pdf)<br>[计算](https://github.com/dawncx0825/JSP000302-Erdos366/blob/8f76fe9ea60687d07f1788cf11fd544d833c522a/paper/COMPUTATION.md) | JSP-000302<br>[#5884](https://github.com/TheJustinSunPrize/awards/pull/5884) |
| **[整除筛中的间隔](https://github.com/dawncx0825/JSP000396-sieved-gaps-palomar)**<br>[Erdős #489](https://www.erdosproblems.com/489) | 在稀疏整除筛的条件下，间隔平方和除以截点有有限极限。尾项估计沿用 Snyder 和 GPT-5.6 的除数对方法。 | [论文](https://github.com/dawncx0825/JSP000396-sieved-gaps-palomar/blob/a92ad25ae12488701aa3cc22984910ef3f0efe0e/paper/SievedGaps.pdf)<br>[Lean](https://github.com/dawncx0825/JSP000396-sieved-gaps-palomar/blob/0cde9ff46c6fe07468791a533e19fac3edddcfa7/Answer.lean)<br>[Palomar](https://github.com/PalomarRegistry/PalomarSubmission/actions/runs/50757703560) | JSP-000396<br>[#5892](https://github.com/TheJustinSunPrize/awards/pull/5892) |
| **[等差数列与完全幂](https://github.com/dawncx0825/JSP-000546)**<br>[Erdős #672](https://www.erdosproblems.com/672) | 首项和公差均为正整数且互素时，任何长度至少为 4 的等差数列的各项乘积都不是完全幂。两套证明，其中一套已形式化。 | [论文](https://github.com/dawncx0825/JSP-000546/blob/f099e49fcb2d4271068bc8839af42cb9d3cdacbd/paper/main.pdf)<br>[补充稿](https://github.com/dawncx0825/JSP-000546/blob/42df82f64f7d85cf791057d154f135521ba10885/supplement/JSP546-supplement.pdf)<br>[Lean](https://github.com/dawncx0825/JSP-000546/blob/dd98d13275dcf6375532dc907b1ec586c449e864/lean/JSP546/Erdos672.lean) | JSP-000546<br>[#5834](https://github.com/TheJustinSunPrize/awards/pull/5834) · [#5838](https://github.com/TheJustinSunPrize/awards/pull/5838) |
| **[素因子集合相同的区间](https://github.com/dawncx0825/jsp-000773-erdos-931-lean)**<br>[Erdős #931](https://www.erdosproblems.com/931) | 固定前后两段长度 k ≥ ℓ ≥ 3，乘积具有相同素因子集合的不相交连续正整数区间对只有有限多组。沿用 Peilin Liu 的策略和数据。 | [论文](https://github.com/dawncx0825/jsp-000773-erdos-931-paper/blob/17fa50623258952901dfb6aaa0197731ce052c3d/Erdos-931.pdf)<br>[Lean](https://github.com/dawncx0825/jsp-000773-erdos-931-lean/blob/ca6f672c0cc866417ea855b7bd82f9da4e2d4237/JSP773/Solution.lean) | JSP-000773<br>[#5829](https://github.com/TheJustinSunPrize/awards/pull/5829) |
| **[r 次幂满数的和](https://github.com/dawncx0825/jsp-000780-erdos-939-lean)**<br>[Erdős #939](https://www.erdosproblems.com/939) | 取 r−2 个互异且整体互素的正 r 次幂满数，要求其和也为 r 次幂满数。r=4 无解，r≥5 有解。论文另给定量下界。 | [论文](https://github.com/dawncx0825/jsp-000780-erdos-939-paper/blob/eef414229d7b18d6bebe1fe521825c262bcf2c0d/Erdos-939.pdf)<br>[补充稿](https://github.com/dawncx0825/jsp-000780-erdos-939-paper/blob/4b1281c6ce1d285d9589d420a8a540f79fc545a6/Lean/Erdos-939-Lean.pdf)<br>[Lean](https://github.com/dawncx0825/jsp-000780-erdos-939-lean/blob/ef6d003ba59eb2b1a5abf2c86fd9672a4c4e1daf/Original.lean) | JSP-000780<br>[#5833](https://github.com/TheJustinSunPrize/awards/pull/5833) · [#5837](https://github.com/TheJustinSunPrize/awards/pull/5837) |

## 图论

| 项目仓库 | 结论与贡献范围 | 材料 | 孙宇晨奖投稿 |
| --- | --- | --- | --- |
| **[超图密度跳跃](https://github.com/dawncx0825/JSP000894-hypergraph-jump-palomar)**<br>[Erdős #1075](https://www.erdosproblems.com/1075) | 用已公开的循环构造，在 Lean 中给出五一致超图的反例，否定全称命题。 | [论文](https://github.com/dawncx0825/JSP000894-hypergraph-jump-palomar/blob/49c29593bd6e8b7ae66e65044ccbed5f49de06e2/paper/main.pdf)<br>[Lean](https://github.com/dawncx0825/JSP000894-hypergraph-jump-palomar/blob/316a7ef10a59b006058f2e615bbbee2e153417b9/Answer.lean)<br>[Palomar](https://github.com/PalomarRegistry/PalomarSubmission/actions/runs/50752883585) | JSP-000894<br>[#5891](https://github.com/TheJustinSunPrize/awards/pull/5891) |
| **[随机三角形删除](https://github.com/dawncx0825/JSP000960-triangle-removal)**<br>[Erdős #1155](https://www.erdosproblems.com/1155) | Lean 覆盖剩余边数和部分结构结论。论文另给距离的联合分布和一般固定子图计数。 | [论文](https://github.com/dawncx0825/JSP000960-triangle-removal/blob/d2ec5e3174cdbe4335d0c22c27fd75aff7af312b/paper/terminal-structure-revised.pdf)<br>[Lean](https://github.com/dawncx0825/JSP000960-triangle-removal/blob/1dc368365fa431367bf3eb484451c5f60e5d134e/lean/JSP960.lean) | JSP-000960<br>[#5875](https://github.com/TheJustinSunPrize/awards/pull/5875) |

## 加性组合学

| 项目仓库 | 结论与贡献范围 | 材料 | 孙宇晨奖投稿 |
| --- | --- | --- | --- |
| **[两数和的表示次数](https://github.com/dawncx0825/JSP000084-erdos-66)**<br>[Erdős #66](https://www.erdosproblems.com/66) | 整理已有 Lean 证明，阐述两数和表示次数的对数渐近规律。仓库列有 F1Justin 早期版本的源码比对。 | [论文](https://github.com/dawncx0825/JSP000084-erdos-66/blob/b45e9d7486a9c46ddbe02f93f524d0c4b83cda84/paper/Erdos-66.pdf)<br>[Lean](https://github.com/dawncx0825/JSP000084-erdos-66/blob/b45e9d7486a9c46ddbe02f93f524d0c4b83cda84/lean/JSP084/Main.lean) | JSP-000084<br>[#5871](https://github.com/TheJustinSunPrize/awards/pull/5871) |
| **[Sidon 子集](https://github.com/dawncx0825/JSP-000621-Lean)**<br>[Erdős #757](https://www.erdosproblems.com/757) | 对满足 (4,5) 条件的实数集，可保证的最优 Sidon 子集比例为 5/9。Lean 证明基于 Peilin Liu 的框架。数学署名讨论见投稿。 | [论文](https://github.com/dawncx0825/JSP-000621-Lean/blob/34928792c536ee6fa8f0b0f5a3a8433409d7615c/paper/Erdos-757.pdf)<br>[Lean](https://github.com/dawncx0825/JSP-000621-Lean/blob/055473060a851ca4e2678ac83b52ac126492bbfb/JSP621/Solution.lean)<br>[Palomar](https://github.com/PalomarRegistry/PalomarSubmission/actions/runs/50745261061) | JSP-000621<br>[#5822](https://github.com/TheJustinSunPrize/awards/pull/5822) |

## 极值集合论

| 项目仓库 | 结论与贡献范围 | 材料 | 孙宇晨奖投稿 |
| --- | --- | --- | --- |
| **[Chvátal 猜想](https://github.com/dawncx0825/JSP000571-chvatal-palomar)**<br>[Erdős #701](https://www.erdosproblems.com/701) | 形式化 Chang、Liu 和 Liu 的证明。在遗传集族中，存在一个星形子族，其大小不小于任意相交子族。 | [论文](https://github.com/dawncx0825/JSP000571-chvatal-palomar/blob/19865389a6f78737268f672d26d08c36c158cafe/paper/main.pdf)<br>[Lean](https://github.com/dawncx0825/JSP000571-chvatal-palomar/blob/26908e821b96d55ff30d5dc164a6493987482f45/Answer.lean)<br>[Palomar](https://github.com/PalomarRegistry/PalomarSubmission/actions/runs/50768058870) | JSP-000571<br>[#5890](https://github.com/TheJustinSunPrize/awards/pull/5890) |

## 随机多项式

| 项目仓库 | 结论与贡献范围 | 材料 | 孙宇晨奖投稿 |
| --- | --- | --- | --- |
| **[Littlewood 多项式的实根](https://github.com/dawncx0825/JSP000417-random-real-roots-palomar)**<br>[Erdős #521](https://www.erdosproblems.com/521) | 沿用 Ming-Chih Kao 的符号游走法，形式化证明不同实根数除以 log n 并不以概率 1 收敛到 2/π。 | [论文](https://github.com/dawncx0825/JSP000417-random-real-roots-palomar/blob/5933c0beaa44249a7d1a9d00aae74079fab3d231/paper/Erdos-521.pdf)<br>[Lean](https://github.com/dawncx0825/JSP000417-random-real-roots-palomar/blob/a96c404c94a15838ef3a3d365abb6a7bea99315d/Answer.lean)<br>[Palomar](https://github.com/PalomarRegistry/PalomarSubmission/actions/runs/50790185933) | JSP-000417<br>[#5898](https://github.com/TheJustinSunPrize/awards/pull/5898) |

## 离散几何

| 项目仓库 | 结论与贡献范围 | 材料 | 孙宇晨奖投稿 |
| --- | --- | --- | --- |
| **[Erdős–Ulam 问题](https://github.com/dawncx0825/jsp-000196-erdos-212-lean)**<br>[Erdős #212](https://www.erdosproblems.com/212) | 利用强 Bombieri–Lang 定理，形式化证明平面上不存在两两距离均为有理数的稠密点集。 | [Lean](https://github.com/dawncx0825/jsp-000196-erdos-212-lean/blob/fb16a5ccc159faad1444191414e7dc13c8e8871a/JSP196/Main.lean) | JSP-000196<br>[#5802](https://github.com/TheJustinSunPrize/awards/pull/5802) 已关闭 |
| **[平面定点距离](https://github.com/dawncx0825/JSP000530-pinned-distances)**<br>[Erdős #654](https://www.erdosproblems.com/654) | 对无四点共圆的平面点集，给出适用于所有规模的双轴反例。结合 Solved Conjectures 的均值估计，证明充分大时有正比例的点能看到超过 (1/3+c)n 种距离。 | [论文](https://github.com/dawncx0825/JSP000530-pinned-distances/blob/99831446a7842b895c0b116f8b377c06d7bee8f8/paper/main.pdf)<br>[Lean](https://github.com/dawncx0825/JSP000530-pinned-distances/blob/99831446a7842b895c0b116f8b377c06d7bee8f8/lean/Solution.lean)<br>[Palomar](https://github.com/PalomarRegistry/PalomarSubmission/actions/runs/50742415627) | JSP-000530<br>[#5877](https://github.com/TheJustinSunPrize/awards/pull/5877) |

## 算术几何

| 项目仓库 | 结论与贡献范围 | 材料 | 孙宇晨奖投稿 |
| --- | --- | --- | --- |
| **[Taniyama–Shimura Conjecture（谷山–志村猜想）](https://github.com/dawncx0825/JSP000036-modularity)** | 从 OpenAI 的一般模性定理出发，形式化推导傅里叶系数与 Hecke 特征值等式。 | [Lean](https://github.com/dawncx0825/JSP000036-modularity/blob/9b2c012ed2b2f1c59da85bba411e79fabf87af64/lean/JSP036.lean) | JSP-000036<br>[#5873](https://github.com/TheJustinSunPrize/awards/pull/5873) |

## 如何查看记录

- **论文**和 **Lean** 链接指向固定版本。部分论文还有超出所列 Lean 定理范围的结果。#366 只提交了论文和计算验证。
- **Palomar** 链接指向通过机械验证的具体版本。有些验证使用了移植版，与奖方投稿选定的版本不同。
- **贡献归属**见各项目仓库，包含在先证明、代码复用、合作者和 AI 辅助说明。这里也收录了对已有数学成果的形式化。投稿和机械验证本身不能确定优先权或获奖情况。

*更新于 2026 年 12 月 22 日。每道题只计一次，包含已关闭的投稿。*
