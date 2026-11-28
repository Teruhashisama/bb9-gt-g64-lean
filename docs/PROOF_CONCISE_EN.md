# A 9-State Turing Machine Exceeding Graham's Number: $S(9) \ge \Sigma(9) > G_{3\uparrow\uparrow\uparrow 3} > G_{64}$

## 1. Main Result and Machine Definition

For $n$-state, $2$-symbol (alphabet $\{0, 1\}$) Turing machines started on an all-zero doubly infinite blank tape, let $S(n)$ (also denoted $\mathrm{BB}(n)$) be the maximum number of steps taken by a halting machine, and let $\Sigma(n)$ be the maximum number of `1`s remaining on the tape upon halting.

**Main Theorem.** Consider the 9-state, 2-symbol Turing machine $M$ (referred to as `P6_G64` in the accompanying Lean 4 formalization), started in state `A` on the all-zero blank tape, defined by the following standard transition table (only state `I` reading `1` is undefined, i.e., halts):

```text
1RC1RA_1RA0RG_0RD0LH_0LE0LD_0LF1LE_1RB1LF_0LD0RA_1LG0LI_1LH---
```

| State | `A` (start) | `B` | `C` | `D` | `E` | `F` | `G` | `H` | `I` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Read `0` | `1RC` | `1RA` | `0RD` | `0LE` | `0LF` | `1RB` | `0LD` | `1LG` | `1LH` |
| Read `1` | `1RA` | `0RG` | `0LH` | `0LD` | `1LE` | `1LF` | `0RA` | `0LI` | Halt |

Let Knuth's up-arrow notation be defined recursively by
$$a\uparrow^0 b = ab, \qquad a\uparrow^{k+1} 0 = 1, \qquad a\uparrow^{k+1}(b+1) = a\uparrow^k (a\uparrow^{k+1} b),$$
and define Graham's sequence by $G_0 = 4$ and $G_{n+1} = 3\uparrow^{G_n} 3$ (so $G_{64}$ is Graham's number). Then $M$ halts from the blank tape, and both its halting step count and the number of `1`s left on the tape exceed $G_{3\uparrow\uparrow\uparrow 3}$. Consequently,
$$S(9) \ge \Sigma(9) \ge \Sigma(M) > G_{3\uparrow\uparrow\uparrow 3} > G_{64}.$$

> **Remark (Why $S \ge \Sigma$).** The tape starts entirely `0`, and each step can change at most one cell from `0` to `1`. Therefore, the number of `1`s remaining when a machine halts cannot exceed its total step count. It suffices to prove that $M$ halts with more than $G_{3\uparrow\uparrow\uparrow 3}$ ones on the tape.

---

## 2. Proof Overview

The machine $M$ consists of two cooperating parts. Its first 7 states `A..G` implement a fast-growing sequence-clearing submachine (identical to the known 7-state machine `champ_231` up to swapping states `A` and `B`). The two additional states `H` and `I` are entered via `C1 = 0LH` once a sequence is cleared, and determine whether the machine halts or constructs a longer sequence for the next round.

The computation unfolds in cleanly structured rounds:

1. **Sequence clearing and counter growth:** The tape stores a sequence of nonnegative integers $(d_1,\dots,d_k)$ together with a counter $b$. States `A..G` clear the sequence entry by entry, amplifying the counter to Knuth up-arrow scale. Moreover, the resulting counter $B$ satisfies the exact identity $2B + 9 = 5 \cdot 3^{e+1}$.
2. **Modulo-$3$ branching:** Once all entries reach $0$, the head triggers `C1` and enters the phase controlled by `H` and `I`. This phase repeatedly decrements the length parameter $k$ by $3$: if $k \equiv 0 \pmod 3$, the machine halts directly at `I1`; otherwise, it constructs a longer sequence on the tape and returns to states `A..G` for the next round.
3. **Exact length recurrence:** The length $k'$ of the new sequence satisfies a simple linear relation with $(k, B)$:
   - $3k' + 2k = 3B + 5$ when $k \equiv 1 \pmod 3$,
   - $3k' + 2k = 3B + 1$ when $k \equiv 2 \pmod 3$.
4. **Forced halting by descending powers of $3$:** Set $q_r = 2k_r + 5$. Round 1 yields an exponent $e_1 > 3\uparrow\uparrow\uparrow 3 > 64$. From round 4 onward, each round lowers the power of $3$ dividing $q_r$ by exactly $1$. Regardless of the parity of $e_1$, round $e_1 + 3$ necessarily satisfies $k_{e_1+3} \equiv 0 \pmod 3$, causing $M$ to halt. Meanwhile, each round pushes the sequence length across another level of Graham's sequence, so more than $G_{3\uparrow\uparrow\uparrow 3}$ ones remain untouched on the tape upon halting.

```mermaid
flowchart LR
  A["All-0 blank tape"] -- "535 steps" --> B["Initial sequence (0,1,1,1)"]
  B -- "Round 1 clearing" --> C["Length k₁ = 4, exponent e₁ > 3↑↑↑3"]
  C --> D{"Check k mod 3"}
  D -- "k ≡ 1 or 2" --> E["Build longer sequence & clear it<br/>(from round 4, 3-adic valuation drops by 1 per round)"]
  E --> D
  D -- "Round e₁ + 3: k ≡ 0" --> F["Halt at I1<br/>Right tape preserves > G_(3↑↑↑3) ones"]
```

---

## 3. Clearing Laws of the 7-State Submachine

We use standard tape notation: $0^\infty$ denotes an infinite half-tape of `0`s, $w^k$ denotes $k$ repetitions of a word $w$, `[q>s]` denotes the head in state `q` scanning symbol `s`, and $\to^+$ (resp. $\to^*$) denotes a transition of at least $1$ step (resp. at least $0$ steps). Below, $\mathbf{d}$ denotes an arbitrary finite (possibly empty) sequence of nonnegative integers.

For any right tape content $T$ or $R$, define three canonical configuration families:
- **Sequence configuration:** $K_T(d_1,\dots,d_k;\; a, b) := 0^\infty\, [E>0]\, 1^{2b+1} 00\, 1^{2a} 00\, 1^{2d_1} 00 \cdots 1^{2d_k} 00\, T$. When $T = 1 0^\infty$, we write simply $K(d_1,\dots,d_k;\; a, b)$.
- **Boundary configuration:** $E(k, R) := 0^\infty (10)^{2k-1} 11 00 1\, [C>1]\, 1 00\, R$. When $R = (1100)^N 1 0^\infty$, we write $E(k, N)$.
- **Descent configuration:** $P(m, R) := 0^\infty\, [E>0]\, 100\, 1^{13} 0^4 (1100)^m 111 0^4\, R$.

### 3.1 Initialization and Basic Transitions

- **Lemma 1 (Initialization).** Starting from the all-zero blank tape in state `A`, machine $M$ reaches $K(0, 1, 1, 1;\; 4, 0)$ in exactly $535$ steps. *(Verified directly by deterministic simulation.)*

- **Lemma 2 (Four basic transitions of states `A..G`).** Whenever `C1` is not triggered, for every right tape content $T$ (never read during the transition, hence preserved intact):
  1. **Merge:** $K_T(\mathbf{d};\; a, b) \to^* K_T(\mathbf{d};\; 0, b + 3a)$;
  2. **Decrement head:** $K_T(y+1, \mathbf{d};\; 0, b) \to^+ K_T(y, \mathbf{d};\; b+3, 0) \to^* K_T(y, \mathbf{d};\; 0, 3b+9)$;
  3. **Borrow across zeros** (requires $b \ge m+1$): $K_T(0^{m+1}, y+1, \mathbf{d};\; 0, b) \to^+ K_T(1^m, b+2-m, y, \mathbf{d};\; 1, 0)$;
  4. **All-zero completion** (requires $b \ge k$ and $T = 10^\infty$): $K(0^k;\; 0, b) \to^* E(k,\; b+1-k)$.

  In addition, for every integer $u \ge 0$ and every right tape content $Z$, the same local sweeping motion yields the rule:
  $$0^\infty [E>0] 100\, 1^u 00\, 11\, Z \longrightarrow^+ 0^\infty [E>0] 100\, 1^{3u+6} 00\, Z. \tag{$\ast$}$$

*Proof sketch.* The rule `A1 = 1RA` sweeps rightward across arbitrary blocks of `1`s, while `E1 = 1LE` and `F1 = 1LF` sweep leftward. Crossing each `0` consumes one `1` from the counter block $1^{2b+1}$, explaining the exact guards $b \ge m+1$ and $b \ge k$. Upon hitting `11`, the head reverses direction and rewrites intermediate `00` pairs back into `1100`, producing the transitions above. $\square$

### 3.2 Growth Functions $U_j, W_j$ and Single-Round Clearing

Define $U_j, W_j : \mathbb{N} \to \mathbb{N}$ recursively by
$$U_0(x) = 3x + 9, \qquad U_{j+1}(x) = U_j^{\,x+2-j}\!\big(W_j(3)\big), \qquad W_0(b) = b, \qquad W_{j+1}(b) = U_j(W_j(b)).$$
Simple induction on $j$ shows $U_j(x) \ge x + 1$ and $W_j(b) \ge b + j$.

**Lemma 3 (Clearing recursion, exact power-of-$3$ identity, and up-arrow lower bound).**
1. **Entry clearing:** For all $m \le b$ and all $v, \mathbf{d}, T$, $K_T(0^m, v, \mathbf{d};\; 0, b) \to^* K_T(0^{m+1}, \mathbf{d};\; 0, U_m^v(b))$.
2. **Exact power-of-$3$ law:** For all $j \ge 1$ and $x \ge j$, there exists an integer $e \ge x + 2$ such that
   $$2 U_j(x) + 9 = 5 \cdot 3^{e+1}.$$
3. **Up-arrow bound:** For all $j, y \ge 0$, $U_j(y) \ge 3\uparrow^j (y + 3 - j)$.

*Proof.*
- **(1)** Induct on $m$. For $m=0$, apply Lemma 2(2) $v$ times. Assuming the statement holds up to $i$, for $m = i+1$ and $v = w+1$, borrowing (valid since $i+1 \le b$) and merging yield $K_T(1^i, b+2-i, w, \mathbf{d};\; 0, 3)$. By the induction hypothesis, clearing the first $i$ ones raises the counter to $W_i(3)$, and clearing $b+2-i$ at index $i$ raises it to $U_i^{b+2-i}(W_i(3)) = U_{i+1}(b)$. Inducting on $w$ completes the step.
- **(2)** Observe that $2 U_0(y) + 9 = 3(2y + 9)$. For $j = 1$, $U_1(x) = U_0^{x+2}(3)$; since $2\cdot 3 + 9 = 15 = 5\cdot 3$, we get $2 U_1(x) + 9 = 5\cdot 3^{x+3}$ (with $e = x+2$). For $j = i+2$ and $x \ge i+2$, the iteration count satisfies $x + 2 - (i+1) \ge 1$, so $U_{i+2}(x) = U_{i+1}(y)$ where $y = U_{i+1}^{x-(i+1)}(W_{i+1}(3)) \ge x + 3 \ge i+1$. Applying the induction hypothesis to $U_{i+1}(y)$ concludes the proof.
- **(3)** For $j = 0$, $3y + 9 = 3(y+3)$. Assuming the bound for $j$, we prove by induction on $t$ that $U_j^t(W_j(3)) \ge 3\uparrow^{j+1}(t+1) + j$. The base case $t=0$ holds because $W_j(3) \ge 3 + j$. For the inductive step, set $\alpha = 3\uparrow^{j+1}(t+1) \ge 3$ and $Y = U_j^t(W_j(3)) \ge \alpha + j$. Using the elementary inequality $3\uparrow^j(\alpha + 3) \ge 3\uparrow^j \alpha + j + 1$ and monotonicity,
  $$U_j(Y) \ge 3\uparrow^j(Y + 3 - j) \ge 3\uparrow^j(\alpha + 3) \ge 3\uparrow^{j+1}(t+2) + j.$$
  Setting $t = y + 2 - j$ gives the claim. $\square$

**Corollary 1 (Single-round clearing).** Consider $K(p_1,\dots,p_s, 0, 1^\ell;\; a_0, 0)$ with $a_0, s, \ell \ge 1$ and each $p_i \ge 1$, and let $k = s + 1 + \ell \ge 3$. Then $M$ clears the entire sequence and reaches $E(k,\; B+1-k)$ for some counter $B$ satisfying
$$B \ge 3\uparrow^{k-1} 5, \qquad B \ge k + 5, \qquad \exists e \in \mathbb{N},\; 2B + 9 = 5 \cdot 3^{e+1}.$$

*Proof.* Merging yields $b = 3a_0 \ge 3$. Clearing the positive entries $p_1,\dots,p_s$ increases the counter by at least $1$ per entry, keeping it above the current index and ending at $b_1 \ge s + 3$. Passing over the unique `0` (index $s+1 \le b_1$) and clearing the first $\ell - 1$ ones gives $b_2 \ge s + 3 + (\ell - 1) = k + 1$. Finally, clearing the last `1` at index $k - 1 \ge 2$ yields $B = U_{k-1}(b_2)$. Lemma 3(2)–(3) gives $2B + 9 = 5\cdot 3^{e+1}$ and $B \ge 3\uparrow^{k-1}(b_2 + 3 - (k-1)) \ge 3\uparrow^{k-1} 5 \ge k + 5$; Lemma 2(4) then takes the machine to $E(k,\; B+1-k)$. $\square$

---

## 4. Modulo-$3$ Branching Controlled by States `H` and `I`

Upon reaching $E(k, N)$ ($k \ge 4,\; N \ge 2$), the head triggers `C1 = 0LH` for the first time. This phase composes four local transitions (every fixed-step transition acts solely within a bounded neighborhood of the head and never touches the remaining right tape $Z$):

1. **Entering the descent configuration:** For all $k \ge 3$ and any right tape $R$,
   $$E(k, R) \longrightarrow^+ P(k - 3,\; R).$$
   *(19 steps reach `D0`; $k-1$ repetitions of an 8-step leftward loop rewrite $(10)^{2k-2}$ on the left into $(1100)^{k-1}$ on the right; 149 steps then form the prefix `100 1^13 0^4`.)*

2. **Prefix expansion and halting at $m = 0$:** For all $m \ge 0$ and any right tape $R = 11 Z$, a borrow transforms $P(m, R)$ into a configuration starting with `100 11 00 1^43`. Viewing `1^43` as $21$ pairs of `11` plus a trailing `1`, applying rule $(\ast)$ $21$ times expands the leading `11` into an even block $1^{2c_1}$ (since $u \mapsto 3u + 6$ preserves parity; explicitly $2c_1 = 5\cdot 3^{21} - 3$), followed by `00 1 00`. Then:
   - **If $m = 0$:** The remaining cells are `1 0^4 11 Z`. After a single turnaround, the head reaches `[I>1]` and **halts** in $9$ steps without ever reading $Z$.
   - **If $m \ge 1$:** After a turnaround and $86$ local steps, the machine reaches $0^\infty [E>0] 100 1^8 00 1^{6c_1+4} \cdots$.

3. **Clearing the residual block and returning to $E$ ($m \ge 1$):** Before the suffix `1 0^4 R`, the tape encodes a sequence of positive entries. By Lemmas 2 and 3, states `A..G` clear the first $m$ entries and the first two `1`s of `111` (never reading `1 0^4 R`), raising the counter to $b_0 \ge m + 3$. Sweeping across $0^{2m+4} 1 0^4$ consumes the leading `11` of $R = 11 Z$ and returns precisely to a boundary configuration:
   $$P(m,\; 11 Z) \longrightarrow^+ E\big(m,\; 1^{2 d'} 00\, Z\big), \qquad d' = b_0 + 3 - m \ge 6.$$

4. **Three outcomes depending on $m$** (interpreting the right tape as an encoded integer sequence, consuming a leading `11` decrements its first entry by $1$):
   - **$m \ge 3$ (decrement by $3$):** Applying Step 1 again gives $P(m - 3,\; 1^{2 d'} 00\, Z)$, reducing $m$ by $3$ while prepending an entry $d' \ge 6$ to the right sequence.
   - **$m = 1$ (return to sequence, case 1):** A 276-step local transition reaches $K(7,\; d' - 1,\; \dots;\; 1, 0)$, increasing the sequence length by $2$.
   - **$m = 2$ (return to sequence, case 2):** After 176 local steps and a turnaround, the prefix becomes `100 1^8 00 1^43`. Consuming the $21$ pairs of `11` in `1^43` via $21$ applications of $(\ast)$ expands `1^8` to an even block $1^{2c_2}$ ($2c_2 = 11\cdot 3^{21} - 3$). A 14-step transition and final sweep reach $K(d' - 3,\; \dots;\; 9c_2 + 13, 0)$, increasing the sequence length by $1$.

The initial right tape $R = (1100)^N 1 0^\infty$ encodes the all-ones sequence $(1^N)$. The first consumption of `11` turns its leading `1` into a unique `0` (followed by $1^{N-1}$). Every subsequently prepended entry satisfies $d' \ge 6$, so whether it is decremented by $1$ on the next step or by $3$ in the $m = 2$ case, it remains strictly positive. Hence the returned sequence always contains **exactly one `0`**, satisfying the hypotheses of Corollary 1.

Counting the $t = \lfloor (k-4)/3 \rfloor$ descent steps and resulting lengths (with $N = B + 1 - k$) yields:

**Lemma 4 (Single-round transition).** Let $k \ge 4$ and $B \ge k + 5$, and put $N = B + 1 - k \ge 2$. Starting from $E(k, N)$:
- If $k \equiv 0 \pmod 3$: after $(k-3)/3$ descent steps the machine reaches $P(0, \cdot)$ and **halts at `I1`**, leaving the suffix $(1100)^{N-1} 1$ completely intact on the right tape (at least $N - 1$ ones).
- If $k \equiv 1 \pmod 3$ ($k = 3t + 4$): the machine enters a new sequence satisfying Corollary 1 whose length $k' = N + t + 2$ obeys
  $$3 k' + 2 k = 3 B + 5.$$
- If $k \equiv 2 \pmod 3$ ($k = 3t + 5$): the machine enters a new sequence satisfying Corollary 1 whose length $k' = N + t + 1$ obeys
  $$3 k' + 2 k = 3 B + 1.$$

---

## 5. Halting Proof: Descending Powers of $3$

Let $E(k_r,\; B_r + 1 - k_r)$ denote the boundary configuration reached at the end of round $r$.

### 5.1 Initial Exponent and Divisibility in Later Rounds

- **Round 1 ($k_1 = 4$):** By Lemma 1, $M$ reaches $K(0, 1, 1, 1;\; 4, 0)$. Merging gives $b = 12$, and Lemma 3(1) clears the three ones at indices $1, 2, 3$:
  $$b_1 = U_1(12) \ge 13, \qquad b_2 = U_2(b_1) \ge 3\uparrow^2 14 \ge 5, \qquad B_1 = U_3(b_2) \ge 3\uparrow^3 5.$$
  By Lemma 3(2), there exists an integer $e_1$ with **$2 B_1 + 9 = 5 \cdot 3^{e_1 + 1}$**. Since
  $$B_1 \ge 3\uparrow^3 5 = 3\uparrow^2(3\uparrow^3 4) \ge 3^{\,3\uparrow^3 4} \ge 3^{\,3\uparrow^3 3 + 2},$$
  we have $5 \cdot 3^{e_1 + 1} = 2 B_1 + 9 > 2 \cdot 3^{\,3\uparrow^3 3 + 2}$. If $e_1 + 2 \le 3\uparrow^3 3 + 2$, the right-hand side would be at least $6 \cdot 3^{e_1+1}$, a contradiction. Thus
  $$e_1 > 3\uparrow\uparrow\uparrow 3 > 64.$$

- **Later rounds ($r \ge 2$):** Whenever $k_r \ge e_1 + 5$, Corollary 1 gives $B_r \ge 3\uparrow^{k_r - 1} 5$ and $2B_r + 9 = 5\cdot 3^{e_r + 1}$ for some $e_r$. Using the elementary bounds $3\uparrow^j 5 \ge 3^{\,j+9}$ ($j \ge 2$) and $3\uparrow^j 5 \ge 9(3\uparrow^j 3) \ge 9(j+9)$, we obtain:
  1. $B_r \ge 9(k_r + 8)$, so $3 k_{r+1} \ge 3 B_r - 2 k_r \implies k_{r+1} \ge k_r + 1 \ge e_1 + 5$ (the invariant propagates automatically);
  2. $B_r \ge 3^{\,k_r + 8} \ge 3^{\,e_1 + 13}$, which implies $e_r + 1 \ge e_1 + 13$, and therefore
     $$3^{e_1 + 2} \mid (2 B_r + 9).$$

### 5.2 Tracking the Orbit to Halting

Set $q_r := 2 k_r + 5 \in \mathbb{Z}$. Modulo $3$, $k_r$ and $q_r$ correspond bijectively:
$$k_r \equiv 2 \iff q_r \equiv 0, \qquad k_r \equiv 1 \iff q_r \equiv 1, \qquad k_r \equiv 0 \iff q_r \equiv 2 \pmod 3.$$
Multiplying the two length equations in Lemma 4 by $2$ and rewriting in terms of $q_r$ yields:
- when $k_r \equiv 1 \pmod 3$: $3 q_{r+1} = 3(2 B_r + 9) - 2 q_r + 8$;
- when $k_r \equiv 2 \pmod 3$: $3 q_{r+1} = 3(2 B_r + 9) - 2 q_r$ (the constant terms cancel identically).

Write $2 B_r + 9 = 3^{e_1 + 2} d_r$ ($r \ge 2$, $d_r \in \mathbb{Z}$) and trace the first four rounds:
1. **Round 1** ($k_1 = 4 \equiv 1$, $q_1 = 13$): $3 q_2 = 3(5 \cdot 3^{e_1+1}) - 26 + 8 \implies q_2 = 5 \cdot 3^{e_1+1} - 6$. Since $e_1 \ge 2$, $3 \mid q_2$, so **$k_2 \equiv 2 \pmod 3$** (and $k_2 = B_1 - 1 \ge e_1 + 5$).
2. **Round 2** ($k_2 \equiv 2$): $3 q_3 = 3(3^{e_1+2} d_2) - 2(5 \cdot 3^{e_1+1} - 6) \implies q_3 = 3^{e_1+2} d_2 - 10 \cdot 3^{e_1} + 4$. Thus $q_3 \equiv 4 \equiv 1 \pmod 3$, so **$k_3 \equiv 1 \pmod 3$**.
3. **Round 3** ($k_3 \equiv 1$): the constants $-2\cdot 4 + 8$ cancel, giving
   $$3 q_4 = 3(3^{e_1+2} d_3) - 2(3^{e_1+2} d_2 - 10\cdot 3^{e_1} + 4) + 8 \implies q_4 = 3^{e_1+1}(3d_3 - 2d_2) + 20\cdot 3^{e_1 - 1}.$$
   Hence, for $j = 0$, the following divisibility relation holds:
   $$3^{e_1 + 1 - j} \mid \big(q_{4+j} - (-2)^j \cdot 20 \cdot 3^{e_1 - 1 - j}\big). \tag{$\dagger$}$$
4. **Induction on $0 \le j \le e_1 - 1$ for $(\dagger)$:**
   - If $j < e_1 - 1$, then $e_1 - 1 - j \ge 1$, so $(\dagger)$ forces $3 \mid q_{4+j}$, i.e. $k_{4+j} \equiv 2 \pmod 3$. Substituting into $3 q_{4+j+1} = 3(3^{e_1+2} d_{4+j}) - 2 q_{4+j}$ and dividing both sides by $3$ yields $(\dagger)$ for $j + 1$.
   - At $j = e_1 - 1$ (**round $e_1 + 3$**), $(\dagger)$ becomes $9 \mid \big(q_{e_1+3} - (-2)^{e_1-1}\cdot 20\big)$. Since $-2 \equiv 1 \pmod 3$, we have $(-2)^{e_1-1} \equiv 1 \pmod 3$ regardless of whether $e_1$ is even or odd, and therefore
     $$q_{e_1+3} \equiv 1 \cdot 20 \equiv 2 \pmod 3 \iff k_{e_1+3} \equiv 0 \pmod 3.$$

By Lemma 4, $M$ halts at `I1` in round $e_1 + 3$. $\square$

> *Remark (3-adic viewpoint).* In $\mathbb{Z}_3$, $k = -\tfrac{5}{2}$ is a repelling fixed point of the map $k \mapsto -\tfrac{9}{2} + \tfrac{1-2k}{3}$. Round 4 places $k_4$ at 3-adic distance $3^{-(e_1-1)}$ from $-\tfrac{5}{2}$; each subsequent round multiplies this distance by $3$, escaping the congruence class $2 \pmod 3$ after exactly $e_1 - 1$ steps and landing in $0 \pmod 3$.

---

## 6. Graham's Number Lower Bound

We prove by induction on $r = 2, 3, \dots, e_1 + 3$ that **$k_r \ge G_{r-2} + 2$**:
- **Base case ($r = 2$):** $k_2 = B_1 - 1 \ge e_1 + 9 > 6 = G_0 + 2$.
- **Inductive step ($r \to r+1$):** Since $k_r - 1 \ge G_{r-2}$, Corollary 1 gives
  $$B_r \ge 3\uparrow^{k_r - 1} 5 \ge 9 \cdot (3\uparrow^{k_r - 1} 3) \ge 9 \cdot (3\uparrow^{G_{r-2}} 3) = 9 G_{r-1}.$$
  Combined with $B_r \ge 9(k_r + 8) > 9 k_r$ and $3 k_{r+1} \ge 3 B_r - 2 k_r$, this yields $k_{r+1} \ge 2 G_{r-1} \ge G_{r-1} + 2$.

Setting $r = e_1 + 3$ and using $B_{e_1+3} \ge 9 k_{e_1+3}$ together with $e_1 > 3\uparrow\uparrow\uparrow 3 > 64$, Lemma 4 guarantees that the number of `1`s preserved on the right tape upon halting satisfies
$$\Sigma(M) \ge N_{e_1+3} - 1 = B_{e_1+3} - k_{e_1+3} \ge k_{e_1+3} \ge G_{e_1 + 1} + 2 > G_{3\uparrow\uparrow\uparrow 3} > G_{64}.$$
Together with $S(M) \ge \Sigma(M)$ from Section 1, this completes the proof of the Main Theorem. $\blacksquare$

---

## 7. Formal Verification in Lean 4

The entire proof above is formally verified in a standalone, **zero-Mathlib Lean 4.16.0** project (`lean4/`). All top-level theorems are stated directly over textbook `Int → Bool` doubly infinite blank-tape semantics (including the universal $\Sigma \le S$ bound), and all finite-step local transitions in Sections 1 and 4 are checked directly inside the Lean 4 kernel without `native_decide`.

Running `cd lean4 && lake clean && lake build` under Lean 4.16.0 succeeds with zero errors, zero warnings, zero `sorry`, and only the three standard Lean 4 axioms `[propext, Classical.choice, Quot.sound]`. See the repository [README](../README.md) for the exact ~65-line trusted specification audit guide and independent Node.js / Rust verification scripts.

---

*Co-creation & AI Disclosure: Co-created by `Teruhashisama` with the **Gemini-neon** model. All mathematical claims are independently verified by the Lean 4.16.0 kernel without relying on AI trust.*
