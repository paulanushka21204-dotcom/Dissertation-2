# Paper 2 --- LPCLNet: Local Pixel-wise Contrastive Learning for Image Tampering Localization

## 1. Bibliographic details

-   **Authors:** Jun Sang, Xiaowen Chen, Wenhui Gong, Sergey Gorbachev,
    Shanjun Zhang
-   **Venue:** *Information Sciences*, Volume 740 (2026), Article 123205
-   **DOI:** https://doi.org/10.1016/j.ins.2026.123205
-   **Received:** 4 November 2025; revised 30 January 2026; accepted 5
    February 2026; available online 6 February 2026

## 2. Research objective and problem

The paper focuses on the limited availability of authentic,
pixel-annotated tampering samples for training image manipulation
localization (IML) models. Many existing methods depend on large
synthetic training datasets. The authors argue that synthetic
manipulations may not reproduce the subtle forensic traces of real
edits, creating a distribution gap between training and real-world
testing.

The objective is to improve localization using a limited set of
authentic tampered images, reducing dependence on large-scale synthetic
pre-training.

## 3. Proposed method: LPCLNet

LPCLNet is a pixel-level localization network built around a local
pixel-wise contrastive learning strategy.

### 3.1 Feature extraction

-   **Backbone:** ImageNet-pretrained ResNet-34, modified to preserve
    higher spatial resolution.
-   **Feature Fusion Module (FFM):** combines feature maps from multiple
    backbone stages. Features are resized, concatenated, and reduced
    with a 1×1 convolution to form pixel-level representations.
-   Sliding-window cropping divides feature representations into local
    patches for contrastive learning.

### 3.2 Localization classifier

The classifier uses: - **Atrous Spatial Pyramid Pooling (ASPP):**
parallel convolution branches with different dilation rates to capture
multi-scale context. - **Upsampling with lateral connections:**
progressively restores spatial resolution and refines localization
details. - A final sigmoid prediction produces a pixel-level tampering
map.

An important architectural detail is that the FFM supports the auxiliary
contrastive-learning task; it is not simply a direct serial input to the
final classifier. The branches share backbone parameters and are jointly
optimized.

### 3.3 Three patch categories and contrastive objective

The training method divides patches into: 1. **Authentic patches:**
contain only authentic pixels. 2. **Tampered patches:** contain only
manipulated pixels. 3. **Contour patches:** contain both authentic and
tampered pixels and lie around manipulation boundaries.

The method uses patch-level contrastive learning to distinguish
authentic from tampered patches, and pixel-level contrastive learning
for contour patches. Binary cross-entropy losses are also used. The
authors argue that discarding contour patches would lose important
boundary information.

## 4. Datasets and experimental protocol

The paper reports: - CASIA v2 for initial training (approximately 5,000
authentic tampered samples; no synthetic tampering pre-training). -
CASIA v1 and Columbia for evaluation without fine-tuning. - Coverage and
NIST16 for evaluation with and without dataset-specific fine-tuning,
depending on the reported experiment.

The paper reports IoU, AUC, F1, Dice score, and normalized surface
distance (NSD), and compares LPCLNet with a range of published
localization methods, including CAT-Net, TruFor, DiffusionIML, MPC, and
SAFIRE.

## 5. Main findings

The paper reports: - Average IoU of 0.500 across its benchmark
comparison. - Average AUC of 0.830 across CASIA v1, Coverage, Columbia,
and NIST16 in its reported table. - AUC of 0.974 on Coverage after the
described fine-tuning protocol. - The model can achieve useful results
without synthetic pre-training, using a limited authentic tampered
dataset. - Fine-tuning has a substantial effect on some datasets. For
example, the reported Coverage Dice score increases from 0.4444 to
0.8533 after fine-tuning; NIST16 also improves, but remains
challenging. - The ablation study shows gains from FFM and ASPP, and the
loss-function experiments show the importance of the contour-patch
treatment.

**Interpretation caution:** these are the authors' reported figures
under their stated training/fine-tuning settings. The results are not
directly interchangeable with scores from papers using different splits,
input sizes, thresholds, or training data.

## 6. Limitations and future directions

The paper's discussion and conclusion indicate: 1. **Boundary/detail
loss:** high-resolution NIST16 images lose fine details during
compression, affecting boundary localization. 2. **Large-region
continuity:** visualizations show that the interiors of some large
manipulated regions are not completely continuous. 3. **Fine-tuning
dependence:** performance on Coverage and NIST16 improves substantially
after dataset-specific fine-tuning, so cross-dataset transfer is not
uniformly strong without adaptation. 4. **Limited authentic training
data:** the approach reduces reliance on synthetic data but still uses a
particular authentic training corpus and annotated masks. 5.
**Computational/architectural scope:** the authors propose more
efficient backbones and multi-scale localization as future work. 6.
**Context modelling:** future work includes cross-image contrastive
learning and graph structures to better capture contextual dependencies.

The paper does not propose image provenance registration, blockchain,
Merkle proofs, or cryptographic authentication.

## 7. Critical assessment

### Strengths

-   Directly addresses the synthetic-to-real training gap in image
    manipulation localization.
-   Uses authentic tampered examples rather than relying on a large
    synthetic pre-training corpus.
-   Explicitly treats boundary/contour patches as a separate learning
    problem.
-   Reports multiple localization metrics and ablation experiments.
-   Evaluates on several established benchmarks and includes both
    fine-tuned and non-fine-tuned settings.

### Weaknesses and scope boundaries

-   It remains a supervised image manipulation localization approach
    requiring tampered-image annotations.
-   It does not verify an image against a trusted registered original.
-   It does not distinguish benign transformations from malicious
    modifications through reference matching.
-   It does not establish image ownership, capture origin, signing
    identity, or provenance history.
-   Its localization performance is affected by fine detail loss and
    dataset adaptation.
-   The paper's reported results should be compared carefully with other
    methods because training and fine-tuning protocols differ.

## 8. Relevance to the proposed research topic

**Topic context:** "A Tamper-Evident Framework for Digital Image
Provenance, Authentication, and Integrity Verification."

LPCLNet is highly relevant to the manipulation-localization part of the
topic. It shows that contrastive learning, local patch representations,
contour-aware training, and pixel-level masks are already being explored
for image tampering localization.

It therefore cautions against claiming novelty merely from using
patch-level contrastive learning or from improving localization with
authentic data. The paper leaves the provenance/authentication problem
outside its scope: it does not compare a query image with a
cryptographically registered reference or prove the integrity of a
provenance record.

A potential system-level distinction to investigate is whether a
reference-conditioned integrity verifier can combine registered-image
identity, tolerance to benign transformations, regional difference
localization, and authenticated provenance. This is a candidate
direction for comparison across the full set of papers, not a confirmed
research gap yet.

## 9. Questions to compare against other papers

-   How stable is localization when the same image is resized,
    recompressed, or mildly blurred before verification?
-   Can the method separate benign processing from a local edit when the
    original registered image is available?
-   How small can an altered region be before localization quality
    degrades?
-   Can it detect AI inpainting, object replacement, and fully
    regenerated images across unseen generators?
-   Can contrastive patch features be used for reference matching as
    well as supervised tamper localization?
-   How could a localization mask be connected to a verifiable
    provenance record?

## 10. Overall assessment

**Relevance: High for manipulation localization and patch-level
learning; limited for provenance and cryptographic authentication.**

LPCLNet is an important recent paper for the localization side of the
project. It shows that local contrastive learning and explicit
contour-patch treatment are already published techniques. Its most
relevant limitations for future comparison are fine-boundary loss,
incomplete continuity in some large regions, and the need for
dataset-specific fine-tuning in certain evaluations. It does not address
reference-conditioned provenance verification.

------------------------------------------------------------------------

*Source note: This analysis is based on the uploaded full paper. Claims
about methods, experiments, and limitations are attributed to the paper;
the relevance assessment is critical analysis for the current research
topic.*
