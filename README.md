# QualityScaler MOD

**Local AI upscaling for images and video on Windows, with CUDA and optional TensorRT acceleration.**

QualityScaler MOD builds on [Djdefrag’s QualityScaler](https://github.com/Djdefrag/QualityScaler). It adds an NVIDIA inference pipeline, an interactive model preview, and per-file batch settings. Media processing runs locally.

[![Support QualityScaler MOD on Coinos](https://img.shields.io/badge/Coinos-Support%20QualityScaler%20MOD-F7931A?logo=bitcoin&logoColor=white)](https://v3.coinos.io/snojzpmkpj/receive)

## Screenshots

Captured from the running MOD using a locally generated demo clip. Benchmark figures are measurements from that run.

**Video rendering** — live progress, ETA, FPS, and hardware telemetry.

![QualityScaler MOD rendering a demo video](screenshots/video-render.png)

**Model Preview** — inspect an upscaled frame with a draggable before/after divider, or compare a synchronized three-second video loop.

![Model Preview showing the original and the upscaled frame](screenshots/model-preview.png)

**Model benchmark** — measure and compare models within a 1×, 2×, or 4× scale group using a fixed test profile.

![Model benchmark results measured in QualityScaler MOD](screenshots/model-benchmark.png)

## What the MOD adds

- **CUDA and TensorRT:** Cached FP16 TensorRT engines for compatible fixed shapes, with CUDA for other shapes. An automatic warm-up comparison keeps CUDA Graphs only when they’re faster.
- **GPU tiling and post-processing:** Padded inputs can be uploaded once and tiled in GPU memory. Tile sizes can step down under memory pressure. Output resizing and sharpening can run on the GPU; 16-bit blending retains FP32 precision and sharpening leaves alpha untouched.
- **Batch processing:** Compatible image jobs can run in asynchronous batches. Both video pipelines skip identical consecutive frames; use the on-disk pipeline if you need to resume a stopped job.
- **Preview and per-file settings:** Compare models before committing to a render. Each queued file can have its own model, scaling and output settings.
- **Model management:** Verify and import custom ONNX models, filter by scale, and sort by name or measured performance. Benchmark results are saved per GPU.

## Release status

The latest local MOD package passed a fresh Python 3.11 environment installation
on the reference RTX 4070 Laptop GPU system: all eleven built-in models with CUDA,
GUI and real image/video preview tests passed. Optional TensorRT installation,
NomosUni TensorRT inference and preview integration also passed. This does not
certify other PCs, Windows installations, GPU models or drivers.

Screenshots show that local build; the repository's existing application files
have not yet been replaced by the finalized MOD package. **This is a source
distribution, not a standalone executable or installer.**

## Download

From the [Releases page](https://github.com/snojzpmkpj/QualityScaler-MOD/releases)
download (once the first beta is published):

| File | Purpose |
|---|---|
| `QualityScaler-MOD-2026.5-source.zip` | Application source and start/setup scripts |
| `QualityScaler-MOD-Builtin-Models.zip` | The eleven built-in models (13 ONNX files) |
| `SHA256SUMS.txt` | SHA-256 checksums for both ZIP files |

Verify a download in PowerShell and compare it with `SHA256SUMS.txt`:

```powershell
Get-FileHash .\QualityScaler-MOD-2026.5-source.zip -Algorithm SHA256
Get-FileHash .\QualityScaler-MOD-Builtin-Models.zip -Algorithm SHA256
```

Use these Release assets — not GitHub's automatically generated source archive,
which contains neither the model weights nor FFmpeg.

## Installation

Requirements: Windows 64-bit, Python **3.11 x64** (with the Windows Python
launcher), a current NVIDIA driver/GPU for acceleration, and several GB of
download and free disk space. CPU inference is also available. TensorRT is
optional. This MOD uses CUDA, not the upstream DirectML backend.

1. Extract `QualityScaler-MOD-2026.5-source.zip` into a writable folder.
2. Run **`Setup-QualityScaler.bat`** in that folder and confirm the download
   prompt. It creates a local `venv\` with CUDA-enabled PyTorch and all
   requirements. No administrator rights or system changes are needed.
3. Extract `QualityScaler-MOD-Builtin-Models.zip` into the **same** application
   folder, so the models land in `AI-onnx\`. Each model retains its own license.
4. For video, obtain a Windows FFmpeg build from
   [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) and place the executable at
   `bin\ffmpeg.exe`. FFmpeg is not included in the ZIP files. Check it with:

   ```powershell
   .\bin\ffmpeg.exe -version
   ```

5. Run **`Start-QualityScaler.bat`**. Add media, choose a model and output
   settings, optionally compare the result in **Model Preview**, then start.

Equivalent manual installation in PowerShell:

```powershell
py -3.11 -m venv venv
.\venv\Scripts\python.exe -m pip install --upgrade pip
.\venv\Scripts\python.exe -m pip install torch==2.11.0 --index-url https://download.pytorch.org/whl/cu128
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\venv\Scripts\python.exe -m pip check
.\venv\Scripts\python.exe -B QualityScaler.py
```

Optional TensorRT (close the app first, then restart it):

```powershell
.\venv\Scripts\python.exe -m pip install -r requirements-tensorrt.txt
```

Reference versions tested together: PyTorch 2.11.0+cu128, ONNX Runtime GPU
1.21.0, TensorRT CUDA 12 10.5.0. The first TensorRT engine build may take
several minutes. Do not mix `onnxruntime`, `onnxruntime-directml` and
`onnxruntime-gpu` in the same environment, and do not copy another PC's
`venv\` or TensorRT engine cache.

## Troubleshooting

Check the installed runtime with:

```powershell
.\venv\Scripts\python.exe -c "import torch, onnxruntime as ort; print(torch.__version__, torch.cuda.is_available()); print(ort.__version__, ort.get_available_providers())"
```

- **"Python environment is missing"** — run `Setup-QualityScaler.bat` first.
- **CUDA not available** — update the NVIDIA driver and confirm
  `torch.cuda.is_available()` prints `True`; check driver/CUDA/cuDNN versions
  before reinstalling packages.
- **TensorRT errors** — the TensorRT version must match the ONNX Runtime GPU
  build; remove the local engine cache under `benchmarks\_trt_cache\` and let
  it rebuild.
- **Video processing fails to start** — `bin\ffmpeg.exe` is missing or not a
  working Windows build (see step 4 above).
- **A model shows as missing** — extract the model ZIP into the application
  folder so the files are in `AI-onnx\`; missing built-in models stay visible
  in the list by design.
- **On-disk vs. in-memory video** — on-disk processing can resume a stopped
  job; in-memory jobs restart from the beginning.

For a failed start, run `Start-QualityScaler.bat` from a terminal and read the
error output (details may also be in `crash.log`).

## Credits and licenses

- **QualityScaler MOD:** modifications by **(Ada)Fork (snojzpmkpj)**.
- **Original application:** [Djdefrag / QualityScaler](https://github.com/Djdefrag/QualityScaler). The original Annunziata Gianluca and Djdefrag copyright notices are preserved in [LICENSE](LICENSE) and [LICENSE.txt](LICENSE.txt).
- **NomosUni Compact Medium ×2** by Philip Hofmann (Phhofm): [original model](https://github.com/Phhofm/models/releases/tag/2xNomosUni_compact_otf_medium), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The MOD converts the FP32 ONNX export to FP16, corrects the output dimension names, and renames the file. See the [model attribution](licenses/NomosUni-CC-BY-4.0.txt) and [full license terms](licenses/CC-BY-4.0-legalcode.txt).
- Other components and models retain their own licenses; see [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
