# Paper 5 --- Localization of Diffusion Model-Based Inpainting Through the Inter-Intra Similarity of Frequency Features

## 1. Bibliographic details

-   **Authors:** Seung-Lee Lee, Minjae Kang, Jong-Uk Hou
-   **Journal:** *Image and Vision Computing*, Volume 148 (2024),
    Article 105138
-   **DOI:** https://doi.org/10.1016/j.imavis.2024.105138
-   **Published online:** 22 June 2024
-   **Paper length:** 12 pages

## 2. Research objective

The paper investigates pixel-level localization of image regions edited
using diffusion-model inpainting. The authors note that diffusion-based
edits can look realistic and may leave weaker or different forensic
traces than GAN-based generation. Conventional forensic localization
models trained on traditional splicing or GAN-era traces may therefore
fail to identify these edits.

The work has two main goals: 1. Introduce a dataset containing
diffusion-inpainted images and their ground-truth masks. 2. Develop a
frequency-feature-based method that localizes the inpainted regions.

## 3. Dataset: DMID

The authors introduce the **Diffusion Model Inpainting Dataset (DMID)**.

### Source images and generation

-   Source images are selected from COCO 2014.
-   2,479 source images are used.
-   Four diffusion-based inpainting systems are used: Palette, latent
    diffusion model (LDM), RePaint, and Stable Diffusion 2.
-   Three mask types are used:
    1.  Random rectangular/box masks.
    2.  Irregular masks drawn from an irregular-mask dataset.
    3.  Object masks based on COCO object segmentation annotations.
-   The dataset contains 29,745 inpainted images, split into 20,817
    training, 5,952 validation, and 2,976 test images.
-   Additional test data with different diffusion sampling-step settings
    are also described.

The paper also examines the frequency characteristics of
diffusion-inpainted regions. Laplacian preprocessing followed by FFT
makes differences more visible in the frequency domain than analysis of
the unprocessed images alone.

## 4. Proposed methodology

The proposed end-to-end CNN consists of three main stages.

### 4.1 Preprocessing

A Laplacian filter is applied to emphasize high-frequency forensic
traces. The authors' experiments indicate that Laplacian preprocessing
alone gives the strongest AUC among the preprocessing combinations they
tested.

### 4.2 Inter-Intra Similarity (IIS) module

The central contribution is the IIS module, which models two types of
frequency-feature relationships:

-   **Inter-patch similarity:** A learnable global filter (inspired by
    Global Filter Networks) processes patch embeddings in the frequency
    domain. FFT, learnable spectrum modulation, and inverse FFT are used
    to learn patterns shared across patches, including patterns
    associated with forged and authentic regions.
-   **Intra-image similarity:** A self-similarity matrix is computed
    between patch features within the same image. The diagonal
    self-similarities are excluded, and the remaining relationships are
    aggregated to create a spatial feature map that helps distinguish
    inpainted from original regions.

The input is divided into 32 × 32 patches, with learnable positional
encodings and a feature embedding dimension of 1,024. The global-filter
layer is repeated eight times.

### 4.3 Localization network

The IIS-derived feature map is resized to the input resolution and
concatenated with the preprocessed image. A U-Net-style encoder-decoder
then predicts a pixel-level forgery probability map. The reported output
is thresholded at 0.5 for binary localization.

### 4.4 Training

The network is trained with Dice-BCE and BCE-related segmentation
objectives, using Adam, a learning rate of 1 × 10⁻⁴, cosine scheduling,
batch size 4, and 30 epochs. Experiments are conducted using an NVIDIA
RTX 3090 GPU.

## 5. Experimental evaluation and findings

The authors compare the method with established forgery-localization and
segmentation baselines, including ResU-Net, RRU-Net, FPN, FCN, and
MVSS-Net. The experiments examine: - Localization across different mask
types. - Generalization across the four diffusion inpainting models. -
Changes in sampling-step settings. - Robustness to JPEG compression. -
The contribution of preprocessing and IIS components through ablation
experiments.

The paper reports that the IIS module improves localization compared
with the tested baseline approaches on DMID and that Laplacian
preprocessing is useful for exposing frequency traces. The experiments
also demonstrate that the diffusion model used to generate an edit and
the sampling configuration affect forensic characteristics.

**Interpretation:** The method is designed for diffusion-model
inpainting localization, not for all forms of image manipulation. Its
performance on DMID should not be treated as proof of generalization to
every current diffusion model, generator, editing workflow, or
real-world social-media pipeline.

## 6. Limitations and scope boundaries

The paper positions DMID as a starting benchmark for
diffusion-inpainting forensics. Important limitations and boundaries
are:

1.  **Narrow manipulation scope:** The main target is diffusion-based
    inpainting. The method is not a general-purpose detector for
    copy-move, splicing, arbitrary retouching, or every AI-generated
    image.
2.  **Generator coverage:** The dataset uses four diffusion systems
    available at the time of the study. It does not establish
    performance on all later diffusion models or commercial editing
    systems.
3.  **Dataset construction:** The benchmark is generated from COCO
    source images and three defined mask families. Real-world edits may
    differ in source content, mask shape, prompt design, blending, and
    post-processing.
4.  **Frequency-trace dependence:** The approach relies on forensic
    differences exposed by Laplacian/frequency processing. If an editing
    or laundering pipeline suppresses or changes those traces,
    performance may be affected.
5.  **No provenance verification:** The method predicts manipulated
    regions but does not register a trusted original, verify ownership,
    authenticate an image history, or validate a cryptographic record.
6.  **No benign-transformation-versus-edit decision based on a
    registered reference:** JPEG robustness is examined, but the system
    is not a reference-conditioned verifier that compares a query
    against a known registered original.

The paper discusses the need for further research and provides DMID to
support future work. Its dataset and method are therefore useful
baselines, but broader cross-generator and real-world testing remains
important.

## 7. Critical assessment

### Strengths

-   Targets a specific and increasingly relevant problem:
    diffusion-based inpainting.
-   Provides a dataset with multiple diffusion systems and three
    distinct mask types.
-   Combines inter-patch frequency relationships with intra-image
    self-similarity.
-   Evaluates JPEG compression and different sampling-step settings.
-   Provides ablations for the preprocessing and IIS components.

### Weaknesses / research boundaries

-   The approach is specialized to diffusion inpainting rather than
    general image provenance.
-   It localizes based on learned forensic traces; it does not establish
    the image's source or history.
-   The benchmark is synthetic and generated from a fixed set of source
    images, models, and mask types.
-   Its frequency-based assumptions may be challenged by newer
    generators, heavy post-processing, or edits that leave weak local
    traces.
-   Pixel-level localization is not equivalent to proving that a
    submitted image is derived from a registered original.

## 8. Relevance to the proposed research topic

**Current provisional topic:** "A Tamper-Evident Framework for Digital
Image Provenance, Authentication, and Integrity Verification."

This paper is highly relevant to the AI-manipulation localization part
of the topic. It shows that frequency-domain forensic analysis,
patch-level similarity, and pixel-level localization for diffusion
inpainting were already explored in 2024.

It therefore rules out claiming novelty simply for applying frequency
features or patch similarity to diffusion-inpainted regions. A possible
system-level distinction to investigate is whether a trusted registered
reference can be authenticated and compared with a transformed query
while identifying localized differences. This paper does not implement
that provenance-and-reference-verification workflow.

## 9. Questions for comparison with the remaining papers

-   Does the method generalize to newer diffusion models and commercial
    AI editing tools?
-   How does localization change after resizing, recompression,
    screenshots, or social-media processing?
-   Can it distinguish diffusion edits from benign image enhancement?
-   Does it localize small edits and edits with weak frequency traces?
-   Can a reference image improve reliability compared with a detector
    operating on the query image alone?
-   How can a predicted mask be associated with an authenticated
    registration record?

## 10. Overall assessment

**Relevance: High for diffusion-inpainting localization; limited for
registered-image authentication and cryptographic provenance.**

The main contribution is the DMID dataset and the IIS module, which
combines learnable inter-patch frequency filtering with intra-image
patch self-similarity. This paper is a close prior work for any proposed
frequency/patch-based AI-inpainting localization component. It leaves
image registration, reference-conditioned integrity verification, and
cryptographic provenance outside its scope.

------------------------------------------------------------------------

*Source note: This analysis is based on the uploaded 12-page paper,
including its dataset description, architecture diagrams, experiments,
and discussion. Interpretive comments about how it relates to the
current project are critical assessment rather than claims made by the
authors.*
