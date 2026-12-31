# Runtime dependencies and model exports

The application source is MIT-licensed; dependencies and model files are not
relicensed by it. The root LICENSE credits the original authors and the MOD
modifications by (Ada)Fork (snojzpmkpj). The original upstream MIT notice is
preserved in `QualityScaler-upstream-MIT.txt`. Existing third-party notices are retained in
`THIRD_PARTY_NOTICES.txt`. License files copied from installed distributions are
provided in this directory as reference material. Source archives do not
bundle installed PyTorch, ONNX Runtime, CUDA, cuDNN or TensorRT binaries.

- PyTorch: https://github.com/pytorch/pytorch/blob/main/LICENSE
- ONNX Runtime: https://github.com/microsoft/onnxruntime/blob/main/LICENSE
- TensorRT: NVIDIA license; review before downloading or redistribution.
  https://docs.nvidia.com/deeplearning/tensorrt/latest/reference/license.html
- NVIDIA CUDA and cuDNN retain NVIDIA's applicable license terms.
- Model weights must be considered separately from model architecture code.
- NomosUni: see `NomosUni-CC-BY-4.0.txt` and the accompanying CC BY 4.0 legal text.
- BSRGAN / Real-ESRGAN / TinySR upstream notices are retained. The provenance and
  conversion history of each existing local ONNX export has not been independently
  established. Existing standard exports are preserved unchanged in the separate
  model ZIP, not the source archive; review their conditions before publication.
- LVA, MSharp and IRCNN inherited export provenance/license coverage has not been
  independently verified during this release preparation.
- FFmpeg: see `docs/FFMPEG.md` at the project root; the GPL-enabled local executable
  belongs in `bin/` and is not included in public ZIPs.

The custom `Assets/github.jpeg` (GitHub header banner) and `Assets/bt.gif`
(animated Bitcoin button) graphics were created with Image Banana 3 and are
released into the public domain by the maintainer. Third-party names and logos
retain their applicable rights; GitHub and Bitcoin names/logos do not imply
endorsement.

The inherited notice compendium also covers optional upstream build tooling,
including PyInstaller. Such tools are not required by this source distribution
unless a maintainer separately chooses to build a standalone executable.
