# A proof of the Cao–Kool–Monavari crepant resolution conjecture for Calabi–Yau fourfolds

**Mengzhudong Feng** · [research@timfeng.com](mailto:research@timfeng.com)

**AI-generated preprint · Version 2** · Released November 29, 2026 · 28 pages

**This manuscript is AI-generated.** OpenAI’s ChatGPT and Codex developed the proposed arguments, drafted the text, and helped check the calculations. The proposed proof awaits independent specialist review.

[Paper webpage](https://www.timfeng.com/research/ckm-crepant-resolution) · [Read version 2 (PDF)](https://www.timfeng.com/research/ckm-crepant-resolution/paper-v2.pdf) · [Version 2 downloads](https://github.com/timfeng-research/ckm-crepant-resolution/releases/tag/v2) · [LaTeX source](ckm-correspondence.tex) · [Research catalog](https://github.com/timfeng-research/research)

## Overview

How can a count of points on a quotient stack be recovered from a crepant resolution of its coarse space? For two families of group actions on affine four-space, Cao, Kool, and Monavari predict that the orbifold point series equals the product of three series on the resolution. One counts points. The other two count stable pairs, with the curve variables inverted in the last factor. [Cao, Kool, and Monavari, §5.10, Conjecture 5.16](https://arxiv.org/html/2301.11629v3#S5.SS10).

The manuscript proposes a proof for cyclic groups of every order $r \ge 2$ and for the Klein-four group, in equivariant $K$-theory at generic weights and mass. It specifies orientations, treats every degree and curve class, and gives the cohomological limits. The link between the two parts is the order-two cyclic calculation, which is used on each of the three Klein-four branches.

## Reading guide

The links open the indicated pages of the version 2 PDF.

| Start here | What to look for |
| --- | --- |
| [The correspondence, p. 3](https://www.timfeng.com/research/ckm-crepant-resolution/paper-v2.pdf#page=3) | Equation (2) identifies the point-degree variable $q$ and the curve variables $Q$. Equation (3) states the conjectured identity in those variables. |
| [Cyclic quotients, p. 4](https://www.timfeng.com/research/ckm-crepant-resolution/paper-v2.pdf#page=4) | Theorem I.1 gives the formulas for the action with weights $(1,-1,0,0)$. Part I uses factorization over disjoint supports to constrain the poles of the orbifold series. |
| [Stable-pair recurrence, p. 16](https://www.timfeng.com/research/ckm-crepant-resolution/paper-v2.pdf#page=16) | Lemma I.7 relates coefficients of the plethystic logarithm at fixed curve class and different Euler characteristics. For the boundary values needed to start the recurrence, see the oriented McKay comparison in Lemma I.5. |
| [Klein-four quotient, p. 21](https://www.timfeng.com/research/ckm-crepant-resolution/paper-v2.pdf#page=21) | Theorem II.1 is the main statement of Part II. Removing the three order-two branch contributions leaves a calculation on their common line. On the resolution, the recurrence carries the stable-pair calculation from the boundary into the interior. |
| [Cohomology and coefficient checks, p. 25](https://www.timfeng.com/research/ckm-crepant-resolution/paper-v2.pdf#page=25) | Section II.5 gives the cohomological product and a formula for extracting coefficients. It reports exact checks for 14 interior exponents at degree two and a separate localization check on the reduced triple curve through degree ten at two choices of weights. |
| [Stable-pair formula, p. 26](https://www.timfeng.com/research/ckm-crepant-resolution/paper-v2.pdf#page=26) | Corollary II.2 extracts the degree-one stable-pair index at mass $y=t_4$ and derives the abelian cases of CKM Conjecture 1.1 (= 4.3). |
| [Orbifold formulas, p. 27](https://www.timfeng.com/research/ckm-crepant-resolution/paper-v2.pdf#page=27) | Corollary II.3 combines the correspondence with the stable-pair and smooth point series to recover CKM Conjectures 5.13 and 5.14. |

## Citation and versions

> Mengzhudong Feng. *A proof of the Cao–Kool–Monavari crepant resolution conjecture for Calabi–Yau fourfolds*. AI-generated preprint, version 2, November 29, 2026. [GitHub release v2](https://github.com/timfeng-research/ckm-crepant-resolution/releases/tag/v2).

```bibtex
@misc{feng2026ckm,
  author = {Feng, Mengzhudong},
  title = {A proof of the {Cao--Kool--Monavari} crepant resolution conjecture for {Calabi--Yau} fourfolds},
  year = {2026},
  month = nov,
  note = {AI-generated preprint, version 2},
  url = {https://github.com/timfeng-research/ckm-crepant-resolution/releases/tag/v2}
}
```

The [version 2 citation metadata](https://github.com/timfeng-research/ckm-crepant-resolution/blob/v2/CITATION.cff) is machine-readable. Version 2 expands the arguments for the global orientations, the Klein-four branch maps and the stable-pair recurrence, and adds Corollaries II.2–II.3. Both [version 2](https://github.com/timfeng-research/ckm-crepant-resolution/releases/tag/v2) and the [first public release](https://github.com/timfeng-research/ckm-crepant-resolution/releases/tag/v1) include a PDF and standalone LaTeX source archive.

## Build the manuscript

With TeX Live and `latexmk` installed, run this command from the repository root to produce `ckm-correspondence.pdf`.

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error ckm-correspondence.tex
```

## Questions and corrections

Open a [GitHub issue](https://github.com/timfeng-research/ckm-crepant-resolution/issues) or email [research@timfeng.com](mailto:research@timfeng.com). Please include the version and the relevant page, equation, or lemma number so readers can locate the step in question.
