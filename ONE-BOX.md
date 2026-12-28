> **Superseded by [Nshipyard’s one-box preprint v1](https://github.com/Nshipyard/preprint/tree/main/preprints/one-box), 28 December 2026.** [Read the revised PDF](https://github.com/Nshipyard/preprint/blob/main/preprints/one-box/paper.pdf) or [review the changes](https://github.com/Nshipyard/preprint/blob/main/preprints/one-box/REVIEW.md). The revision replaces the numerical monotonicity check with exact bounds and limits the theorem to periodic spatial doublings. The continuum starting condition remains open.
>
> This repository preserves the earlier draft. Please direct corrections to [Nshipyard/preprint](https://github.com/Nshipyard/preprint/issues).

# A one-box criterion for the mass gap that survives the continuum limit

22 Dec 2026. Private. Checked by one AI referee (verdict: proof correct, wording repairs, all applied below); no human review. Not a registered probe; it changes no count.

> **Update, 22 Dec 2026.** `../threshold/THRESHOLD.md` weakens the condition: U <= 0.0099 is enough in d=4 (0.030 in d=3, 0.086 in d=2), not 1/5000. Identity (*) and the properties of C are now checked in Lean there. The proof below is unchanged.

## 1. Setting

A lattice model in d dimensions on periodic boxes with integer sides. Z(a_1,...,a_d) is its partition function. Assumptions:

- **(S) Symmetry.** Z does not change when two sides are swapped.
- **(T) Positive transfer matrix.** For each choice of d-1 widths w there is a positive, self-adjoint, trace-class operator with eigenvalues l_0(w) >= l_1(w) >= ... >= 0, l_0 > 0, and Z(w,t) = sum_n l_n(w)^t for every integer t >= 1.

Bonds and plaquettes are counted once per site and direction, so sides 1 and 2 are well defined. For beta >= 0, both hold for nearest-neighbour O(N) models with weight exp(beta s.s'), and for the isotropic Wilson action with any compact gauge group (temporal gauge, with the projection on gauge-invariant states inside the operator; positivity is Osterwalder-Seiler, Luscher). Energies are E_n = -ln l_n.

**Excited weight.** X(w; t) = ln sum_n (l_n(w)/l_0(w))^t = ln Z(w,t) + t E_0(w) >= 0.

It is zero only when the vacuum alone contributes. It counts **every** state of the periodic box (gauge-invariant states in a gauge theory, winding states included; static-charge sectors are not included).

## 2. Two facts

**(F1)** exp X(w; 2t) - 1 <= (exp X(w; t) - 1)^2, since a sum of squares of nonnegative numbers is at most the square of their sum. X(w; t) does not increase with t.

**(F2)** Fix all sides except two, call them R, and write X_R(a; b) for width a and time b. There is a function C_R(a) >= 0, not increasing in a, with

    b C_R(a) - a C_R(b) = X_R(b; a) - X_R(a; b)     for all a, b.      (*)

*Proof.* Put h(a) = -E_0(a). By (S), ln Z = b h(a) + X(a; b) = a h(b) + X(b; a). Divide by b and let b grow: X(a; b)/b tends to 0, so h(a) = lim [a h(b)/b + X(b; a)/b].
Existence of p = lim h(b)/b: by (T) and Cauchy-Schwarz (Holder), ln Z(a,b) is convex in a, so h is convex and h(b)/b has a limit in (-inf, inf]; it is finite because X >= 0 gives a h(b)/b <= h(a) + o(1).
Hence C(a) := h(a) - p a = lim_b X(b; a)/b exists, is >= 0, and does not increase with a, because X(b; a) does not. Substituting h = p a + C in the two expressions for ln Z gives (*). QED

C_R is the finite-size shift of the vacuum energy (Casimir energy).

## 3. Growth lemma

**Lemma.** X_R(4a; a) <= 4 X_R(2a; a) for every a and R.

*Proof.* Write v = exp X_R(a; 2a) - 1. From (*) with b = 2a and C(2a) <= C(a),

    X(2a; a) = X(a; 2a) + 2a C(a) - a C(2a) >= ln(1+v) + a C(a).

From (*) with b = 4a, dropping -a C(4a), and (F1),

    X(4a; a) <= X(a; 4a) + 4a C(a) <= ln(1+v^2) + 4a C(a).

Since 1 + v^2 <= (1+v)^4, the right side is at most 4 [ln(1+v) + a C(a)] <= 4 X(2a; a). QED

## 4. Theorem

Let Q = 4^(d-1), and let U(L) = X(2L,...,2L; L): all d-1 widths 2L, time L.

**Step.** U(2L) <= ln(1 + (exp(Q U(L)) - 1)^2).

*Proof.* Raise the d-1 widths from 2L to 4L one at a time at fixed time L. Each time the lemma applies, with R the other widths, and costs a factor 4. So X(4L,...,4L; L) <= Q U(L). Doubling the time and (F1) give the claim. QED

**Theorem.** Put w = Q U(L) and K = Q ((e^w - 1)/w)^2. If K w < 1 for one box, then for every k >= 0 the box with all widths 2^(k+1) L has

    E_1 - E_0 >= (1/L) ln(1/(K w)).

*Proof.* With w_k = Q U(2^k L), the step gives w_{k+1} <= Q (e^{w_k}-1)^2 <= K w_k^2, so K w_k <= (K w)^(2^k). One excited state alone has exp(-2^k L (E_1-E_0)) <= e^{U(2^k L)} - 1 <= 2 w_k/Q <= (K w)^(2^k), as K >= Q >= 4 and U < 1. Take logarithms. QED

The bound does not depend on k. (For U = 0 there is nothing to prove.)

**Other widths.** The same proof gives X_R(ca; a) <= c X_R(2a; a) for every c >= 2 with ca an integer: X(ca; a) <= X(a; ca) + ca C(a), with X(a; ca) <= X(a; 2a), and X(2a; a) >= X(a; 2a) + a C(a). So widths between 2^k L and 2^(k+1) L are covered too, with slightly worse constants.

**Infinite volume.** What is proved here: in these periodic boxes, connected time-direction correlations of gauge-invariant observables decay at a rate that does not depend on the box. It passes to any infinite-volume limit taken along periodic boxes whose time extent grows as well. Not proved here: uniqueness of the infinite-volume state for other boundary conditions, and an area law.

| d | Sufficient condition on one box |
|---|---|
| 2 | U <= 1/20 |
| 3 | U <= 1/300 |
| 4 | U <= 1/5000 |

**Partition functions only.** If p_n are the normalised weights at time L, then U = -ln p_0 and p_0 >= sum p_n^2 = Z(2L,...,2L; 2L)/Z(2L,...,2L; L)^2. So it suffices that

    -ln [ Z(2L,...,2L,2L) / Z(2L,...,2L,L)^2 ] <= the number in the table.

## 5. Why it can survive the continuum limit
The bulk free energy cancels in that ratio: both sides cover the same volume. There is no boundary, so there is no boundary sum to diverge. The gap bound is a number divided by L. If one physical box size satisfies the condition at every spacing, the gap is bounded below in physical units at every spacing.

## 6. What it does not do
It does not show that the condition is ever met near the continuum. That is now the whole question on this route.

Existence and nontriviality of the continuum limit are separate problems, as is the choice of physical scale.

The criterion is a **reduction**, not a weaker statement than the gap. If the theory has a uniform gap and a reasonable density of states, U(L) tends to 0 and the condition holds in some box. What is gained is that "all boxes" becomes "one box".

## 7. Relation to known work
A short search found no statement of this theorem. Novelty is **not** claimed. Closest: Ebel, Kennedy and Rychkov, arXiv:2506.03247 (halve one direction, rotate, explicit basin of the high-temperature fixed point in 2D); Kennedy and Rychkov, arXiv:2107.11464; Ebel, arXiv:2401.04229. Older finite-volume criteria: Dobrushin-Shlosman, Simon-Lieb, Knabe. A specialist should check whether the theorem is folklore.
