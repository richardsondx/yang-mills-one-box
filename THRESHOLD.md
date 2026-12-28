> **Superseded by [Nshipyard’s one-box preprint v1](https://github.com/Nshipyard/preprint/tree/main/preprints/one-box), 28 December 2026.** [Read the revised PDF](https://github.com/Nshipyard/preprint/blob/main/preprints/one-box/paper.pdf) or [review the changes](https://github.com/Nshipyard/preprint/blob/main/preprints/one-box/REVIEW.md). The revision replaces the numerical monotonicity check with exact bounds and limits the theorem to periodic spatial doublings. The continuum starting condition remains open.
>
> This repository preserves the earlier draft. Please direct corrections to [Nshipyard/preprint](https://github.com/Nshipyard/preprint/issues).

# The one-box condition for SU(2)

22 Dec 2026. Private, no independent review yet. Follows ONE-BOX.md; same notation. **The mass gap is not solved.**

U(L) is the excited weight of the box with widths 2L and time L. One-box theorem: U(L) below a threshold in one box gives a gap in all boxes 2^k larger.

## 1. A 50 times weaker condition is enough

**Lemma.** X(4a; a) <= 2 X(2a; a) + X(4a; 2a), at any fixed other widths.

*Proof.* From (*) of ONE-BOX.md,
X(4a; a) - 2 X(2a; a) = [X(a; 4a) - 2 X(a; 2a)] + 2a C(2a) - a C(4a).
The bracket is <= 0, because ln(1+v^2) <= 2 ln(1+v). Next, (*) at width 2a gives 4a C(2a) - 2a C(4a) = X(4a; 2a) - X(2a; 4a), and C(4a) <= C(2a), so 2a C(2a) <= X(4a; 2a). QED

Since X(4a; 2a) <= ln(1 + (e^Y - 1)^2) with Y = X(4a; a), this reads Y - ln(1 + (e^Y - 1)^2) <= 2X. The left side increases for e^Y <= sqrt 2, and Y <= 4X from the old lemma, so for 4X <= (ln 2)/2 Y is at most the small root Y(X) = 2X + O(X^2). Apply this d-1 times and then double the time. Call the result Phi_d(U), so U(2L) <= Phi_d(U(L)). Phi_d(U)/U^2 increases (checked on a grid, not proved), so Phi_d(U) < U is enough, and

    gap >= (1/L) ln( U / Phi_d(U) )   for widths 2^(k+1) L, every k >= 0.

| d | Old condition | New condition |
|---|---|---|
| 2 | U <= 1/20 | U <= 0.086 |
| 3 | U <= 1/300 | U <= 0.030 |
| 4 | U <= 1/5000 | **U <= 0.0099** |

408 exact tests (Ising, Potts, clock, random reflection-positive models), no violation. The largest ratio of the two sides is 0.9999, so this lemma cannot be improved much without new input.

**The two inputs that were only on paper are now in Lean** (`Inputs.lean`): C >= 0, C nonincreasing, and (*). The new proof needs no convexity: h(b)/b tends to its infimum. Still only on paper: that the lattice models satisfy the symmetry and transfer-matrix hypotheses, and the assembly of the full theorem.

## 2. What the condition means physically
A box of time L is a gas at temperature T = 1/L. With widths 2L, up to finite-volume effects,

    U = 8 p / T^4.

So the condition is: **at one temperature, the pressure is below about 0.00124 T^4.** For massless photons U = 8 pi^2/45 = 1.75 at every temperature, so U(1) in its massless phase never qualifies. SU(2) qualifies if it confines: below the transition the pressure is exponentially small.

## 3. Where SU(2) should meet it
- **Estimate** (free glueballs with literature masses, box momenta and winding strings included): U = 0.0099 at T/Tc = 0.665. That is a box about 3.0/Tc wide, near 2 fm. With masses 10 percent lower, 0.627. The old condition needed 0.45.
- **Published lattice data**, Caselle, Nada and Panero, arXiv:1505.01106 (SU(2), confined phase; at these temperatures only two spacings, Nt = 5 and 6): p/T^4 is about 0.0011 at T/Tc = 0.68 and 0.0013 at 0.70, so 8p/T^4 crosses 0.0099 near 0.69. These values were read from plots by a converter and are approximate. Their boxes are wide (9 to 12 times the time length), so winding strings do not contribute there.

So the earlier claim that the condition is out of reach of simulations no longer holds. It is within published precision. This is numerical evidence at two spacings, not a proof at every spacing.

## 3b. Does the box stay the same physical size? (measured here)
V = -ln[Z((2L)^4)/Z((2L)^3 x L)^2] by integrating the plaquette in beta. Scale from literature values of the transition coupling, recalled.

| Lattice L | V = 0.3: T/Tc | V = 1: T/Tc | V = 1: box width x Tc |
|---|---|---|---|
| 2 (scale extrapolated) | 0.786(7) | 0.919(2) | 2.18 |
| 3 | 0.851(22) | 0.951(8) | 2.10 |
| 4 | 0.70(12) | 0.915(21) | 2.19 |

- At V = 1 the box size agrees within 5 percent while the spacing halves. No sign of the box growing in physical units.
- At V = 0.3 the L = 3 and L = 4 values differ by 19 percent, outside the pinned 15 percent but only 1.2 standard errors. This row does not test scaling well.
- The threshold V near 0.01 to 0.02 is **not** resolved here for L = 3 or 4 (errors about 0.08 and 0.16). For L = 2 it is crossed near beta = 1.
- Pinned P3 (V = 0.3 near T/Tc of 0.95 to 1.05) was wrong: the value is about 0.85 at L = 3. It left out heavier glueballs and winding strings. The fuller estimate gives 0.88 (and is too high near the transition: 1.06 against 0.92 to 0.95 at V = 1), but it was made after P3, though before this analysis.
- These are coarse lattices, well short of the continuum.
- The flow exponent c = -dlnV/dln l of section 5 is positive wherever it was resolved: between 3.9 and 11, falling as V grows.

## 4. Proved for SU(2) at strong coupling
**Proposition.** For the isotropic SU(2) Wilson action in 4D with weight exp(beta sum_p (1/2) tr U_p) and 0 < beta <= 0.049, the box with L = 2 has U <= 0.0099. So the transfer matrix has a gap bounded below in all boxes of width 4 * 2^k.

*Proof.* Write T = S^(1/2) K S^(1/2): S = exp(beta sum of the N = 192 spatial plaquettes), K the temporal kernel with the gauge projection, divided by its value on constants. K has eigenvalue product a_j = I_(2j+1)(beta)/I_1(beta) over links.
(i) l_n(T) <= sup S * l_n(K) <= e^(192 beta) l_n(K).
(ii) l_0(T) >= <1, T 1> >= (integral of S^(1/2))^2 >= 1 by Jensen, as plaquettes have mean zero.
So e^U - 1 <= e^(384 beta) (Tr K^2 - 1).
(iii) Tr K^2 - 1 sums, over nonzero spin assignments, the product of a_j^2 times the number of invariants. A gauge-invariant assignment has no endpoint, so its support is a union of connected sets with all degrees >= 2. The 4^3 periodic lattice is the 6-cube graph: 192 edges, 240 four-cycles, 2560 six-cycles, no such set with 5 edges, and with 6 edges only the six-cycles. Sets with n >= 7 edges are at most 192 (10e)^n in number, each edge weighing at most q = sum_j (2j+1)^2 a_j^2. Hence
Tr K^2 - 1 <= exp(240 r_4 + 2560 r_6 + 192 (10 e q)^7/(1 - 10 e q)) - 1, with r_n = sum_j a_j^(2n).
At beta = 0.049 the right side times e^(384 beta) is below e^0.0099 - 1 (`strong.py`). QED

This is far from the continuum, and gaps at strong coupling are long known. It shows that the hypothesis is not empty for SU(2).

## 5. Where Yang-Mills has to enter
Let V = -ln[Z((2L)^4)/Z((2L)^3 x L)^2] >= U. Exactly, on the lattice,

    dV/dbeta = N_p (u_hot - u_cold),

the number of plaquettes in (2L)^4 times the difference of mean plaquettes in the short and the long box. Where V depends only on the physical size l = L a(beta),

    - dV / d ln l  =  [ d beta / d ln(1/a) ]  x  [ N_p (u_hot - u_cold) ].
                          running                    melting

The first factor is the running coupling, positive because the group is non-Abelian. The second is how much heating the box melts the gluon condensate.

**The inequality still to be proved:** from some fixed physical size l_1 on, until V falls below 0.0099,

    running x melting >= c V,   with c > 0 and V(l_1) <= C, both independent of the spacing.

Then V falls at least like l^(-c), and passes the threshold at a finite size (`Sharp.reach`).
- Massless U(1): no running, so V stays constant. Our earlier control showed this (V about 6 to 8 at two sizes).
- SU(2) with massless matter: V levels off at a positive constant, so melting must vanish at large size. A proof must fail there.
- The bound V(l_1) <= C is itself not available: the outside construction has no cutoff-uniform upper bound for these ratios.

This is a restatement in one inequality, **not** a weaker problem. Its value is that both ingredients appear explicitly and both factors can be measured.
