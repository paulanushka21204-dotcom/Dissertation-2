# Paper 16 — Literature Analysis

## Bibliographic information
- **Title:** Detecting Localized Deepfakes: How Well Do Synthetic Image Detectors Handle Inpainting?
- **Authors:** Serafino Pandolfini, Lorenzo Pellegrini, Matteo Ferrara, Davide Maltoni
- **Source:** arXiv:2512.16688v1, dated 18 December 2025 in the supplied PDF. No journal/conference venue or DOI is stated in the supplied version.
- **Source file:** `2512.16688v1.pdf` (17 pages).

## 1. Research objective
This paper does not introduce a new detector. It systematically evaluates whether image detectors trained for whole-image real-versus-synthetic classification can generalize to localized inpainting and region-level generative edits. It studies how performance changes with mask size, inpainting method, generator identity, and JPEG compression.

## 2. Proposed methodology and techniques
The authors evaluate three existing detector backbones:
- ResNet-50 with CLIP features.
- DINOv2 ViT-L/14.
- DINOv3 ViT-L/16.

All are trained on AI-GenBench using binary real/fake supervision, without inpainting-specific training examples or localization labels. Inputs are resized to the model's native resolution and processed as whole images in a single forward pass; no sliding-window or multi-crop inference is used.

The task is strictly image-level classification: predict whether an image contains AI-generated content, without predicting where the edited region is. The evaluation is stratified by dataset, mask area, manipulation type, generator, and JPEG quality.

## 3. Datasets and experimental setup
The test corpus combines:
- BR-Gen: 150,000 inpainted and 15,000 real images.
- TGIF: 74,808 inpainted and 9,372 real images.
- TGIF-2: 112,464 inpainted and 6,248 real images.

Total: **337,272 manipulated images and 30,620 real images**. The generators include LaMa, MAT, PowerPaint, BrushNet, Stable Diffusion 2/XL, Adobe Firefly, and Flux.1 variants. Mask sizes span small local edits through large regenerated regions. Evaluation includes uncompressed images and JPEG Q80/Q60. AUROC is the primary metric.

## 4. Main findings and results
Key findings include:
- On BR-Gen, DINOv3 reaches AUROC **0.86**, DINOv2 0.83, and ResNet-50 CLIP 0.64.
- On TGIF, when all manipulated types are combined, DINOv3 reaches **0.69**, DINOv2 0.66, and ResNet-50 CLIP 0.54.
- On TGIF-2, all three models are close to chance: 0.52 for DINOv2/DINOv3 and 0.53 for ResNet-50 CLIP.
- Performance correlates with mask size. All detectors are near chance for regions smaller than 5%; detection improves for larger regions, particularly above 20%.
- Across masked inpainting versus full regeneration, DINOv3 reports AUROC 0.71 versus 0.60; DINOv2 0.70 versus 0.60.
- Firefly and Flux variants are especially difficult. For Flux.1 variants, DINOv2/DINOv3 scores are generally around 0.41–0.49.
- JPEG compression has limited impact in the reported tests: DINOv3 AUROC changes from 0.68 uncompressed to 0.66 at Q60.

The paper's qualitative examples (page 14) show that detectors succeed more often on boundary inconsistencies, classical inpainting texture discontinuities, and large semantic changes; they struggle with small masks and semantically coherent high-quality diffusion edits.

## 5. Limitations and future work
The authors explicitly conclude that classification-based detectors struggle with small localized manipulations and recommend hybrid approaches combining global classification with fine-grained localization.

Further limitations evident from the experimental design:
- No spatial supervision or localization output is used; the models only indicate whether an image contains generated content.
- The results depend on the chosen generators and datasets; the near-chance TGIF-2 scores show poor transfer to some newer, high-quality generation pipelines.
- Dataset mask-size distributions are imbalanced, so aggregate AUROC should be interpreted alongside mask-stratified results.
- The study evaluates common JPEG compression but does not establish robustness to all transformations or adversarial adaptation.

## 6. Critical assessment
This paper is useful because it quantifies a central weakness of whole-image synthetic detectors: global features can miss small, localized changes. Its mask-size and generator-wise analyses make clear that “AI-generated image detection” is not equivalent to detecting a locally edited authentic photograph.

The work is an evaluation study, not a provenance system or a localization model. It does not compare an input to a registered original, produce a tamper map, or authenticate a signed edit history. Its strongest contribution to this dissertation is evidence that a global detector alone is insufficient for reliable localized manipulation assessment.

## 7. Relevance to the dissertation topic
**High relevance to the problem definition and evaluation design.** The findings support evaluating small-region manipulations separately from large-area regeneration and testing across modern generators rather than reporting only aggregate accuracy.

It also supports keeping global image-level detection separate from regional localization. A provenance framework would need an additional reference-matching and cryptographic-authentication layer, neither of which is addressed here.

## 8. Questions for cross-paper comparison
- Does each method detect the presence of manipulation globally or localize affected pixels?
- How does performance vary by manipulated-area percentage?
- Are modern generators such as Firefly and Flux included in training, testing, or both?
- Are the evaluation sets balanced across mask size and generator family?
- Does JPEG robustness translate to robustness under resizing, cropping, or other transformations?
- Is the output evidence of visual manipulation, image lineage, or cryptographic authenticity?

## 9. Overall assessment
The paper provides a useful empirical baseline showing partial transfer from full-image synthetic detection to inpainting detection, but poor sensitivity to small and high-quality localized edits. It reinforces the need for dedicated fine-grained localization and careful generator/mask-stratified evaluation. It does not address provenance registration, perceptual retrieval, or cryptographic proof.
