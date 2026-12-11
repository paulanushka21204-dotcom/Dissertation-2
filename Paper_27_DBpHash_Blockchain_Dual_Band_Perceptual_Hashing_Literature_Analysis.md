# Literature Analysis — Paper 27

## Bibliographic details
**Title:** DBpHash: a blockchain-based dual-band perceptual hashing framework for copyright protection of purely chromatic background images  
**Authors:** Mrithulasree Nainar, Saikiran Sankaranarayanan, and Karthika Veeramani  
**Venue:** *Scientific Reports*, 16 (2026), article 23439  
**DOI:** https://doi.org/10.1038/s41598-026-54102-1

## 1. Research objective
The paper addresses false similarity matches when perceptual hashes are used for purely chromatic background images (PCBIs), which contain large uniform colour regions and relatively little structural detail. The authors aim to improve discrimination between visually different PCBIs while retaining robustness to ordinary photometric distortions, and to integrate this matching process into a blockchain-based copyright registration and verification workflow.

## 2. Proposed methodology and techniques
- Resize each RGB image to 32×32, convert to grayscale, and normalize pixel values.
- Apply a global 2D DCT-II.
- Exclude low-frequency coefficients and form separate mid- and high-frequency bands.
- Independently L2-normalize each band and mean-threshold its coefficients to create two 64-bit binary descriptors; concatenate them into a 128-bit DBpHash.
- Compare the bands separately using normalized Hamming distances. Fuse their similarity scores using weights estimated from genuine-pair variability (the paper describes inverse-variance weighting).
- Learn a decision threshold from genuine and imposter similarity distributions. Borderline cases are intended for manual review; the operating policy prioritizes avoiding false acceptance.
- Generate and compare hashes off-chain. Solidity smart contracts store ownership records and verification logs on Ethereum; IPFS stores image files off-chain.

## 3. Datasets and experimental setup
The main PCBI dataset is the Guo dataset, containing 200 images at 256×256. The paper uses an 80/20 train/test split, keeping each original and its distorted versions in the same split. Tested distortions include Gaussian noise (σ=0.02), JPEG quality 10, 3×3 median filtering, 30° rotation, and scaling by 0.9. Baselines include aHash, dHash, pHash, wHash, and ipHash. The implementation uses Python 3.10, OpenCV and NumPy on an Intel Core i7 3.0 GHz system with 16 GB RAM; blockchain experiments use a local Ethereum test network with Hardhat. Cross-dataset validation is reported on BSDS500 and DTD without retraining.

## 4. Main findings and results
- On the PCBI test protocol, DBpHash reports FPR 0.095, TPR 0.645, FNR 0.355, and balanced accuracy 0.775 at threshold γ=0.63075.
- Its leakage rate is reported as 9.5%, compared with 78% for pHash and 73.5% for ipHash. The conservative operating point reduces false acceptance but also rejects a substantial share of genuine pairs.
- For Gaussian noise, JPEG compression, and median filtering, genuine-pair mean similarity is reported around 0.92–0.94, while imposter-pair mean similarity is around 0.497.
- Geometric robustness is weaker: reported genuine mean similarity is 0.530 for rotation and 0.500 for scaling, with very small separation margins.
- The paper reports hash-quality statistics including near-ideal entropy (approximately 0.998) and balanced bit distributions.
- The abstract reports cross-dataset validation on BSDS500 and DTD, with FPR remaining at 0.095 and similarity above 0.92 under common photometric distortions.

## 5. Limitations and future work
The supplied article does not present a clearly delineated, dedicated limitations/future-work section. The experiments themselves expose important boundaries: the main PCBI dataset is small (200 source images); the chosen operating point has a relatively low TPR and high FNR; and rotation/scaling results are notably weaker than photometric-distortion results. The system is tailored to copyright duplicate screening for PCBIs, not localized manipulation detection or general image provenance. These are critical observations from the reported scope and results, not claims quoted as author-stated limitations.

## 6. Critical assessment
This is a close match to the proposed combination of perceptual hashing and blockchain registration: it already builds a domain-specific perceptual hash, stores ownership records on Ethereum, uses IPFS for off-chain files, and logs verification decisions. Consequently, “combine perceptual hashing with blockchain” is not a defensible novelty claim by itself. Its conservative false-acceptance policy is relevant to immutable registries, but the reported trade-off must be considered: the FPR of 0.095 is accompanied by TPR 0.645 and FNR 0.355. Also, a high hash entropy value is not by itself a security proof against deliberately constructed collisions or adversarial attacks.

## 7. Relevance to the dissertation topic
**High relevance to perceptual hashing and blockchain-based copyright registration; low relevance to pixel-level tamper localization.** DBpHash addresses global image similarity and duplicate registration, not which regions have been changed relative to a registered reference. It provides direct evidence that a blockchain-plus-perceptual-hash architecture already exists, and that the hashing/decision layer—not merely the ledger—is critical.

## 8. Questions for cross-paper comparison
1. How does the method distinguish benign transformations from malicious local edits, rather than global image-level similarity?
2. Does it authenticate a specific registered reference, or only decide whether a candidate is a near-duplicate of an existing entry?
3. Can it identify missing, inserted, replaced, or inpainted regions?
4. How does it perform on contemporary AI-generated edits and small localized changes?
5. What is the false-accept/false-reject trade-off under realistic, diverse datasets?
6. How does its blockchain registry compare with Merkle-based commitments, signed provenance records, and C2PA-style assertions?

## 9. Overall assessment
A particularly important overlap paper: it already combines a tailored perceptual hash, conservative similarity decisions, Ethereum smart contracts, and IPFS-backed copyright registration. It does not solve reference-conditioned regional integrity verification or manipulation localization. Any claimed contribution should therefore be framed beyond the basic pHash–blockchain combination and tested against the clear limitations of global similarity matching.
