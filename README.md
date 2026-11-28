# `BB(9) > G₆₄`: A Lean 4 Formal Proof for a 9-State Turing Machine Exceeding Graham's Number

[![Verify BB(9) > G64 Formal Proof](https://github.com/Teruhashisama/bb9-gt-g64-lean/actions/workflows/ci.yml/badge.svg)](https://github.com/Teruhashisama/bb9-gt-g64-lean/actions/workflows/ci.yml)
[![Lean 4.16.0](https://img.shields.io/badge/Lean-4.16.0_(zero_Mathlib)-blue.svg)](lean4/lean-toolchain)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

This repository presents a **9-state, 2-symbol** blank-tape Turing machine **`P6_G64`** together with a complete natural-language proof and a standalone, **zero-Mathlib, zero-`sorry`, zero-custom-axiom Lean 4.16.0** formal verification proving that it halts and exceeds Graham's number $G_{64}$ in both ones left on the tape ($\Sigma$) and total halting steps ($S$):

$$S(9) \ge \Sigma(9) \ge \Sigma(\text{P6\_G64}) > G_{3\uparrow\uparrow\uparrow 3} > G_{64}.$$

- **Human-readable proofs:** [English Proof (`docs/PROOF_CONCISE_EN.md`)](docs/PROOF_CONCISE_EN.md) | [中文精炼版证明 (`docs/PROOF_CONCISE_ZH.md`)](docs/PROOF_CONCISE_ZH.md)
- **Full bit-exact verification manuscript:** [`docs/BB9_G64_REVIEW_MANUSCRIPT.md`](docs/BB9_G64_REVIEW_MANUSCRIPT.md)

---

## 1. The Turing Machine (`P6_G64`)

Started in state `A` on an all-zero doubly infinite tape over $\{0, 1\}$, **`P6_G64`** is given in standard TNF format by:

```text
1RC1RA_1RA0RG_0RD0LH_0LE0LD_0LF1LE_1RB1LF_0LD0RA_1LG0LI_1LH---
```

| State | `A` (start) | `B` | `C` | `D` | `E` | `F` | `G` | `H` | `I` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Read `0`** | `1RC` | `1RA` | `0RD` | `0LE` | `0LF` | `1RB` | `0LD` | `1LG` | `1LH` |
| **Read `1`** | `1RA` | `0RG` | `0LH` | `0LD` | `1LE` | `1LF` | `0RA` | `0LI` | **Halt (`---`)** |

It has 17 defined transitions and a single halting transition (`I1`).

---

## 2. Quick Verification (Lean 4.16.0, Zero Dependencies)

No Mathlib or external Lean packages are required. With [Lean 4 / `elan`](https://lean-lang.org/) installed (`lean-toolchain` pins `leanprover/lean4:v4.16.0`), run:

```bash
cd lean4
lake clean && lake build
```

Expected output (zero errors, zero warnings, zero `sorry`, zero `native_decide`):

```text
✔ [2/9] Built BB9.TM
✔ [3/9] Built BB9.Bound
✔ [4/9] Built BB9.Arith3Adic
✔ [5/9] Built BB9.CoreRules
✔ [6/9] Built BB9.GadgetRules
✔ [7/9] Built BB9.Main
ℹ [8/9] Built BB9
info: BB9.lean:8:0: 'BB9.P6_G64_standard_string' does not depend on any axioms
info: BB9.lean:9:0: 'BB9.P6_G64_beats_G64' depends on axioms: [propext, Classical.choice, Quot.sound]
info: BB9.lean:10:0: 'BB9.P6_G64_halts_exceeding_G_pent3' depends on axioms: [propext, Classical.choice, Quot.sound]
Build completed successfully.
```

### Independent Non-Lean Verifiers (Optional)

You can also run the standalone Node.js and Rust verifiers (which independently check all 18 local finite-window transitions, the 535-step blank-tape initialization, and the arbitrary-precision arithmetic orbit):

```bash
bash verify/verify_all.sh
```

---

## 3. Auditing the Trusted Specification (~65 Lines)

Because all proofs are checked by the Lean 4 kernel using only `[propext, Classical.choice, Quot.sound]` (and without `native_decide`), a reviewer only needs to inspect ~65 lines of definitions and top-level theorem statements:

| Component | File & Line Range | What to Verify |
| :--- | :--- | :--- |
| Machine table & TNF string | [`lean4/BB9/TM.lean#L14-L69`](lean4/BB9/TM.lean#L14-L69) | 9 states `A..I`, 2 symbols `{false, true}`, `P6_G64`, and `rfl` proof `P6_G64_standard_string` |
| Textbook `Int → Bool` semantics | [`lean4/BB9/TM.lean#L73-L99`](lean4/BB9/TM.lean#L73-L99) | `StdCfg`, `stdBlank`, `stdStep`, `StdSteps`, and `HasAtLeastOnes` |
| Knuth up-arrow & Graham sequence | [`lean4/BB9/Bound.lean#L135-L147`](lean4/BB9/Bound.lean#L135-L147) | Standard definitions of `arrow` and `graham` ($G_0 = 4$, $G_{n+1} = 3\uparrow^{G_n} 3$) |
| Headline theorems | [`lean4/BB9/Main.lean#L422-L453`](lean4/BB9/Main.lean#L422-L453) | `P6_G64_halts_exceeding_G_pent3` and `P6_G64_beats_G64` |

Every intermediate lemma—including the universal $\Sigma \le S$ theorem (`stdSteps_ge_of_hasAtLeastOnes`), bisimulation between functional tape streams and `Int → Bool` tapes (`steps_toStd`), all finite-step local transitions, and the full halting/growth induction—is kernel-checked.

---

## 4. High-Level Proof Idea

1. **7-state clearing engine (`A..G`):** Identical to the known high-growth 7-state machine `champ_231` up to swapping states `A` and `B`. Starting from the blank tape, `P6_G64` reaches the initial 4-element sequence configuration $K(0, 1, 1, 1;\; 4, 0)$ in 535 steps. Clearing any valid sequence of length $k$ amplifies the counter to $B \ge 3\uparrow^{k-1} 5$ while obeying the exact power-of-$3$ identity $2B + 9 = 5 \cdot 3^{e+1}$.
2. **2-state modulo-$3$ controller (`H, I`):** Entered via `C1 = 0LH` when a sequence is cleared. It decrements the length parameter $k$ by $3$ repeatedly:
   - if $k \equiv 0 \pmod 3$, the machine halts directly at `I1`, leaving at least $B - k$ untouched `1`s on the right tape;
   - if $k \equiv 1 \pmod 3$, it constructs a new sequence of length $k'$ satisfying $3k' + 2k = 3B + 5$;
   - if $k \equiv 2 \pmod 3$, it constructs a new sequence of length $k'$ satisfying $3k' + 2k = 3B + 1$.
3. **Forced halting via descending powers of $3$:** Setting $q_r = 2k_r + 5$, round 1 produces an exponent $e_1 > 3\uparrow\uparrow\uparrow 3 > 64$. From round 4 onward, every round divides out one factor of $3$ from $q_r$:
   $$3^{e_1 + 1 - j} \mid \big(q_{4+j} - (-2)^j \cdot 20 \cdot 3^{e_1 - 1 - j}\big) \qquad (0 \le j \le e_1 - 1).$$
   Since $-2 \equiv 1 \pmod 3$, regardless of the parity of $e_1$, round $e_1 + 3$ yields $q_{e_1+3} \equiv 20 \equiv 2 \pmod 3 \iff k_{e_1+3} \equiv 0 \pmod 3$, guaranteeing halting at `I1` after more than $G_{3\uparrow\uparrow\uparrow 3}$ steps and with more than $G_{3\uparrow\uparrow\uparrow 3}$ ones remaining on the tape.

---

## 5. Repository Structure

```text
.
├── .github/workflows/ci.yml              # Automated Lean 4.16.0 build, axiom gate, and Node/Rust verification
├── LICENSE                               # MIT License
├── README.md                             # This file
├── docs/
│   ├── PROOF_CONCISE_EN.md               # Concise human-readable proof (English)
│   ├── PROOF_CONCISE_ZH.md               # Concise human-readable proof (Simplified Chinese)
│   └── BB9_G64_REVIEW_MANUSCRIPT.md      # Full bit-exact manuscript with all 18 local windows & checklist
├── lean4/                                # Standalone zero-Mathlib Lean 4.16.0 formalization (3,326 lines)
│   ├── lakefile.toml
│   ├── lake-manifest.json
│   ├── lean-toolchain                    # leanprover/lean4:v4.16.0
│   ├── BB9.lean                          # (10 lines)  Root import & #print axioms checks
│   └── BB9/
│       ├── TM.lean                       # (611 lines) Machine definition, Int→Bool semantics, Σ≤S, window reflection
│       ├── Bound.lean                    # (359 lines) U/W clearing functions, 3-adic power law, arrow & graham bounds
│       ├── Arith3Adic.lean               # (243 lines) Pure integer 3-adic valuation-descent arithmetic
│       ├── CoreRules.lean                # (783 lines) 7-state submachine rules & general clearing lemmas
│       ├── GadgetRules.lean              # (866 lines) H/I modulo-3 transitions & single-round theorem
│       └── Main.lean                     # (454 lines) 535-step init, round induction & top-level theorems
└── verify/                               # Zero-dependency independent scripts (Node.js / Rust)
    ├── symbolic_proof_p6.mjs             # 18 finite-window checks with left/right boundary guards
    ├── prove_p6_arithmetic.mjs           # Arbitrary-precision BigInt orbit verifier
    ├── redteam_complete_symbolic_proof.rs# Standalone Rust symbolic RLE verifier
    ├── redteam_p6_g64.rs                 # Standalone Rust blank-tape 535-step simulator
    ├── redteam_p6_full_audit.rs          # Standalone Rust boundary stress verifier
    └── verify_all.sh                     # One-command local verification runner
```

---

## 6. Acknowledgments & AI Disclosure

- **Co-creation & AI disclosure:** Co-created by [`Teruhashisama`](https://github.com/Teruhashisama) with the **Gemini-neon** model during machine search, proof exploration, Lean 4 formalization, and writing. No claim in this repository relies on trusting AI output: the complete proof is independently verified by the Lean 4.16.0 kernel (and cross-checked by standalone Node.js and Rust verifiers).
- **Prior work:** The 7-state sequence-clearing core (`A..G`) is based on the known fast-growing 7-state machine `champ_231` (up to relabeling states `A` and `B`). This work builds on the broader Busy Beaver literature and the `bbchallenge` community's efforts on small Turing machines exceeding Graham's number (such as prior $\text{BB}(10) > G_{64}$ milestones).

---

## License

Released under the [MIT License](LICENSE).
