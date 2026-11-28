# A proper factor of a proposed Pell-prime candidate

The rational parts of powers of $2+\sqrt3$ form the integer sequence
$r_0=1$, $r_1=2$, $r_{j+2}=4r_{j+1}-r_j$. A proposed very large prime
candidate in this sequence has the small proper factor $1310719$.

Prove all clauses of [Target.lean](Target.lean): divisibility at index 65536,
the proper-factor bounds, and compositeness. This formalizes Corollary 5 of
[the source note](https://doi.org/10.5281/zenodo.24058057).

The written proof reduces a doubling identity modulo 1310719 through 17
residues. It should not require constructing the enormous full integer.
The recurrence in the target is the original sequence; connecting any
faster certificate to that recurrence is part of the proof.

Coordinate in [shared request #97](https://github.com/the-omega-institute/trureturing-requests/issues/97).
Read the [contribution instructions](../../README.md), fork the repository,
and add `proofs/request-97/Solution.lean` and any helper modules. The target
and checking environment stay fixed.

Greathouse (2016) already excluded the candidate by a stronger search bound;
Andrews (2019) supplied the explicit factor. Preserve these credits and the
note's attribution to Haobo Ma and Wenlin Zhang. This is a formalization of
known written mathematics, not a claim to a new number-theoretic result.
