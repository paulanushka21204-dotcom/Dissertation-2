# Paper 07 — Literature Analysis

## Bibliographic details
**Title:** Do not overestimate RGB: Improving image manipulation detection and localization via multi-noise-view fusion  
**Authors:** Joonkyo Shim and Hyunsoo Yoon  
**Journal:** *Neurocomputing*, 663 (2026), 131915  
**DOI:** https://doi.org/10.1016/j.neucom.2025.131915

## 1. Research objective
The paper addresses image manipulation detection and localization (IMDL). Its central argument is that existing RGB-centred systems give too much weight to RGB features and do not fully exploit complementary manipulation traces in noise representations. It proposes a multi-branch approach that treats RGB and several noise views as complementary inputs, for both pixel-level localization and image-level detection.

## 2. Proposed methodology and techniques
- **Input modalities:** RGB, Steganalysis Rich Model (SRM), Bayar Convolution (BayarConv), and NoisePrint++.
- **MNVFusion:** a four-branch encoder processes the four modalities. The branches share weights to reduce parameter redundancy.
- **MB-CMM (Multi-Branch Channel Mixing Module):** concatenates the modality feature maps, applies MLP-based channel mixing, adds a residual connection, and splits the fused features back into the branches. The authors design it to support more than two aligned modalities.
- **Localization decoder:** an MLP decoder predicts a pixel-level manipulation map.
- **Loss:** weighted binary cross-entropy, Dice loss, and edge loss.
- **Fixed GeM:** a training-free generalized-mean pooling operation with fixed parameter p = 7 converts the localization map into an image-level detection score.

## 3. Datasets and experimental setup
**Training data:** CASIA v2, FantasticReality, IMD2020, and manipulated COCO/RAISE-derived data.  
**Main evaluation datasets:** CASIA v1+, DSO-1, Columbia, Coverage, CocoGlide, and NIST16. CocoGlide includes locally AI-created images. Additional evaluations include AutoSplice and CSI-IMD.

The authors test ConvNeXt-Small, SegFormer-B2, VMamba-T, and VMamba-S backbones. Inputs are resized, randomly cropped to 512 × 512, and JPEG-compressed with quality factors from 30 to 100 during augmentation. Localization is evaluated with pixel-level F1 at threshold 0.5; image-level detection uses AUC and balanced accuracy. Training is reported as 70 epochs, with SGD and gradient accumulation.

## 4. Main findings and results
- MNVFusion-VMamba (S) reports the best average localization performance among the evaluated MNVFusion variants and comparison methods, and the best average image-level detection results in the six-dataset comparison.
- In the image-level detection table, MNVFusion-VMamba (S) reports average **AUC 0.881** and **balanced accuracy 0.811**.
- The proposed MB-CMM requires 4.90 GFLOPs under the reported MiT-B2/512 × 512 comparison, versus 6.40 GFLOPs for Early Fusion and 19.21 GFLOPs for Late Fusion.
- Fixed GeM with p = 7 achieves performance comparable to the trainable ConvGeM alternative in the reported evaluation.
- The paper also evaluates performance on AI-generated manipulation artefacts and reports competitive localization results on AutoSplice and CSI-IMD.

## 5. Limitations and future work
**Explicitly stated by the authors:** the study focuses on noise-view modalities alongside RGB and does not explore other representation domains. DCT- or wavelet-based frequency representations may provide complementary information. The robustness study is limited to common post-processing artefacts, principally Gaussian blur and JPEG compression; adversarial perturbations and unseen corruptions remain future evaluation directions.

**Additional critical observations:** the system is a passive detector/localizer. It does not register a trusted original, identify ownership, establish provenance, or provide cryptographic proof. The reported localization robustness should not be interpreted as proof that benign transformations can be distinguished from malicious edits relative to a known registered reference.

## 6. Critical assessment
This is a strong and recent IMDL paper. Its contribution is primarily the multi-modal fusion design and the training-free image-level detection step, rather than a new provenance or authentication mechanism. Its evaluation across several conventional and AI-related manipulation datasets is relevant, but its own limitations indicate that broader corruption and representation coverage remains open.

## 7. Relevance to the current research topic
**Relevance: High for manipulation detection/localization; low for provenance and ownership.**

It is important to include in the survey because it shows that combining RGB with multiple forensic/noise views is already an active and competitive direction. A proposed framework that simply adds noise maps or multi-view features to an image verifier would need a more specific contribution. The paper does not solve reference-conditioned authenticity verification or cryptographically verifiable provenance.

## 8. Questions for cross-paper comparison
1. Does the method detect manipulation without access to the original, or compare against a registered reference?
2. Which manipulation types and benign post-processing operations are actually tested?
3. Does it produce image-level detection, pixel-level localization, or both?
4. How well does it generalize to unseen AI editing and real-world social-media transformations?
5. Could its noise-view evidence complement a perceptual-hash or provenance-verification system?

## 9. Overall assessment
A highly relevant paper for the forensic detection/localization component, but not a direct solution to image provenance. It narrows the novelty space for multi-modal noise-view fusion and highlights the need to define a distinct reference-conditioned or provenance-oriented contribution.
