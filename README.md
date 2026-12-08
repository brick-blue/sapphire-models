# sapphire-models

Two things live here:

- **`catalog.json`** — the list of AI models the Sapphire app for iPhone offers: the one chosen as best for each task.
  The app has a copy inside and reads a newer one from here, so the choice changes with no new version of the app.
- **Sapphire's own builds of models** — one release per version of a model; published files are never changed (the app
  checks every file by size and SHA-256).

## catalog.json — the list of models

```json
{ "kind": "sapphire-models", "format": 1, "sequence": 2,
  "models": [ … ],      what's offered: the best for each task, in the order shown
  "kept":   [ … ] }     no longer offered; still known to those who have it downloaded
```

Each entry names a model for good (`id` — another revision or quantization is another id), the engine in the app that
runs it, what it's for (`tasks`), its sizes, its words in English, Russian and Spanish, and — where the engine takes its
files from the list — a repository at a pinned commit with every file's path, length and SHA-256. Most models are
other people's work, fetched from where their authors publish them; the ones built here are the releases below.

`catalog.json.sig` is an Ed25519 signature (base64) over the file's bytes. The app takes a list only if the signature
is by a key whose public half it carries, and never an older one after a newer one (`sequence`). An entry a version of
the app can't run is passed over by that version.

# Sapphire's own builds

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
