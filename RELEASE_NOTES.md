# QualityScaler MOD 2026.5 — source distribution

This is a source distribution, not a standalone executable or installer.
The application retains upstream version 2026.5.

## Highlights

- NVIDIA CUDA and optional TensorRT FP16 processing with engine/timing caches.
- Measured CUDA Graph selection, padded GPU tiles and memory-pressure retries.
- GPU output resizing/sharpening and compatible asynchronous image queues.
- Resume-aware duplicate-frame skipping in both video pipelines.
- Isolated frame/three-second Model Preview and split comparison.
- Verified custom-model import, fixed-profile model benchmark and saved scale choices.
- Per-file settings, hardware telemetry, pause-aware ETA and status activity scanner.
- Flicker-protected dialogs/window restore, aligned setting labels and compact scale resets.
- GitHub header banner and animated Coinos support link.
- NomosUni Compact Medium x2 converted to FP16 with author attribution.

## Source distribution changes

- Corrected CUDA dependencies instead of the upstream DirectML requirements.
- Added explicit Python 3.11 setup/start scripts and optional TensorRT requirements.
- Retained the original application MIT notices and added model/FFmpeg guidance.
- Excluded private settings, caches, virtual environments, development videos,
  large binaries and model weights from the source ZIP.
- Preserved all inherited standard models in a separate built-in-model ZIP,
  including the attributed NomosUni FP16 replacement.
- Organized graphics in `Assets/`, FFmpeg in `bin/`, documentation in `docs/`
  and third-party licenses in `licenses/`; all resource paths follow this layout.
- Credited the fork alongside the original authors in the root MIT license.
- Removed the upstream social-support shortcut from the fork's header.

## Known limitations

- Requires a separately installed Python environment; setup downloads dependencies.
- A fresh-machine dependency install has not yet been validated.
- NVIDIA driver/CUDA/cuDNN/TensorRT compatibility depends on the system.
- TensorRT's first engine build can take several minutes; cached engines are not portable.
- The source ZIP requires at least one separately installed model.
- Missing built-in models remain visible in the model menu; select an installed model.
- FFmpeg must be installed separately for video when using the public ZIPs.
- Individual inherited ONNX exports retain their existing license obligations;
  their exact conversion provenance has not been independently reverified.
- TinySR's INT8 transformer is inherited from upstream's December 2026 update;
  it is not an experimental MOD addition.
