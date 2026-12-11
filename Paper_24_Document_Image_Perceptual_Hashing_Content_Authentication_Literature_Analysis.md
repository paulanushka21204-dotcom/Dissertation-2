# Paper 24 — Literature Analysis

## Bibliographic information
**Title:** Document-Image Perceptual Hashing for Content Authentication  
**Authors:** Xiaotong Situ, Tong Liu, Heng Yao, Chuan Qin, and Xinpeng Zhang  
**Venue:** *IEEE Transactions on Big Data*, vol. 11, no. 6, November/December 2025, pp. 3474–3487  
**Published online:** 7 August 2025; current version 13 November 2025  
**DOI:** https://doi.org/10.1109/TBDATA.2025.3596854  
**Source:** Supplied 14-page IEEE article.

## 1. Research objective
The paper develops a perceptual hashing method for authentication of document images. Its central motivation is that small text alterations can substantially change a document's meaning while occupying only a tiny portion of the image. Conventional image perceptual hashes may overlook such character-level edits because they emphasize visual appearance. The proposed method combines textual and visual information so that it can detect subtle text changes while retaining robustness to content-preserving image operations.

## 2. Proposed methodology and techniques
The proposed **ResViT-OCR** framework has two feature branches followed by fusion and hash generation:

- **Text branch:** a Connectionist Text Proposal Network (CTPN) detects text regions; a CRNN recognizes the text; Chinese BERT converts recognized text into contextual text features. The authors note that another language-specific BERT can be substituted for other languages.
- **Visual branch:** ResNet18 extracts local visual features, followed by a Vision Transformer (ViT) that models global dependencies and contextual image information.
- **Feature fusion:** the text feature is projected through a fully connected layer to match the image-feature dimensions, then concatenated/fused with visual features.
- **Hash generation:** a fully connected layer produces a fixed-length **50-dimensional hash sequence**.
- **Training objective:** the OCR model is trained with CTC loss. The perceptual hash network is trained to keep hashes close for perceptually identical versions and separate for tampered versions, using an MSE-based distance and sigmoid-normalized terms.

A key design choice is that tampered document images—not merely unrelated images—are used as negative examples during hash training, to increase sensitivity to text tampering.

## 3. Datasets and experimental setup
- **OCR training:** Synthetic Word dataset, with the OCR module trained for 200 epochs using RMSProp and learning rate 1×10⁻⁴.
- **Hash training dataset (DIPHD1):** 500 original document images from the Alibaba/Tianchi Document Forgery Attack dataset. Each original is used to generate 35 content-preserving versions and 35 tampered versions, giving 35,500 images in total.
- **Tampering synthesis:** text regions/characters are identified using OCR; text style/background is handled using styleText; altered text is generated through selective copy-paste or text replacement.
- **Robustness testing (DIPHD2):** 100 original images, each with 35 content-preserving variants and 35 tampered variants.
- **Discrimination/authentication testing (DIPHD4):** 100 DocuImg originals and 900 tampered images, yielding 499,500 pairwise hash-distance comparisons.
- **Implementation:** PyTorch, NVIDIA RTX 3090; images resized to 224×224; hash length 50.
- **Tested transformations:** seven content-preserving operation types, including JPEG compression, Gaussian noise, cropping, and scaling (with parameter settings in Table II).

The paper evaluates perceptual robustness, discrimination, ROC/F1 authentication performance, threshold sensitivity, OCR ablation, adversarial perturbations (FGSM/PGD), and computational complexity.

## 4. Main findings and results
- On the discrimination test, distances between different document images are substantially separated from those for content-preserving versions. The reported mean hash distance for the 499,500 comparisons is **50.69**, with standard deviation **26.88**.
- The authors recommend an MSE hash-distance threshold of **2.1** as a balance between robustness and discrimination.
- At threshold **2.1**, the reported correct classification rates are **93.54%** for perceptually similar images and **95.46%** for tampered images (Table V).
- At threshold **1.5**, the corresponding values are 92.10% and 96.4%, illustrating the robustness/discrimination trade-off.
- ROC curves and F1 comparisons indicate that the proposed method outperforms the compared hashing baselines on the tested document-image authentication task, particularly where text is modified.
- The OCR ablation degrades authentication performance, supporting the contribution of text features.
- Under FGSM/PGD tests, the authors report some resistance at small perturbation magnitudes; performance drops at larger perturbations. For FGSM above ε=0.3, reported accuracy falls to 59.6%; for PGD above ε=0.35, it falls to 62.2%.

These are document-image hash-authentication results, not pixel-level localization metrics. The system outputs a global hash comparison decision rather than a tamper mask.

## 5. Limitations and future work
**Future work stated by the authors:**
- Improve tamper detection under OCR noise.
- Explore more effective fusion methods for text and visual features.
- Reduce model complexity using knowledge distillation and quantization.
- Develop lighter-weight modules to improve computational efficiency.

**Additional critical observations:**
- OCR errors, low resolution, blur, skew, complex layouts, and language/domain changes can affect the textual branch.
- The method is designed for document images and Chinese-language OCR/BERT in the reported implementation; generalization to natural photographs or other languages is not established by these experiments.
- It uses a global 50-dimensional hash and a threshold, so it does not identify where in the document a change occurred.
- The benchmark uses constructed tampering and selected content-preserving operations; it does not establish performance against modern generative inpainting or sophisticated semantic image edits.
- No external provenance record, signature, Merkle structure, or blockchain is included.

## 6. Critical assessment
This paper is a close and useful predecessor for **content-authentication hashing that combines multiple modalities**. It shows that global perceptual hashes can be made more sensitive to small, semantically important text alterations by adding OCR-derived language features to visual features. It also demonstrates the practical trade-off between tolerance to benign transformations and discrimination of altered content.

Its task and domain are narrower than the dissertation's intended scope. The system authenticates document images using a global hash; it does not retrieve a registered natural-image reference, localize manipulated regions, or establish cryptographic provenance. Its OCR/BERT branch is valuable where text is the semantic payload, but it is not a general replacement for regional visual forensic analysis.

The recommended threshold is dataset- and model-dependent. The reported 93.54%/95.46% rates at threshold 2.1 should not be treated as universal operating characteristics or directly compared with localization F1/IoU values from manipulation-segmentation papers.

## 7. Relevance to the current research topic
**Moderate-to-high relevance to perceptual authentication; limited relevance to provenance and localization.** The paper strengthens the literature on robust perceptual hashing and highlights an important issue: perceptual similarity should preserve the content that matters for the image's purpose. For document images, OCR/text semantics can reveal alterations that a purely visual hash might miss.

For the dissertation, it reinforces that a global perceptual hash can support identity/authentication but cannot by itself explain or localize a regional change. A possible system could treat text-aware or semantic descriptors as complementary evidence, but the current paper does not address a cryptographically authenticated reference registry or region-level proof.

## 8. Questions for cross-paper comparison
- How do global perceptual hash methods compare with block/patch hashes for localizing small edits?
- Can OCR/text-aware hashing be generalized to scene text in natural images, or is it specific to document layouts?
- How should OCR uncertainty be incorporated into an authentication threshold?
- Does a single global hash hide the location and extent of a small but consequential modification?
- How do the method's benign transformation tests compare with social-media re-encoding and generative-edit benchmarks?
- Could text-aware features be one branch of a reference-conditioned regional verification system?
- How could a signed registration record authenticate the hash model/version and the reference hash?

## 9. Overall assessment
A relevant perceptual-hashing paper that addresses a real weakness of visual-only hashing for text-rich documents. Its OCR+BERT and ResNet+ViT fusion improves authentication of subtle text changes in the tested setting. It does not perform localization or cryptographic provenance, and its results should be interpreted within the document-image domain. It is best treated as a modality-fusion and global-authentication comparator rather than a direct solution to the dissertation's full provenance-and-localization problem.
