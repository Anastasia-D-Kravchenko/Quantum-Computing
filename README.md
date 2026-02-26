# 🌀 Quantum Journey with Qiskit 1.x

A collection of fundamental and advanced quantum algorithms updated for the post-Qiskit 1.0 era.

## 📋 Prerequisites

In 2026, Qiskit is modular. Ensure you have the necessary packages installed:

```bash
pip install qiskit qiskit-aer qiskit-algorithms qiskit-ibm-runtime matplotlib pylatexenc

```

---

## 🔬 1. Fundamental Circuits & Hardware Emulation

Gone are the days of needing a constant cloud connection. We use **Fake Backends** to simulate real-world noise locally.

* **Key Concept:** Using `FakeBrisbane` to mimic 127-qubit hardware.
* **Workflow:** Circuit Design $\rightarrow$ `transpile()` $\rightarrow$ `backend.run()`.

## 🛰️ 2. Quantum Teleportation

Transferring the state of one qubit to another using entanglement and classical communication.

* **Protocol:** Alice creates a Bell pair, performs a Bell measurement, and Bob applies corrections ($X$ or $Z$ gates) based on her results.

## 🕵️ 3. Bernstein-Vazirani Algorithm

Finding a hidden bitstring (e.g., `'1010101'`) in exactly **one** query.

* **Quantum Advantage:** Classical computers require $N$ queries; quantum requires 1.
* **Mechanism:** Phase kickback from an auxiliary qubit in the $|-\rangle$ state.

## ⚖️ 4. Deutsch-Jozsa Algorithm

Determining if a function is "constant" or "balanced."

* **Result:** Measuring `0` indicates constant; measuring `1` indicates balanced.

## 🔍 5. Grover’s Algorithm (Search)

Searching an unsorted database of size $N$ in $\sqrt{N}$ steps.

* **The Oracle:** Marks the correct answer by flipping its phase.
* **The Diffuser:** Amplifies the probability of the marked state.

## 🧩 6. Logical Expression Oracles

Using Boolean algebra (e.g., `'(James & Lars) | (Kirk & Rob)'`) to define Grover search problems.

* **Update:** We use `PhaseOracle` (with warnings suppressed) or `PhaseOracleGate` in Qiskit 1.x.
* **Result Handling:** Utilizing the `Sampler` primitive to extract quasi-probabilities.

## 🔐 7. Shor’s Factorization Algorithm

Breaking RSA encryption by finding the prime factors of an integer.

* **Core Logic:** Modular exponentiation to find the period $r$ of $a^x \pmod N$.
* **Modern Implementation:** Manual construction of the period-finding circuit and Inverse QFT, followed by **Continued Fractions** post-processing.

---

## 🛠️ Troubleshooting & Evolution Notes

* **The "Sampler" Shift:** In Qiskit 1.x, use `StatevectorSampler` for local simulation and `SamplerV2` for hardware.
* **Result Access:** Use `list(result.data.keys())[0]` to dynamically find your measurement register in the `DataBin` output.
* **Deprecation:** `cu1` gates are now `cp`; `qiskit.tools` is now `qiskit.visualization`.
