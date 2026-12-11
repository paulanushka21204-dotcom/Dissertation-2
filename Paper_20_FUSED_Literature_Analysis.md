# Paper 20 — Literature Analysis

## Bibliographic information
- **Title:** FUSED: Forensic–Semantic Mixture-of-Experts for AI Inpainting Detection and Localization
- **Authors:** Anton Nuzhdin, Marcel Worring, and Ivona Najdenkoska
- **Affiliation:** Informatics Institute, University of Amsterdam, The Netherlands.
- **Source:** arXiv:2608.28302v1, 28 August 2026. No journal/conference venue or DOI is stated in the supplied version.
- **Source file:** `2608.28302v1.pdf` (15 pages including supplementary material).

## 1. Research objective
The paper addresses joint detection and pixel-level localization of diffusion-based AI inpainting under generator and editing-pipeline distribution shifts. It highlights that global VAE artifacts can make an entire frame appear synthetic even when only a local region was edited, while low-level forensic cues may localize well but transfer poorly to unseen generators. The objective is to combine local forensic evidence with transferable semantic context.

## 2. Proposed methodology and techniques
FUSED combines two feature streams using a token-wise sparse Mixture-of-Experts (MoE):

- **Forensic branch:** SparseViT learns non-semantic, manipulation-sensitive features. Multi-scale features are aggregated and attention-pooled into eight forensic tokens.
- **Semantic branch:** A frozen CLIP-ConvNeXt-XXL extracts a 16×16 grid of semantic feature tokens.
- **Sparse MoE fusion:** The token sets are concatenated and routed through eight SwiGLU experts, with top-k=2 experts selected per token. Cross-stream self-attention follows the routing.
- **Two outputs:** A classification head predicts image-level manipulation, while a segmentation bridge combines the forensic feature map with post-fusion semantic tokens to decode a full-resolution tampering mask.
- **Training objective:** Combines segmentation, boundary, image classification, MoE load-balancing, and token-diversity losses.

The architecture diagram on page 3 shows per-token routing between the forensic and semantic streams and a shared path to image-level classification and pixel-level mask decoding.

## 3. Datasets and experimental setup
The evaluation includes several transfer settings:
- **OpenSDID:** Train only on the SD1.5 split; test on SD1.5 (in-domain) and four unseen generators: SD2.1, SDXL, SD3, and Flux.1.
- **AutoSplice and CocoGlide:** Zero-shot transfer to pixel-space editing benchmarks that do not contain the global latent-VAE artifact.
- **INP-X:** Paired evaluation with the global VAE artifact present (INP) and removed (INP-X), isolating dependence on that artifact.
- **So-Fake-Set / So-Fake-OOD:** Additional multi-generator training and transfer to held-out commercial generators.
- Robustness tests include Gaussian blur and JPEG compression.

The main OpenSDID model is trained for 20 epochs using two NVIDIA H100 GPUs. Metrics include pixel F1/IoU for localization and image-level F1/accuracy/AUC for detection.

## 4. Main findings and results
On OpenSDID, FUSED reports average localization IoU **44.5** and pixel F1 **55.3**, compared with MaskCLIP's 42.7 IoU and 49.4 F1. Its largest localization gains occur on unseen SDXL, SD3, and Flux.1 generators. Average image-level detection F1 is **88.0** and accuracy **89.5**, compared with MaskCLIP's 77.8 F1 and 82.0 accuracy.

On zero-shot transfer:
- AutoSplice pixel F1: **51.4**, versus 33.1 for the strongest listed baseline (CAT-Net).
- CocoGlide pixel F1: **62.8**, versus 25.6 for CAT-Net.
- FUSED also reports the highest listed ROC-AUC and accuracy on both transfer datasets.

On INP-X, FUSED remains the strongest evaluated method both with and without the global artifact, but its accuracy drops from 80.8 (artifact present) to 68.3 (artifact removed). The authors explicitly note that no evaluated method fully bases its decision only on the manipulated region.

On So-Fake-OOD, after multi-generator training, FUSED reports pixel F1 42.8 and IoU 33.6, compared with MaskCLIP's 28.3 and 20.5. The supplementary analysis indicates localization IoU remains below 0.25 for edits covering less than 2% of the image, even though detection recall remains above approximately 0.90.

## 5. Limitations and future work
**Authors' stated limitations:** residual sensitivity to the global VAE artifact; localization is harder for the smallest edits; experiments focus on generation-based inpainting, leaving other manipulation types for future work.

**Further critical observations:**
- Supplementary failure examples show zero-IoU cases where the model predicts a region elsewhere in the image, indicating spatial attribution errors rather than simply failing to activate.
- The model's performance depends on a large frozen semantic backbone (ConvNeXt-XXL) and substantial GPU resources.
- Results are benchmark-specific and do not establish robustness to all real-world transformations, adversarial attacks, or non-generative manipulations.
- The method does not compare against a registered original image and does not provide provenance or cryptographic authenticity evidence.

## 6. Critical assessment
FUSED is a strong contemporary contribution because it jointly predicts whether an image is manipulated and where the inpainted region is, using token-level adaptive fusion rather than one global blend of forensic and semantic evidence. Its cross-generator and zero-shot transfer experiments are especially relevant. The INP/INP-X comparison is important because it exposes residual reliance on whole-image VAE artifacts even in a model designed to localize the edited region.

However, FUSED remains a learned forensic detector/localizer. It does not distinguish authorized from unauthorized edits using a trusted reference or policy, does not retrieve a registered image perceptually, and does not authenticate an edit chain.

## 7. Relevance to the dissertation topic
**Very high relevance to regional AI-inpainting detection and localization.** FUSED should be included among the principal localization comparators, especially for evaluation across unseen generators, pixel-space editing pipelines, and removal of global VAE artifacts.

It reinforces the importance of separately measuring image-level detection and pixel-level localization. It does not overlap directly with the cryptographic registry/provenance component in Papers 8, 12–14, and 18, but it narrows what can be claimed as novel on the forensic localization side.

## 8. Questions for cross-paper comparison
- Does the method output image-level detection, pixel-level localization, or both?
- Does it rely on global generator/VAE artifacts, and has that dependency been isolated experimentally?
- How well does it transfer to unseen generators and pixel-space editors?
- How does localization change as manipulated area becomes very small?
- Does it handle fully regenerated images as well as partial inpainting?
- Is there reference-conditioned comparison, edit authorization, provenance registration, or cryptographic proof?

## 9. Overall assessment
FUSED is a strong joint detector/localizer for diffusion-based inpainting, with substantial cross-generator and zero-shot transfer results. Its own analysis identifies residual VAE-artifact reliance and poor spatial precision on very small edits. It does not provide registered-reference matching or cryptographic provenance verification, and its stated scope leaves other manipulation types for future work.
