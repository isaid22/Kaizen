+++
title = 'Quantum Error Correction: The Three-Qubit Bit-Flip Code'
date = 2026-12-19T00:00:00-06:00
draft = false
tags = ['quantum-computing', 'quantum-error-correction', 'bit-flip-code']
summary = 'An introduction to the three-qubit bit-flip code, syndrome measurements, and the limits of correcting physical bit flips.'
katex = true
+++

# Quantum error correction · Lesson 1

## The three-qubit bit-flip code

The code stores **one logical qubit in three physical qubits**. It can correct one physical bit flip by measuring whether neighboring qubits agree. Each parity measurement can reveal an error without revealing the encoded logical value.

## 1. Start with a classical bit

Send `000` for 0 and `111` for 1. Decode by majority vote. For example, `010` decodes to 0, and `110` decodes to 1.

If the three bits flip **independently**, each bit flips with probability $p$ and stays the same with probability $1-p$. The majority vote is wrong only when two or three bits flip.

Suppose we send `000`.

- **Exactly two flips.** The received word can be `110`, `101`, or `011`. For each pattern, multiply the probabilities of two flips and one unchanged bit: $p\cdot p\cdot(1-p)=p^2(1-p)$. There are three such patterns, so their total probability is $3p^2(1-p)$.
- **Exactly three flips.** The only pattern is `111`, with probability $p\cdot p\cdot p=p^3$.

These cases are mutually exclusive, so we add their probabilities to get the logical failure probability $p_L$.

$$
p_L=3p^2(1-p)+p^3=3p^2-2p^3.
$$

When $p$ is small, the $p^3$ term is much smaller than the $p^2$ term, so $p_L\approx 3p^2$. At $p=0.01$, the exact failure probability is $0.000298$, or $0.0298\%$, about 34 times lower than the original $1\%$.

## 2. Read the notation and operators

Write the three physical qubits as $|q_1q_2q_3\rangle$, with qubit 1 on the left. A ket such as $|010\rangle$ is a computational-basis state. In a superposition $\alpha|000\rangle+\beta|111\rangle$, $\alpha$ and $\beta$ are amplitudes, with $|\alpha|^2+|\beta|^2=1$.

| Operator | Matrix in the $\lvert0\rangle,\lvert1\rangle$ basis | Action |
|---|---|---|
| Identity $I$ | $\begin{pmatrix}1&0\\0&1\end{pmatrix}$ | Leaves either basis state unchanged |
| Pauli $X$ | $\begin{pmatrix}0&1\\1&0\end{pmatrix}$ | Swaps $\lvert0\rangle$ and $\lvert1\rangle$ |
| Pauli $Z$ | $\begin{pmatrix}1&0\\0&-1\end{pmatrix}$ | Keeps $\lvert0\rangle$ and sends $\lvert1\rangle$ to $-\lvert1\rangle$ |

The tensor product $\otimes$ puts one factor in each qubit’s slot. The subscript names the qubit. In our ordering, $X_2=I\otimes X\otimes I$ flips the middle qubit. For four physical qubits, $X_2=I\otimes X\otimes I\otimes I$ flips the second slot.

For example,

$$
X_2|000\rangle
=(I|0\rangle)\otimes(X|0\rangle)\otimes(I|0\rangle)
=|010\rangle.
$$

Operators act on each term of a superposition by linearity:

$$
X_2(\alpha|000\rangle+\beta|111\rangle)
=\alpha|010\rangle+\beta|101\rangle.
$$

Similarly, $Z_2=I\otimes Z\otimes I$. It changes a component’s sign when the middle bit is 1. For example, $Z_2(\alpha|110\rangle+\beta|001\rangle)=-\alpha|110\rangle+\beta|001\rangle$.

When combining operators, juxtaposition means **ordinary matrix multiplication**. Matching tensor slots let you multiply the factors slot by slot:

$$
Z_1Z_2=(Z\otimes I\otimes I)(I\otimes Z\otimes I)
=(ZI)\otimes(IZ)\otimes(II)
=Z\otimes Z\otimes I.
$$

The rightmost operator acts first. $Z_1$ and $Z_2$ commute because they act on different qubits, so reversing their order gives the same product. In this example the full matrices are diagonal, so entrywise multiplication happens to give the same result too.

## 3. Encode an unknown qubit

Start with $(\alpha|0\rangle+\beta|1\rangle)\otimes|00\rangle$. Apply CNOT from qubit 1 to qubit 2, then from qubit 1 to qubit 3:

$$
\alpha|000\rangle+\beta|100\rangle
\xrightarrow{\mathrm{CNOT}_{1\to2}}
\alpha|000\rangle+\beta|110\rangle
\xrightarrow{\mathrm{CNOT}_{1\to3}}
\alpha|000\rangle+\beta|111\rangle.
$$

The logical basis states are $|0_L\rangle=|000\rangle$ and $|1_L\rangle=|111\rangle$. The two CNOTs encode the amplitudes into one shared state, which is entangled when both amplitudes are nonzero. Three independent copies would have the form $(\alpha|0\rangle+\beta|1\rangle)^{\otimes 3}$.

## 4. Measure parity and decode

Measure $Z_1Z_2$ and $Z_2Z_3$. Each check gives $+1$ for an agreeing pair ($00$ or $11$) and $-1$ for a disagreeing pair ($01$ or $10$). Each checked 1 contributes a minus sign, so $11$ contributes two minus signs that cancel.

The pair of outcomes is the **syndrome**. The decoder uses it as a lookup table:

| Error assumed by decoder | $Z_1Z_2$ | $Z_2Z_3$ | Correction |
|---|---:|---:|---|
| None | $+1$ | $+1$ | Do nothing |
| $X_1$ | $-1$ | $+1$ | Apply $X_1$ |
| $X_2$ | $-1$ | $-1$ | Apply $X_2$ |
| $X_3$ | $+1$ | $-1$ | Apply $X_3$ |

For a single $X_2$ error, the state becomes $\alpha|010\rangle+\beta|101\rangle$. In both components, the middle bit disagrees with both neighbors. The syndrome is $(-1,-1)$, so the decoder applies $X_2$ again. Two flips of the same qubit cancel because $X^2=I$.

$Z_1Z_2$ and $Z_2Z_3$ are **stabilizers** of the code. Applying either operator to any valid encoded state gives back the same state, with eigenvalue $+1$.

### Why parity preserves the superposition

In $(|000\rangle+|111\rangle)/\sqrt2$, both components agree on the first pair’s parity. An ideal joint measurement of $Z_1Z_2$ gives $+1$ with certainty and preserves the whole superposition, including its relative phase. One way to make this measurement is to start a helper qubit in $|0\rangle$, use each of the two data qubits as the control of a CNOT targeting the helper, and measure the helper. Its bit records only whether the pair agrees.

Measuring $Z_1$ alone reveals the first bit. Outcome $+1$ leaves $|000\rangle$, while outcome $-1$ leaves $|111\rangle$, each with 50% probability in this example. This selection of one component is **collapse**. An immediate repeat of the same ideal measurement gives the observed result with 100% probability. After a parity-only measurement, the first bit still has a 50/50 outcome if you measure it next.

## 5. Work through the code’s limits

### Two bit flips can cause a miscorrection

If $X_1$ and $X_2$ both occur, the state becomes $\alpha|110\rangle+\beta|001\rangle$. The first pair agrees and the last pair disagrees in both components. The syndrome $(+1,-1)$ also matches a single $X_3$ error, so the decoder applies $X_3$:

$$
\alpha|110\rangle+\beta|001\rangle
\xrightarrow{X_3}
\alpha|111\rangle+\beta|000\rangle
=\alpha|1_L\rangle+\beta|0_L\rangle.
$$

The decoder returns the state to the code space, and both parity checks now pass. The net operation $X_1X_2X_3$ swaps the logical basis states. The decoder’s action is a **miscorrection**, and the net effect is a **logical bit flip** $X_L$. For example, starting from $|0_L\rangle$ leaves you in $|1_L\rangle$.

### A phase flip can go undetected

If $Z_1$ acts on the encoded state, the result is

$$
\alpha|000\rangle-\beta|111\rangle
=\alpha|0_L\rangle-\beta|1_L\rangle.
$$

Both pairs still agree, so the syndrome is $(+1,+1)$ and the decoder does nothing. The physical $Z_1$ acts as a **logical phase flip** $Z_L$ on this code. The parity checks detect changes in bit agreement and are insensitive to this change of relative phase.

## 6. Check your understanding

1. Write $X_3$ as a tensor product for four physical qubits, then apply it to $|1010\rangle$.
2. A single $X_1$ hits $\alpha|000\rangle+\beta|111\rangle$. Write the corrupted state, find both parity outcomes, and name the correction.
3. Suppose $X_1$ and $X_3$ both occur. What syndrome appears? What does the decoder apply, and what state remains?
4. Start with $(|000\rangle-|111\rangle)/\sqrt2$. What happens if you measure $Z_1Z_2$? If you then measure $Z_1$, what are the possible outcomes and states?
5. Starting with the original encoded state, suppose $Z_2$ and $Z_3$ both occur. What happens to the relative phase, and what syndrome do you get?

### Answer key

1. $X_3=I\otimes I\otimes X\otimes I$, so $X_3|1010\rangle=|1000\rangle$.
2. The state is $\alpha|100\rangle+\beta|011\rangle$. The syndrome is $(-1,+1)$. Applying $X_1$ restores the original state.
3. The state is $\alpha|101\rangle+\beta|010\rangle$. Both pairs disagree, so the syndrome is $(-1,-1)$. The decoder applies $X_2$, leaving $\alpha|111\rangle+\beta|000\rangle$.
4. The parity result is $+1$ with certainty and the relative minus sign survives. Measuring $Z_1$ then gives $+1$ or $-1$ with 50% probability each, leaving $|000\rangle$ or $|111\rangle$, respectively, up to a global phase.
5. Both $Z$ operators act as $+1$ on $|000\rangle$. Each gives $-1$ on $|111\rangle$, so the two signs cancel. The encoded state is unchanged and the syndrome is $(+1,+1)$.
