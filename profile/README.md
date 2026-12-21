# Scientia Finita

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24733979.svg)](https://doi.org/10.5281/zenodo.24733979)

**Scientia Finita** formalizes discrete causality, reversible thermodynamics, IEEE-754 floating-point rounding deadzones, exact rational Buckingham-Pi scaling, and finite-sample statistical power without continuum infinities or non-constructive axioms. It pairs 55 constructive `Lean 4.36.0` theorems (`0 sorry`, `0 Classical.choice`) with zero-unsafe `Rust` 64-bit SWAR lattice gases (`182.11 Gcells/s`), multi-generation `CUDA` stencil and Krylov defect-correction solvers, and an interactive 60 FPS WebGPU observatory.

- **Live 60 FPS WebGPU Observatory & 8-Page Monograph:** [https://scientia-finita.github.io/](https://scientia-finita.github.io/) (`EN` and `DE`)
- **Companion Interactive Failure Replay Lab (`v1.2.0`):** [https://zuhalsicimkaradavut.com/physdeck/](https://zuhalsicimkaradavut.com/physdeck/)
- **Archival Zenodo Record:** [`10.5281/zenodo.24733979`](https://doi.org/10.5281/zenodo.24733979) · **License:** `Apache-2.0`

---

## Five Repositories, Five Verified Layers

Each repository uses a single primary stack, seals every empirical figure with a SHA-256 JSON provenance digest, and enforces SPDX `Apache-2.0` headers and `zizmor` workflow checks in CI:

| Repository | Physical & Computational Mechanism | Primary Stack |
| :--- | :--- | :--- |
| **[Scientia-finita.github.io](https://github.com/Scientia-finita/Scientia-finita.github.io)** | Bilingual (`EN` / `DE`) 60 FPS WebGPU and deterministic CPU simulation observatory across four experiments, interactive Lean 4 theorem inspector, and 8-page executable LaTeX monograph. | `TypeScript 6`, `React 19`, `WebGPU (.wgsl)`, `LaTeX` |
| **[proofs](https://github.com/Scientia-finita/proofs)** | 55 constructive machine-checked theorems (`0 sorry`, `0 Classical.choice`) covering radius-1 causal light-cones, bijective HPP mass conservation, Landauer bit erasure, rational SI nullspaces, `float32` deadzones, commuting gate cancellation, and finite-sample statistical gates. | `Lean 4 (v4.36.0)` |
| **[automata](https://github.com/Scientia-finita/automata)** | 64-cells-per-word SWAR cellular automata (`182.11 Gcells/s` Rule 30, `94.96 Gcells/s` reversible `Rule 30R`) and zero-float 2D Margolus `HppGas` (`15.76 Gsites/s`), resolving Loschmidt's paradox and auditing exhaustive $2^{16}$-state Landauer heat ($k_B T \ln 2$). | `Rust (#![forbid(unsafe_code)])` |
| **[physics](https://github.com/Scientia-finita/physics)** | Perturbation-shifted `float32` stencils (`8.33 Gsites/s` in `48 MB` Ada L2, `2.47x` over `float64`), 1-sweep mixed-precision Conjugate Gradient defect correction (`2.37e-11` error on `NVIDIA L4`, `1.76x` on `Tesla T4`), exact rational ($\mathbb{Q}$) Buckingham-$\Pi$ surrogates (`0.035%` vs `263.3%` OOD), and finite-bit coronagraph wave optics. | `Python 3.13`, `NumPy`, `CUDA 13`, `PyTorch` |
| **[gate](https://github.com/Scientia-finita/gate)** | Exact rational ($\mathbb{Q}^7$) dimensional RREF, unconditional trinomial McNemar statistical power (`N = 668` for `80.0%` vs `26.9%` at `N = 200`), Tango non-inferiority intervals, `CertifiedPredictor` Second-Law fallback guards (`0` untrusted escapes), PostgreSQL 17 `FORCE RLS`, and stateless `MCP v2`. | `Python 3.13`, `FastAPI`, `PostgreSQL 17`, `MCP` |

---

## Where Teams Use This & Connection to the `v1.2.0` Verification Triangle

Scientific computing, simulation, and formal-methods teams use `@Scientia-finita` whenever numerical solvers, quantized neural surrogates, or discrete state machines silently break physical invariants while aggregate RMSE or small smoke tests look green. These five foundational repositories supply the formal theorems, bit-packed reference kernels, and hardware profiles consumed directly by the unified `v1.2.0` verification suite:

- **[`vericore` (`v1.2.0`)](https://github.com/zuhalsicim/vericore)** ([live WASM studio](https://zuhalsicimkaradavut.com/vericore/)): embeds the `Finitum` constructive Lean 4.36.0 proof kernel, 64-bit SWAR cellular automata, reversible 2D `HppGas`, commuting circuit optimizer, and zero-dependency FIPS 180-4 SHA-256 implementation inside a zero-dependency Rust workspace (`vericore-automata`, `vericore-circuit`) with a pointer-free C11/C++20 header (`include/vericore.h`) and SARIF 2.1.0 certifier.
- **[`invaria` (`v1.2.0`)](https://github.com/zuhalsicim/invaria)** ([live Pyodide studio](https://zuhalsicimkaradavut.com/invaria/)): packages the `physics` and `gate` invariants (`precision.float32_stagnation`, `precision.krylov_defect`, `physics.thermal_conservation`, `optics.nyquist_propagation`, `stats.paired_release_gate`, `stats.sample_size_power`) as drop-in Python Array API, PyTorch, JAX, NVIDIA Warp, and Apache Arrow CI gates emitting `PASS`, `HOLD`, `INSUFFICIENT_POWER`, or `FAIL`.
- **[`physdeck` (`v1.2.0`)](https://github.com/zuhalsicim/physdeck)** ([live 60 FPS browser lab](https://zuhalsicimkaradavut.com/physdeck/)): extends [`scientia-finita.github.io`](https://scientia-finita.github.io/) with interactive trace replay (`physdeck.trace.v1` and `#trace=<base64url>` permalinks) so engineers can scrub frame-by-frame between a failing candidate solver and its repaired fallback across reversible `HppGas` ([Deck 2](https://zuhalsicimkaradavut.com/physdeck/#deck=automata-gas&seed=42)), Fraunhofer wave optics ([Deck 5](https://zuhalsicimkaradavut.com/physdeck/#deck=wave-tomography&seed=42)), and `288.15 K` `float32` stagnation ([Deck 6](https://zuhalsicimkaradavut.com/physdeck/#deck=float32-fleet&seed=42)).

---

## How It Compares to Existing Tools

| Capability | Textbook PDE / SciML Suites | Unit Trackers (`Pint`, `unyt`) | Standard Eval Harnesses | `@Scientia-finita` + `v1.2.0` Triangle |
| :--- | :--- | :--- | :--- | :--- |
| **Formal Foundation** | Paper derivations over $\mathbb{R}$ | Runtime unit tags only | Asymptotic Gaussian $z$-tests | **55 constructive Lean 4.36.0 theorems (`0 sorry`, `0 Classical.choice`)** |
| **Sub-ULP `float32` Stagnation** | Silent rounding loss on warm offsets | Not modeled | Not checked | **Exact half-ULP deadzone proof + shifted stencil & 1-sweep Krylov defect repair** |
| **Dimensional Surrogate Scaling** | Raw dimensional features or float SVD | Unit compatibility errors | Aggregate test-set RMSE | **Exact $\mathbb{Q}^7$ Gauss-Jordan RREF $\Pi$-groups + `CertifiedPredictor` fallback (`0` escapes)** |
| **Microscopic Reversibility** | Float truncation breaks time reversal | Not applicable | Not applicable | **Zero-float 64-bit SWAR (`182.11 Gcells/s`) & 2D `HppGas` (`0` bit errors out & back)** |
| **Browser & CI Reproducibility** | Static plots or local notebooks | Python runtime only | Scalar pass/fail logs | **60 FPS WebGPU + CPU deterministic labs, SHA-256 JSON artifacts, SARIF 2.1.0** |

---

## Quickstart

```sh
# 1. Machine-check all 55 constructive Lean 4.36.0 theorems (< 10 s, zero external dependencies)
git clone https://github.com/Scientia-finita/proofs.git
cd proofs
lake build
lake exe finitum-proofs

# 2. Run 64-bit SWAR and 2D HppGas Loschmidt/Landauer Rust benchmarks
git clone https://github.com/Scientia-finita/automata.git
cd automata
cargo test --release

# 3. Verify GPU/CPU numerical physics and SHA-256 hardware artifacts
git clone https://github.com/Scientia-finita/physics.git
cd physics
uv sync --frozen
uv run pytest
uv run python scripts/verify_all.py
```

---

## Scope and Limits

- **Model-to-code boundary:** The Lean 4.36.0 proofs verify the discrete lattice maps, dyadic rounding operators, exact rational nullspace algebra, commuting gate rewrites, and finite-sample binomial decision rules. Rust, Python, CUDA, and WGSL kernels mirror those discrete definitions and cross-check outputs against SHA-256 test vectors rather than compiling through a formally verified machine-code backend.
- **Physical regime coverage:** `physics` and `gate` target explicit/implicit finite-difference and finite-volume thermal/acoustic diffusion, 1D enthalpy solidification, scalar Fraunhofer/Angular-Spectrum coronagraph diffraction, and paired discrete evaluation gates; 3D turbulent Navier-Stokes and coupled multi-physics contact mechanics remain outside this foundational scope.

---

Created by [Zuhal Karadavut](https://zuhalsicimkaradavut.com) ([@zuhalsicim](https://github.com/zuhalsicim) · [ORCID 0009-0008-0228-3282](https://orcid.org/0009-0008-0228-3282)) and [Yücel Numan Karadavut](https://github.com/nubabanu) ([@nubabanu](https://github.com/nubabanu)). Licensed under the [Apache License, Version 2.0](LICENSE).
