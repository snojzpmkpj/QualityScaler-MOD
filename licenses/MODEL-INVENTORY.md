# Built-in models

The MOD preserves the standard model list in upstream QualityScaler's
[December 16, 2026 revision](https://github.com/Djdefrag/QualityScaler/commit/0876aa619ee2145fb10b4db02ac1382eaa0b1fad).
That upstream update explicitly changes the TinySR transformer from FP16 to
INT8. The earlier `2026.5` tag still refers to FP16; the MOD follows the later
upstream revision for this file.

## Inherited standard exports

| Model | Files |
|---|---|
| LVA x2 | `LVAx2_fp16.onnx` |
| RealESR General x4 | `RealESR_Gx4_fp16.onnx` |
| RealESR Anime x4 | `RealESR_Ax4_fp16.onnx` |
| BSRGAN x2 | `BSRGANx2_fp16.onnx` |
| BSRGAN x4 | `BSRGANx4_fp16.onnx` |
| RealESRGAN x4 | `RealESRGANx4_fp16.onnx` |
| MSharp x4 | `MSharpx4_fp16.onnx` |
| IRCNN Medium x1 | `IRCNN_Mx1_fp16.onnx` |
| IRCNN Large x1 | `IRCNN_Lx1_fp16.onnx` |
| TinySR x4 | `tinysr_vae_encoder_fp16.onnx`, `tinysr_transformer_int8.onnx`, `tinysr_vae_decoder_fp16.onnx` |

These are twelve inherited files for ten models. Files are preserved unchanged
from the project's existing model directory. This source-code inventory is not
a claim of independent binary provenance verification for every ONNX export.

## MOD addition

`NomosUni_compact_otf_mediumx2_fp16.onnx` by Philip Hofmann (Phhofm), CC BY 4.0.
Converted to FP16, renamed and assigned distinct output dimension names.
See [NomosUni attribution](NomosUni-CC-BY-4.0.txt).

Total: **thirteen ONNX files for eleven models**.
No custom Gater exports or superseded NomosUni models are part of this package.

The MIT license of the application does not relicense model weights. Consult
[Third-party notices](THIRD_PARTY_NOTICES.txt) and
[Runtime notices](RUNTIME-NOTICES.md) for the inherited license records.
