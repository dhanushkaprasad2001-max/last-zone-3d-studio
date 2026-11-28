# LAST ZONE 3D STUDIO — Original 3D AI Training Blueprint

Status: architecture and implementation plan only. No model has been trained and no GPU backend is deployed yet.

## Goal

Build an independently trained, multi-category 3D asset generator for LAST ZONE 3D STUDIO. Do not call Tripo, Meshy, or another hosted generation API. Train and own the model weights and inference service. Dataset assets must be license-screened; do not assume every public 3D asset is commercially reusable.

## Proposed model architecture

Use a staged sparse-3D latent generative system, designed and trained by this project:

1. **Input encoders**
   - Image encoder: train-from-scratch Vision Transformer over a single image; later add multi-view input.
   - Text encoder: train-from-scratch Transformer for prompts and category metadata.
   - Optional structured controls: category, style, dimensions, symmetry, polygon budget.

2. **3D representation and geometry**
   - Sparse 3D VAE: encode/decode geometry into compact sparse spatial latents.
   - Conditioned latent generator: transformer with rectified-flow/diffusion objective, conditioned on image and/or text embeddings.
   - Geometry decoder: produce a surface mesh with topology cleanup and LOD generation.

3. **Appearance**
   - Material/texture decoder trained on paired 3D assets and multi-view renders.
   - PBR outputs: base color, roughness, metallic, normal, opacity where supported.

4. **Game-asset post-processing**
   - Mesh repair, decimation, UV validation, collision proxies and GLB export.
   - Character-only branch: body-part labels, skeleton fitting, skin weights, retargeted idle/walk/run/jump/attack/death animations. This is a separate supervised pipeline; generic image-to-3D generation alone does not guarantee animation-ready rigs.

5. **Serving**
   - FastAPI inference service on a Linux NVIDIA GPU host.
   - Job queue, upload validation, progress state, output storage and authenticated API.
   - GitHub Pages remains the iPhone-friendly static UI; it calls the separately deployed API. Never put secrets in frontend JavaScript.

## Dataset plan

Create a manifest-first dataset. Every asset record must include source, creator if known, exact license, commercial-use permission, attribution text, category, file hash, geometry validation, texture availability, and split (train/validation/test).

Candidate discovery sources:
- Objaverse / Objaverse-XL / Objaverse-2026, subject to per-asset license and source terms.
- Original assets commissioned or created by the project.
- Public-domain or CC0 assets with verified provenance.

Exclude assets with unknown, non-commercial, or incompatible licenses from commercial training. Keep attribution records. Deduplicate by file hash and geometry/render similarity. Filter corrupt, tiny, empty, highly broken, and unsuitable assets.

Initial curation targets (planning targets, not existing data):
- Prototype: 10k–50k clean assets across categories to validate the pipeline.
- First useful training corpus: 100k–300k licensed assets with balanced category sampling.
- Larger quality target: 500k+ high-quality assets, with multi-view renders and captions.

For each 3D asset, generate 6–12 consistent camera renders, masks, normal/depth maps where practical, captions, category labels, and geometry/material targets. Split by source/model identity to prevent near-duplicate leakage.

## GPU and storage plan

- CPU/iPhone/Windows integrated graphics: UI, metadata, dataset review, small preprocessing tasks only; not large 3D model training.
- 15GB Tesla T4: useful for small experiments and some preprocessing; not a realistic target for training a large high-resolution model from scratch.
- 24GB GPU: may support selected inference configurations, but is not a promise of full training capability.
- Training prototype: target a Linux machine with 1× NVIDIA A100 80GB or H100-class GPU, subject to measured model/batch memory.
- Larger multi-category model: plan for multi-GPU A100/H100-class training, fast NVMe storage, high-throughput data loading and checkpoint storage. Exact GPU count and duration can only be estimated after a small profiling run.
- No unlimited free GPU is assumed. Cloud GPU availability, quotas, and costs are provider-dependent.

## Training phases

A. Data audit and license manifest; build a small legally usable dataset.
B. Build and test 3D preprocessing, multi-view renderer, and sparse latent representation.
C. Train geometry VAE from random initialization; evaluate reconstruction quality.
D. Train image/text encoders and conditioned latent generator from random initialization.
E. Train PBR appearance decoder.
F. Train category balancing and specialist adapters/heads for characters, weapons, vehicles, animals and environments.
G. Add character rigging/animation pipeline and game-ready optimization.
H. Deploy API and connect the existing frontend; verify uploads from iPhone.

## Evaluation gates

- Dataset: license completeness, category balance, duplicate rate, corrupt-file rate.
- Geometry: Chamfer distance / F-score, watertightness where required, topology and silhouette.
- Appearance: multi-view consistency and PBR material checks.
- Game readiness: polygon budget, UV validity, texture sizes, GLB round-trip test, skeleton/animation validation.
- User test: repeatable photo-to-GLB generation without any third-party generation API.

## Immediate implementation order

1. Inspect and extract the source ZIP currently stored in the GitHub repository.
2. Add `ai_training/` package: dataset manifest schema, license filter, asset validator, multi-view render job, train configs, checkpoint layout and smoke tests.
3. Implement a tiny end-to-end training experiment on a small permitted subset before scaling.
4. Profile memory/time on an actual GPU before committing to a model size or cloud budget.
5. Only after training and evaluation gates pass, connect the inference API to the deployed frontend.

## Current repository limitation

The repository currently documents that the original project is uploaded as `LAST-ZONE-3D-STUDIO-source.zip` and the Pages workflow extracts only the browser frontend. GitHub Pages does not run Python/CUDA. The source ZIP must be unpacked and inspected before modifying the actual backend or frontend. This document does not claim that training, GPU deployment, or photo-to-3D generation is already working.
