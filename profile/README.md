# Scientia Finita

**Physics, mathematics, and machine learning built without fake infinities.**

Nature holds no actual infinity: a finite volume of space carries a finite number of bits, erasing a bit costs real heat ($k_B T \ln 2$), and every change spreads at finite speed from neighbour to neighbour. Yet standard equations assume infinite decimal places and infinite data—so when they meet real silicon, small signals round to zero, compressed neural networks quietly break physical laws, and small benchmarks mistake noise for progress.

**Scientia Finita** treats every law and model as a simple, finite program that anyone can touch in the browser and any compiler can verify from first principles.

---

### Five Questions, Five Clean Repositories

Each repository uses a single primary stack, stays small enough to read in one sitting, and tests every number it prints in CI:

| Repository | Everyday Question | Stack |
| :--- | :--- | :--- |
| **[Scientia-finita.github.io](https://github.com/Scientia-finita/Scientia-finita.github.io)** | *Can you see and touch every law in your browser at 60 frames per second?* Interactive WebGPU experiments (`EN` & `DE`) and an 8-page illustrated monograph. | `TypeScript 6`, `React 19`, `WebGPU (.wgsl)`, `LaTeX` |
| **[proofs](https://github.com/Scientia-finita/proofs)** | *Does the math hold without hand-waving or `sorry`?* Constructive machine-checked proofs for finite light-cones, reversible conservation, bit erasure, dimensional ratios, and rounding deadzones. | `Lean 4 (v4.36.0)` |
| **[automata](https://github.com/Scientia-finita/automata)** | *Why doesn't spilled perfume go back into the bottle?* Bit-packed reversible lattice gases and cellular automata showing how heat and time's arrow emerge from tiny reversible rules. | `Rust (unsafe forbidden)` |
| **[physics](https://github.com/Scientia-finita/physics)** | *Why did the computer forget the breeze, and why does twice the thickness take four times the wait?* GPU defect correction, dimensionless surrogates (cooling & battery life), `CUDA INT4` kernels, and starlight wave optics. | `Python 3.13`, `CUDA 13`, `NVIDIA Warp`, `JAX`, `PyTorch` |
| **[gate](https://github.com/Scientia-finita/gate)** | *How many questions before you actually know?* Evolutionary law search, exact finite-sample power, Tango non-inferiority gates, Second-Law fallback guards (`0` untrusted answers), `Temporal`, `PostgreSQL RLS`, and `MCP v2`. | `Python 3.13`, `FastAPI`, `PostgreSQL 17`, `Temporal`, `MCP` |

---

Created by **[Zuhal Karadavut](https://zuhalsicimkaradavut.com)** ([@zuhalsicim](https://github.com/zuhalsicim) · [ORCID 0009-0008-0228-3282](https://orcid.org/0009-0008-0228-3282)).
