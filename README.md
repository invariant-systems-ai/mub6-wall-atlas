# The MUB(6) Wall Atlas

Two fair dice match about 1,667 times in 10,000 rolls. How close can two independent copies of the same pure quantum state come? Pick a spot on the map to choose three measurements. On each trial, choose one measurement uniformly at random and use it on both copies. The **wall** at that spot is the lowest average match rate any pure state can reach.

**[Meet the states that reach the wall](CORRIDOR.md)**

[![Counts of states reaching the minimum at the center, two corners and the marked strip](assets/corridor.png)](CORRIDOR.md)

The numbers on the picture count states that tie. The lowest wall in the continuous family is about **1,708 expected matches** per 10,000 pairs. At the center it is **1,746**. The orange strip is enlarged for visibility.

On the 15° spoke, six states win, then twelve tie, then the other six win as the pin moves outward. The crossings approach radius 0.6713 near 30°. On the 30° mirror, both groups tie all the way from just outside the center to just short of the tip.

[**One equator, three axes** (v1.6)](https://doi.org/10.5281/zenodo.24829337) gives the argument for the full map.
The preprint has not been peer reviewed. Its computational certificates for the full map are private.
The [v1.5.1 reader](https://doi.org/10.5281/zenodo.24805044) described as open in v1.6 is now restricted,
as are the files for [v1.4](https://doi.org/10.5281/zenodo.24640236) and [v1.3](https://doi.org/10.5281/zenodo.24637309).

## How many messages can four measurements hide?

Imagine four buttons. Press any one and all six answers are equally likely, whichever
message was sent. How many messages can a receiver still tell apart perfectly with
a different measurement on one copy?

The answer depends on which states the sender can use. The first two rows use the
[four fixed bases in Proposition 8.1 of v1.6](https://zenodo.org/records/24829337/files/One_equator_three_axes_v1.6.pdf#page=28).
The last row uses their complex representation. Each of the six outcomes now corresponds
to a two-dimensional subspace.

| States the sender can use | Maximum messages | *Two Is the Limit* |
| --- | ---: | --- |
| Quaternionic dimension six, pure states | **2** | Theorem 1 |
| Same four bases, mixtures allowed | **4** | Theorem 3 |
| Complex dimension twelve, pure states | **12** | Theorem 4 |

The companion classifies the twelve-message codes. Once message order and overall
phases are ignored, the codes form 94 connected components. Symmetries of the tests
group them into **11 classes**, one per weighted overlap pattern. Some patterns
contain infinitely many codes.

| Read on Hexagon | Check on Zenodo |
| --- | --- |
| [Two Is the Limit](https://hexagonmath.org/2612.09291v1) | [Message limits](https://doi.org/10.5281/zenodo.25658740) · [Download ZIP](https://zenodo.org/records/25658740/files/Two-Is-the-Limit-Verification.zip?download=1) |
| [Eleven overlap patterns for twelve messages](https://hexagonmath.org/2612.09292v1) | [Classification and angles](https://doi.org/10.5281/zenodo.25658723) · [Download ZIP](https://zenodo.org/records/25658723/files/Eleven-Patterns-Checks.zip?download=1) |

Both preprints use computer-assisted proofs. Neither has been peer reviewed.
The PDFs are CC BY 4.0. The ZIPs use the Reader Verification License.

### Check the quaternionic pair

[Proposition 8.3 of v1.6, p. 29](https://zenodo.org/records/24829337/files/One_equator_three_axes_v1.6.pdf#page=29)
rules out adding a third orthogonal unbiased state to one particular pair.
Theorem 1 of *Two Is the Limit* proves this for **every** such pair in the same quartet.

For the full check, start with Section 13 of *Two Is the Limit*. The companion relies
on that paper’s catalogue. Section 16 of the companion explains how to compare the
two ZIPs. Neither ZIP checks the earlier wall map.

---

## Where the Atlas began

The original question concerned the isolated product triple
`{Z₂⊗Z₃, X₂⊗Q₀, Y₂⊗Q₁}`. For this triple, two independent copies of the same pure
state measured in the same uniformly chosen setting agree with probability at least
**(24 − √6)/120 ≈ 17.96%**. A state attains that bound.

The ledger records the same result as a maximum of the fourth-vector feasibility score
`f`. [Theorem 4.1 and Corollary 4.2 of v1.6](https://doi.org/10.5281/zenodo.24829337) connect the two scales.

> **max f = W = (88 + 3√6) / 100**

Two 2026 preprints report proofs that the maximum number of mutually unbiased bases in
complex dimension six is three. [OpenAI preprint](https://github.com/openai/math/tree/main/preprints/The-maximum-number-of-mutually-unbiased-bases-in-dimension-six-September-24-2026) · [Cárdenes Wuttig and Tindall classification](https://arxiv.org/abs/2611.06917).

[McNulty and Weigert, Theorem 1](https://arxiv.org/abs/1203.6887) showed that no pure state
gives uniform outcomes in all three bases of a mutually unbiased product triple in complex dimension six.
The Atlas asks how close a state can get. See [Acknowledgments](ACKNOWLEDGMENTS.md)
for work by Wootters and Fields, Zauner, Bengtsson and colleagues, Jaming and colleagues,
and others.

## First time here

Start with [`START-HERE.md`](START-HERE.md) if you want the one-page route map. It points
researchers, Lean formalizers, Wolfram users, Qiskit players, and first-time contributors to the
right door without asking anyone to read the whole archive first. Prepared community launch drafts
live in [`COMMUNITY-POSTS.md`](COMMUNITY-POSTS.md).

AI-assisted exploration is welcome here. Use AI for search, explanation, drafting, code review, or
translation between systems; just keep the evidence boundary clear. Claims move only by rerunnable
artifacts: verifier transcripts, exact scripts, Lean theorems, independent ports, notebooks, or
clear written critiques.

## For researchers (verification path)

In [v1.6](https://doi.org/10.5281/zenodo.24829337), Theorems 3.1 and 3.2 cover the family bounds
and center. For the isolated triple, the proof combines an explicit state with an exact
positive semidefinite certificate on `Sym⁴`, using 432 symmetries of the triple.
See the [FAQ](FAQ.md) for the scope of the checks and `W.canonical-triple` in
[`ledger/nodes.json`](ledger/nodes.json) for the evidence behind that bound.

The original ledger entries pin the [June v1.1 bundle](https://doi.org/10.5281/zenodo.20682233) (files restricted).
The original certificate's identity is
`sha256:c6badfeb...9f0b7`, which is the hash of the **decompressed** certificate. The June manifest
`SHA256SUMS` pins the compressed file `evidence/global-wall-certificate-Q-exact.json.gz` at
`116f8e63...`, and `gunzip -c global-wall-certificate-Q-exact.json.gz | sha256sum` reproduces
`c6badfeb...` for readers who have the file. The [replay instructions below](#start-in-five-minutes)
require a copy of the restricted reader for step 3. If you work in Lean, start at
[`LEAN-LANDING.md`](LEAN-LANDING.md): the combinatorial spine is kernel-checked in `lean/`
(`lake build Mub6Lemmas`, no mathlib), with scoped first formalization bricks. The `qiskit_game/`
puzzle lab is a separate on-ramp for newcomers; you can ignore it entirely.

## Why an atlas, and why now

A numerical search for unbiased vectors can produce a near miss that looks like a solution.
The atlas records which constructions have exact certificates and which have numerical evidence,
so others can audit or extend each result.

That is what this atlas is: exact pinned-triple walls, failed extensions (negative results
matter), verifier bundles, formalized lemmas, SOS and certificate attempts, Weyl-board
structure, and carefully labeled numerical evidence. Every contribution can be local. No one
has to buy the whole story. Experts can contribute corrections without endorsing everything;
newcomers can help by running an artifact and reporting what happened.

The goal is not for one person to own the problem. **The goal is to make the wall mappable.**

## Start in five minutes

You can check the ledger and explore the wall numerically from this repository.
The exact upper-bound certificate for the isolated triple is in a separate, restricted archive.

**1. See the map (this repo, no dependencies):**

```sh
python3 ledger/score_atlas.py      # validates the ledger, prints atlas points + open frontiers
```

**2. Feel the wall numerically (this repo, needs `numpy`):** Mode B, runs from what you hold.

```sh
pip install numpy
python3 qiskit_game/src/mub6_game/feasibility.py   # self-test: the witness sits at the wall, |f(v*) - W| = 0
python3 qiskit_game/play.py                         # climb toward the wall and stall just below it
```

**3. Earlier exact checks (restricted archive).** If you already have the
[v1.5.1 reader](https://doi.org/10.5281/zenodo.24805044), run these commands from the extracted
directory with Python 3.11 or later, NumPy installed and assertions enabled.

```sh
python -B verify.py published
python -B verify.py fixed-pair
```

The first command includes the isolated complex bound. The second checks the original
quaternionic pair and excludes a third vector for that pair alone. Neither checks the
full v1.6 map. Without the archive, you can still read the proofs in [v1.6](https://doi.org/10.5281/zenodo.24829337)
and run steps 1 and 2. The numerical test illustrates the bound but cannot certify it.

## What's here

| file | what it is |
|---|---|
| [`START-HERE.md`](START-HERE.md) | The one-page route map: theorem check, Lean, Wolfram, Qiskit, contribution, and posting doors. |
| [`COMMUNITY-POSTS.md`](COMMUNITY-POSTS.md) | Prepared launch drafts for Lean, Wolfram, GitHub/GitLab, and short-form posts. |
| [`INTENT.md`](INTENT.md) | The statement of intent, in one paragraph. Quote it anywhere. |
| [`ACKNOWLEDGMENTS.md`](ACKNOWLEDGMENTS.md) | The prior work this stands on, and what is actually new here vs not. |
| [`LEAN-LANDING.md`](LEAN-LANDING.md) | The Lean front door: build `lean/`, the theorem inventory, and the first formalization bricks. |
| [`lean/`](lean/) | The kernel-checked Lean 4 layer (`lake build Mub6Lemmas`, no mathlib); 4 modules, axiom-audited. |
| [`WOLFRAM-LANDING.md`](WOLFRAM-LANDING.md) | The exact-symbolic door: a runnable Wolfram starter that reproduces the wall (`wolfram/`). |
| [`wolfram/`](wolfram/) | A Wolfram Language starter: rebuilds the triple, proves mutual unbiasedness exactly, checks `f(v*) = W`. |
| [`ATLAS.md`](ATLAS.md) | The wall map: what is mapped (with evidence level), and what is open. |
| [`POINTS.md`](POINTS.md) | Atlas points and badges: verified progress as a nonfinancial, revocable score. |
| [`ledger/`](ledger/) | The machine-readable ledger (`nodes.json` + schema), the stdlib scorer, and the receipt emitter. |
| [`.aiir/`](.aiir/) | AIIR research-evidence receipts: a content-addressed, tamper-evident binding of every claim to its artifacts. |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How to claim a brick, the evidence-level rules, how to submit. |
| [`DCO.md`](DCO.md) | Developer Certificate of Origin: how contributions are signed and licensed. |
| [`FAQ.md`](FAQ.md) | A skeptical FAQ. Read this if your first instinct is "this can't be right." |
| [`SEED_ISSUES.md`](SEED_ISSUES.md) | Ready-to-open issues: the first bricks anyone can pick up. |
| [`bricks/`](bricks/) | A worked example brick to copy (a B1 reproduction template). |
| [`CHANGELOG.md`](CHANGELOG.md) | Releases, and the bundle deposit each one targets. |
| `.github/ISSUE_TEMPLATE/` | Issue templates for contributing a brick or proposing a new wall. |
| [`qiskit_game/`](qiskit_game/) | The puzzle lab: a Qiskit-powered teaching game that lets people *feel* the wall (search), then routes them to the proof (verify). |

The original bundle inventories the verifier, research modules, Lean project and evidence
files in its README. Access to that bundle is restricted.

## Provenance: the ledger carries its own receipts

The atlas runs Invariant's own evidence-receipt tool on itself. `ledger/emit_receipts.py`
projects every ledger node into an [`aiir/research_evidence_receipt.v0.1`](ledger/research_evidence_receipt.v0.1.schema.json)
record (content-addressed, tamper-evident, Apache-2.0 open format) written to
[`.aiir/research-evidence.jsonl`](.aiir/research-evidence.jsonl). Each receipt binds a claim to
its artifacts by **sha256 digest** (resolved from the bundle's `SHA256SUMS`, vendored at
`ledger/bundle.SHA256SUMS`), names its verifier, and records an honest `status`: a self-verified
exact result is `proof_sketch`, **not** `verified`. Nothing reaches `verified` until a node has
an independent rerun. CI regenerates the receipts and fails if they drift from the ledger or if
any content hash does not match (`python3 ledger/emit_receipts.py --check`).

An earlier workflow also emitted signed commit receipts with an external tool whose source is no longer public; it has been removed. The research-evidence receipts described here are unaffected: the standard-library `ledger/emit_receipts.py` in this repository produces and checks them.

To be clear about what that label means, because it is easy to misread: `proof_sketch` is AIIR's
coarse research-evidence enum value, and in this atlas it means *author-supplied exact
certificate, not yet independently rerun*. It does **not** mean the proof path is informal or the
theorem is downgraded. The restricted June bundle checks the exact certificate deterministically
(`make verify-global`). The label records that the Atlas has not yet received an *external*
reproduction. Because that one enum value is ambiguous to mathematicians, each receipt also
carries a finer label in `extensions.atlas_status`: `self_verified_exact`, `kernel_checked` (the
Lean board layer), `computational_evidence`, `hypothesis` (open), or `independently_reproduced`.
A node's AIIR `claim.status` reaches `verified` (and `atlas_status` reaches
`independently_reproduced`) the moment someone other than the author reruns it.

## The method

The pattern this repository runs on is general: a smaller claim, an easier check, open
ownership. Map a hard problem as a surface of small, independently checkable bricks rather than
one monolith. Here it is pointed entirely at MUB(6); the method is the only thing that travels.

## License

Code in this repository is licensed under the **Apache License 2.0** ([`LICENSE-CODE`](LICENSE-CODE)); documents
under **CC BY 4.0** ([`LICENSE-DOCS.md`](LICENSE-DOCS.md)). See [`LICENSE`](LICENSE) for the
summary and [`DCO.md`](DCO.md) for how contributions are signed. Evidence JSONs are program
output and carry no separate license. You keep authorship of your bricks. To cite the atlas,
see [`CITATION.cff`](CITATION.cff).
