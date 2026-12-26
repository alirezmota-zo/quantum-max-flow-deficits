# Quantum max-flow deficits and heterogeneous binary stars

**Revision of 26 December 2026.** The sector paper cites [Cui et al., Note 3.17](https://arxiv.org/pdf/1508.04644#page=15) for vanishing ratios by repetition and links the shared generic-pencil argument in [FanoutRank](FanoutRank.pdf). Here fixed (3,5) arms share a free center. The bridge-graph reference in FanoutRank now gives V. Steffan’s correct initial.

**Ali Reza Motavalli** · Independent researcher · [ORCID 0009-0002-7640-125X](https://orcid.org/0009-0002-7640-125X)

Contact: armotresearch@gmail.com

## Sector-aware lower bounds and vanishing quantum max-flow ratios in heterogeneous binary stars

Unrefereed preprint, 26 December 2026.

For heterogeneous binary stars with central input dimension \(r\), the manuscript establishes the uniform ordinary-cut factor \(1-(1-1/r)^r\) for \(r\le34\) over infinite fields, without a large-block restriction. At arbitrary \(r\), a refined sector cut admits the same factor, and the ordinary cut admits a weaker dimension-independent lower bound. An explicit connected 48-arm star with leaf dimensions (3,5) violates the proposed ordinary-cut factor over every field; a family of connected examples has flow-to-cut ratio tending to zero. The result concerns algebraic tensor-network rank, not operational success probability.

- [Manuscript (PDF)](FanoutSectorBounds.pdf)
- [LaTeX source](FanoutSectorBounds.tex)
- [Source and verification archive](FanoutSectorBounds-source-and-checks.zip)

The archive includes the exact material proof certificates, Lean source modules, strict and native replay logs, and verification scope. The manuscript records the precise hypotheses and verification statements.

## Exact quantum max-flow deficits and multigraded Hilbert series of multilinear ideals

Unrefereed preprint, 26 December 2026.

### Abstract

The paper computes exact one-shot quantum max-flow ranks for binary fanout trees and several families of mixed-capacity stars. For binary fanout trees the rank depends only on the leaf dimensions, not the tree shape. For binary stars, balanced matrix pencils and multihomogeneous polynomial multiplication identify the algebraic syzygies that cause deficits. The sector formulas also determine the full multigraded Hilbert series for three or four generic multilinear generators on arbitrary products of projective lines. A trilinear example gives Hilbert function six at multidegree (1,3,3), not the five predicted by componentwise positive truncation. For every r≥3 and s≥r factors, a structural family at multidegree (1,3,…,3) exceeds the predicted coefficient by binom(r,3), with independent signed-minor syzygies. This addresses the multigraded question of Fröberg and Lundqvist, not the classical singly graded Fröberg conjecture. A large-block star family has sharp rank-to-cut ratio infimum 1−(1−1/r)^r for central input dimension r and connected examples tending to 1−1/e; this is not a bound for every tensor network. The sharp infima 19/27 and 175/256 hold throughout heterogeneous binary stars with three and four central inputs, respectively, over infinite fields (three inputs over all fields, four inputs within the stated finite-field attainment regimes).

### Files

- [Manuscript (PDF)](FanoutRank.pdf)
- [LaTeX source](FanoutRank.tex)
- [Source and verification archive](FanoutRank-source-and-checks.zip)
- [Verification scope](VERIFICATION.md)
- [SHA-256 manifest](SHA256SUMS)

The archive contains the exact manuscript source, thirteen Lean modules, their strict-compilation and native replay logs, two exact regression scripts and their outputs, a reproduction guide, and an internal SHA-256 manifest. The proof sources and results are included in inspectable form; the compiler and external Mathlib library are not redistributed.

## Author contribution and assistance

The author contributed to problem selection, critical interrogation of intermediate arguments, and the direction of solution strategies.

**AI assistance.**  OpenAI ChatGPT assisted with mathematical development, computation, formalization and drafting. Google Gemini assisted with mathematical critique and refinement. The mathematical statements and verification scope are given in the manuscript; an unrefereed preprint is not an independent peer-review certification.

## Revision record

OpenAI Codex assisted with the citation review, editing and typesetting of this revision. The [revision record](REVISION-2026-12-26.md) distinguishes these edits from the earlier proof checks. The original contribution disclosures remain in the manuscripts.

---

[Voluntary gifts](https://alirezmota-zo.github.io/donate)
