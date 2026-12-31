# Model files

The public source ZIP does not contain model weights. Put models here before using them.

The separately prepared `QualityScaler-MOD-Builtin-Models.zip` preserves the
standard models inherited from the original project and includes the MOD replacement:

`NomosUni_compact_otf_mediumx2_fp16.onnx`

Extract that ZIP into the application root, preserving its `AI-onnx/` and `licenses/` folders.
For NomosUni, select **2x** and **NomosUni_compact_otf_mediumx2**.

Author: Philip Hofmann (Phhofm). License: CC BY 4.0.
Source: https://github.com/Phhofm/models/releases/tag/2xNomosUni_compact_otf_medium
Changes: converted the original FP32 ONNX Opset 17 export to FP16, corrected output
dimension names, and renamed the file. See `licenses/NomosUni-CC-BY-4.0.txt`.

The other built-in model files are also preserved in the model ZIP:

- `LVAx2_fp16.onnx`
- `RealESR_Gx4_fp16.onnx`, `RealESR_Ax4_fp16.onnx`
- `BSRGANx2_fp16.onnx`, `BSRGANx4_fp16.onnx`
- `RealESRGANx4_fp16.onnx`, `MSharpx4_fp16.onnx`
- `IRCNN_Mx1_fp16.onnx`, `IRCNN_Lx1_fp16.onnx`
- TinySR: `tinysr_vae_encoder_fp16.onnx`, `tinysr_transformer_int8.onnx`,
  `tinysr_vae_decoder_fp16.onnx`

The existing exports are copied without changing weights. Existing upstream
BSRGAN, Real-ESRGAN and TinySR notices are retained in
`licenses/THIRD_PARTY_NOTICES.txt` at the project root.
The exact conversion provenance and license coverage of every inherited ONNX export
has not been independently reverified here; review the model inventory and notices
before public redistribution. Inheriting files from a fork does not relicense them.
The application does not automatically hide missing built-in models.
