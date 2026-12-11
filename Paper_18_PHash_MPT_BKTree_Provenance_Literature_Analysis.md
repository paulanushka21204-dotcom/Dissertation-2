# Paper 18 — Literature Analysis

## Bibliographic information
- **Title:** Provenance Verification of AI-Generated Images via a Perceptual Hash Registry Using Merkle Patricia Trie and BK-Tree
- **Authors:** Apoorv Mohit, Bhavya Aggarwal, and Chinmay Gondhalekar
- **Affiliations shown:** S&P Global (Gurugram, India; New York, USA)
- **Source:** arXiv:2602.02412v2, 7 November 2026. No journal/conference venue or DOI is stated in the supplied version.
- **Source file:** `2602.02412v2.pdf` (10 pages).

## 1. Research objective
The paper proposes a registry-based mechanism for identifying AI-generated images that were registered by participating generation platforms at creation time. It does not attempt to classify every unseen image as real or synthetic. Instead, it checks whether an uploaded image matches a previously registered AI-generated image or a near-duplicate after benign transformations or partial modifications.

## 2. Proposed methodology and techniques
The framework combines three components:
- **64-bit perceptual hashing:** pHash represents overall image structure and is compared using Hamming distance, allowing approximate rather than byte-exact matching.
- **Merkle Patricia Trie (MPT):** prefix-based organization of hash buckets, with cryptographic commitments to support tamper-evident registry integrity.
- **BK-trees:** each MPT bucket points to a BK-tree indexing full pHashes for approximate nearest-neighbor search under Hamming distance.

The system registers hashes at image creation time. At upload, it computes the query pHash, searches the corresponding prefix bucket and, if needed, expands to nearby buckets with limited prefix bit flips. The paper describes full hashes and metadata as off-chain data, with the MPT root optionally anchored to a blockchain. Metadata may include creation timestamp and generating-platform identifier.

## 3. Datasets and experimental setup
The paper describes two experiments:
1. **Registry verification/classification:** query images are classified according to whether their source pHash is registered. Intact and edited AI-generated images are positive; real images are negative. It tests Hamming-distance thresholds and 2-bit/4-bit prefix expansion, with continuous and discontinuous prefix configurations.
2. **Scalability:** synthetically generated 64-bit hashes are indexed at 100,000, 500,000, and 1,000,000 entries. It compares a flat linear array, standalone BK-tree, and the proposed MPT-prefix plus BK-tree design. Fifty queries (25 registered and 25 unregistered) are used per registry size.

The supplied paper does not clearly document the full image-dataset composition, image-generation/editing pipeline, or all transformations in sufficient detail to reproduce the registry-verification experiment. The scalability test uses synthetic hash values rather than a real production registry.

## 4. Main findings and results
- At a Hamming threshold around **τ = 6**, the paper reports approximately **98–99% recall** with false-positive rates below 0.2% in its reported registry-classification tables. The exact values vary by prefix configuration: for example, discontinuous 2-bit expansion reports recall 0.98092 and FPR 0.00150; discontinuous 4-bit expansion reports recall 0.98987 and FPR 0.00193.
- Increasing the threshold improves recall only modestly but causes false positives to rise sharply. At τ = 10, reported FPR is already around 1.4–2.2% for the discontinuous-prefix cases; at higher thresholds it rises substantially.
- In the one-million-hash scalability experiment, the MPT + BK-tree structure reports average query time **6.68 ms** and p95 **14.30 ms**. The flat array reports 68.04 ms average and 99.73 ms p95; standalone BK-tree reports 1,169.28 ms average and 2,411.78 ms p95.
- The paper concludes that prefix partitioning before BK-tree traversal improves query latency and tail-latency behavior in the tested synthetic registry.

The paper's reported prose occasionally describes sub-millisecond behavior at one million entries, but Table IV gives 6.68 ms average and 14.30 ms p95. The table values are the more precise figures and should be used when reporting results.

## 5. Limitations and future work
**Authors' stated future directions:**
- Interoperability with other blockchain-based trust infrastructures and standards.
- Extension to multimodal provenance, including video and audio.
- Hybrid pHash and deep feature embeddings to improve robustness to heavier transformations and adversarial attacks.
- Federated blockchain networks.

**Limitations and caveats evident from the design/evaluation:**
- It can only identify content whose perceptual hash was registered; it is not a universal AI-image detector.
- Global 64-bit pHash matching does not provide pixel-level localization or explain which region was modified.
- Similarity-based matching is threshold-sensitive: higher recall increases false positives.
- The million-entry performance test uses synthetic random hashes and only 50 queries per registry size, so it does not by itself establish production-scale behavior under realistic hash distributions, insertion patterns, or adversarial query loads.
- The paper's described MPT is an authenticated registry structure; blockchain anchoring is optional. A Merkle Patricia Trie is not itself proof that an image depicts a true scene or that the registered source assertion is truthful.
- The supplied evaluation does not establish resistance to carefully crafted perceptual-hash collisions or robust handling of extensive semantic edits.

## 6. Critical assessment
This paper is a very close match to the original dissertation title. It explicitly combines perceptual hashing, a Merkle Patricia Trie, BK-tree approximate search, optional blockchain anchoring, and tamper-evident registry verification for AI-generated images. It therefore substantially overlaps with the proposed pHash-plus-Merkle-based provenance registry concept.

Its scope is nevertheless narrower than a complete image-integrity and manipulation-localization system. The method answers whether a query resembles a registered AI-generated image under a chosen Hamming threshold. It does not authenticate arbitrary image-edit sequences, identify manipulated pixels, or distinguish an authorized regional edit from an unauthorized one using a trusted original and edit policy. Its threshold trade-off and reliance on registration at generation time are central design constraints.

## 7. Relevance to the dissertation topic
**Very high relevance; direct architectural overlap.** This paper must be treated as a key comparator when defining the dissertation's novelty. A proposal that simply combines pHash, MPT/Merkle authentication, BK-tree retrieval, and blockchain anchoring would have substantial prior-art overlap.

A possible distinction to investigate across the remaining papers is reference-conditioned regional integrity analysis: use registry matching to identify the reference, then compare regions and provide localized evidence of changes, while separately authenticating the reference and its provenance record. This is only a candidate distinction, not yet a confirmed research gap.

## 8. Questions for cross-paper comparison
- Does the system support registration of original photographs, AI-generated images, or both?
- Is matching global or region/patch based?
- Which transformations and degrees of editing are tolerated, and how are false positives calibrated?
- Does the output include only registry membership or also a tamper map and edit classification?
- Is the registry root actually blockchain-anchored in the evaluated implementation, or is anchoring only optional in the architecture?
- How are hash collisions, malicious registrations, deletion/revocation, and governance handled?
- How does the system compare with hybrid perceptual/semantic embeddings under heavy edits?

## 9. Overall assessment
This is one of the most directly relevant papers in the reviewed set because it already proposes a pHash + Merkle Patricia Trie + BK-tree registry for scalable, tamper-evident AI-image provenance verification. It creates a substantial overlap that must be explicitly addressed. Its main uncovered capability in the described design is regional forensic localization and reference-conditioned assessment of unauthorized edits; whether that forms a defensible research gap requires comparison with the remaining papers.
