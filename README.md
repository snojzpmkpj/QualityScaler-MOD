# QualityScaler MOD (Ada Fork)

> **High-performance fork of [Djdefrag/QualityScaler](https://github.com/Djdefrag/QualityScaler) engineered for NVIDIA Ada Lovelace GPUs (RTX 40-series) and modern CUDA/TensorRT pipelines.**

This fork keeps the single-file portability and existing model compatibility of the original project while reworking the inference, memory-transfer, tiling, and preview pipelines for maximum GPU throughput and stability.

---

## Key Improvements Over Upstream

### TensorRT & CUDA Graphs
* **Expanded TensorRT Coverage:** Uniform reflect-padding and exact post-crop allow odd input resolutions with tiling to run on cached TensorRT engines instead of falling back to dynamic CUDA.
* **A/B-Verified CUDA Graphs:** Static input/output buffers with automatic warm-up benchmarking enable TensorRT CUDA Graphs only when they measurably beat normal TensorRT execution.
* **Shared Timing Cache & 2 GiB Workspace:** Cross-resolution TensorRT timing cache with file locking speeds up cold engine builds, paired with VRAM- and Windows-commit-guarded 2 GiB workspace allocation.

### GPU Memory & Tiling Pipeline
* **Single-Upload GPU Tiling:** Padded images are uploaded once to VRAM and sliced directly on the GPU, avoiding redundant host-to-device transfers across overlapping tiles.
* **FP16 Blending with 16-Bit Protection:** 8-bit inputs blend in FP16 to halve memory bandwidth, while 16-bit images stay in FP32 with proper rounding and clamping (0-65535) to prevent overflow.
* **2-Slot Pinned-Memory Pipelining & Adaptive OOM Recovery:** Event-synchronized pinned host buffers overlap transfers on large images, and VRAM limits automatically step down tile sizes without aborting the job.

### GPU Post-Processing & Color Integrity
* **VRAM Resize & Unsharp Mask:** Output scaling and separable Gaussian sharpening run directly on the GPU before readback, with a zero-copy no-op fast path when scaling is 100% and sharpening is off.
* **Alpha Channel Protection:** Transparent PNG/RGBA alpha channels are scaled cleanly without sharpening artifacts on both GPU and CPU paths.

### Interactive Model Preview & Batch Efficiency
* **Frame & 3-Second Loop Preview:** Inspect any video timestamp or image before rendering with a synchronized split-screen slider, zoom/pan, and live render-time (ETA) estimation.
* **Async GUI Image Batches & Resume-Safe Duplicate Skip:** Identically configured GUI image queues automatically bundle into asynchronous TensorRT batches, while identical consecutive video frames are skipped safely across chunk boundaries and resumes.

---

## System Requirements & Tested Environment
* **OS:** Windows 10 / 11 (64-bit)
* **GPU:** NVIDIA GPU with CUDA & TensorRT support (tested on **RTX 4070 Laptop GPU / AD106**, 8 GB VRAM)
* **Runtime:** Python environment with [PyTorch](https://github.com/pytorch/pytorch) (CUDA), [ONNX Runtime GPU](https://github.com/microsoft/onnxruntime) (`1.21+` with TensorRT `10.5+`), [OpenCV](https://github.com/opencv/opencv), and [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter)

---

## Setup & Usage
1. Download the base project folders (`commonCore`, `commonUI`, `AI-onnx`, `Assets`) from [Djdefrag/QualityScaler](https://github.com/Djdefrag/QualityScaler).
2. Place the [AI models](https://gofile.io/d/2JtkMMNk) into `/AI-onnx` and [FFmpeg](https://www.gyan.dev/ffmpeg/builds/) (`ffmpeg.exe`) into `/Assets/ffmpeg.exe`.
3. Replace `QualityScaler.py` with the modified version from this repository.
4. Run `python QualityScaler.py`.

## Credits
* Upstream application and UI design by [Djdefrag](https://github.com/Djdefrag/QualityScaler).
