# Project structure

```text
QualityScaler-MOD/
  .github/FUNDING.yml           Coinos support link
  Assets/                      Icons, logos, github.jpeg and animated bt.gif
  AI-onnx/                     Built-in/custom model weights and model instructions
  bin/ffmpeg.exe               Separately obtained Windows FFmpeg executable
  commonCore/                  Included backend library
  commonUI/                    Included UI library
  docs/                        Documentation and screenshots
  licenses/                    Original MIT notice and third-party license records
  benchmarks/                  Regression tests; generated preview/engine caches
  QualityScaler.py             Main application
  model_preview.py             Isolated preview implementation and worker
  gpu_pipeline_helpers.py      GPU pipeline helpers
  LICENSE                      Application MIT license, original and MOD credits
  README.md                    Setup, features and usage
  RELEASE_NOTES.md              Distribution notes
  requirements.txt             CUDA application dependencies
  requirements-tensorrt.txt     Optional TensorRT dependencies
  Setup-QualityScaler.bat       Create the local Python environment
  Start-QualityScaler.bat       Run the application
```

Resources are resolved relative to the application, not the current shell folder.
Start/setup scripts switch to the application folder automatically.

The source ZIP has no FFmpeg executable or model weights. Extract the separate
built-in-model ZIP into the application root, and obtain FFmpeg separately.
Do not move the Python modules or the included `commonCore`/`commonUI` package
folders independently. The application creates caches below `benchmarks/`;
they are local, machine-dependent and excluded from Git.

## License layout

- Root `LICENSE`: MIT terms crediting the original authors and the MOD changes.
- `licenses/QualityScaler-upstream-MIT.txt`: original upstream notice, unchanged.
- `licenses/THIRD_PARTY_NOTICES.txt`: inherited component/model notice compendium.
- `licenses/RUNTIME-NOTICES.md`: dependency and redistribution overview.
- `licenses/MODEL-INVENTORY.md`: upstream model list and the NomosUni addition.
- Other files in `licenses/`: applicable dependency/model license texts.
