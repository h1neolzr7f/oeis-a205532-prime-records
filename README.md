# Primes at Which Records of OEIS A205531 and A205535 Occur: A Formally Verified Lean 4 Proof of Hasler's Shift Conjecture

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24771318.svg)](https://doi.org/10.5281/zenodo.24771318)
[![License: CC BY 4.0 / MIT](https://img.shields.io/badge/License-CC%20BY%204.0%20%2F%20MIT-blue.svg)](LICENSE)
[![Lean 4](https://img.shields.io/badge/Lean-v4.33.1-blueviolet.svg)](lean/lean-toolchain)
[![Kernel Hygiene](https://img.shields.io/badge/Hygiene-Zero%20Sorry%20%2F%20Zero%20Axiom-brightgreen.svg)](reports/verification_report.json)

**Authors:** `litangking` ([ORCID 0009-0004-8721-354X](https://orcid.org/0009-0004-8721-354X), corresponding: `dinglitangking@gmail.com`), `yv bian` ([ORCID 0009-0002-6149-1264](https://orcid.org/0009-0002-6149-1264)), `hanhai bei` ([ORCID 0009-0002-3372-995X](https://orcid.org/0009-0002-3372-995X)), `freeman` ([ORCID 0009-0004-0913-7297](https://orcid.org/0009-0004-0913-7297)), `12gg` ([ORCID 0009-0001-2046-7703](https://orcid.org/0009-0001-2046-7703)), `YAN SANG` ([ORCID 0009-0001-8935-8572](https://orcid.org/0009-0001-8935-8572)), `JKLORI` ([ORCID 0009-0003-8860-3972](https://orcid.org/0009-0003-8860-3972))  
**Affiliation:** 理塘学术俱乐部  
**Preprint PDF:** [`paper/main.pdf`](paper/main.pdf)  
**Problem Reference:** [OEIS A205532](https://oeis.org/A205532) (conjecture by M. F. Hasler, Jan 2012; statement formalized in Lean 4 by `@rantech-za` as `OMA.S_oeis_a205532.main`; proof PR #185689)

## Main Result

For a prime $p$, let $a_{205535}(p)$ denote the least integer $y \in [0, p]$ satisfying the Kronecker symbol condition $\left(\frac{y^2 - 4}{p}\right) = -1$ together with both quadratic quotient-ring congruences $(X + 2)^{p+1} \equiv 5 \pm 2y \pmod{p,\; X^2 \mp yX + 1}$ in $(\mathbb{Z}/p\mathbb{Z})[X]$, or $-1$ if none exists (OEIS A205535 restricted to primes, i.e., OEIS A205531). Let `IsRecord` denote the set of primes at which $a_{205535}(p)$ sets a strict record (OEIS A205532), and let `IsA102295` denote the set of odd primes at which `leastNonres(p)`—the smallest $k \ge 1$ such that $k$ or $-k$ is a quadratic nonresidue modulo $p$—sets a strict record (OEIS A102295). We prove formally in Lean 4 (`OMA.solution`):

$$\forall k \ge 4,\qquad \mathrm{Nat.nth}\;\mathrm{IsRecord}\;k = \mathrm{Nat.nth}\;\mathrm{IsA102295}\;(k + 1).$$

In 1-indexed OEIS notation, $\mathrm{A205532}(n) = \mathrm{A102295}(n+1)$ for all $n > 4$, starting from the fifth term $1009$.

- **Quadratic Frobenius Collapse (`frobenius_poly_congr`, `test_iff_jacobiSym`):** In $\mathbb{F}_p[X]/(X^2 - cX + 1)$ for an odd prime $p$, whenever $(c^2 - 4)^{(p-1)/2} = -1$, Frobenius yields $X^p \equiv c - X$ and hence $(X + 2)^{p+1} \equiv 5 + 2c$. Thus both polynomial congruences hold automatically whenever $\left(\frac{y^2-4}{p}\right) = -1$.
- **Exact Shift & Universal Small-$m$ Ceiling (`a205535_eq_leastNonres_sub_two`, `a205535_le_six_of_leastNonres_lt_nine`):** Factoring $y^2 - 4 = (y - 2)(y + 2)$ shows $a_{205535}(p) = 0$ for $p \equiv 3 \pmod 4$, $a_{205535}(p) = m(p) - 2$ whenever $p \equiv 1 \pmod 4$ and $m(p) \ge 9$, and $a_{205535}(p) \le 6$ whenever $p \equiv 1 \pmod 4$ and $m(p) < 9$ (with $y = 6$ giving $6^2 - 4 = 32 = 2^5$ when $m(p) = 2$, sharply attained at $p = 109$).
- **Kernel-Verified Prefix & Tail Lock-In (`isRecord_lt_242`, `isA102295_lt_242`, `isRecord_iff_isA102295_of_ge`, `nth_shift_of_eq_on_tail`):** Pure kernel reduction (`decide`, zero `native_decide`) certifies the exact prefixes below $242$—$\{2, 13, 61, 109\}$ (4 terms) vs $\{3, 5, 17, 73, 241\}$ (5 terms)—forcing exact predicate equivalence `IsRecord p ↔ IsA102295 p` for all $p \ge 242$ and yielding the shifted `Nat.nth` identity uniformly without invoking Dirichlet's theorem.
- **Kernel Hygiene:** 1,212 lines (52,741 bytes), 51 lemmas/theorems, 8 definitions, zero `sorry`, zero `admit`, zero `axiom`, zero `native_decide` (`reports/verification_report.json`).

## Independent Reproduction (< 1 second)

```bash
# 1. Run static Lean hygiene audit + independent Python verification (p <= 2,000 poly + p <= 1,100,000 sieve)
python3 scripts/01_verify_artifact.py lean/oeis-a205532.lean reports/verification_report.json

# 2. Recompile paper/main.pdf from LaTeX source (requires tectonic)
python3 scripts/04_build_paper.py paper/main.tex

# 3. Run automated Claim-Evidence, Lean-Traceability, and Zenodo 100-point Readiness Audit
python3 scripts/03_review_harness.py .
```

### Lean 4 Kernel Verification

```bash
cd lean
lake exe cache get
lake build OMAStatements.S_oeis_a205532
lake env lean oeis-a205532.lean
```

## Repository Layout

| Path | Description |
|---|---|
| `paper/main.pdf`, `paper/main.tex`, `paper/refs.bib` | Publication-grade preprint PDF & LaTeX/BibTeX source |
| `lean/oeis-a205532.lean`, `lean/OMAStatements/S_oeis_a205532.lean` | Self-contained Lean 4.33.1 proof & statement |
| `scripts/01_verify_artifact.py` | Independent stdlib-only Python number-theoretic & hygiene verifier |
| `scripts/02_prior_art_audit.py` | Primary-source Zenodo / arXiv / OpenAlex / Left-to-Solve auditor |
| `scripts/03_review_harness.py` | Automated Claim-Evidence, Traceability, & Zenodo-readiness harness |
| `scripts/04_build_paper.py` | Tectonic LaTeX build + log QA + PNG previews |
| `reports/` | Machine-stamped independent verification, prior-art, & review reports |
