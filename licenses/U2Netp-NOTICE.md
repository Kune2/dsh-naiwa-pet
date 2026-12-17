# U-2-Netp model notice

- Model: `u2netp.onnx` from `@planby-tech/rmbg-webgpu@0.2.1` (bundled in `client.cutout.js` in modified form)
- Model family: U-2-Net / U-2-Netp, <https://github.com/xuebinqin/U-2-Net>
- License: Apache License 2.0 (see `Apache-2.0.txt`)
- Upstream release artifact: `u2netp.onnx` from `rembg` v0.0.0, <https://github.com/danielgatis/rembg/releases>
- Original file SHA-256: `309c8469258dda742793dce0ebea8e6dd393174f89934733ecc8b14c76f4ddd8`
- Modified file SHA-256: `f311c376a87578199c3705c4d8682e90cf2319e2bac1ee5bc927d13a66de3b23`
- Modification: all MaxPool `ceil_mode` attributes were changed from `1` to `0` so the model can run on ONNX Runtime Web's WebGL execution provider. The input is fixed at 320 × 320, and CPU inference on a test input produced bit-identical values for the original and modified models (maximum absolute difference 0).

The original and modified model files are the same size (4,574,861 bytes). The model is embedded as a base64 string in `client.cutout.js`.
