# Travelling Salesman Problem — Quantum Optimization with FALQON

> **Finding optimal routes with a feedback-driven quantum algorithm — no classical optimizer required.**

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)](https://python.org)
[![Qiskit](https://img.shields.io/badge/Qiskit-Aer-purple?logo=ibm)](https://qiskit.org)
[![Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)](TSP_FALQON.ipynb)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

## What this is

This project solves the **Travelling Salesman Problem (TSP)** using **FALQON** — a feedback-based quantum optimization algorithm that converges *without* any classical optimization loop.

The full pipeline goes from combinatorial problem → QUBO → Ising Hamiltonian → quantum circuit, executed via statevector simulation on Qiskit Aer.

---

## Why FALQON over QAOA?

| | QAOA | FALQON |
|:--|:--:|:--:|
| Classical optimizer | ✅ Required | ❌ Not needed |
| Monotonic convergence guarantee | ❌ No | ✅ Yes (Lyapunov) |
| Adaptive parameters | ❌ Fixed per layer | ✅ Feedback-driven |
| Barren plateau risk | High | Lower |

FALQON computes each layer's parameter β directly from a quantum measurement:

$$\beta_{k+1} = -\langle \psi_k \mid \hat{A} \mid \psi_k \rangle, \qquad \hat{A} = -i[H_M,\, H_C]$$

This guarantees **monotonically decreasing expected cost** at every step — a property QAOA cannot ensure.

---

## Problem Encoding

Each route is encoded with binary variables $x_{i,t} \in \{0,1\}$, meaning *"city $i$ at position $t$"*. For $n$ cities this requires $n^2$ qubits.

The cost Hamiltonian has four components:

$$H_{\text{TSP}} = \underbrace{H_{\text{dist}}}_{\text{route cost}} + A\underbrace{(H_{c_1} + H_{c_2})}_{\text{permutation constraints}} + A\underbrace{H_{\text{pin}}}_{\text{fix city 0}}$$

The pinning term $H_{\text{pin}} = 1 - x_{0,0}$ eliminates the $n$-fold cyclic degeneracy of valid routes, aligning the quantum search space with the classical solver.

---

## Experiments

### Experiment 1 — 3 Cities (9 qubits)
**Trivial case:** only $(3-1)!/2 = 1$ valid route exists. Used as correctness proof-of-concept.

| Solver | Route | Cost |
|:--|:--|:--:|
| Classical (brute force) | 0 → 1 → 2 → 0 | **35** |
| FALQON (quantum) | 0 → 1 → 2 → 0 | **35** ✅ |

### Experiment 2 — 4 Cities (16 qubits)
**Non-trivial case:** $(4-1)!/2 = 3$ distinct routes with different costs. The algorithm must genuinely discriminate between candidates.

| Route | Cost |
|:--|:--:|
| 0 → 1 → 2 → 3 → 0 | **52** ← optimal |
| 0 → 1 → 3 → 2 → 0 | 57 |
| 0 → 2 → 1 → 3 → 0 | 69 |

FALQON correctly concentrates probability mass on the optimal route across $2^{16} = 65{,}536$ possible states.

---

## Ablation Study

Systematic analysis of the three key hyperparameters, all on the 3-city instance for efficiency:

### Penalty coefficient $A$ — has an **analytical threshold**

$$\boxed{A > C_{\max}} \quad \Longleftrightarrow \quad \text{valid routes dominate the energy spectrum}$$

For the 3-city instance: $C_{\max} = 35$, so $A > 35$ is sufficient. Tested values: `[10, 20, 30, 40, 60, 100, 200]`.

### Step size $\delta t$ — no closed form

Trotter error per layer scales as $\mathcal{O}((\delta t)^2 \|[H_C, H_M]\|)$. Too large → instability; too small → slow evolution. Tested values: `[1e-3, 5e-4, 2e-4, 1e-4, 5e-5, 1e-5]`.

### Number of layers $K$ — no closed form

Monotonic convergence is guaranteed, but optimal $K$ scales as $\mathcal{O}(1/(\Delta E)^2)$ with the spectral gap. P(optimal route) grows with $K$. Tested values: `[50, 100, 200, 400, 700, 1000]`.

---

## Stack

- **Qiskit / Qiskit Aer** — statevector simulation, SparsePauliOp
- **NumPy** — numerical backend
- **Matplotlib** — convergence and result plots
- **NetworkX** — graph utilities

---

## Running

```bash
pip install qiskit qiskit-aer networkx matplotlib
jupyter notebook TSP_FALQON.ipynb
```

All experiments run end-to-end in a single notebook. Each section is self-contained.

---

## References

1. Magann et al. (2023). *Feedback-based quantum optimization.* [arXiv:2103.08619](https://arxiv.org/abs/2103.08619)
2. Qian et al. (2023). *Comparative study of QAOA variants for TSP.* [arXiv:2307.07243](https://arxiv.org/abs/2307.07243)
3. Hadfield et al. (2019). *From QAOA to Quantum Alternating Operator Ansatz.* [arXiv:1709.03489](https://arxiv.org/abs/1709.03489)
4. Lucas (2014). *Ising formulations of many NP problems.* [Frontiers in Physics](https://doi.org/10.3389/fphy.2014.00005)

---

<sub>Developed as part of the Brazil Quantum Camp · Quantum Optimization track</sub>
