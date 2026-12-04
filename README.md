### Hi, I'm Matteo: GPU kernel & HPC engineer

- 🔬 **M.Sc. thesis at Max Planck IPP:** ported the particle-in-cell module of JOREK (a production fusion-plasma code) to
  multi-node **H100** clusters with single-source HIP: **up to 32.9× over the CPU code** and **8.6× over the previous
  OpenMP GPU port**, scaling to 48 GPUs; runs unchanged on H100, A100 and AMD MI300A.
  [Report (DOI)](https://doi.org/10.17617/2.3737841)
- ⚡ **[cuda-gemm-demo](https://github.com/MatteoArrigo/cuda-gemm-demo):** transformer kernels from scratch in CUDA C++,
  inline PTX and CuTe: Tensor Core GEMM with a TMA + warp-specialized mainloop (within 1.5 % of CUTLASS), fused
  attention, paged-KV decode, W4A16 GEMV, NCCL tensor parallelism. Every number profiled with Nsight Compute.
- 🎓 Double M.Sc. in High Performance Computing (EUMaster4HPC), Politecnico di Milano & University of Luxembourg, 110/110 cum laude.
- 🇺🇸 U.S. citizen · available immediately · open to relocate to the SF Bay Area · [LinkedIn](https://www.linkedin.com/in/matteoarrigo/)

**Tools:** CUDA · PTX · HIP/ROCm · CUTLASS/CuTe · NCCL · MPI · Nsight Compute/Systems · C++ · Fortran · Python · Slurm
