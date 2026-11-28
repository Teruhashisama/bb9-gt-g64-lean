# `BB(9) > G₆₄`: A Lean 4 Formal Proof for a 9-State Turing Machine Exceeding Graham's Number

[![Verify BB(9) > G64 Formal Proof](https://github.com/Teruhashisama/bb9-gt-g64-lean/actions/workflows/ci.yml/badge.svg)](https://github.com/Teruhashisama/bb9-gt-g64-lean/actions/workflows/ci.yml)
[![Lean 4.16.0](https://img.shields.io/badge/Lean-4.16.0_(zero_Mathlib)-blue.svg)](lean4/lean-toolchain)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Language:** English | [简体中文](#简体中文说明)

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

---

## 简体中文说明

本仓库给出了一台 **9 状态、2 符号**空白纸带图灵机 **`P6_G64`** 及其完整的自然语言证明与独立 **Lean 4.16.0** 形式化验证（不依赖 Mathlib，无任何 `sorry` 或自定义公理），严格证明了它从全 `0` 空白纸带启动后会停机，且停机时留存的 `1` 的个数（$\Sigma$）与总运行步数（$S$）均超过 Graham 数 $G_{64}$：

$$S(9) \ge \Sigma(9) \ge \Sigma(\text{P6\_G64}) > G_{3\uparrow\uparrow\uparrow 3} > G_{64}.$$

- **自然语言证明：** [中文精炼版证明 (`docs/PROOF_CONCISE_ZH.md`)](docs/PROOF_CONCISE_ZH.md) | [English Proof (`docs/PROOF_CONCISE_EN.md`)](docs/PROOF_CONCISE_EN.md)
- **完整逐比特审稿手稿：** [`docs/BB9_G64_REVIEW_MANUSCRIPT.md`](docs/BB9_G64_REVIEW_MANUSCRIPT.md)

### 1. 图灵机定义（`P6_G64`）

从全 `0` 双向无限空白纸带、状态 `A` 启动，**`P6_G64`** 的标准 TNF 格式编码为：

```text
1RC1RA_1RA0RG_0RD0LH_0LE0LD_0LF1LE_1RB1LF_0LD0RA_1LG0LI_1LH---
```

| 状态 | `A`（起点） | `B` | `C` | `D` | `E` | `F` | `G` | `H` | `I` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **读 `0`** | `1RC` | `1RA` | `0RD` | `0LE` | `0LF` | `1RB` | `0LD` | `1LG` | `1LH` |
| **读 `1`** | `1RA` | `0RG` | `0LH` | `0LD` | `1LE` | `1LF` | `0RA` | `0LI` | **停机 (`---`)** |

全表共定义 17 条转移与唯一 1 条停机转移（`I1`）。

### 2. 一键验证（Lean 4.16.0，零外部依赖）

无需安装 Mathlib 或任何第三方 Lean 包。安装 [Lean 4 / `elan`](https://lean-lang.org/) 后（`lean-toolchain` 已锁定 `leanprover/lean4:v4.16.0`），执行：

```bash
cd lean4
lake clean && lake build
```

预期全部 7 个模块零错误、零警告、零 `sorry`、零 `native_decide` 通过，且顶层定理仅依赖 Lean 4 的三条标准公理 `[propext, Classical.choice, Quot.sound]`。

如需同时运行独立的 Node.js 与 Rust 交叉验证脚本（独立核验全部 18 条局部窗口转移、535 步空白纸带初始化与任意精度整数轨道），可执行：

```bash
bash verify/verify_all.sh
```

### 3. 人工核对指南（约 65 行核心定义）

由于全部中间引理（包括通用结论 $\Sigma \le S$ 的证明 `stdSteps_ge_of_hasAtLeastOnes`、函数式纸带流与 `Int → Bool` 语义的双模拟等价 `steps_toStd`、所有有限步局部转移以及停机与下界归纳）均由 Lean 4.16.0 内核逐一校验，复核者只需人工检查以下约 65 行顶层定义与定理陈述：

| 核对内容 | 文件与行号 | 核对要点 |
| :--- | :--- | :--- |
| 图灵机转移表与 TNF 编码 | [`lean4/BB9/TM.lean#L14-L69`](lean4/BB9/TM.lean#L14-L69) | 9 状态 `A..I`、2 符号 `{false, true}`、`P6_G64` 转移表及 `rfl` 核验 `P6_G64_standard_string` |
| 标准 `Int → Bool` 语义 | [`lean4/BB9/TM.lean#L73-L99`](lean4/BB9/TM.lean#L73-L99) | `StdCfg`、`stdBlank`、`stdStep`、`StdSteps` 与 `HasAtLeastOnes` |
| Knuth 上箭头与 Graham 序列 | [`lean4/BB9/Bound.lean#L135-L147`](lean4/BB9/Bound.lean#L135-L147) | 标准递归定义 `arrow` 与 `graham`（$G_0 = 4$，$G_{n+1} = 3\uparrow^{G_n} 3$） |
| 顶层主定理声明 | [`lean4/BB9/Main.lean#L422-L453`](lean4/BB9/Main.lean#L422-L453) | `P6_G64_halts_exceeding_G_pent3` 与 `P6_G64_beats_G64` |

### 4. 核心证明思路概览

1. **七态清零引擎（`A..G`）：** 与已知高增长 7 状态图灵机 `champ_231` 仅差 `A, B` 状态互换。`P6_G64` 从全 `0` 空白纸带启动，经 535 步到达初始 4 元序列格局 $K(0, 1, 1, 1;\; 4, 0)$；每次清空长度为 $k$ 的有效序列都会把计数器放大至 $B \ge 3\uparrow^{k-1} 5$，且精确满足 $2B + 9 = 5 \cdot 3^{e+1}$。
2. **两态模 $3$ 控制器（`H, I`）：** 序列清空后经 `C1 = 0LH` 进入该阶段，并将长度参数 $k$ 反复减 $3$：
   - 若 $k \equiv 0 \pmod 3$，直接停机于 `I1`，纸带右侧完好留存至少 $B - k$ 个未被触及的 `1`；
   - 若 $k \equiv 1 \pmod 3$，构造出满足 $3k' + 2k = 3B + 5$ 的新序列（长度 $k'$）；
   - 若 $k \equiv 2 \pmod 3$，构造出满足 $3k' + 2k = 3B + 1$ 的新序列（长度 $k'$）。
3. **因子 $3$ 幂次递减导致必然停机：** 记 $q_r = 2k_r + 5$。第 1 轮产生指数 $e_1 > 3\uparrow\uparrow\uparrow 3 > 64$；从第 4 轮起，每经过一轮，$q_r$ 中因子 $3$ 的幂次恰好下降 $1$：
   $$3^{e_1 + 1 - j} \mid \big(q_{4+j} - (-2)^j \cdot 20 \cdot 3^{e_1 - 1 - j}\big) \qquad (0 \le j \le e_1 - 1).$$
   由于 $-2 \equiv 1 \pmod 3$，无论 $e_1$ 为奇为偶，第 $e_1 + 3$ 轮必然出现 $q_{e_1+3} \equiv 20 \equiv 2 \pmod 3 \iff k_{e_1+3} \equiv 0 \pmod 3$，从而在第 $e_1 + 3$ 轮停机于 `I1`，且停机步数与留存 `1` 的个数均超过 $G_{3\uparrow\uparrow\uparrow 3} > G_{64}$。

详细推导请参阅 [中文精炼版完整证明 (`docs/PROOF_CONCISE_ZH.md`)](docs/PROOF_CONCISE_ZH.md)。

### 5. 致谢与共创说明

- **共创与说明：** 本项目由 `Teruhashisama` 与 **Gemini-neon** 共创完成。仓库内全部数学推导均独立经由 Lean 4.16.0 内核验证通过（并辅以独立 Node.js 与 Rust 脚本交叉核验），任何结论均不依赖对 AI 输出的信任。
- **前人工作致谢：** 七态序列清零核心（`A..G`）基于已知高增长 7 状态图灵机 `champ_231`（仅差 `A, B` 状态重标记），整体研究承接 Busy Beaver 领域及 `bbchallenge` 社区关于超越 Graham 数的小型图灵机的探索成果（如先前的 $\text{BB}(10) > G_{64}$ 工作）。

本仓库以 [MIT License](LICENSE) 开源发布。
