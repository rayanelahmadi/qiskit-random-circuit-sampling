# Random Circuit Sampling with Qiskit

Simulation study of **random circuit sampling (RCS)** on small quantum systems (N = 6, 8, 10 qubits)
using Qiskit's `AerSimulator`. We characterize the "probability of probabilities" distribution of
output bit-strings, measure how simulation runtime scales with system size and circuit depth, and
model environmental noise by tracing out qubits.

**ECE/COS 396 Final Project — Project 11**
Joel Awuku-Asante · Edward Deleu · Rayan Elahmadi — December 2025

---

## Background

Random circuit sampling is the benchmark task used to argue for quantum advantage: a device samples
bit-strings from a distribution believed to be classically hard to reproduce. For circuits deep
enough to approximate Haar-random unitary evolution, the output probabilities converge to the
**Porter–Thomas distribution**,

```
P(p) → D · exp(−D·p),    D = 2^N
```

This project reproduces the qualitative features of that convergence at small `N`, where everything
is still classically simulable, and examines what happens when part of the system is treated as an
inaccessible environment.

## What was done

The work splits into two parts, both implemented in
[`project11_ECE396_Jupyter.ipynb`](project11_ECE396_Jupyter.ipynb).

### Part 1 — Probabilities of probabilities

1. **Distribution vs. system size.** Generated 100 random circuits each for `N = 6, 8, 10` at depth
   `d = N`, ran 2^16 = 65,536 shots per circuit, and converted counts to probabilities over all 2^N
   bit-strings (unobserved strings explicitly assigned `p = 0`). Histogrammed the pooled
   probabilities, with log-scale insets.
2. **Runtime scaling.** Timed `AerSimulator` execution for `N = 2 … 24` with `d = N`, 25 circuits
   per point, 2^15 shots each.
3. **Depth dependence at fixed `N = 8`.** Swept `d = 1 … 2N` and tracked the mean and median
   bit-string probability, then repeated the histogram and runtime analyses against depth.

### Part 2 — Noisy sampling via partial trace

Noise is modeled by declaring `m` of the 8 qubits to be an unobservable environment and keeping only
the remaining `8 − m`. Two independent implementations were used, and they agree:

- **Marginalization (`AerSimulator`).** Sample the full 8-qubit circuit, discard the environment
  bits from each measured bit-string, and renormalize — equivalent to a partial trace at the level
  of the density matrix.
- **Explicit partial trace (`Statevector` / `DensityMatrix`).** Build the exact state, form the
  density matrix, and reduce over the environment qubits directly. Run over 1,000 circuits as a
  correctness check on the sampling-based method.

Both sweep `m = 0 … 4` and `d = 2, 4, 8, 16`.

## Key results

**Output probabilities concentrate near zero, more sharply as `N` grows.** Most bit-strings receive
very small probability, and the density at `p > 0` falls with increasing `N` — the exponential-decay
signature of Porter–Thomas, though not fully converged at these shallow depths.

**The mean probability is pinned to `1/2^N` at every depth; the median rises toward it.** The mean
is fixed by normalization. The median starts far below it because shallow circuits leave many
outcomes unreachable, and climbs as depth increases and the circuit better approximates a
Haar-random unitary.

**Runtime is flat until `N ≈ 16`, then grows roughly as `2^N`** — below that, memory and I/O
dominate over the linear algebra.

| N  | Mean runtime (ms) | Std. dev. (ms) |
|---:|------------------:|---------------:|
| 2  |             17.98 |           7.70 |
| 8  |             57.77 |          23.05 |
| 16 |             90.99 |          25.66 |
| 20 |            827.50 |         272.72 |
| 22 |           2950.97 |         856.93 |
| 24 |          13528.34 |        5163.30 |

*25 circuits per point, 2^15 shots, `d = N`. The `N = 8` point is anomalously slow, likely a
different internal transpilation routine.*

**Tracing out qubits leaves the mean exact but inflates the spread.** After discarding `m` qubits
the mean is exactly `1/2^(8−m)` by construction, while the standard deviation grows monotonically
with `m` — entanglement with the discarded environment shows up as increased variance on the
retained subsystem.

| m | Qubits kept | Mean p  | Expected `1/2^(8−m)` | Std. dev. |
|--:|------------:|--------:|---------------------:|----------:|
| 0 |           8 | 0.00391 |              0.00391 |   0.04139 |
| 1 |           7 | 0.00781 |              0.00781 |   0.05827 |
| 2 |           6 | 0.01563 |              0.01563 |   0.08166 |
| 3 |           5 | 0.03125 |              0.03125 |   0.11336 |
| 4 |           4 | 0.06250 |              0.06250 |   0.18394 |

*Single random circuit, `N = 8`, `d = 8`, 2^15 shots.*

**Deeper circuits suppress that variance.** At every `m`, std(p) drops as `d` goes 2 → 4 → 8 → 16:
more entanglement drives the reduced subsystem toward maximally mixed, so the probabilities become
more uniform. The marginalization and explicit-partial-trace implementations reproduce this within
a few percent, confirming the sampling-based approach.

## Repository layout

| File | Description |
|---|---|
| `project11_ECE396_Jupyter.ipynb` | All simulation and plotting code, with outputs |
| `ECE396_Final_Project.pdf` | Final written report (9 pages, with appendix) |
| `ECE396_Project11_JupyterNB.pdf` / `RCS_Project11_CodeNotebook.pdf` | PDF exports of the notebook |
| `probability_histograms_step1.pdf` | P(p) histograms for `N = d = 6, 8, 10` |
| `probability_histograms_d_dependence.pdf` | P(p) histograms at `N = 8`, `d = 2, 4, 16` |
| `runtime_scaling_step2.pdf` | Runtime mean/variability vs. `N` |
| `runtime_scaling_step3_d.pdf` | Runtime mean/variability vs. `d` at `N = 8` |
| `mean_median_vs_depth_step3.pdf` | Mean and median probability vs. depth |
| `std_vs_m_noisy_sampling_qasm.pdf` | std(p) vs. `m` — marginalization method |
| `std_vs_m_noisy_sampling.pdf` | std(p) vs. `m` — explicit partial trace |
| `requirements.txt` | Frozen environment (Python 3.11) |

## Running it

Core dependencies: `qiskit==2.2.1`, `qiskit-aer==0.17.2`, `numpy==2.3.4`, `matplotlib==3.10.7`,
`scipy==1.16.2`, on Python 3.11.

```bash
python -m venv .venv && source .venv/bin/activate
pip install qiskit==2.2.1 qiskit-aer==0.17.2 numpy matplotlib scipy jupyterlab
jupyter lab project11_ECE396_Jupyter.ipynb
```

Two notes:

- `requirements.txt` was produced by `pip freeze` under PowerShell and is UTF-16 encoded, so
  `pip install -r` will not read it as-is. Convert first if you want the full pinned environment:
  `python -c "open('req-utf8.txt','w').write(open('requirements.txt',encoding='utf-16').read())"`
- The plotting style calls for a LaTeX installation (`text.usetex: True` with Computer Modern). Set
  `"text.usetex": False` in the first cell if you don't have one.

Every cell is self-contained after the imports, so sections can be run independently. Circuits are
generated without a fixed seed, so re-runs will differ slightly from the committed outputs — the
statistical trends are stable, individual numbers are not.

## References

1. F. Arute *et al.*, "Quantum supremacy using a programmable superconducting processor,"
   *Nature* **574**, 505–510 (2019).
2. D. Aharonov *et al.*, "A polynomial-time classical algorithm for noisy random circuit sampling,"
   STOC (2023).
3. C. E. Porter and R. G. Thomas, "Fluctuations of nuclear reaction widths," *Phys. Rev.* **104**,
   483 (1956).
4. Qiskit, [`qiskit.circuit.random.random_circuit`](https://docs.quantum.ibm.com/api/qiskit/qiskit.circuit.random.random_circuit).
