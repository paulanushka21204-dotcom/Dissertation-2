# Paper 15 — Literature Analysis

## Bibliographic information
- **Title:** DinoLizer: Separating VAE and Diffusion Artifacts in Generative Inpainting Localization
- **Authors:** DOI Minh Thong, Vincent Itier, Jan Butora, Jérémie Boulanger, Patrick Bas
- **Source:** arXiv:2511.20722v2, dated 30 July 2026 in the supplied PDF. No journal/conference venue or DOI is stated in the supplied version; verify publication status and final citation details before citing.
- **Source file:** `2511.20722v2.pdf` (7 pages).

## 1. Research objective
The paper proposes a DINOv2-based method to localize regions altered by generative inpainting. It focuses on a specific challenge: areas outside the inpainting mask may also be passed through a VAE encoder/decoder, changing forensic traces even though their semantic content remains unchanged. Treating those reconstructed areas as simply “real” can confuse a detector.

## 2. Proposed methodology and techniques
The proposed method, **DinoLizer**, uses:
- A DINOv2 ViT-B/14 backbone with register tokens, fine-tuned using LoRA on the Query and Value projections.
- A lightweight linear classifier applied to patch tokens to predict a dense, patch-resolution map.
- A three-class formulation: **Real**, **VAE-reconstructed**, and **Inpainted**. The separate VAE class is intended to prevent reconstruction artifacts from being conflated with the actual manipulated content.
- Sliding-window inference for arbitrary-resolution images. Overlapping 504×504 windows are evaluated and their pixel predictions aggregated; the adopted stride is 128.
- Weighted cross-entropy and augmentation including resizing/cropping, rotations, blur, Gaussian noise, color jitter, and single/double JPEG compression.

The model uses approximately 2.4 million trainable parameters under LoRA adaptation.

## 3. Datasets and experimental setup
The paper evaluates on Beyond the Brush, CocoGlide, TGIF, SAGI-SP, SAGI-FR, SIDA, Magic Brush, and the newly introduced FOSSIL benchmark. FOSSIL includes both:
- **FOSSIL-SP:** manipulated region is inpainted while the surrounding background is retained from the original.
- **FOSSIL-FR:** the surrounding background is also regenerated.

The evaluation covers approximately 48,000 images. Training uses B-Free (reported as 51k real and 309k synthetic images) and a subset of TGIF (118k synthetic images). Training is performed on a single NVIDIA A6000 GPU (48 GB), with AdamW, batch size 64, and up to 100 epochs. Metrics are pixel-level IoU and F1, with a fixed 0.5 threshold.

## 4. Main findings and results
Across the listed test datasets, DinoLizer reports average **IoU 0.55** and **F1 0.64**, compared with average F1 0.41 for TruFor and 0.33 for DINOv3-IML in the paper's comparison table. TruFor performs slightly better on TGIF, but DinoLizer leads on the other listed datasets.

Notable reported results include:
- CocoGlide: IoU 0.74, F1 0.82.
- TGIF: IoU 0.60, F1 0.68.
- FOSSIL-SP: IoU 0.66, F1 0.72.
- FOSSIL-FR: IoU 0.45, F1 0.53.

The paper reports improved robustness under JPEG compression, including double compression, resizing, and several other common perturbations. Gaussian noise remains a sensitivity.

## 5. Limitations and future work
The conclusion emphasizes the value of separating VAE reconstruction traces from inpainted regions and reports strong results across the tested benchmarks. In the supplied text, no detailed standalone limitations list is given. The following are therefore critical observations rather than claims explicitly stated by the authors:
- Performance depends on the coverage and representativeness of the training and evaluation generators and datasets.
- The localization map is patch-token based and aggregated through sliding windows, so very fine boundaries may remain difficult.
- The model is trained specifically for generative inpainting localization; broader splicing, copy-move, non-generative edits, and arbitrary transformations are not established by these experiments.
- The approach is forensic localization, not cryptographic provenance or proof of image lineage.

## 6. Critical assessment
DinoLizer is directly relevant to localized generative manipulation detection. Its key conceptual contribution is distinguishing three kinds of regions rather than forcing VAE-reconstructed background pixels into the authentic class. The FOSSIL-SP/FOSSIL-FR distinction is also useful because it separates localized editing with preserved surroundings from full-background regeneration.

However, DinoLizer does not register an original image, retrieve a reference using perceptual hashing, or authenticate provenance metadata. It predicts a manipulation mask from forensic visual features. Its reported performance should not be interpreted as evidence that the image's source or edit history is cryptographically verified.

## 7. Relevance to the dissertation topic
**High relevance to the regional manipulation-localization component.** DinoLizer is a strong contemporary baseline/reference for generative inpainting localization and highlights the importance of modeling VAE traces separately from semantic edits.

For the broader dissertation, it reinforces that the localization component should be evaluated independently from perceptual identity matching and cryptographic provenance. A combined system would need to explain how these outputs interact rather than treating a forensic mask as proof of origin.

## 8. Questions for cross-paper comparison
- Does the method output an image-level authenticity score, a regional mask, or both?
- Does it distinguish actual semantic edits from benign VAE reconstruction traces?
- How does it perform on small masks and fully regenerated backgrounds?
- Which modern generators are represented in training and testing, and are there cross-generator splits?
- How robust is localization to JPEG, resizing, blur, and noise?
- Does the method use a registered reference or provide any cryptographic provenance evidence?

## 9. Overall assessment
DinoLizer offers a relevant and technically useful approach to pixel-level localization of generative inpainting, with a three-class Real/VAE/Inpainted design and strong reported benchmark results. It does not address reference-based provenance, perceptual retrieval, or cryptographic integrity verification. It should be treated as an important localization-side comparator, not as a complete provenance solution.
