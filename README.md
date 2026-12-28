> **Superseded by [Nshipyard’s one-box preprint v1](https://github.com/Nshipyard/preprint/tree/main/preprints/one-box), 28 December 2026.** [Read the revised PDF](https://github.com/Nshipyard/preprint/blob/main/preprints/one-box/paper.pdf) or [review the changes](https://github.com/Nshipyard/preprint/blob/main/preprints/one-box/REVIEW.md). The revision replaces the numerical monotonicity check with exact bounds and limits the theorem to periodic spatial doublings. The continuum starting condition remains open.
>
> This repository preserves the earlier draft. Please direct corrections to [Nshipyard/preprint](https://github.com/Nshipyard/preprint/issues).

![Yang–Mills — One Box](brand/banner.png)

# One-box transfer for the Yang–Mills mass gap

**Conditional reduction · Open for review**  
The argument transfers a bound from one box to larger boxes. Establishing the starting bound remains open.

[Read the paper](ONE-BOX.md) · [Review the argument](REVIEW-PACKET.md) · [Explore the threshold](THRESHOLD.md) · [Inspect the Lean code](OneBox.lean)

## What this is

- A short argument about the mass gap in lattice gauge theory.
- The argument is a transfer: it moves a hard question from
  every box to one box.
- This repo holds the paper, its sharpening, the Lean files,
  and a review packet asking for human review.
- No human has reviewed any step yet. That is the point of
  publishing it.

## The claim, at its true strength

- The claim is a reduction, not a solution.
- If one box of the theory has excited weight U at most
  0.0099, every larger box built by doubling has a spectral
  gap bounded below.
- The bound does not shrink as the box grows.
- Whether a box of the real theory meets that condition at
  every lattice spacing is a separate question.
- We call that question Clause 1. Clause 1 is unproved.
- The continuum limit is a separate problem again.
- This repo does not claim the mass gap is solved.

## The eleven steps and their grades

- The review packet grades each of the eleven steps.
- Proved on paper: 2 steps.
- Lean-checked at the core: 5 steps.
- Paper-only: 5 steps or parts.
- Unproved, and named as unproved by the paper itself: 1.
- Two inputs rest on paper only, and they matter most:
  the fit of the hypotheses to the Wilson action, and the
  assembly of the full theorem.
- One AI referee read the first paper and reported it
  correct, before the sharpening. No human review exists.

## What a useful review looks like

- One verdict per step, eleven in all.
- A verdict can be: correct, correct with repairs, gap,
  or wrong.
- Each verdict should name the exact line or claim it
  turns on.
- A review of only the two paper-only inputs still helps.
- A check of the novelty question still helps.
- The paper names its closest known work and does not
  claim to be new. Its own words: a specialist should
  check whether the theorem is folklore.

## Files

- ONE-BOX.md: the first paper, Dec 22, 2026.
- THRESHOLD.md: the sharpening, Dec 22, 2026.
- REVIEW-PACKET.md: the step list, the grades, and what
  checking each paper-only input takes.
- OneBox.lean, Inputs.lean, Sharp.lean: the Lean files.
- inputs-lean.log, sharp-lean.log: the Lean check logs.
  The checked theorems use only the standard axioms.

---

[Project artwork](brand/README.md)
