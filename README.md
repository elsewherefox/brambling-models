# Brambling models

Unchanged copies of the on-device models the Brambling app downloads the first time you use a feature. They are kept here so the app never depends on someone else's account. Nothing in this repository has been retrained or modified.

The files are attached to the release [`models-v1`](../../releases/tag/models-v1). The app checks each download's exact size and SHA-256 before using it.

| File | Used for | Size (bytes) | SHA-256 | Source | Licence |
|---|---|---|---|---|---|
| `bioclip2_vitl14_image_int8.onnx` | Identify (photo ID) | 306927209 | `c95ddf2d2b5cf6ab18ac34fc341aea1f841235a19100a08323546f83eab26a04` | [fushanbobfan/bioclip2-vitl14-image-onnx](https://huggingface.co/fushanbobfan/bioclip2-vitl14-image-onnx): int8 ONNX export of [imageomics/bioclip-2](https://huggingface.co/imageomics/bioclip-2) | MIT ([LICENSE-BIOCLIP2-MIT.txt](LICENSE-BIOCLIP2-MIT.txt)) |
| `perch_v2_8bit.tflite` | Listen (bird sounds) | 105059056 | `9ccbfc424bf35efd1d1f4604a3339c2bb9e03b1c7f2ca7b8ccea7f0a026ceb0c` | [Arm/perch-v2-int8-litert](https://huggingface.co/Arm/perch-v2-int8-litert): 8-bit LiteRT build of Google's Perch v2 | Apache 2.0 ([LICENSE-APACHE-2.0.txt](LICENSE-APACHE-2.0.txt)) |

The upstream model cards are copied in `upstream/`.

If you use BioCLIP 2, cite the original authors (Gu et al., 2025). Perch v2 is by Google DeepMind; the 8-bit build is by Arm.
