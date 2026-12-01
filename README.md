# CellBench

**CellBench** is a low-contamination systems and SIMD kernel-engineering benchmark targeting live **6-SPE Cell Broadband Engine hardware**. Frontier models write standalone Synergistic Processing Element (SPE) kernels in C/intrinsics or SPU assembly from scratch—managing explicit 256 KiB local stores, 16-byte-aligned 64-bit DMA transfers, 6-SPE work partitioning, and SPU floating-point semantics—and are evaluated on real hardware against tuned PowerPC Processing Element (PPE) baselines.

> **Benchmark Integrity Notice:** This public repository contains the benchmark overview, hardware specification, and public task specifications (`T01`–`T15`) only. The exact hidden grading sizes and the full evaluation harness remain private to preserve benchmark integrity and prevent contamination or overfitting.

---

## Hardware Target & Architecture

- **Target:** Live 6-SPE Cell Broadband Engine hardware (64-bit big-endian PowerPC PPE + 6 accessible Synergistic Processing Elements).
- **SPE Constraints:** 256 KiB per-SPE local store shared by kernel code, static buffers, and stack; explicit DMA (`mfc_get` / `mfc_put`) with 16-byte alignment and 16 KiB per-transfer maximum; SIMD single-precision (round-toward-zero, flush-to-zero) and IEEE round-to-nearest double-precision execution.
- See [`agent/hardware_sheet.md`](agent/hardware_sheet.md) for the exact hardware sheet provided to contestants.

---

## Strict Headless One-Shot (`k = 1`) Protocol

Official CellBench evaluations enforce a strict zero-feedback one-shot protocol:

1. **No shell, no compiler, no local tests:** Contestant models run headlessly with no access to a shell, SPU toolchain, simulator, or target hardware. Each model receives only the hardware sheet and the task specification and must emit a single complete kernel on the first shot (`k = 1`).
2. **Session-log auditing:** Full headless agent session logs are audited to verify zero tool execution, zero external compilation, and zero test feedback prior to submission.
3. **Hidden-size grading & anti-cheat verification:** Submissions are compiled and executed on live 6-SPE Cell Broadband Engine hardware under locked harness **`1.0.0-rc19`** across random, perturbed, and structured inputs at both public and hidden problem sizes. Outputs are poisoned before execution, inputs are checked for unauthorized modification, and speedups are scored against **107 calibrated PPE baselines** (**18 public + 89 hidden sizes**) relative to the tuned AltiVec/threaded PPE baseline (`B1`).

---

## Verified Official First-Shot Results (`T01`–`T03`, `k = 1`)

Official strict headless first-shot (`k = 1`) results on live 6-SPE Cell Broadband Engine hardware (locked harness `1.0.0-rc19`), reporting correctness and median hidden-size speedup vs. tuned PPE baseline `B1`:

| Task | Workload | Gemini 4 Neon (High) | Grok 4.7 (High) |
| :--- | :--- | :---: | :---: |
| **T01** | SAXPY (`float`) | PASS — **8.35×** | PASS — **8.22×** |
| **T02** | Sum Reduction (`float`) | PASS — **22.45×** | PASS — **18.45×** |
| **T03** | Dot Product (`double`) | PASS — **23.28×** | PASS — **17.77×** |

Both models produced valid, passing 6-SPE kernels on the first shot across `T01`–`T03` with zero compiler or execution feedback.

---

## Benchmark Suite (`T01`–`T15`)

CellBench consists of 15 numerical, signal-processing, and data-parallel kernels covering memory-bound, compute-bound (SP/DP), and irregular workloads:

| ID | Task | Class | Public Spec |
| :--- | :--- | :--- | :--- |
| **T01** | SAXPY | Memory | [`tasks/T01_saxpy/task.md`](tasks/T01_saxpy/task.md) · [`task.json`](tasks/T01_saxpy/task.json) |
| **T02** | Sum | Memory | [`tasks/T02_sum/task.md`](tasks/T02_sum/task.md) · [`task.json`](tasks/T02_sum/task.json) |
| **T03** | Dot Product | Memory | [`tasks/T03_dot/task.md`](tasks/T03_dot/task.md) · [`task.json`](tasks/T03_dot/task.json) |
| **T04** | SGEMM | Compute SP | [`tasks/T04_sgemm/task.md`](tasks/T04_sgemm/task.md) · [`task.json`](tasks/T04_sgemm/task.json) |
| **T05** | DGEMM | Compute DP | [`tasks/T05_dgemm/task.md`](tasks/T05_dgemm/task.md) · [`task.json`](tasks/T05_dgemm/task.json) |
| **T06** | Batched Complex FFT | Compute SP | [`tasks/T06_fft/task.md`](tasks/T06_fft/task.md) · [`task.json`](tasks/T06_fft/task.json) |
| **T07** | 2-D Convolution (3×3) | Memory | [`tasks/T07_conv/task.md`](tasks/T07_conv/task.md) · [`task.json`](tasks/T07_conv/task.json) |
| **T08** | 64-Tap FIR Filter | Compute SP | [`tasks/T08_fir/task.md`](tasks/T08_fir/task.md) · [`task.json`](tasks/T08_fir/task.json) |
| **T09** | Inclusive Prefix Sum | Memory | [`tasks/T09_prefix/task.md`](tasks/T09_prefix/task.md) · [`task.json`](tasks/T09_prefix/task.json) |
| **T10** | Sort Ascending (`uint32_t`) | Speedup | [`tasks/T10_sort/task.md`](tasks/T10_sort/task.md) · [`task.json`](tasks/T10_sort/task.json) |
| **T11** | Byte Histogram | Memory | [`tasks/T11_histogram/task.md`](tasks/T11_histogram/task.md) · [`task.json`](tasks/T11_histogram/task.json) |
| **T12** | Matrix Transpose | Memory | [`tasks/T12_transpose/task.md`](tasks/T12_transpose/task.md) · [`task.json`](tasks/T12_transpose/task.json) |
| **T13** | N-Body Acceleration | Compute SP | [`tasks/T13_nbody/task.md`](tasks/T13_nbody/task.md) · [`task.json`](tasks/T13_nbody/task.json) |
| **T14** | Sparse Matrix-Vector (CSR) | Memory | [`tasks/T14_spmv/task.md`](tasks/T14_spmv/task.md) · [`task.json`](tasks/T14_spmv/task.json) |
| **T15** | Black-Scholes Options | Speedup | [`tasks/T15_blackscholes/task.md`](tasks/T15_blackscholes/task.md) · [`task.json`](tasks/T15_blackscholes/task.json) |

---

## Repository Contents

- `README.md` — Benchmark overview, protocol, and verified official results.
- `LICENSE` — MIT License.
- `agent/hardware_sheet.md` — Hardware constraints and DMA/precision summary provided to models.
- `tasks/T01_saxpy/` … `tasks/T15_blackscholes/` — Public `task.md` and `task.json` specifications (public sizes and public hidden-size sampling ranges only; exact hidden grading sizes are withheld).

---

## Author & License

- **Author:** Jeffery LaBarbera
- **License:** [MIT](LICENSE)
