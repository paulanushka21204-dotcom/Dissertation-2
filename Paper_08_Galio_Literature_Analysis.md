# Paper 08 — Literature Analysis

## Bibliographic details
**Title:** Galio: Defending ownership of AI-generated images against content-preserving tampering  
**Authors:** Jiangdi Yang, Youliang Tian, Shuangli Chen, and Kedi Yang  
**Journal:** *Knowledge-Based Systems*, 340 (2026), 115714  
**DOI:** https://doi.org/10.1016/j.knosys.2026.115714

## 1. Research objective
The paper proposes a verifiable ownership-storage and verification framework for AI-generated images. It targets attempts to claim ownership of another creator's registered image after traditional content-preserving transformations (such as JPEG compression or resizing) or slight AIGC-based editing. It also considers misuse by an AIGC service that reuses a registered image and presents a transformed version as newly generated content.

## 2. Proposed methodology and techniques
### A-Phash perceptual hash
The authors introduce **A-Phash**, a 512-bit perceptual hash:
- Multi-scale, multi-direction Gabor filtering extracts texture responses.
- Maximum responses across selected scales and directions reduce sensitivity to local pixel-level changes and spatial misalignment.
- PCA decorrelates and reduces the feature representation.
- Local second-order statistical descriptors summarize energy/variation in the PCA feature space.
- Thresholded comparisons use Hamming distance to distinguish content-preserving variants from visually different images.

### Galio ownership framework
The system involves four entities: the user, edge AIGC generation servers, ownership-evidence computation nodes, and a distributed evidence repository. The image's perceptual hash is computed and bound to the owner's identity at registration. The paper describes using a content identifier (CID) and IPFS-based evidence storage/retrieval. During verification, the computation node hashes a suspected image, retrieves the relevant registered evidence, compares Hamming distance against a threshold, and can submit a takedown request to the platform when a match is found.

The framework therefore combines perceptual similarity evidence with distributed storage and an ownership-attribution protocol. The paper does not describe the perceptual hash itself as a cryptographic proof of image content.

## 3. Datasets and experimental setup
The authors use:
- **USC-SIPI:** 20 original images and 64 transformation types, producing 1,280 content-preserving pairs.
- **Copydays:** 157 originals and 64 transformations, producing 10,048 pairs for robustness testing.
- **UCID:** 1,338 natural images, yielding 894,453 distinct-image pairs for discrimination analysis.
- **GenImage SDv5 validation subset:** 7,992 original AIGC images after duplicate removal. The authors create 15,984 AIGC-based content-preserving pairs and use 31,932,036 distinct-image pairings for discrimination evaluation.
- A separate retrieval-style benchmark selects 1,000 GenImage images in ten visually similar scene groups and creates 1,180 transformed images using 16 traditional transformations and two mild AIGC edits.

The paper compares A-Phash with several perceptual-hashing baselines, including DCT-LLE, MDS, TD, HLPP, TMICH, and PRRN. Metrics include Hamming-distance distributions, ROC/AUC, precision-recall, F1, and top-k retrieval accuracy.

## 4. Main findings and results
- The abstract reports **98.88% accuracy** in identifying content-preserving images under a Top-18 most-similar-images evaluation.
- On traditional content-preserving operations, the paper reports AUC **0.99997** for A-Phash in its comparison table.
- The authors report strong robustness on Copydays and USC-SIPI transformations, while using UCID and GenImage-derived pairs to assess discrimination against different-content images.
- For the AIGC-based editing test, the reported table shows a threshold-dependent trade-off: at threshold 130, recall is 0.9555 and F1 is 0.9750; at threshold 150, recall is 0.9732 and F1 is 0.9577. Thus, the operating threshold materially affects false positives and precision.
- The paper argues that the Galio registration and verification protocol can use A-Phash to support ownership attribution without storing the original image or embedding a fragile watermark.

## 5. Limitations and future work
**Explicitly stated by the authors:** future work should investigate scalable indexing strategies and system optimizations for large-scale verification, as well as lightweight authentication and interaction protocols among participating entities for secure practical deployment.

**Additional critical observations:**
- The threat model is explicitly a **non-adversarial content-reuse environment**; the collision analysis is not a demonstration of resistance to a capable adversary deliberately crafting hash collisions or evading the threshold.
- The framework uses perceptual similarity to support ownership attribution. A perceptual hash is not equivalent to a cryptographic commitment to the exact image bytes.
- The system's central task is ownership matching under content-preserving changes, not pixel-level localization of manipulated regions.
- The experiments are based on selected datasets and constructed transformation/editing procedures. Their coverage should not be generalized to every current image generator or editing pipeline.
- The paper does not establish a general mechanism for distinguishing every benign transformation from every malicious localized edit.

## 6. Critical assessment
This paper is a particularly close match to the original research direction. It already combines a purpose-built perceptual hash with a distributed/IPFS-based ownership-evidence framework and a registration/verification protocol for AIGC images. Its focus on content-preserving tampering and ownership attribution substantially overlaps with perceptual-hash-based image provenance.

The distinction to preserve is that Galio primarily performs image-level similarity/ownership verification. It does not provide regional manipulation localization, nor does its perceptual hash authenticate exact image bytes in the way a cryptographic digest or signed commitment would.

## 7. Relevance to the current research topic
**Relevance: Very high; direct overlap with perceptual hashing plus distributed ownership/provenance storage.**

Galio is a key paper for evaluating novelty. The original proposal cannot claim novelty merely from combining perceptual hashing, blockchain/distributed storage, and ownership verification. A possible remaining distinction to investigate across the full paper set is whether a system can bind a registered reference to cryptographically verifiable provenance while also performing reference-conditioned, region-level integrity assessment—separating benign transformations, missing/cropped content, and localized malicious edits. This is a comparison question, not yet a confirmed research gap.

## 8. Questions for cross-paper comparison
1. What exact ownership evidence is stored, and what role does IPFS/distributed storage play?
2. Is the system using a blockchain consensus/transaction layer, or distributed content-addressed storage and protocol components?
3. Does it authenticate exact bytes, perceptual identity, ownership claims, or some combination?
4. Does it localize altered regions, or only decide whether an image matches a registered image?
5. Which benign transformations and AIGC edits are covered, and how is the decision threshold calibrated?
6. Does the threat model include adaptive/adversarial attackers?
7. How does Galio compare with earlier perceptual authentication hashing and robust image hashing papers in this survey?

## 9. Overall assessment
A central paper for this dissertation survey because it directly combines perceptual hashing and distributed ownership evidence for AI-generated images under content-preserving tampering. It significantly narrows the novelty available in the original concept. The most important potential distinction to investigate is regional, reference-conditioned integrity localization with cryptographic provenance guarantees, rather than another image-level perceptual-hash ownership registry.
