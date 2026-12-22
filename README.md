<div align="center">

# Parallel Computing and GPU Programming (PGC) Laboratory
### Laboratory Experiments, Parallel Architectures, Synchronization Benchmarks & Implementations

**Student:** Sunayana Kamat  
**Repository:** [sunayanakamat04/PGC_lab](https://github.com/sunayanakamat04/PGC_lab)  

---

</div>

## Repository Index

| Directory | Experiment / Project | Technologies | Key Highlights |
| :--- | :--- | :--- | :--- |
| [`Experiment_1/`](./Experiment_1) | **Experiment 1:** High Performance Matrix Multiplication & Parallel Models | OpenMP, MPI, CUDA, C | Sequential vs OpenMP vs MPI vs CUDA benchmarks, speedup & roofline analysis |
| [`Experiment_2/`](./Experiment_2) | **Experiment 2:** Multithreaded Programming with Pthreads & OpenMP | POSIX Threads, OpenMP, C | Thread creation, mutexes, barriers, work-sharing, race conditions |
| [`Experiment_3/`](./Experiment_3) | **Experiment 3:** Analyze Synchronization Mechanisms in Parallel Programs | OpenMP, POSIX Semaphores, C | Race conditions, critical sections, atomics, barriers, binary semaphores, 1-8 thread benchmark |
| [`Experiment_4/`](./Experiment_4) | **Experiment 4:** Analyze Cache Coherence (MSI, MESI, MOESI) & NUMA Performance | OpenMP, numactl, Python, C | Snooping protocols simulator, false sharing ping-pong analysis, 512MB memory sweep |
| [`Experiment_5/`](./Experiment_5) | **Experiment 5:** Neural Network Layers in CUDA | CUDA, C++, Python | Matrix multiplication + bias, ReLU & Sigmoid kernels, CPU vs GPU forward pass benchmark |
| [`Experiment_6/`](./Experiment_6) | **Experiment 6:** CUDA Memory Coalescing & Matrix Operations | CUDA, C++ | Uncoalesced vs coalesced shared-memory tiled transpose (4096×4096) & naive matmul (1024×1024) |
| [`Experiment_7/`](./Experiment_7) | **Experiment 7:** GPU Profiling, Utilization & Stream Overlap | PyTorch, CUDA, Python | Pinned memory, double-buffered multi-stream overlap, `torch.profiler` trace & `nvidia-smi` analysis |
| [`Experiment_8/`](./Experiment_8) | **Experiment 8:** Mixed Precision Model Training | PyTorch, AMP, Python | FP32 vs Automatic Mixed Precision (AMP) CNN training on MNIST across batch sizes 32–256 |
| [`Team_Assignment/`](./Team_Assignment) | **Team Assignment:** Parallel Vector Multiplication | OpenMP, C, Python | Scalability and vector operation acceleration |
| [`PGC_Course_Project/`](./PGC_Course_Project) | **Course Project:** CUDA Embedding-Bag and Irregular Memory-Access Optimization | CUDA, C++, PowerShell, Python, HTML/JS | CPU vs Naive CUDA vs Warp CUDA, 32-config + 10M–40M Wikipedia benchmarks, live dashboard |
