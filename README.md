# Yanwen Xu

GPU driver engineer at Samsung, with a Ph.D. in heterogeneous computing from UC Santa Cruz.
I measure, model, and speed up GPU workloads on mobile and edge SoCs.

### Selected work

- **ExecuTorch Vulkan backend**: cooperative-matrix kernels for linear and matmul operators, merged into PyTorch's on-device runtime.
  The 4-bit kernels give 2.0x to 4.3x faster Llama 3.2 1B prefill on Intel Arc B580 and NVIDIA RTX 4070 Ti SUPER.
  [#24000](https://github.com/pytorch/executorch/pull/24000) · [#19009](https://github.com/pytorch/executorch/pull/19009) · [poster](https://events.linuxfoundation.org/pytorch-conference-north-america/program/schedule-posters/?id=1294854) at PyTorch Conference North America 2026
- **[igpu-roofline](https://github.com/xuyanwen2012/igpu-roofline)** measures achievable compute, bandwidth, and latency limits of mobile and integrated GPUs with Vulkan.
- **[BetterTogether](https://github.com/ucsc-redwood/better-together)** pipelines an application across the CPU cores and integrated GPU of one SoC.
  2.14x geomean speedup over the faster of CPU-only and GPU-only baselines on NVIDIA, Arm, and Qualcomm GPUs.
  **Best Paper Award, IISWC 2025** · [paper](https://xuyanwen2012.github.io/publications/pdf-iiswc.pdf) · [slides](https://xuyanwen2012.github.io/publications/pdf-iiswc-slides.pdf)
- **[Redwood](https://github.com/xuyanwen2012/redwood-rt)** splits tree-traversal workloads between CPUs and accelerators, with CPU, CUDA, and SYCL backends.
  ISPASS 2023 · [paper](https://xuyanwen2012.github.io/publications/pdf-ispass.pdf) · [slides](https://xuyanwen2012.github.io/publications/pdf-ispass-slides.pdf)
- **GPU Goldmines** specifies, runs, and tunes WebGPU kernels for LLM inference on edge devices.
  arXiv 2026 · [paper](https://arxiv.org/pdf/2610.17321)

### Tools

C++ · Vulkan · OpenCL · CUDA · SYCL · Python · Rust

### More

[Website](https://xuyanwen2012.github.io/) · [Google Scholar](https://scholar.google.com/citations?user=dz62UqAAAAAJ) · [LinkedIn](https://www.linkedin.com/in/yanwenxu/) · [Email](mailto:xuyanwen2012@gmail.com)
