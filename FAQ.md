# Skeptical FAQ

The Atlas asks how close three measurements can come to giving uniform outcomes.
The two message papers ask what a receiver can still distinguish when four fixed
measurements give exactly uniform outcomes.

### Did you solve MUB(6)?

No. Two 2026 preprints report proofs that three is the maximum number of mutually unbiased
bases in complex dimension six. [OpenAI preprint](https://github.com/openai/math/tree/main/preprints/The-maximum-number-of-mutually-unbiased-bases-in-dimension-six-September-24-2026) · [Cárdenes Wuttig and Tindall classification](https://arxiv.org/abs/2611.06917).

Our question is about one pure state and three measurements. How close to uniform can the outcomes be? [Theorems 3.1 and 3.2 of v1.6](https://doi.org/10.5281/zenodo.24829337) give both extremes of the continuous family and the value at its center.

### Then what is the actual claim?

For the isolated product triple `{Z₂⊗Z₃, X₂⊗Q₀, Y₂⊗Q₁}`, the lowest match rate is
`(24 − √6)/120`, about 17.96%. Measure two independent copies of the same pure state
in the same uniformly chosen setting. Even at the minimum they agree more often than
two fair dice (1/6). [Theorem 4.1 and Corollary 4.2 of v1.6](https://doi.org/10.5281/zenodo.24829337)
give the sharp bound and its equivalent ledger score `max f = (88 + 3√6)/100`.

### Could a different quaternionic pair admit a third unbiased vector?

For the [four bases in Proposition 8.1 of v1.6](https://zenodo.org/records/24829337/files/One_equator_three_axes_v1.6.pdf#page=28), the answer is **no**.
[Proposition 8.3, p. 29](https://zenodo.org/records/24829337/files/One_equator_three_axes_v1.6.pdf#page=29)
answers this for one pair. Theorem 1 of *Two Is the Limit* covers all pairs for
those bases. No three mutually orthogonal pure states give uniform outcomes in all four.

### Why do the papers give limits of two, four and twelve?

Each message must give all six answers with equal probability on each test.
A receiver can use a different measurement to identify the message perfectly on one copy.

- **Two** is the maximum for quaternionic pure states in dimension six.
- **Four** is the maximum when mixtures are allowed. Theorem 3 achieves it with two pure and two mixed states.
- **Twelve** is the maximum for pure states in the complex twelve-dimensional model of Theorem 4. Each test still has six outcomes, each represented by a rank-two projector.

### Does eleven mean there are only eleven codes?

No. Theorem 1 of *Eleven overlap patterns for twelve messages* counts codes after
ignoring message order and overall phases. It finds **88 isolated codes, four circles
and two six-dimensional tori**. These are 94 connected components.

The messages themselves are orthogonal. So what overlaps? Give the receiver the
partner of each message under the symmetry `J` and record how often the reader gives
each answer. Those probabilities form a 12 × 12 table. Relabeling the messages moves
the rows and columns together. Figure 1 shows the eleven patterns side by side.

By Theorem 2, two codes have the same pattern exactly when a symmetry of the four
tests followed by a continuous change through valid codes takes one to the other.
Within a flexible family, Theorems 5 and 6 decide whether a symmetry alone suffices.

### Did 128 cells finish the whole map?

The 128 cells cover the orange strip on the figure. Within it the same six moving states tie throughout. The later [v1.6 preprint](https://doi.org/10.5281/zenodo.24829337) treats the whole continuous family. Interior spokes have one crossing, while the two groups tie at every positive radius short of the tip on the 30° mirror. See [the counts on each edge and the evidence for each result](CORRIDOR.md). A single run of 10,000 pairs can dip below the wall because the wall bounds the expected match rate.

### Didn't McNulty and Weigert already prove no vector extends this triple?

Yes. [McNulty and Weigert, Theorem 1](https://arxiv.org/abs/1203.6887) proved that no state vector
gives uniform outcomes in all three bases of a mutually unbiased product triple in
complex dimension six. For the isolated triple, this implies `f < 1`. The Atlas asks
how close `f` can get to 1. The answer is the attained maximum `(88 + 3√6)/100`.
See [Acknowledgments](ACKNOWLEDGMENTS.md) for the earlier work.

### Which checks can I run without requesting access?

The [ledger and numerical example](README.md#start-in-five-minutes) run from this repository.
The two message preprints use computer-assisted proofs and provide public checks.
Neither has been peer reviewed.

| Read on Hexagon | Verification files on Zenodo |
| --- | --- |
| [Two Is the Limit](https://hexagonmath.org/2612.09291v1), Section 13 | [Catalogue and message limits](https://doi.org/10.5281/zenodo.25658740) |
| [Eleven overlap patterns for twelve messages](https://hexagonmath.org/2612.09292v1), Section 16 | [Classification and angles](https://doi.org/10.5281/zenodo.25658723) |

The companion checks run on their own, but completeness depends on the catalogue
in the first paper. For a full replay, extract the archives separately and follow
both guides. Keep the first ZIP intact for the companion’s optional cross-check.

The earlier [v1.5.1 record](https://doi.org/10.5281/zenodo.24805044) is public.
Its reader files are restricted, even though v1.6 describes them as open.
The full-map certificates are private.

### Why should I believe the upper bound rather than just the attainment?

For readers with the v1.5.1 archive, `python -B verify.py published` includes the original
v1.3 calculation. That part of the replay uses a
standard-library-only Python verifier that loads a stored exact PSD certificate `Q` and checks,
in exact arithmetic, that `ztilde(v)ᵀ Q ztilde(v) = G_hom(v)·|v|⁴` as a polynomial identity
(full symbolic expansion, not sampling) and that `Q` is PSD on the complement of its exact
kernel. If both hold, `max f ≤ W` follows.

### The dimensions 441, 432, 370 appear in different places. Do they cohere?

Yes; they are three distinct objects. `Q` is the `441×441` exact Veronese (degree-4 `Sym⁴`)
certificate matrix. It has an exact `71`-dimensional kernel. The PSD check therefore runs on the
congruence block `S = WᵀQW` of dimension `441 − 71 = 370` (the verifier reports
`370/370 rows` strictly diagonally dominant). The `432` is unrelated to those sizes: it is the
order of the triple's symmetry group, over which the closure that produces `Q` is deterministic.

### Does the verifier rebuild the certificate, or just check a stored one?

It checks a stored one, and says so plainly. `Q` ships in the bundle; the verifier imports
nothing from the construction pipeline, reruns no group BFS or solver, and rebuilds the
canonical triple from first principles before checking. That is the strong answer to the
referee question: the trusted base is "this stored matrix has these exact properties," and the
properties are machine-checkable.

### The certificate has a 2095-digit denominator. Is that a red flag?

It is the honest size of the exact object. The certificate solves a linear system whose Bareiss
pivot determinant lands in the denominators; the big integer is that determinant, not
obfuscation. The artifact records the hash of the exactified solution it was assembled from,
which matches the value committed in the certificate run, so the stored `Q` is byte-bound to
the run that produced it.

### Couldn't this be a plausible-looking false positive, like so many MUB(6) attempts?

That risk is exactly why the atlas exists and why nothing is labeled above its true evidence
level. The load-bearing claim is `exact`/`kernel`, not numerical. The numerical results
(d=10, d=24) are labeled `float`/`60-digit` and are explicitly *not* proof. If you find a gap,
that is the most useful possible contribution; please open an issue.

### Why Lean for only part of it?

The combinatorial board layer is in the Lean kernel today (`{propext, Quot.sound}` axioms, no
mathlib, no `native_decide`). The analytic chain (the PSD certificate, the local interval
bound) is `exact` in Python but not yet in Lean. Carrying more of it into the kernel is an open
brick (B4) and a great contribution.

### Isn't this just Lean? Why the receipts at all?

No, and the receipts are not a replacement for Lean; they sit *around* it. **Lean proves; the
receipts record provenance.** Lean answers "does this theorem follow inside the kernel from these
definitions and axioms?", which is one of the strongest evidence engines there is. It does not, by
itself, certify the Python exact-arithmetic verifier, the stored certificate file, the SHA-256
manifest, the Zenodo deposit, the relation between the manuscript theorem and the artifact bundle,
whether a rerun was independent, or the honest status label of each claim. The atlas's AIIR
research-evidence layer binds all of that to each claim. If Lean is the court-certified witness,
the receipt is the case file: claim, non-claims, witness, exhibits, hashes, who has independently
checked it, current evidence status, and the next gate. A Lean proof is the strongest exhibit the
case file can hold; the case file is still useful. Here the board layer *is* a Lean exhibit
(`atlas_status: kernel_checked`); the analytic wall is an exact-arithmetic exhibit
(`self_verified_exact`), pending an independent rerun.

### What stops two people redoing the same work?

Nothing formal, by design. Claiming a brick is a comment, not a lock. For the verification
bricks, *independent duplication is the point*: two from-scratch checks of the same certificate
in different systems is stronger than one.

### Can the atlas points or the reproduction counts be gamed?

The intrinsic points come from a node's evidence level and status, which any reader can re-derive
from the artifact, so there is nothing to inflate there. The two counts that *could* be gamed,
`independent_reruns` and `independent_implementations`, are not free integers: each is **derived**
from a list of checkable evidence entries (who, when, and an artifact a stranger can open), and the
scorer rejects any count that does not equal the number of entries backing it. CI runs that check,
and a separate regression test (`ledger/test_score_atlas.py`) keeps the check itself from being
quietly weakened. So a number can never run ahead of the proof behind it, and no maintainer has to
police it by hand. Points are also non-financial and revocable the moment a claim breaks.

### Who is behind this and what do they get out of it?

It is published research (DOI on Zenodo) released so others can audit, extend, and own pieces.
The author's interest is a mapped wall, not credit for the whole problem. The framing is
deliberate: smaller claim, easier check, open ownership. If that posture ever slips in
practice, call it out in an issue.

### Is AI use allowed here?

Yes. AI-assisted search, explanation, code drafting, and notebook exploration are welcome;
[`qiskit_game/PLAY-WITH-AI.md`](qiskit_game/PLAY-WITH-AI.md) gives one no-install route. The rule
is not "no AI." The rule is "label the evidence." A model's argument is not a certificate, but
an artifact it helps produce can count if others can run or check it. If the AI interaction is part
of the route, include the prompt, transcript, or a short note so others can reproduce what you did.

### I think the whole framing is wrong / the functional is the wrong object / the triple is unnatural.

Good, write that up. A reasoned critique of the framing, with a concrete alternative, is a
document-class brick and goes in the atlas. The map improves by disagreement in the open.
