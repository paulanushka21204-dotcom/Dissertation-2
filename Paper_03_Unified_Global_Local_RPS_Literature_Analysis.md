# Paper 1 --- Unified Global--Local Feature Modeling via Reverse Patch Scaling for Image Manipulation Localization

## 1. Bibliographic details

-   **Authors:** Jingying Cai, Hang Cheng, Jiabin Chen, Haichou Wang,
    Meiqing Wang
-   **Journal:** *Journal of Visual Communication and Image
    Representation*, 116 (2026), Article 104731
-   **DOI:** https://doi.org/10.1016/j.jvcir.2026.104731
-   **Received:** 5 July 2025; accepted 22 January 2026; available
    online 23 January 2026

## 2. Research objective

The paper addresses image manipulation localization (IML), aiming to
identify manipulated pixels in splicing, copy-move, and
removal/inpainting cases. The authors argue that existing approaches
often process global semantic context and local forensic details in
separate branches, with limited interaction. Fixed patching strategies
also fail to adapt to the different spatial and semantic properties of
features at different network depths.

The objective is to unify global and local feature modeling and improve
the precision of manipulation boundaries.

## 3. Proposed methodology

The method is a single-stream framework built on a **Swin-B
Transformer** backbone.

### 3.1 Reverse Patch Scaling (RPS)

Hierarchical global features from different backbone stages are divided
into local patches. Patch size and overlap vary by depth: - Shallow
layers use larger patches and lower overlap to preserve broader context
and training stability. - Deeper layers use smaller patches and higher
overlap to capture subtle local traces in semantically abstract
features.

Self-attention is applied within the patches, and the local features are
reconstructed into feature maps.

### 3.2 Reverse Patch Scaling Cross-Attention (RPSCA)

Local features provide the queries, while corresponding global features
provide keys and values. Asymmetric cross-attention allows local
forensic details to be guided by global semantic context. Residual
connections combine the attended representation with the global feature.

### 3.3 Dual-Strategy Fusion (DSF) decoder

The decoder integrates four scales using two strategies: - Element-wise
addition for selected deeper features. - Concatenation for selected
shallow/mid-level features.

The fused features are upsampled to produce a pixel-level manipulation
mask.

### 3.4 Statistically-Guided Edge Awareness (SGEA)

The method derives boundary cues from its predicted mask rather than
directly from the input image. It calculates local variance and entropy,
normalizes and combines them, and produces an edge mask. This edge
supervision is intended to improve both sharp and blended manipulation
boundaries.

### 3.5 Training objective

The model uses Dice loss and cross-entropy loss for localization,
together with an edge Dice loss. The edge-loss weight is set to 0.5 in
the reported experiments.

## 4. Datasets and experimental setup

The paper evaluates on four established datasets: - **CASIA v2:** 5,123
training images. - **CASIA v1:** 920 test images. - **COLUMBIA:** 130
training and 50 test images. - **COVERAGE:** 75 training and 25 test
images. - **NIST16:** 404 training and 160 test images.

The reported implementation uses 512 × 512 input images, an
ImageNet-pretrained Swin-B backbone, PyTorch, an NVIDIA Tesla A800 GPU,
and Adam with an initial learning rate of 5 × 10⁻⁵ and cosine decay.
Metrics include pixel-level AUC and F1. Baselines include RGB-N,
ManTra-Net, SPAN, MVSS-Net, MFFAES, ObjectFormer, NCL, EMT-Net, EAN,
DH-GAN, and SGFE.

## 5. Main findings

The authors report: - Average AUC of **96.6%** and average F1 of
**82.6%** across the four benchmark datasets. - On COLUMBIA, AUC of
**99.9%** and F1 of **98.9%**. - On CASIA, F1 of **68.2%**, reported as
higher than the compared methods. - Competitive performance on COVERAGE
and NIST16, although the method does not lead every metric on every
dataset. - Ablation studies indicate that RPS, asymmetric
cross-attention, DSF, and SGEA contribute to the reported performance.

The paper also presents qualitative failure cases (Fig. 9), showing that
the model is not uniformly successful on all CASIA examples.

## 6. Limitations and critical assessment

The paper's discussion identifies visually ambiguous cases as a
challenge. Localization can be incomplete when manipulated foreground
content is strongly integrated with the background or comes from the
same scene as authentic content. The authors attribute this partly to
mixed authentic/tampered patches weakening local-global discrimination
and to shallow texture cues entering the fusion process relatively late.
They propose better semantic-texture alignment, edge-aware
normalization, and uncertainty-guided fusion as future work.

Further scope limitations relevant to this research: - The method is an
image manipulation **localizer**, not a provenance or registration
system. - It does not compare a query image against a cryptographically
registered original. - It does not establish image ownership, source
identity, capture history, or authenticity of the depicted scene. - Its
evaluation uses established manipulation datasets and does not, from the
described experiments, establish robustness to arbitrary social-media
pipelines or all forms of modern AI-generated editing. - The benchmark
split and dataset size matter when interpreting very high scores;
results should not be generalized beyond the stated protocol.

## 7. Relevance to the proposed research topic

**Topic:** "A Tamper-Evident Framework for Digital Image Provenance,
Authentication, and Integrity Verification."

This paper is highly relevant to the manipulation-localization
component. It shows that hierarchical global-local modeling, patch-size
adaptation, cross-attention, multi-scale decoding, and statistically
derived edge supervision are already published approaches.

Therefore, using patches, global/local features, attention, or
edge-aware localization alone would not establish a new contribution. A
potential distinction to investigate is a reference-conditioned system
that verifies a submitted image against a registered original and
connects regional differences to an authenticated provenance record.
This is only a candidate direction; it must be compared with the
remaining papers.

## 8. Questions for cross-paper comparison

-   Can a registered reference help distinguish benign transformations
    from actual localized edits?
-   How does the method behave after JPEG recompression, resizing,
    cropping, or social-platform processing?
-   How reliably does it detect small edits, same-scene copy-move, and
    AI inpainting?
-   Can it report calibrated uncertainty for ambiguous boundaries?
-   Can its localization output be linked to a verifiable record of the
    original image?

## 9. Overall assessment

**Relevance: High for modern manipulation localization; limited for
provenance and cryptographic authentication.**

This paper is an important recent IML baseline. Its principal
contribution is the unified interaction of hierarchical global and local
features through reverse patch scaling and asymmetric cross-attention,
supported by a multi-scale decoder and statistical edge refinement. It
does not solve registered-reference authentication or cryptographic
provenance.

------------------------------------------------------------------------

*Analysis based on the uploaded 10-page paper. Method and reported
results are summarized from the paper; relevance and research
implications are critical assessment.*
