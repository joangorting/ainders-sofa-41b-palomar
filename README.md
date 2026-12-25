# Tao Optimization Constant 41b (`C_41b <= 178/100`) — Lean 4 (`v4.36.0`) Palomar Package (`v1.0.1`)

Unconditional formal proof in Lean 4 (`v4.36.0`, Mathlib `v4.36.0`) by Anders Houlberg that Tao's optimization constant $C_{41b}$ — the supremum planar Lebesgue outer area of an unrestricted continuous ambidextrous moving sofa navigating a unit-width Z-shaped corridor — satisfies

$$1 \;\le\; C_{41b} \;\land\; C_{41b} \;\le\; \frac{178}{100} \;\land\; C_{41b} \;<\; 2\sqrt{2} - 1$$

(numerically $1 \le C_{41b} \le \frac{178}{100} = 1.780 < 2\sqrt{2} - 1 \approx 1.828427$).

Repository: `https://github.com/joangorting/ainders-sofa-41b-palomar` (release tag `v1.0.1`).

All ten definitions in namespace `C41b` (`rot2`, `rigidMotion`, `sqDist`, `EntryArm`, `MidArm`, `ExitArm`, `ZCorridor`, `IsAmbidextrousSofa`, `area`, `C_41b`) are preserved **verbatim** from `PALOMAR-2026-12-19-000269 v1` (`math-optimization-problems/c41b-ambidextrous-sofa`, commit `91ce06d2a370809956263a954c2dfef7c3e738d5`, `dxspacescience` `#1314`, which proved $C_{41b} \le 2\sqrt{2} - 1$), without assuming connectedness, compactness, measurability, or monotone rotation. Within this fixed separated-corner corridor model, omitting connectedness, compactness, and measurability enlarges the admissible class, so the upper bound immediately applies to compact connected measurable sofas satisfying the same motion and separation conditions. This tightens the formally certified unrestricted upper bound by **$\approx 0.048427$** ($2\sqrt{2} - 2.78 \approx 0.0484271247$).

## Target Theorems (`Challenge.lean` / `Solution.lean` / `comparator.json`)

| Theorem | Statement | Axioms |
|---|---|---|
| `C41b.upper_bound` | `C_41b ≤ (178 : ℝ) / 100` | `propext`, `Classical.choice`, `Quot.sound` |
| `C41b.c41b_ambidextrous_sofa_upper_bound` | `(1 : ℝ) ≤ C_41b ∧ C_41b ≤ (178 : ℝ) / 100 ∧ C_41b < 2 * Real.sqrt 2 - 1` | `propext`, `Classical.choice`, `Quot.sound` |

- **Zero `sorry`** outside the 2 intended stubs in `Challenge.lean`.
- **Zero `native_decide`**, `Lean.ofReduceBool`, `axiom`, `unsafe`, `implemented_by`, `extern`, or `partial`.
- **100% `module` headers** across all 72 `.lean` files (`Challenge.lean` is 88 lines and imports only Mathlib; `Solution.lean` does not import `Challenge.lean`; max file length is `3,283` lines in `C41b/Cert/Master.lean`; generated chunks `Chunk00.lean`..`Chunk58.lean` span `123`–`565` lines).
- **Definition-block hashes (author-verified against `PALOMAR-2026-12-19-000269 v1`, upstream `Challenge.lean` SHA-256 `d444adb6abeef7c107afc74a982197c357052d67e7ca83edb4235ecf08523367`):**
  - Lines 29–75 of `Challenge.lean` including doc comments, without trailing LF: `280cc0234eb54738e391689d6062d471ce23b8e967209813697f7d7c23fcb909`.
  - Doc-stripped declarations with trailing LF (identical across `Challenge.lean`, `C41b/Defs.lean`, and outer `scripts/Fidelity.lean`): `bcd09b2873edd0f7ddc1d8b470503359b899e38ad8230d62e441e3c0d64b237e`.
  - `C41b/MeasureTools.lean` (SHA-256 `593e85f8cbb914ec02882e95fe58ea3356f3c40aa36da4d2d5a06154c0793d55`, author-verified byte-for-byte identical to upstream commit `91ce06d2a370809956263a954c2dfef7c3e738d5`).
- **Toolchain:** `leanprover/lean4:v4.36.0`, Mathlib pinned at `fc4f59e577feb1a4956671bc04ac18aaaf8cd842` (`v4.36.0`).
- **License:** `CC-BY-NC-SA-4.0` (matching the ShareAlike terms of `PALOMAR-2026-12-19-000269 v1`; see `LICENSE` and `THIRD_PARTY_NOTICES.md`).

## Proof Architecture

1. **Definitions & Haar-Measure Utilities** (`C41b/Defs.lean`, `C41b/MeasureTools.lean`):
   Verbatim definitions from `PALOMAR-2026-12-19-000269 v1` and planar rigid-motion/reflection measure-invariance tools.
2. **Three-Angle 5D Continuous Motion Reduction** (`C41b/Region5D.lean`, `C41b/MotionReduction5D.lean`):
   Uses $\theta_0 = \pi/4$ (widening the unnormalized inner offset $\sqrt{2}$ in $x \pm y$ coordinates outward to $q_+ = 23171/16384 > \sqrt{2}$) and the Pythagorean triple $(104, 153, 185)$ ($\theta_1 = \arcsin(104/185)$, $\theta_2 = \arcsin(153/185)$, where $185/104 = 1.778846\ldots < 178/100$) to reduce any unrestricted sofa with $\mathrm{area}(S) > 178/100$ to a 5D intersection $\mathrm{Region5D}(p)$ with $x$-reflection symmetry $x_1 + x_2 \le 0$.
3. **Analytic Disconnected-Tail Bound** (`C41b/DisconnectedTail.lean`):
   Unconditionally bounds $\mathrm{vol}(\mathrm{Region5D}(p)) \le 178/100$ across all 10 exterior faces of the compact dyadic root box $B_0 = [-q_+, 1] \times [-17/4, 37/16] \times [0, 31/8] \times [-37/16, 17/4] \times [0, 31/8]$ with zero connectedness assumption.
4. **Elementary Horizontal-Slab Measure Bounds** (`C41b/TrapQuadMeasure.lean`):
   Tonelli-based slab bounds (`Measure.prod_apply_symm`, `volume_slab_empty`, `volume_slab_const_le`, `volume_trap_lin_le`, `volume_trap_quad_le`) enabling first-order gradient cancellation across an 8-piece cover of $\mathrm{Region5D}(p)$.
5. **Pure-Enum CPS GMP-`Nat` Verifier & Formal Soundness** (`C41b/CertChecker.lean`, `C41b/CertSound.lean`):
   Zero-`Nat`-match pure-enum continuation-passing-style verifier over recursive binary-split trees `CertTree` (integer midpoint $m = l + \lfloor (h - l)/2 \rfloor$, discrete box center $p_c = l + \lfloor (h - l)/2 \rfloor$, radius $r = \lceil (h - l)/2 \rceil$, clipped center widths $w_j = \max(0, R_j(p_c) - L_j(p_c))$) with exact integer area scale $S_A = 34{,}170{,}759{,}806{,}976$ and target $T_{\mathrm{scaled}} = 60{,}823{,}952{,}456{,}417 = \lfloor \frac{178}{100} S_A \rfloor$. Under the explicit `ValidBox` premise, `checkTree_sound` proves soundness end-to-end: per-evaluator coordinate specifications guarantee safe biased boundary evaluation from `ValidBox` and the box endpoint bounds, while the `StateSafe` invariant bounds the five biased gradient accumulators and consumed vertical extent ($\mathrm{usedDy} \le 1024$) against unintended `Nat.sub` underflow (truncated subtraction is used intentionally for positive widths and absolute differences).
6. **5D Binary-Split Certificate & Assembly** (`C41b/Cert/Chunk00.lean`..`Chunk58.lean`, `C41b/Cert/Master.lean`, `C41b/Main.lean`, `Solution.lean`):
   `48,288` leaves (`3,357` symmetry-pruned, `13,101` `DisjointFat`, `31,830` `TrapQ`) partitioned into `1,601` subtrees ($\le 64$ leaves per `rfl`) across `59` chunk modules, assembled by `1,600` internal split lemmas in `Master.lean`.

## Build and Verification Commands

Copy this repository to a writable working directory before building (staged release archives may be read-only):

```bash
# 1. Verify repository manifest
shasum -a 256 -c SHA256SUMS.txt

# 2. Fetch Mathlib cache (optional, speeds up setup)
lake exe cache get

# 3. Strict zero-warning build of library and Solution (Challenge has 2 intended stubs)
lake --wfail build
lake build Challenge

# 4. Lean kernel fresh replay
lake env leanchecker --fresh -v Solution
```

When using the outer `v1.0.1` verification package (which also includes `scripts/`, `tools/`, `paper/`, and `receipts/`), run the full 8-gate local verification suite from inside a **clean extracted archive or exported source tree without `.git/` metadata inside `repo/`** (the exhaustive manifest checker excludes only `.lake/` and `SHA256SUMS.txt` itself, so extra hidden directories such as `.git/` are intentionally rejected) into a fresh empty external directory:

```bash
bash ../scripts/verify_all.sh "$(mktemp -d /tmp/c41b_verify.XXXXXX)"
```

When regenerating certificates via the outer `Makefile` (`make gen`), staged files are written into a temporary sibling directory (cleaned unconditionally via a shell `EXIT` trap on exit), checked for 60/60 reference SHA-256 parity against `repo/SHA256SUMS.txt`, and atomically swapped into `repo/C41b/Cert` (replacing existing regular files with expected certificate names while refusing unexpected files or non-regular entries).

Note on verification and review scope: all `72/72` `.lean` files and `78/80` non-doc files in `v1.0.1` are 100% SHA-256 byte-identical to the clean-built RC1 manifest (`740036460fe02e3e3596cc2094dc6d2a97eaaddc981fac05191eac4eea57f4d9`; only `formalization.yaml` and `README.md` received metadata/documentation clarifications). No independent external human mathematical peer review was completed prior to submission; pre-submission checks comprise Anders Houlberg's project oversight and local multi-kernel verification suite plus an isolated zero-prior-context automated audit (`gpt-6.3-astra`, `xhigh`) with full exact-integer Python replay of all `48,288` leaves and `1,443,038` slabs. On macOS (where Linux `bwrap` is unavailable), the local driver runs `lake comparator --inadvisably-no-sandbox` with `external_kernels: {}` as a local default-kernel comparison diagnostic while independently checking the exported `.ndjson` files with `nanoda_bin` (2 theorem targets; `0` typechecker errors, note `nanoda_bin` logs a non-fatal pretty-printer message `"Unable to print axioms"` while axioms are checked separately via `#print axioms` and `unpermitted_axiom_hard_error: true`) and `con-ron --verified --jobs=2` (35 targets, modelling the `Lean.Syntax` inductive block in-process). Palomar's own Linux `x86_64` `bwrap`-sandboxed `lake comparator` verification (with `enable_nanoda: true` and `con-ron --verified`) and automated editorial review take place prior to the registration decision and are separate from pre-submission review. Exact clean-build timings, peak RSS, export byte counts, and SHA-256 digests are recorded in `../receipts/verification_manifest.json` and `../receipts/`.

## AI-Assisted Research & Verification Disclosure

This work was conducted by **Anders Houlberg** (Research Lead, Ainders Math Lab, Copenhagen, Denmark) using Ainders Math Lab's AI-assisted mathematical research and formal-verification workflow, covering literature analysis, search-heuristic engineering, formalization, code synthesis, and independent multi-model adversarial review. Every mathematical claim and certificate in this repository is independently machine-checked by formal proof kernels and/or deterministic external verifiers, and the human author takes full responsibility for the release.
