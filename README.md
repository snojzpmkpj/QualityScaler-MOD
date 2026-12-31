# QualityScaler MOD

**Local AI upscaling for images and video on Windows, with CUDA and optional TensorRT acceleration.**

QualityScaler MOD builds on [Djdefrag’s QualityScaler](https://github.com/Djdefrag/QualityScaler). It adds an NVIDIA inference pipeline, an interactive model preview, and per-file batch settings. Media processing runs locally.

## Screenshots

Captured from the running MOD using a locally generated demo clip. Benchmark figures are measurements from that run.

**Video rendering** — live progress, ETA, FPS, and hardware telemetry.

![QualityScaler MOD rendering a demo video](docs/screenshots/video-render.png)

**Model Preview** — inspect an upscaled frame with a draggable before/after divider, or compare a synchronized three-second video loop.

![Model Preview showing the original and the upscaled frame](docs/screenshots/model-preview.png)

**Model benchmark** — measure and compare models within a 1×, 2×, or 4× scale group using a fixed test profile.

![Model benchmark results measured in QualityScaler MOD](docs/screenshots/model-benchmark.png)

## What the MOD adds

- **CUDA and TensorRT:** Cached FP16 TensorRT engines for compatible fixed shapes, with CUDA for other shapes. An automatic warm-up comparison keeps CUDA Graphs only when they’re faster.
- **GPU tiling and post-processing:** Padded inputs can be uploaded once and tiled in GPU memory. Tile sizes can step down under memory pressure. Output resizing and sharpening can run on the GPU; 16-bit blending retains FP32 precision and sharpening leaves alpha untouched.
- **Batch processing:** Compatible image jobs can run in asynchronous batches. Both video pipelines skip identical consecutive frames; use the on-disk pipeline if you need to resume a stopped job.
- **Preview and per-file settings:** Compare models before committing to a render. Each queued file can have its own model, scaling and output settings.
- **Model management:** Verify and import custom ONNX models, filter by scale, and sort by name or measured performance. Benchmark results are saved per GPU.

## Download

Source distribution based on QualityScaler 2026.5. This is **not a standalone
Windows executable or installer**. See [Release Notes](RELEASE_NOTES.md).
Find published packages on the [Releases page](https://github.com/snojzpmkpj/QualityScaler-MOD/releases).

The source ZIP excludes model weights, FFmpeg and the Python runtime.
The separate built-in-model ZIP preserves the standard models inherited from the
original project, plus the attributed NomosUni FP16 replacement.
Each model retains its own applicable license terms.

## Requirements

- Windows x64, Python **3.11 x64**, and a compatible NVIDIA driver/GPU for acceleration.
  The local reference system uses an RTX 4070 Laptop GPU.
- CUDA-enabled PyTorch and ONNX Runtime GPU. This MOD does not use DirectML.
- Sufficient system RAM, VRAM and disk space; dependency downloads require several GB.
- At least one model in `AI-onnx/`. FFmpeg in `bin/ffmpeg.exe` for video.
- TensorRT is optional; CPU inference remains available.

### Setup

1. Extract the source archive into a writable folder.
2. Install Python 3.11 x64 with the Windows Python launcher.
3. Run **Setup-QualityScaler.bat**. It creates `venv/` and asks before downloads.
4. Extract `QualityScaler-MOD-Builtin-Models.zip` into the same application folder.
   See [Model files](AI-onnx/README.md) for attribution and other models.
5. Obtain FFmpeg separately for video: [instructions](docs/FFMPEG.md).
6. Run **Start-QualityScaler.bat**. Choose a scale and a model.
   Missing built-in models stay visible if you install only some model files.

Equivalent manual installation in PowerShell:

```powershell
py -3.11 -m venv venv
.\venv\Scripts\python.exe -m pip install --upgrade pip
.\venv\Scripts\python.exe -m pip install torch==2.11.0 --index-url https://download.pytorch.org/whl/cu128
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\venv\Scripts\python.exe -m pip check
.\venv\Scripts\python.exe -B QualityScaler.py
```

For optional TensorRT, close the app and install:

```powershell
.\venv\Scripts\python.exe -m pip install -r requirements-tensorrt.txt
```

Reference versions: PyTorch 2.11.0+cu128, ONNX Runtime GPU 1.21.0,
TensorRT CUDA 12 10.5.0. These worked together in an isolated fresh-environment
installation test on the reference RTX 4070 Laptop GPU system (all eleven
built-in models, GUI and real previews passed); other PCs, Windows
installations, GPU models and drivers remain unverified. Do not mix
`onnxruntime`, `onnxruntime-directml`
and `onnxruntime-gpu` in the same environment. Do not copy another machine's
virtual environment or TensorRT engine cache.

### Using the app

Add images or videos, choose a model and output settings, optionally compare in
**Model Preview**, then start upscaling. Settings can be set per file.
On-disk video processing supports resuming; in-memory jobs restart from the beginning.
The first TensorRT build may take several minutes.

### Diagnostics

```powershell
.\venv\Scripts\python.exe -c "import torch, onnxruntime as ort; print(torch.__version__, torch.cuda.is_available()); print(ort.__version__, ort.get_available_providers())"
```

For failed starts, run the start script from a terminal and read its error output.
For missing CUDA DLLs or TensorRT failures, check compatible driver, CUDA/cuDNN
and runtime versions before reinstalling packages. No pagefile or driver changes
are made by the setup script.

## Project layout

See [Project structure](docs/PROJECT-STRUCTURE.md) for the application folders.
Graphics belong in `Assets/`, external executables in `bin/`, documentation in
`docs/`, model weights in `AI-onnx/`, and third-party notices in `licenses/`.

## Credits and licenses

- **QualityScaler MOD:** modifications by **(Ada)Fork (snojzpmkpj)**.
- **Original application:** [Djdefrag / QualityScaler](https://github.com/Djdefrag/QualityScaler), with the original Annunziata Gianluca and Djdefrag copyright notices preserved. See [LICENSE](LICENSE) and [upstream MIT notice](licenses/QualityScaler-upstream-MIT.txt).
- **NomosUni Compact Medium ×2** by Philip Hofmann (Phhofm): [original model](https://github.com/Phhofm/models/releases/tag/2xNomosUni_compact_otf_medium), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The MOD converts the FP32 ONNX export to FP16, corrects the output dimension names, and renames the file.
- **Header graphics:** The GitHub header banner (`Assets/github.jpeg`) and the animated Bitcoin button (`Assets/bt.gif`) were created with Image Banana 3 and are released into the public domain by the maintainer.
- Other components and models retain their own licenses; see [Third-party notices](licenses/THIRD_PARTY_NOTICES.txt), [Runtime notices](licenses/RUNTIME-NOTICES.md), and [Model inventory](licenses/MODEL-INVENTORY.md).
