# Paper 17 — Literature Analysis

## Bibliographic information
- **Title:** DiffusionPrint: Learning Generative Fingerprints for Diffusion-Based Inpainting Localization
- **Authors:** Paschalis Giakoumoglou and Symeon Papadopoulos
- **Affiliation:** Information Technologies Institute, CERTH
- **Source:** arXiv:2604.12443v1, 14 April 2026. No journal/conference venue or DOI is stated in the supplied paper.
- **Source file:** `2604.12443v1.pdf` (12 pages, including supplementary material).

## 1. Research objective
The paper targets localization of diffusion-based inpainting when the entire image is regenerated through a latent decoder. This process changes forensic traces even in semantically untouched background regions, undermining traditional camera-noise-based localization. The authors aim to learn a generative fingerprint that distinguishes inpainted patches from authentic-but-latent-reconstructed patches.

## 2. Proposed methodology and techniques
**DiffusionPrint** is a patch-level contrastive forensic feature extractor intended to replace Noiseprint++ in existing image-forgery-localization (IFL) fusion systems.

Key elements:
- A 17-layer DnCNN backbone produces a dense 64-channel feature map.
- A MoCo-style contrastive objective uses a momentum encoder, an embedding projector, and a queue of negative examples.
- Asymmetric positive-pair construction teaches two complementary properties: (a) invariance between original real patches and their VAE-reconstructed counterparts outside masks; and (b) similarity between source and inpainted patches from the same generative model inside masks.
- Cross-category hard-negative mining selects highly similar patches from the opposite class; the primary configuration uses top-k = 512.
- A generator-aware classification head (real, SD 2.1, SDXL, Flux) is used during training; the projector and classification head are discarded at inference.
- The dense feature map is fused with RGB features in TruFor, MMFusion, and a lightweight two-stream baseline to produce localization maps.

## 3. Datasets and experimental setup
- **Contrastive pretraining:** Dragon dataset, with 10,000 real COCO val2017 images and 10,000 generated images each from SD 2.1, SDXL, and Flux 1. Images are divided into 64×64 patches using a 4×4 grid. The paper reports 2,150,728 patches in the resulting training/negative pools.
- **Representation evaluation:** 180,000 patches from 25 generative models, plus 90,000 latent-reconstructed COCO patches and 90,000 unaltered RAISE patches; 70/30 train/test split for linear probing.
- **Localization evaluation:** TGIF/TGIF2 fully regenerated (FR) setting, including semantic and random masks. Fusion models are fine-tuned on semantic FR images; random-mask results test generalization to unseen mask types. DiffusionPrint is pretrained on SD 2.1, SDXL, and Flux, with an additional setting trained only on SD 2.1 and SDXL to test unseen Flux variants.
- **Hardware:** Contrastive pretraining on one NVIDIA RTX 4090. Downstream fusion training uses 512×512 random crops and 100 epochs, following the respective framework protocols.

## 4. Main findings and results
- The proposed patch-pairing strategy improves linear-probing accuracy from 75.21% for standard MoCo to 86.35% overall (87.69% in-domain).
- Adding the generator-aware classification head raises the reported accuracy to **88.17% overall** and **89.88% in-domain**.
- Replacing Noiseprint++ with DiffusionPrint consistently improves F1 in the three tested fusion frameworks (TruFor, MMFusion, Lite Baseline) on the TGIF fully regenerated subset.
- Reported gains range from **+2 to +15 percentage points** on semantic masks and reach **up to +28 points** on random masks unseen during fine-tuning.
- The paper reports competitive transfer to Flux variants when DiffusionPrint is pretrained only on SD 2.1 and SDXL.
- Qualitative examples show cleaner localization than Noiseprint++, but failure cases include false activation on authentic objects and object/saliency bias.

These are F1 results at the stated 0.5 threshold on the specified TGIF fully regenerated evaluation, not universal image-authenticity accuracy.

## 5. Limitations and future work
**Authors' stated future work:** combine generative fingerprints with camera-noise modalities in a unified IFL pipeline to cover both fully regenerative and traditional spliced manipulations; systematically compare against other self-supervised forensic signals.

**Limitations visible in the experiments and method:**
- Failure cases include activation on authentic salient objects and object bias.
- Evaluation focuses on diffusion inpainting and the TGIF fully regenerated setting; broad performance on arbitrary manipulation types is not established.
- The supplementary ablation shows that JPEG compression and high-pass filtering during forensic pretraining reduce representation accuracy (83.40% and 64.10%, respectively, versus 86.35% with geometric augmentation). This suggests the learned signal can be sensitive to preprocessing that removes generative traces.
- It is a forensic localization modality, not a provenance registry, perceptual reference-retrieval method, or cryptographic proof system.

## 6. Critical assessment
The central contribution is the carefully designed positive-pair strategy: it explicitly teaches the model to ignore VAE reconstruction differences in authentic regions while retaining a same-generator fingerprint in generated/inpainted regions. This addresses a failure mode of conventional noise-based forensics more directly than simply adding another generic noise stream.

The paper is nevertheless a component for a learned localization pipeline. Its outputs are forensic features and downstream masks, not evidence that an image is a derivative of a registered original. It does not authenticate image history or distinguish an authorized edit from an unauthorized one based on a trusted reference.

## 7. Relevance to the dissertation topic
**High relevance to manipulation localization and forensic feature design.** DiffusionPrint is a strong candidate comparator for the localization layer, especially if the dissertation includes diffusion-based inpainting and full-image latent reconstruction.

It also reinforces the need to keep three outputs separate: a forensic localization mask, a perceptual match to a registered image, and cryptographic proof of provenance. DiffusionPrint addresses the first, not the latter two.

## 8. Questions for cross-paper comparison
- Does the method localize manipulated regions or only classify an image globally?
- How does it handle fully regenerated backgrounds compared with conventional splicing?
- Are authentic VAE-reconstructed regions explicitly modeled?
- Does it generalize to unseen generators and mask shapes?
- How sensitive is the learned forensic signal to JPEG compression and other preprocessing?
- Is there any registered-reference matching, edit-history verification, or cryptographic authentication?

## 9. Overall assessment
DiffusionPrint is a relevant, technically focused contribution to fully regenerative diffusion-inpainting localization. Its contrastive learning design and integration into multiple fusion frameworks make it important to compare with other localization methods. It does not provide perceptual provenance retrieval, cryptographic integrity, or authenticated edit history.
