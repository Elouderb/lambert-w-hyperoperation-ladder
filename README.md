# A Lambert-W Deformation of the Hyperoperation Ladder: Characterization by Degeneracy Preservation and Strips from Rank 0 to Pentation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25767806.svg)](https://doi.org/10.5281/zenodo.25767806)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0003--2902--7856-A6CE39?logo=orcid)](https://orcid.org/0009-0003-2902-7856)
[![Paper License: CC BY 4.0](https://img.shields.io/badge/Paper-CC%20BY%204.0-lightgrey.svg)](LICENSE-PAPER.txt)
[![Code License: GPL v3](https://img.shields.io/badge/Code-GPLv3-blue.svg)](LICENSE)

**Author:** Ethan Louderback ([ORCID: 0009-0003-2902-7856](https://orcid.org/0009-0003-2902-7856))  
**Zenodo DOI:** [10.5281/zenodo.25767806](https://doi.org/10.5281/zenodo.25767806) ([Zenodo Record](https://zenodo.org/records/25767806))  
**MSC (2020):** Primary 39B22; Secondary 26A51, 30D05, 37F10, 68V20  
**Manuscript PDF:** [`paper/main.pdf`](paper/main.pdf)  
**Parent Research Archive:** [`Elouderb/operator_theory` (`65939e6`)](https://github.com/Elouderb/operator_theory/tree/65939e6)

---

## Abstract

A generator Phi on (0, infinity) interpolates addition to multiplication and multiplication to exponentiation through A_Phi(a, b) = Phi^-1(Phi(a) + Phi(b)) and M_Phi(a, b) = Phi^-1(bPhi(a)), and the identity 2 + 2 = 2*2 = 2^2 = 4 propagates to every rank as soon as Phi satisfies two conditional Cauchy equations carried by the degeneracy loci a + b = ab and a^b = ab. We prove that a real-analytic generator on (0, infinity) satisfying both lies in span{x, ln x}, selecting the linear pencil Phi_q(x) = (1 - q)x + q ln x with Lambert-W closed forms and rational rank inverses. This characterization is sharp: one locus alone admits C^infinity counterexamples and, under half-plane analyticity, a solution space in bijection with l^infinity.

We then extend the ladder from rank 0 through pentation. Below addition, the invariant 2 [0] 2 = 4 uniquely forces log-sum-exp in base sqrt2 among translation-iterated transport laws, yielding Strip 0 -> 1 as an exponential conjugate of Strip 1 -> 2. Above exponentiation, Koenigs linearization builds the regular third strip T_q (deforming exponentiation toward Szekeres tetration at rate O(1 - q)), selected by Koenigs-coordinate convexity, strictly concave on 1 < a < a_+, and unselectable by any finite-order natural-coordinate convexity axiom. Iterating the height map builds deformed pentation T^(4)_q on all of R as a strictly increasing bounded sigmoid with a unique inflection point. Core algebraic, characterization, and order-theoretic results are machine-checked in Lean 4.

---

## Repository Structure

```text
lambert-w-hyperoperation-ladder/
├── paper/             # Compiled PDF (paper/main.pdf) and complete LaTeX sources

├── lean/              # Backing Lean 4 / Mathlib modules (zero sorry, zero custom axioms)
├── LICENSE            # GNU GPL v3.0 (repository and verification scripts)
└── LICENSE-PAPER.txt  # CC-BY-4.0 (manuscript PDF and LaTeX source)
```

### Building the Paper from LaTeX

```bash
cd paper
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

## Formal Verification

All core algebraic, analytic, and structural theorems in this paper are
machine-checked in Lean 4 / Mathlib (see `lean/`).

## Backing Lean 4 Modules

- `lean/Hyperops/LambertW.lean`
- `lean/Hyperops/Char/Residual.lean`
- `lean/Hyperops/Groups/IdentityCurve.lean`
- `lean/Hyperops/Groups/Q71.lean`
- `lean/Hyperops/Groups/Q71Surface.lean`
- `lean/Hyperops/Groups/RankInverse.lean`
- `lean/Hyperops/Groups/Pentation.lean`
- `lean/Hyperops/Groups/RankLadder.lean`
- `lean/Hyperops/Groups/RankZero.lean`
- `lean/Hyperops/Groups/Strip34.lean`
- `lean/Hyperops/Groups/Strip45.lean`

See [`lean/README.md`](lean/README.md) for instructions on building the complete
Lean 4 / Mathlib project at pinned commit `65939e6`.

---

## Licensing

- **Manuscript (`paper/main.pdf` and LaTeX sources):** Licensed under **CC-BY-4.0** (see [`LICENSE-PAPER.txt`](LICENSE-PAPER.txt)).
- **Companion Repository & Verification Code (`verification/`):** Licensed under **GNU GPL v3.0** (see [`LICENSE`](LICENSE)).
- **Lean 4 Modules (`lean/`):** Preserve upstream **Apache-2.0** headers for Mathlib4 compatibility (compatible with GPL-3.0).

---

## Citation

```bibtex
@misc{louderback2026_lambert_w_hyperoperation_ladder,
  author = {Louderback, Ethan},
  title  = {A Lambert-W Deformation of the Hyperoperation Ladder: Characterization by Degeneracy Preservation and Strips from Rank 0 to Pentation},
  year   = {2026},
  month  = {dec},
  publisher = {Zenodo},
  doi    = {10.5281/zenodo.25767806},
  url    = {https://github.com/Elouderb/lambert-w-hyperoperation-ladder},
  note   = {Zenodo Preprint (DOI: 10.5281/zenodo.25767806); ORCID: 0009-0003-2902-7856}
}
```
