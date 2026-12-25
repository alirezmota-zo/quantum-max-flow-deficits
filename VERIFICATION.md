# Verification scope and reproduction

## Environment and exact checks

- Lean 4.34.1, commit `5045d0056413266e57c625dcd7c365b10e377c52`.
- Mathlib revision `d13f23b723b8a846827a245b89c10fc7d3f11612`.
- All thirteen included modules passed strict source compilation and native kernel replay in a fresh directory. Printed axioms for the named theorems are subsets of `propext`, `Classical.choice`, and `Quot.sound`. The listed source modules contain no admitted proof obligations and do not use `native_decide`.
- The exact Python regression checks the four-input explicit witness ranks at 73 heterogeneous block profiles over the field of 101 elements; and a second exact rational regression checks the pointwise ratio inequality in 27,118 profiles for each central dimension 3 and 4. Neither regression is an exhaustive proof of the general theorem.

## Theorem-to-source map

| Source | Verified statement or mechanism |
|---|---|
| FanoutRankBound.lean | Scalar positive-part rank induction bound; strict elementary ratio inequality. |
| CoordinateColumnRank.lean | Actual coordinate-matrix rank equals the cardinality of its column-index image. |
| CoordinateFanoutRank.lean | Exact product-coordinate image rank using union and intersection cardinalities. |
| CoordinateLeafRank.lean | Explicit first/last-coordinate injections, their exact overlap and actual attaining fanout matrix rank over every field. |
| CategoricalHitCoupling.lean | Actual coordinatewise swap involution and finite conditional cardinality inequality. |
| CategoricalHitCount.lean | Exact finite categorical hit-count inequality for equal no-hit cardinalities. |
| FrobergMinorCertificate.lean | Integer 32-by-27 trilinear multiplication matrix and explicit inverse of a 26-by-26 submatrix, checked by ordinary kernel decision. |
| FrobergActualRank.lean | Nonzero kernel vector and integer-map transport of the explicit witness; matrix rank 26 over every field. |
| FrobergSyzygy.lean | Signed-minor polynomial identity and positivity inequality for truncated predecessor coefficients. |
| FrobergGeneralMatrix.lean | Actual arbitrary-coefficient trilinear multiplication matrix and signed-minor kernel identity. |
| FrobergGenericBound.lean | Rank at most 26 whenever a signed-minor kernel coefficient is nonzero. |
| AllRTruncationPositivity.lean | Arbitrary-r product predecessor positivity under the exponential bound, for finite (1,3,…,3) predecessor profiles. |
| GlobalLowInputRatioScalar.lean | Five rational polynomial and scalar inequalities used in the unrestricted ternary and quaternary pointwise ratio proofs. |

The coordinate conventions linking the explicit and generic matrices, generic-open argument, arbitrary-network contraction and min-cut identification, pencil and orbit theory, dual tensor intersections, sheaf cohomology, full Hilbert-series assembly, and analytic optimization are written proofs. The Lean supplement does not claim complete formalization of every theorem in the manuscript.

## Reproduction

Extract the archive, verify its internal manifest, and use the pinned Lean/Mathlib environment. With the matching Mathlib build and extracted directory on `LEAN_PATH`, run:

```sh
set -e
for m in FanoutRankBound CoordinateColumnRank CoordinateFanoutRank CoordinateLeafRank CategoricalHitCoupling CategoricalHitCount FrobergMinorCertificate FrobergActualRank FrobergSyzygy FrobergGeneralMatrix FrobergGenericBound AllRTruncationPositivity GlobalLowInputRatioScalar; do
  lean -j1 -DwarningAsError=true -o "$m.olean" "$m.lean"
  leanchecker -v "$m"
done
python3 -B verify_four_input_star.py
python3 -B verify_global_low_input_ratio.py
```

The included strict and native logs record the compilation and replay outputs. Use the outer SHA-256 manifest to verify the distributed files and the internal archive manifest to verify individual source and receipt files.
