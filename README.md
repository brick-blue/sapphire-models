# sapphire-models

Model files that the Sapphire app for iPhone downloads on demand. Each release is one version of one model; published
files are never changed (the app checks every file by size and SHA-256).

## bioclip-2-v1 — species recognition

Used by Sapphire's Species Finder (plants, fungi, insects, birds and other animals), entirely on the device.

| File | Size | What it is |
|---|---|---|
| `BioCLIP2Image.mlpackage.*` (3 files) | 305 MB | The image encoder of BioCLIP 2, converted to Core ML |
| `species.f16` | 90 MB | Text embeddings of the species names (float16, 768 dimensions), computed with BioCLIP 2's text encoder |
| `species.json` | 10 MB | The species table: scientific, Russian and English names, lineage, links |

A release has no folders, so the Core ML package's files are published with `/` written as `.`:
`BioCLIP2Image.mlpackage.Data.com.apple.CoreML.weights.weight.bin` is
`BioCLIP2Image.mlpackage/Data/com.apple.CoreML/weights/weight.bin`.

### Credits and licences

- **BioCLIP 2** — Imageomics Institute, <https://huggingface.co/imageomics/bioclip-2>, MIT License (as declared on its model card, DOI 10.57967/hf/5765). The files here are
  a modified form of it: the image encoder converted to Core ML, and embeddings computed with its text encoder.

  > Gu, J., Stevens, S., Campolongo, E. G., Thompson, M. J., Zhang, N., Wu, J., Kopanev, A., Mai, Z., White, A. E.,
  > Balhoff, J., Dahdul, W., Rubenstein, D., Lapp, H., Berger-Wolf, T., Chao, W.-L., Su, Y. *BioCLIP 2: Emergent
  > Properties from Scaling Hierarchical Contrastive Learning.* 2025.

- **Species names and lineage** — the iNaturalist Taxonomy, by iNaturalist contributors,
  <https://www.inaturalist.org/taxa>; how often a species is seen is counted from iNaturalist's observations.
