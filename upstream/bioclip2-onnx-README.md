---
license: mit
base_model: imageomics/bioclip-2
tags:
  - onnx
  - image-feature-extraction
  - bioclip
  - quantized
---

# BioCLIP 2 image tower, ONNX (int8)

The image encoder of [imageomics/bioclip-2](https://huggingface.co/imageomics/bioclip-2)
(ViT-L/14, MIT licence) exported to ONNX and dynamically quantized to int8 with ONNX Runtime.
It is the visual backbone of the Moth Trace identification service; the classifier head and
species prototypes are not part of this repository.

`bioclip2_vitl14_image_int8.onnx` — input `image` (N,3,224,224) float32, output `embedding` (N,768).
SHA-256: `c95ddf2d2b5cf6ab18ac34fc341aea1f841235a19100a08323546f83eab26a04`

Preprocessing: resize shorter side to 224 (bicubic), centre crop 224, scale to [0,1], normalise
with mean (0.48145466, 0.4578275, 0.40821073) and std (0.26862954, 0.26130258, 0.27577711).
Cosine similarity between int8 and fp32 embeddings on a random input: 0.990; the fp32
export matches PyTorch to 8.2e-06. Details in `export.json`.

If you use BioCLIP 2, cite the original authors (Gu et al., 2025).
