# Measured results

Apple M1 Mac mini (8-core GPU, 16 GB), macOS 27.0.1. The same 100 frames (704 × 576, a 1960s puppet series) were used for every row.

| Engine | Speed | Difference from PyTorch (0–255 per pixel) | Looks |
|---|---|---|---|
| PyTorch 2.7.0, Apple GPU (MPS) | **1.86 fps** | reference | reference |
| Core ML FP16, `CPU_AND_GPU` | **2.72 fps** (1.5×) | mean 3.34, worst 76 | indistinguishable |
| Core ML FP16, `ALL` (Neural Engine) | **4.58 fps** (2.5×) | mean 9.27, worst 119 | **visibly washed out**, faces grayer |
| Core ML FP32, `ALL` | 2.23 fps | mean 3.32, worst 79 | indistinguishable |
| Core ML FP32, `CPU_AND_GPU` | 2.22 fps | mean 3.44, worst 86 | indistinguishable |

End to end on the same M1, the Core ML script ran a 140-frame clip at **2.63 fps** (`CPU_AND_GPU`). Full batches with PyTorch ran at 1.77–1.78 fps.

**What that means for running time** (at 2.7 fps with Core ML on the GPU):

| Length | PyTorch on an M1 GPU | Core ML on an M1 GPU |
|---|---|---|
| 25-minute episode (≈37,500 frames) | ≈ 5 h 50 min | ≈ 3 h 50 min |
| 90-minute film at 24 fps (≈129,600 frames) | ≈ 20 h | ≈ 13 h |

**Why the Neural Engine fades the color:** it computes in 16-bit floating point. DDColor's color outputs reach about ±260 before they are turned into a picture, and somewhere in the network the reduced precision costs saturation. The GPU runs the same FP16 model with results that match PyTorch closely. This explanation is Claude's inference from the measurements above, not something Apple or the DDColor authors have stated.
