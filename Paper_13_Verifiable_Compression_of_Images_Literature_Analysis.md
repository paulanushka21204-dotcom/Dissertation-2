# Paper 13 — Literature Analysis

## Bibliographic information
- **Title:** Verifiable Compression of Images
- **Authors:** Yue Zhang, Mingxun Zhou, Benedikt Bünz
- **Affiliations shown:** New York University; The Hong Kong University of Science and Technology
- **Source metadata:** The supplied 33-page PDF does not state a journal/conference venue, DOI, or formal publication date. Its references identify it as a 2026 Cryptology ePrint Archive work only indirectly; verify the final bibliographic record before citation.
- **Source:** Uploaded PDF `2026-1717.pdf`.

## 1. Research objective
The paper addresses the loss of ordinary C2PA signature verifiability when a signed image is converted to JPEG. It asks whether a proof system can authenticate a JPEG-compressed image as a valid derivative of an originally signed image, while keeping prover cost, memory, and proof size practical for transmission.

## 2. Proposed methodology and techniques
The authors introduce **SPEG**, a zero-knowledge proof system for verifiable JPEG compression. Its protocol proves both (a) that the source image hashes to the signed digest and (b) that the published JPEG was produced by the declared JPEG compression parameters from that source.

Key design elements:
- Split JPEG into the lossy **Lossify** stages and lossless **Encoding**. The prover proves the lossy stages; the verifier decodes the JPEG outside the circuit and uses the recovered quantized coefficients as public input. This avoids implementing entropy encoding inside the proof circuit.
- Integer mapping and a modified quantization strategy avoid costly floating-point remainder range checks while retaining the required coefficient sparsity.
- **SPEG-Poseidon** uses packed pixel values and Poseidon hashing, with folding/IVC and a final Spartan decider proof. An additional **SPEG-SHA256** mode supports the conventional SHA-256 digest but is substantially slower.
- **SPEG-Commit** replaces the in-circuit hash with a polynomial commitment to the original image. It uses a GKR-style proof and KZH commitments; the signer performs more work, reducing prover time.
- The paper formally analyzes security and reports formal verification of circuit implementation using Lean 4 (including discussion of a prior VIMz circuit-constraint issue).

## 3. Datasets and experimental setup
This is a cryptographic systems paper, not a benchmark study of image manipulation datasets. It evaluates image resolutions from SD through 4K and standard JPEG parameter configurations. The implementation is in Rust over the Pasta curve cycle and was tested on an Apple M1 Pro, 8 CPU threads, and 16 GB RAM; reported values are averages over five runs unless stated otherwise.

## 4. Main findings and results
At 1280×720 (approximately 1 million pixels), the paper reports:
- SPEG-SHA256: 566.44 s prover time, 7.75 GiB RAM, 37.62 kB proof, 11.80 s verifier time.
- SPEG-Poseidon: 20.95 s, 1.06 GiB, 28.5 kB, 0.53 s.
- SPEG-Commit: 0.82 s, 0.84 GiB, 15.17 kB, 0.40 s.

For SPEG-Commit, the reported 4K result is 6.16 s prover time, 6.48 GiB RAM, 20.80 kB proof, and 2.95 s verification. At 4K, SPEG-Poseidon is reported at roughly 165 s, compared with approximately 1250 s for VerITAS and 1540 s for VIMz; SPEG-Poseidon remains near 1 GiB RAM in the reported comparison.

These results concern proof performance for the specified JPEG-compression/authenticated-source task, not manipulation detection accuracy.

## 5. Limitations and future work
The authors explicitly identify future directions:
- Better sumcheck protocols for approximate computation to handle floating-point/arithmetic-circuit mismatch more cleanly.
- Further improvements to folding schemes and polynomial commitment schemes.
- Potential post-quantum security.

The threat model also makes important exclusions explicit:
- Compromise/extraction of the camera signing key is out of scope.
- A picture-of-a-picture attack is not addressed; the protocol authenticates what the camera captured, not the physical truth of the scene.
- It does not guarantee semantic preservation under aggressive lossy compression; it proves the declared compression operation was performed.

## 6. Critical assessment
SPEG is directly relevant to cryptographic provenance and transformation-aware authentication. It establishes an important distinction: an image can be authenticated as a valid derivative of a signed original without requiring byte identity. The verifier-side JPEG decoding optimization is central to its practicality.

However, SPEG authenticates a **specified transformation pipeline**, not arbitrary image edits. It does not identify or localize malicious object replacement, inpainting, or other unauthorized semantic modifications. It has no perceptual hash-based retrieval stage, no regional tamper map, and no blockchain/Merkle-trie provenance registry in the described design. The signer/source trust assumptions remain essential. Its results therefore complement, rather than replace, forensic manipulation localization.

## 7. Relevance to the dissertation topic
**High relevance to the cryptographic integrity/provenance layer.** This paper is a strong reference for proving that a compressed published image descends from a signed source. It also shows that transformation-aware cryptographic verification is an active area, so a proposed system should not claim novelty simply for combining image provenance with cryptographic proofs.

For the broader dissertation direction, SPEG could be treated as a model for authenticating allowed transformations, while a separate perceptual/forensic mechanism would be needed to identify suspicious localized edits or match an image to a registered reference.

## 8. Questions for cross-paper comparison
- Which transformations are formally proven, and which are merely tolerated by perceptual similarity?
- Does the system authenticate exact derivation from a trusted original, or only identify likely visual correspondence?
- Does it detect unauthorized edits, and can it localize them?
- What assumptions are made about capture hardware, signing keys, and enrollment?
- How do proof size, prover cost, verifier cost, and memory scale with image size and edit-chain length?

## 9. Overall assessment
SPEG provides a technically substantial solution to **C2PA-compatible, zero-knowledge verification of JPEG compression**. Its strongest contribution is efficient cryptographic assurance across a common lossy transmission step. It does not solve reference-based image retrieval or regional manipulation localization, so those remain distinct capabilities to evaluate across the remaining literature.
