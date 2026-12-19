# Verification of the conic matching quotient paper

This directory is the aggregate verification surface for *Quadratic Trade
Rigidity and Cubic Orientation in Conic Matching Quotients*. It
separates four kinds of support:

- proofs given in the manuscript;
- classical inputs attributed to Edge, Dye, the *Atlas*, and Giudici;
- exact finite-field certificates with independent replays; and
- kernel-checked Paper II structural, arithmetic-gluing, Hilbert-symmetry,
  and hyperplane-square implications; the largest arithmetic-gluing `H_3`
  leaves are certificate-backed.

`statement_identity.json` contains the exact theorem-like statements in the
manuscript. `extract_statement_identity.py --check` rejects any
unrecorded change to those statements.

`trust_manifest.json` maps every statement to its proof modes and evidence
bundles. `verify_release.py` checks the statement identity, the manifest
partition, the exact command and evidence-path allowlist, safe checksum
targets, every recorded digest, and the primary and independent replays. It
then elaborates the Paper II structural, arithmetic-gluing, Hilbert-symmetry,
and hyperplane-square Lean gates, runs the generic first-wall and shared-radial
replays, and builds the paper with the pinned manuscript Nix environment and
`check_manuscript_build.py`, enforces the exact gate-terminal identity and
axiom allowlist, and rejects manuscript warnings.

The structural gate follows the manuscript spine from projective pullback
through finite-root and outer-defect abstractions, affine contraction, and
the rank-three endpoint. It does not prove the all-field detector lemmas,
the Doty--Henke tilting calculation, the source-specific Hom vanishings, or
Faber's tame subgroup theorem. Those human and classical inputs are proved
or cited in the manuscript's specialist appendix and are not marked as Lean
proofs in the trust manifest.

`evidence_fingerprint.json` pins the complete manuscript source and statement
identity file, statement extractor, paper README, Nix inputs, manuscript checker,
adversarial boundary checker, this documentation, the guarded-Lean launcher,
and the complete project-owned Lean import closure,
the admitted checksum manifests, exact command vectors, verification runner, trust
manifest, Python version, Lean toolchain, Mathlib revision, Nix lock, and
expected success lines. The expected metadata line is derived from the
statement and evidence counts the runner observes, and the runner rejects a
fingerprint whose recorded line disagrees with them, so a stale count cannot
survive a metadata-only check. The fingerprint covers the listed inputs. Refresh it only
after an intentional change to those inputs. If the manuscript changed,
first run `python3 verification/extract_statement_identity.py` to update
the statement record. Then run the following from the paper directory
with the Lean companion available.

```text
python3 verification/verify_release.py \
  --update-fingerprint --metadata-only
```

This command writes only `verification/evidence_fingerprint.json`.
Run `python3 verification/verify_release.py --metadata-only` again to
check it. A README edit leaves the manuscript and PDF unchanged.

From the repository root, run:

```text
python3 verification/verify_release.py
```

Use `--metadata-only` to check the statement map, trust manifest, and evidence
hashes without executing the finite replays or manuscript build. The aggregate
runner does not turn executable checks into formal proofs: the residual trust
boundaries remain those stated in the manuscript, trust manifest, and
certificate module headers.

## What each result rests on

"Certificate" means a deterministic calculation over a prime field, checked
against a canonical JSON output and a SHA-256 manifest. An independent replay
uses a separate implementation. "Lean" means that the stated implication is
checked by the Lean kernel. Neither replaces the cited identification of the
classical groups or configurations.

| Result                                  | Proof in the text or classical input                                                                                                             | Exact evidence                                                                                                                                               |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Matching-secant quotient                | unique conic divisibility and the four-endpoint switch                                                                                           | none                                                                                                                                                         |
| Balanced-orbit completeness             | projective–trade bridge, Faber tame subgroups, targeted linear detectors, root-defect injection, Steinberg/Fischer tests                         | structural Lean corroboration and a q = 9 replay; neither replaces the all-field detector proofs in the appendix `app:modular-detectors`                     |
| Ranks and the middle Fischer layer      | affine cocycle, irreducible Fischer modules; Edge–Dye configurations                                                                             | quotient matrices as cross-checks; all edge-selected alternating cycles and independent Dickson replay                                                       |
| Balanced sheets and cubic orientation   | `prop:radical-hadamard`, `prop:modular-sheet-mechanism`, `lem:hyperplane-square`; maximal-isotropic quotient duality                             | finite moments and ranks as cross-checks; kernel-checked hyperplane-square implication; Gorenstein replay                                                    |
| Fixed-line ambiguity and Chow rigidity  | invariant-space dimensions, subgroup normalizers, unique block systems, radial translation                                                       | structural Lean gate for the radial-translation implications; the coalescence-point square rank is outside the theorem                                       |
| Six-profile reconstruction              | subgroup marks, orbit–stabilizer, the three-ray lemmas                                                                                           | profile rows and replay; decorated-parent bijection                                                                                                          |
| Modular depth and the Tate plane        | projectivity, fixed-point exactness, standard modular-module input                                                                               | invariant, coinvariant and depth calculations with replay                                                                                                    |
| Arithmetic splitting and gluing         | displayed root calculations; cited subgroup identifications                                                                                      | Lean gate and normalized certificate/replay                                                                                                                  |

## Lean gates

`RelativeConicArcs.Gates.ClebschPaperIIStructural` follows the proof spine from
the projective pullback through the finite-root and outer-defect abstractions,
the divided-power detectors and the affine contraction to the rank-three
endpoint. Its terminals include the derived fused q = 5 exclusion and the
point-stabilizer uniqueness certificates for the B₃/𝔽₇ and H₃/𝔽₁₁ matchings. The
H₃ uniqueness check uses twelve explicit point-stabilizer witnesses per sheet,
not a matching census. The gate imports `ClebschFixedLineRadialTranslation`, whose
terminals `annihilates_hadamardSquare_iff_eq_sheetSignLine_of_noncoalescent` and
`card_nonmatchingNoncoalescentParameters` check the table-free Radical–Hadamard
inheritance and the exact q − 2 count after the matching and coalescence
parameters are removed. The inheritance is derived: the evaluation space is
presented as the parameter-independent top space with the constant function and
the radial level, the two radial levels at parameters with nonzero outer constant
span the same line, and the three Radical–Hadamard hypotheses are imposed only at
the reference parameter. `evaluationSpace_eq_reference` records that step.
Identifying the geometric evaluation spaces with this presentation is a human
input, as are the invariant-space, stabilizer, block-system and unique-Chow-point
arguments. Steinberg, Doty–Henke and modular Hermite reciprocity supply the cited
representation-theoretic interfaces. Faber supplies the abstract tame subgroup
types, and Dickson–Giudici enters only in the later exact-order
maximal-overgroup step.

`RelativeConicArcs.Gates.ClebschArithmeticGluing` checks the displayed roots,
matching involutions, projective orders, determinant halves, the A₃/B₃ orbit
calculations and the split–fused conclusion. For H₃ it checks the normalized
certificate rows, intersections, determinant classes, the 11+11 signature split
and the shape of the bounded generation words. Evaluation and completeness of the
660-element coset and word certificates remain generator and replay obligations.
The names S₄, A₄, A₅ and PSL₂(11) are cited inputs; no group name is inferred from
an order.

`RelativeConicArcs.Gates.ClebschHilbertSymmetry` checks that a symmetric finite
Hilbert function of total length 2q with first values 1, q−1, q−1 has socle degree
three and final value one. The Gorenstein proof does not use it: it obtains the
perfect degree-1-by-degree-2 pairing from maximal isotropy.

## Evidence bundles

All bundles use exact prime-field arithmetic.

- The matching-module bundle supplies the three finite quotient ranks and
  cross-checks the moment data.
- The H₃-equivariant-rank bundle checks the Sylow-normalizer weights, A₅-fixed
  dimensions, sheet membership and the top witness.
- The small-field trade bundle exhausts q = 9; its larger-field rows are
  cross-checks only.
- The shared-radial bundle reconstructs every edge-selected pair, its alternating
  cycle and its deepest trace. Its replay starts from the Dickson recurrence.
- The balanced-sheet bundle reconstructs the permutation-module conclusions.
- The Gorenstein bundle checks the ideals, deletion ranks, socles and resolutions.
- The profile-incidence bundle computes one row per double coset.
- The decorated-parent bundle identifies a singleton matching with its parent.
- The relative-cubic-depth bundle computes the modular and Tate rank patterns.

The balanced-orbit classification uses no field census: its executable component
checks the local formulas after the human modular identifications. The general
divisibility theorem, the radical–Hadamard and hyperplane-square lemmas, the
modular-permutation mechanism, the three-ray cubic lemma and the mass-zero
factorization are proved in the text.

The evidence covers only the three marked configurations defined in the paper. It
does not supply an all-characteristic construction or a canonical map from the
relative-cubic Tate plane to the depth plane.

## Evidence manifest

The paper prints the SHA-256 of `SHA256SUMS` in this directory, which lists this
guide, the claim map, the checksum manifests and every file in `evidence/`. It
leaves out the manuscript, its PDF, and the files that read or hash the
manuscript, such as `evidence_fingerprint.json` and `statement_identity.json`.
`check_manuscript_build.py` checks the list and the printed hash.
