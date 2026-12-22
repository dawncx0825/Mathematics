# Mathematics

**Xiru An** · [简体中文](README.zh-CN.md) · [Justin Sun Prize submissions](https://github.com/TheJustinSunPrize/awards/pulls?q=is%3Apr+author%3Adawncx0825)

**18 mathematical problems** · **7 fields** · **17 with Lean proofs** · **7 with Palomar verification**

Select a project title to open its GitHub repository or an Erdős number to read the question.

[Number theory](#number-theory) · [Graph theory](#graph-theory) · [Additive combinatorics](#additive-combinatorics) · [Extremal set theory](#extremal-set-theory) · [Random polynomials](#random-polynomials) · [Discrete geometry](#discrete-geometry) · [Arithmetic geometry](#arithmetic-geometry)

## Number theory

| Project repository | Result and scope | Materials | Prize submission |
| --- | --- | --- | --- |
| **[Consecutive products](https://github.com/dawncx0825/jsp-000141-erdos-137)**<br>[Erdős #137](https://www.erdosproblems.com/137) | Every product of three or more consecutive positive integers has a prime factor of multiplicity one. | [Paper](https://github.com/dawncx0825/jsp-000141-erdos-137/blob/fa8a96390240e6954f7cbcb3d6704800e3310b6e/Erdos-137.pdf)<br>[Companion](https://github.com/dawncx0825/jsp-000141-erdos-137/blob/8503677c251b82f2405a250deede49ae3e8b813a/Lean/Erdos-137-Lean.pdf)<br>[Lean](https://github.com/dawncx0825/jsp-000141-erdos-137/blob/440bfff66c97b0fa8dfd8b6299a359ba4e201a54/Lean/src/UpFinalSolution.lean) | JSP-000141<br>[#5850](https://github.com/TheJustinSunPrize/awards/pull/5850) |
| **[Squarefree gaps](https://github.com/dawncx0825/jsp-000146-lean)**<br>[Erdős #145](https://www.erdosproblems.com/145) | Lean proof of the limiting gap moment for every real exponent α ≥ 0. | [Proof](https://github.com/dawncx0825/jsp-000146-lean/blob/1d8dfeb93fc4b2135e1076cdbef748bf826623bb/PROOF.md)<br>[Lean](https://github.com/dawncx0825/jsp-000146-lean/blob/1d8dfeb93fc4b2135e1076cdbef748bf826623bb/Erdos145/Main.lean) | JSP-000146<br>[#5801](https://github.com/TheJustinSunPrize/awards/pull/5801) closed |
| **[Reciprocal Fibonacci sums](https://github.com/dawncx0825/jsp-000230-erdos-267)**<br>[Erdős #267](https://www.erdosproblems.com/267) | An alternative two-prime proof of irrationality for index ratios bounded below by a fixed c > 1. The paper also classifies sums in ℚ(√5). | [Paper](https://github.com/dawncx0825/jsp-000230-erdos-267/blob/9d132a24bbcba79abcd94dad715edd1ee8cae14c/paper/Erdos267.pdf)<br>[Lean](https://github.com/dawncx0825/jsp-000230-erdos-267/blob/6191fbdde64e0ac722a6505a7454d3a26bc1bdb6/JSP230.lean)<br>[Palomar](https://github.com/PalomarRegistry/PalomarSubmission/actions/runs/50740425215) | JSP-000230<br>[#5854](https://github.com/TheJustinSunPrize/awards/pull/5854) |
| **[Three powerful numbers](https://github.com/dawncx0825/JSP-000300-Lean)**<br>[Erdős #364](https://www.erdosproblems.com/364) | Three consecutive positive integers cannot all be powerful. This formalization follows OpenAI’s proof. | [Lean](https://github.com/dawncx0825/JSP-000300-Lean/blob/d1344db5b7ea267daa381975388b9969ba17aa5e/relative/Solution.lean) | JSP-000300<br>[#5883](https://github.com/TheJustinSunPrize/awards/pull/5883) |
| **[Cube-full successors](https://github.com/dawncx0825/JSP000302-Erdos366)**<br>[Erdős #366](https://www.erdosproblems.com/366) | A weighted three-frequency bound and exhaustive search exclude powerful n with cube-full n + 1. The submission is a computer-assisted paper. | [Paper](https://github.com/dawncx0825/JSP000302-Erdos366/blob/8f76fe9ea60687d07f1788cf11fd544d833c522a/paper/Erdos-366.pdf)<br>[Search](https://github.com/dawncx0825/JSP000302-Erdos366/blob/8f76fe9ea60687d07f1788cf11fd544d833c522a/paper/COMPUTATION.md) | JSP-000302<br>[#5884](https://github.com/TheJustinSunPrize/awards/pull/5884) |
| **[Gaps in a divisor sieve](https://github.com/dawncx0825/JSP000396-sieved-gaps-palomar)**<br>[Erdős #489](https://www.erdosproblems.com/489) | The normalized sum of squared gaps has a finite limit. The tail estimate uses Snyder and GPT-5.6’s divisor-pair method. | [Paper](https://github.com/dawncx0825/JSP000396-sieved-gaps-palomar/blob/a92ad25ae12488701aa3cc22984910ef3f0efe0e/paper/SievedGaps.pdf)<br>[Lean](https://github.com/dawncx0825/JSP000396-sieved-gaps-palomar/blob/0cde9ff46c6fe07468791a533e19fac3edddcfa7/Answer.lean)<br>[Palomar](https://github.com/PalomarRegistry/PalomarSubmission/actions/runs/50757703560) | JSP-000396<br>[#5892](https://github.com/TheJustinSunPrize/awards/pull/5892) |
| **[Arithmetic progressions](https://github.com/dawncx0825/JSP-000546)**<br>[Erdős #672](https://www.erdosproblems.com/672) | In an arithmetic progression with coprime positive first term and step, the product of four or more consecutive terms is never a perfect power. One of two proofs is formalized. | [Paper](https://github.com/dawncx0825/JSP-000546/blob/f099e49fcb2d4271068bc8839af42cb9d3cdacbd/paper/main.pdf)<br>[Companion](https://github.com/dawncx0825/JSP-000546/blob/42df82f64f7d85cf791057d154f135521ba10885/supplement/JSP546-supplement.pdf)<br>[Lean](https://github.com/dawncx0825/JSP-000546/blob/dd98d13275dcf6375532dc907b1ec586c449e864/lean/JSP546/Erdos672.lean) | JSP-000546<br>[#5834](https://github.com/TheJustinSunPrize/awards/pull/5834) · [#5838](https://github.com/TheJustinSunPrize/awards/pull/5838) |
| **[Blocks with the same prime divisors](https://github.com/dawncx0825/jsp-000773-erdos-931-lean)**<br>[Erdős #931](https://www.erdosproblems.com/931) | For fixed lengths k ≥ ℓ ≥ 3, only finitely many pairs of disjoint consecutive-integer blocks have products with the same prime divisors. The proof builds on Peilin Liu’s strategy and data. | [Paper](https://github.com/dawncx0825/jsp-000773-erdos-931-paper/blob/17fa50623258952901dfb6aaa0197731ce052c3d/Erdos-931.pdf)<br>[Lean](https://github.com/dawncx0825/jsp-000773-erdos-931-lean/blob/ca6f672c0cc866417ea855b7bd82f9da4e2d4237/JSP773/Solution.lean) | JSP-000773<br>[#5829](https://github.com/TheJustinSunPrize/awards/pull/5829) |
| **[Sums of r-full numbers](https://github.com/dawncx0825/jsp-000780-erdos-939-lean)**<br>[Erdős #939](https://www.erdosproblems.com/939) | Can r − 2 distinct positive r-full integers with collective gcd one have an r-full sum? No for r = 4, yes for every r ≥ 5. | [Paper](https://github.com/dawncx0825/jsp-000780-erdos-939-paper/blob/eef414229d7b18d6bebe1fe521825c262bcf2c0d/Erdos-939.pdf)<br>[Companion](https://github.com/dawncx0825/jsp-000780-erdos-939-paper/blob/4b1281c6ce1d285d9589d420a8a540f79fc545a6/Lean/Erdos-939-Lean.pdf)<br>[Lean](https://github.com/dawncx0825/jsp-000780-erdos-939-lean/blob/ef6d003ba59eb2b1a5abf2c86fd9672a4c4e1daf/Original.lean) | JSP-000780<br>[#5833](https://github.com/TheJustinSunPrize/awards/pull/5833) · [#5837](https://github.com/TheJustinSunPrize/awards/pull/5837) |

## Graph theory

| Project repository | Result and scope | Materials | Prize submission |
| --- | --- | --- | --- |
| **[Hypergraph jumps](https://github.com/dawncx0825/JSP000894-hypergraph-jump-palomar)**<br>[Erdős #1075](https://www.erdosproblems.com/1075) | A five-uniform counterexample refutes the universal claim. The formalization uses the published cyclic construction. | [Paper](https://github.com/dawncx0825/JSP000894-hypergraph-jump-palomar/blob/49c29593bd6e8b7ae66e65044ccbed5f49de06e2/paper/main.pdf)<br>[Lean](https://github.com/dawncx0825/JSP000894-hypergraph-jump-palomar/blob/316a7ef10a59b006058f2e615bbbee2e153417b9/Answer.lean)<br>[Palomar](https://github.com/PalomarRegistry/PalomarSubmission/actions/runs/50752883585) | JSP-000894<br>[#5891](https://github.com/TheJustinSunPrize/awards/pull/5891) |
| **[Random triangle removal](https://github.com/dawncx0825/JSP000960-triangle-removal)**<br>[Erdős #1155](https://www.erdosproblems.com/1155) | Lean covers the edge count and selected structural results. The paper also gives joint distance laws and general fixed-subgraph counts. | [Paper](https://github.com/dawncx0825/JSP000960-triangle-removal/blob/d2ec5e3174cdbe4335d0c22c27fd75aff7af312b/paper/terminal-structure-revised.pdf)<br>[Lean](https://github.com/dawncx0825/JSP000960-triangle-removal/blob/1dc368365fa431367bf3eb484451c5f60e5d134e/lean/JSP960.lean) | JSP-000960<br>[#5875](https://github.com/TheJustinSunPrize/awards/pull/5875) |

## Additive combinatorics

| Project repository | Result and scope | Materials | Prize submission |
| --- | --- | --- | --- |
| **[Two-summand representations](https://github.com/dawncx0825/JSP000084-erdos-66)**<br>[Erdős #66](https://www.erdosproblems.com/66) | An exposition of an existing Lean development for logarithmic representation counts. The repository documents the earlier F1Justin release. | [Paper](https://github.com/dawncx0825/JSP000084-erdos-66/blob/b45e9d7486a9c46ddbe02f93f524d0c4b83cda84/paper/Erdos-66.pdf)<br>[Lean](https://github.com/dawncx0825/JSP000084-erdos-66/blob/b45e9d7486a9c46ddbe02f93f524d0c4b83cda84/lean/JSP084/Main.lean) | JSP-000084<br>[#5871](https://github.com/TheJustinSunPrize/awards/pull/5871) |
| **[Sidon subsets](https://github.com/dawncx0825/JSP-000621-Lean)**<br>[Erdős #757](https://www.erdosproblems.com/757) | The sharp proportion for real (4,5)-sets is 5/9. The Lean proof builds on Peilin Liu’s framework. The PR records the attribution discussion. | [Paper](https://github.com/dawncx0825/JSP-000621-Lean/blob/34928792c536ee6fa8f0b0f5a3a8433409d7615c/paper/Erdos-757.pdf)<br>[Lean](https://github.com/dawncx0825/JSP-000621-Lean/blob/055473060a851ca4e2678ac83b52ac126492bbfb/JSP621/Solution.lean)<br>[Palomar](https://github.com/PalomarRegistry/PalomarSubmission/actions/runs/50745261061) | JSP-000621<br>[#5822](https://github.com/TheJustinSunPrize/awards/pull/5822) |

## Extremal set theory

| Project repository | Result and scope | Materials | Prize submission |
| --- | --- | --- | --- |
| **[Chvátal’s conjecture](https://github.com/dawncx0825/JSP000571-chvatal-palomar)**<br>[Erdős #701](https://www.erdosproblems.com/701) | A Lean proof following Chang, Liu and Liu. In a hereditary family, one star is at least as large as every intersecting subfamily. | [Paper](https://github.com/dawncx0825/JSP000571-chvatal-palomar/blob/19865389a6f78737268f672d26d08c36c158cafe/paper/main.pdf)<br>[Lean](https://github.com/dawncx0825/JSP000571-chvatal-palomar/blob/26908e821b96d55ff30d5dc164a6493987482f45/Answer.lean)<br>[Palomar](https://github.com/PalomarRegistry/PalomarSubmission/actions/runs/50768058870) | JSP-000571<br>[#5890](https://github.com/TheJustinSunPrize/awards/pull/5890) |

## Random polynomials

| Project repository | Result and scope | Materials | Prize submission |
| --- | --- | --- | --- |
| **[Real roots of Littlewood polynomials](https://github.com/dawncx0825/JSP000417-random-real-roots-palomar)**<br>[Erdős #521](https://www.erdosproblems.com/521) | Using Ming-Chih Kao’s sign-walk method, the Lean proof refutes almost-sure convergence of the distinct real-root count divided by log n to 2/π. | [Paper](https://github.com/dawncx0825/JSP000417-random-real-roots-palomar/blob/5933c0beaa44249a7d1a9d00aae74079fab3d231/paper/Erdos-521.pdf)<br>[Lean](https://github.com/dawncx0825/JSP000417-random-real-roots-palomar/blob/a96c404c94a15838ef3a3d365abb6a7bea99315d/Answer.lean)<br>[Palomar](https://github.com/PalomarRegistry/PalomarSubmission/actions/runs/50790185933) | JSP-000417<br>[#5898](https://github.com/TheJustinSunPrize/awards/pull/5898) |

## Discrete geometry

| Project repository | Result and scope | Materials | Prize submission |
| --- | --- | --- | --- |
| **[Erdős–Ulam problem](https://github.com/dawncx0825/jsp-000196-erdos-212-lean)**<br>[Erdős #212](https://www.erdosproblems.com/212) | A Lean proof that the plane has no dense set with all pairwise distances rational, using strong Bombieri–Lang. | [Lean](https://github.com/dawncx0825/jsp-000196-erdos-212-lean/blob/fb16a5ccc159faad1444191414e7dc13c8e8871a/JSP196/Main.lean) | JSP-000196<br>[#5802](https://github.com/TheJustinSunPrize/awards/pull/5802) closed |
| **[Pinned distances](https://github.com/dawncx0825/JSP000530-pinned-distances)**<br>[Erdős #654](https://www.erdosproblems.com/654) | For planar sets with no four points on a circle, a two-axis example works at every size. The Solved Conjectures mean bound gives a positive proportion of pins above one third for large sets. | [Paper](https://github.com/dawncx0825/JSP000530-pinned-distances/blob/99831446a7842b895c0b116f8b377c06d7bee8f8/paper/main.pdf)<br>[Lean](https://github.com/dawncx0825/JSP000530-pinned-distances/blob/99831446a7842b895c0b116f8b377c06d7bee8f8/lean/Solution.lean)<br>[Palomar](https://github.com/PalomarRegistry/PalomarSubmission/actions/runs/50742415627) | JSP-000530<br>[#5877](https://github.com/TheJustinSunPrize/awards/pull/5877) |

## Arithmetic geometry

| Project repository | Result and scope | Materials | Prize submission |
| --- | --- | --- | --- |
| **[Taniyama–Shimura conjecture](https://github.com/dawncx0825/JSP000036-modularity)** | The modularity theorem for elliptic curves over ℚ. This Lean project derives explicit Fourier coefficients and Hecke eigenvalue identities from OpenAI’s general modularity theorem. | [Lean](https://github.com/dawncx0825/JSP000036-modularity/blob/9b2c012ed2b2f1c59da85bba411e79fabf87af64/lean/JSP036.lean) | JSP-000036<br>[#5873](https://github.com/TheJustinSunPrize/awards/pull/5873) |

## Reading the records

- **Paper** and **Lean** link to specific revisions. Some papers prove additional results beyond the linked theorem. For #366, only the manuscript and computation were submitted.
- **Palomar** opens the successful mechanical check for a particular revision. This may be a port of the version in the prize submission.
- **Credits** vary by project. The repositories document prior proofs, reused code, collaborators and AI assistance. The index includes formalizations of existing work. Submission and verification alone do not establish priority or an award.

*Updated 22 December 2026. Each problem counts once, including those with closed submissions.*
