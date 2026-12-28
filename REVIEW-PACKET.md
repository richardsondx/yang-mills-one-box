> **Superseded by [Nshipyard’s one-box preprint v1](https://github.com/Nshipyard/preprint/tree/main/preprints/one-box), 28 December 2026.** [Read the revised PDF](https://github.com/Nshipyard/preprint/blob/main/preprints/one-box/paper.pdf) or [review the changes](https://github.com/Nshipyard/preprint/blob/main/preprints/one-box/REVIEW.md). The revision replaces the numerical monotonicity check with exact bounds and limits the theorem to periodic spatial doublings. The continuum starting condition remains open.
>
> This repository preserves the earlier draft. Please direct corrections to [Nshipyard/preprint](https://github.com/Nshipyard/preprint/issues).

# Review packet: the one-box transfer for Yang-Mills

Prepared Dec 25, 2026, as Fix 4 of Richardson's six-fix order.
This packet is a draft for Richardson's approval.
Nothing in this folder has been sent to anyone.

## Dead ends, stated first

- No human has reviewed any step of this argument.
- One AI referee read the first paper and reported it correct.
- That read came before the threshold sharpening.
- The Episteme channel has answered zero of about four approaches.
- Two inputs of the argument rest on paper only.
- One of those two is the fit of the hypotheses to Wilson theory.
- The other is the assembly of the full theorem.
- This packet does not claim the mass gap is solved.

## What this packet asks

- Please read two papers and their Lean files.
- Please give a verdict on each of the eleven steps.
- A verdict can be: correct, correct with repairs, gap, or wrong.
- A general impression does not help us.
- The two paper-only inputs matter most.
- Section 5 below says exactly what checking each one takes.

## 1. The argument in plain words

- Take a lattice theory on boxes with periodic sides.
- The theory must meet two assumptions, named (S) and (T) below.
- Measure one number in one box: the excited weight U.
- U counts how much the box's states above the vacuum contribute.
- If U is small enough in that one box, a bound follows.
- Every box built by repeated doubling then has a spectral gap.
- The gap bound does not shrink as the box grows.
- So "all boxes" becomes "one box".
- In four dimensions, small enough means U at most 0.0099.
- That number comes from the sharpening in the second paper.

## 2. The claim at its true strength

- The transfer is a reduction, not a solution.
- If every step holds, one hard question replaces another.
- The remaining question is called Clause 1 in our records.
- Clause 1 asks whether one box of fixed physical size meets U at
  most 0.0099 at every lattice spacing, toward the continuum.
- Clause 1 is unproved.
- The transfer can be fully correct while Clause 1 stays open.
- Constructing the continuum limit is a separate problem again.
- This packet asks for review of the transfer only.
- Novelty is not claimed. Section 6 states that question openly.

## 3. The two assumptions

- (S) Symmetry: the partition function Z is unchanged when two
  sides of the box are swapped.
- (T) Positive transfer matrix: for each choice of widths there is
  a positive, self-adjoint, trace-class operator whose eigenvalues
  l_0 >= l_1 >= ... >= 0 satisfy Z(w, t) = sum over n of l_n(w)^t
  for every integer t >= 1.
- In a gauge theory the states are gauge-invariant states only.
- Winding states are included. Static-charge sectors are excluded.
- Energies are E_n = -ln l_n.
- The excited weight is X(w; t) = ln Z(w, t) + t E_0(w), >= 0.
- U(L) is X with all widths 2L and time L.

## 4. The eleven steps, with grades

Grades: **proved** means a complete proof exists on paper.
**Lean-checked** means a Lean theorem with only standard axioms,
sometimes taking earlier steps as hypotheses.
**Paper-only** means asserted or sketched on paper, not checked.
**Unproved** means the paper itself names it as unproved.
Every step is unreviewed by a human, whatever its grade.

1. **Assumptions (S) and (T) hold for the Wilson action**, for any
   compact gauge group, and for nearest-neighbour O(N) models.
   The paper cites Osterwalder-Seiler and Luescher for positivity
   of the transfer matrix in temporal gauge.
   Grade: **paper-only**. This is paper-only input one, section 5.

2. **Fact F1**: exp X(w; 2t) - 1 <= (exp X(w; t) - 1)^2, and X
   does not increase in t. A sum of squares is at most the square
   of the sum.
   Grade: **proved** on paper; **Lean-checked** as `OneBox.double`.

3. **Fact F2**: a function C_R(a) >= 0, nonincreasing in a, exists
   with b C_R(a) - a C_R(b) = X_R(b; a) - X_R(a; b) for all a, b.
   This is identity (*). The paper proves it through convexity of
   ln Z in a side length. C_R is the finite-size shift of the
   vacuum energy.
   Grade: **proved** on paper; **Lean-checked** as
   `Inputs.casimir`, which proves (*), C >= 0, and C nonincreasing
   from four hypotheses, with no convexity assumption.
   The four hypotheses: side-swap symmetry of ln Z; X >= 0; X
   nonincreasing in time; h(b)/b bounded below.
   That these four follow from (S) and (T) is **paper-only**.
   Identity (*) and the properties of C are the two inputs the
   first Lean file took as hypotheses, now checked in Lean.

4. **Growth lemma**: X_R(4a; a) <= 4 X_R(2a; a).
   Grade: **proved** on paper; **Lean-checked** as
   `OneBox.growth`, taking two instances of (*) and C(2a) <= C(a)
   as hypotheses, which step 3 now supplies in Lean.

5. **Sharper lemma**: X(4a; a) <= 2 X(2a; a) + X(4a; 2a), giving
   the recursion U(2L) <= Phi_d(U(L)) and the weaker thresholds:
   U <= 0.086 in d = 2, 0.030 in d = 3, 0.0099 in d = 4.
   Grade: the lemma's core is **Lean-checked** as `Sharp.widen`.
   The claim that Phi_d(U)/U^2 is nondecreasing is **paper-only**:
   the paper says it was checked on a grid, not proved.
   The 408 exact tests on other models are numerical evidence.
   They are not a proof step.

6. **The step**: raise the d-1 widths from 2L to 4L one at a time.
   Each use of the lemma costs a factor 4, giving Q = 4^(d-1).
   Then double the time with F1.
   Grade: **paper-only**. No Lean file assembles the d-1 uses.
   This is part of paper-only input two, section 5.

7. **Contraction and the gap bound**: with w_k = Q U(2^k L), the
   step gives K w_k <= (K w)^(2^k), and one excited state alone
   then forces E_1 - E_0 >= (1/L) ln(1/(K w)) for every k.
   Grade: **Lean-checked** as `OneBox.contract` and `OneBox.gap`,
   each taking step 6's inequality as a hypothesis.

8. **The full theorem assembly**: steps 1 to 7 composed into the
   theorem as stated, with its table of sufficient conditions.
   The original table: U <= 1/20, 1/300, 1/5000 for d = 2, 3, 4.
   The sharpened table: U <= 0.086, 0.030, 0.0099.
   The assembly also covers boxes with other widths, and the
   partition-function form U = -ln p_0 with p_0 >=
   Z(2L,...,2L; 2L) / Z(2L,...,2L; L)^2.
   Grade: **paper-only**. This is paper-only input two, section 5.

9. **Passage to infinite volume**: connected time-direction
   correlations decay at a box-independent rate in periodic boxes.
   This passes to any infinite-volume limit taken along periodic
   boxes whose time extent grows.
   Grade: **paper-only**, and conditional as stated: it takes the
   limit as given. Uniqueness of the state for other boundary
   conditions is not proved. An area law is not proved.

10. **The strong-coupling anchor**: for the SU(2) Wilson action at
    0 < beta <= 0.049, the L = 2 box has U <= 0.0099, so the
    theorem's hypothesis is not empty for SU(2).
    Grade: **paper-only**, with one piece **Lean-checked**
    (`Sharp.excited`, the eigenvalue-domination inequality).
    The final numeric evaluation was done by code (`strong.py`).
    It was not independently rerun for this packet.
    This step concerns Clause 1's weak-coupling corner.
    It is not part of the transfer itself.

11. **The remaining inequality**: Clause 1 would follow if
    running x melting >= c V, with c and C independent of the
    spacing. The implication, given the inequality, is
    **Lean-checked** as `Sharp.reach`.
    Grade: the inequality itself is **unproved**. The paper calls
    it a restatement in one inequality, not a weaker problem.
    It belongs to Clause 1, not to the transfer.

### Status counts

- Proved on paper: 2 steps (steps 2 and 3).
- Lean-checked at core: 5 steps (steps 2, 3, 4, 5, 7), counting
  each step once by its strongest grade.
- Paper-only: 5 steps or parts (steps 1, 6, 8, 9, and the
  hypothesis derivation inside step 3).
- Unproved, named by the paper itself: 1 (step 11's inequality).
- Steps 10 and 11 sit beside the transfer, not inside it.
- Human review of any step: none.

## 5. The two paper-only inputs, and what checking each takes

### Input one: the hypothesis fit for the Wilson action

- What it claims: the Wilson action's transfer matrix, as built in
  the cited literature, satisfies (S) and (T) exactly as stated.
- It also claims the four hypotheses of step 3 follow from (S)
  and (T).
- What checking takes:
  - Read the temporal-gauge construction in Osterwalder-Seiler
    and in Luescher, clause by clause against (T).
  - Positivity and self-adjointness on the gauge-invariant
    Hilbert space.
  - Trace-class at fixed widths, including infinite volume per
    width.
  - The identity Z(w, t) = sum over n of l_n(w)^t, for every
    integer t >= 1.
  - The sector statement: winding states in, static charges out.
  - Then derive the four hypotheses of `Inputs.casimir` from (S)
    and (T), in writing.

### Input two: the full theorem assembly

- What it claims: steps 1 to 7 compose into the theorem as
  stated, with the constants in both tables.
- What checking takes:
  - The step bookkeeping: each width raising is legal at fixed
    other widths and fixed time.
  - The factor: 4 per width in the original lemma, and the
    sharper recursion's constants in the second paper.
  - A proof, or a repair, of the claim that Phi_d(U)/U^2 is
    nondecreasing. This is the one place the sharpening rests on
    a grid check instead of a proof.
  - The extraction of the single-state bound from X.
  - The other-widths extension.
  - The partition-function identity p_0 >= Z(2L,...,2L; 2L) /
    Z(2L,...,2L; L)^2, with the volume-cancellation claim.

### A third paper-only item, smaller

- Step 9, the infinite-volume passage, is also paper-only.
- Checking it takes: that the correlation-decay statement follows
  from the uniform gap bound in the boxes, and that the class of
  limits named is stated narrowly enough for the claim made.

## 6. The novelty question, stated openly

- The paper does not claim novelty.
- It names the closest known work itself:
  - Ebel, Kennedy and Rychkov, arXiv:2506.03247.
  - Kennedy and Rychkov, arXiv:2107.11464.
  - Ebel, arXiv:2401.04229.
- Older finite-volume criteria: Dobrushin-Shlosman, Simon-Lieb,
  and Knabe.
- The paper's own words: "A specialist should check whether the
  theorem is folklore."
- Please check the theorem against those neighbours first.
- If it is already known, that answer helps us too.

## 7. Who this packet needs, and what a useful review is

- Field: lattice gauge theory, or constructive field theory.
- The reviewer needs the transfer-matrix literature at hand.
- A useful review gives one verdict per step, eleven in all.
- Each verdict names the exact line or claim it turns on.
- Repairs are welcome where a step is close.
- A review of only the two inputs in section 5 still helps.
- A review of only the novelty question in section 6 still helps.

## 8. What is attached

- ONE-BOX.md: the first paper, Dec 22, 2026.
- THRESHOLD.md: the sharpening, Dec 22, 2026.
- OneBox.lean, Inputs.lean, Sharp.lean: the Lean files.
- The Lean logs: every checked theorem depends only on the
  standard axioms (propext, Classical.choice, Quot.sound).
- No `sorry` axioms appear in the logs.
- TRANSFER-REVIEW.md: the graded step list this packet follows.

## 9. Standing limits on every claim here

- Grades report what checking exists. No step was re-derived for
  this packet.
- No number in this packet comes from a simulation.
- The programme's error gate (Fix 3) governs simulation numbers.
- It does not apply here, because this packet quotes none.
- The transfer can be right while the route still fails later.
- Clause 1, the scale certificate, and the continuum limit all
  stay open after a clean review of this packet.
