# Paper 23 — Literature Analysis

## Bibliographic information
**Title:** Decentralized Self-Verifiable Cryptographic Image Provenance in Social Internet of Things  
**Authors:** Junaid Akram, Awais Akram, and Ali Anaissi  
**Venue:** *Future Internet*, 18 (2026), article 402  
**Published:** 30 July 2026  
**DOI:** https://doi.org/10.3390/fi18080402  
**Source:** Supplied 72-page article.

## 1. Research objective
The paper proposes a decentralized, self-verifiable image object for Social Internet of Things (SIoT) settings involving cameras, drones, vehicles, and edge devices. The objective is to let an intermittently connected verifier establish image-byte integrity, publisher authenticity, provenance integrity, and publication authorization without contacting a central verifier, registry, ledger, or certificate authority at verification time.

The authors carefully distinguish cryptographic provenance from truthfulness of the depicted scene: a valid signature establishes who signed the image and that it has not changed since signing, not that the scene was genuine.

## 2. Proposed methodology and techniques
The system uses:
- **Decentralized Identifiers (DIDs):** a DID is derived from a public-key thumbprint, allowing the verifier to check the key binding without a registry lookup. A verifier is provisioned with one root DID as its trust anchor.
- **Signed image attestation:** a JWS signed using Ed25519 binds the image name, SHA-256 hash of the image bytes, and structured provenance fields in one payload.
- **Embedded authorization chain:** DID documents and proofs travel with the image object. Owner, controller, and producer roles support delegation and scoped publication permissions. Prefix caveats and scope-narrowing checks prevent a delegated controller or producer from publishing outside its authorized namespace.
- **Temporal protections:** separate mechanisms address freshness and same-name temporal replay; signed status lists provide revocation with a bounded-staleness guarantee; monotone epochs resist rollback after key rotation.
- **Optional transparency and privacy designs:** transparency logs can help expose issuer equivocation. A pseudonymous/selective-disclosure mode is proposed, but is design-only rather than implemented.
- **Formal analysis:** security reductions are given for the base guarantees, and temporal properties are encoded as inductive invariants and checked with Z3.

A critical distinction in the paper is that it does **not** propose a consensus protocol or blockchain. “Decentralized” refers to removing a shared trusted party from the verification path, not achieving global agreement through a ledger.

## 3. Datasets and experimental setup
The implementation is in Python 3 using Ed25519, SHA-256, canonical JSON serialization, JWS, and Z3 for formal analysis.

The empirical evaluation uses a synthetic corpus of **200 images** with SIoT-like properties:
- Resolutions from 640×480 to 3840×2160.
- JPEG quality from 72 to 90.
- File sizes from about 87 KB to 5 MB, averaging around 1.2 MB.
- Each image is evaluated in 11 conditions: a genuine control plus pixel changes (crop, resize, brightness, small patch), benign recompression, metadata changes (timestamp/publisher), wrong namespace, name-substitution replay, and unauthorized publisher.
- Total: **2,200 verification trials**.

The paper explicitly states that this is a conformance/cost evaluation rather than a visual-forensics benchmark. Since its verifier hashes raw bytes and metadata, it does not train on image content or assess manipulation localization.

## 4. Main findings and results
- The base verifier made the expected decision in all **2,200 trials**: genuine objects were accepted and each tested attack condition rejected. The authors describe this as implementation-conformance evidence, not an independent proof of security.
- Typical cryptographic verification is reported in the abstract as under **2 ms**, with about **1.6 KB** of metadata for the most deeply delegated scenario.
- DID header sizes are **637 bytes** for owner publication, **1,140 bytes** for an authorized producer, and **1,614 bytes** for a delegated producer (Table 13, p. 54).
- The paper separately computes a 64-bit pHash as a diagnostic. It is **not used by the verifier**. For example, benign recompression has mean pHash distance 4.88 and 91.5% of cases fall within the selected tolerance of 10 bits; resize has mean distance 4.74. SHA-256 nevertheless rejects these byte-changed images.
- The formal proofs cover the base guarantees (integrity, authenticity, provenance integrity, authorization, and name-bound replay prevention). Freshness and bounded-staleness revocation/rollback are proven but not runtime-measured. The pseudonymous mode is design-only.

The distinction between strict byte-level integrity and perceptual similarity is especially important: the paper explicitly demonstrates that the two answer different questions.

## 5. Limitations and future work
**Limitations stated by the authors:**
- The synthetic corpus does not represent real capture pipelines, edge transcoding, or deployment-scale device churn.
- The base scheme does not prevent an old, unchanged object from being replayed under its own name in a later context; the additional freshness layer is needed and is not measured.
- Offline revocation is necessarily conditional on the verifier's status-list freshness; there is a residual revocation window bounded by the chosen staleness parameter.
- The verifier must be provisioned with a trusted root DID. Owner-key compromise may require namespace migration and redistribution of the anchor.
- The signature proves the producer and post-signing integrity, not the truth of the captured scene.
- The freshness, revocation, and transparency layers are proven but not implemented/measured in the evaluation; pseudonymous/selective disclosure is design-only.
- The comparison with certificate chains, ledgers, and media-provenance manifests is analytical/cost-model based, not a head-to-head implementation benchmark.

**Future work stated by the authors:** real capture/relay pipeline studies, constrained-device and fleet-scale evaluation, measured key-rotation and revocation synchronization, comparisons with certificate-based and C2PA-style systems, trusted sensing to bind capture itself, and quantitative privacy/linkability studies.

## 6. Critical assessment
This is a highly relevant cryptographic-provenance paper and overlaps substantially with the provenance and integrity part of the dissertation. It already binds image bytes, a stable image name, source identity, and provenance in a signed record; it also treats delegation, freshness, revocation, rollback, and privacy more carefully than a simple hash-on-chain design.

However, its integrity model is deliberately exact-byte integrity. A JPEG recompression, resize, or other benign byte-level transformation invalidates the SHA-256 commitment, even when the visual content remains effectively unchanged. The pHash experiment is diagnostic only and does not restore tolerant verification or influence the acceptance decision.

The system does not retrieve a registered reference by perceptual similarity, compare regional descriptors, or localize edited areas. It also does not use a Merkle trie or blockchain. It is therefore a strong baseline for the cryptographic registration/attestation layer, but not a solution to transformation-tolerant, reference-conditioned regional integrity analysis.

A further caution is that the paper's all-correct 2,200-trial result is a conformance check on a synthetic test corpus; it should not be interpreted as a general image-manipulation detection accuracy result.

## 7. Relevance to the current research topic
**Very high relevance to cryptographic provenance; partial relevance to perceptual integrity.** The paper provides a sophisticated alternative to blockchain-based provenance: a self-verifying object whose authorization chain and signatures travel with it. It makes clear that a provenance layer must address more than a signed image hash, including freshness, key lifecycle, delegation, and revocation.

For the dissertation, the clearest technical distinction to examine is the separation between:
1. cryptographic proof of the registered original bytes and its publisher;
2. perceptual retrieval of that reference after benign transformations; and
3. regional comparison/localization of modifications.

This article addresses the first category strongly, but does not implement the second or third. Its pHash diagnostic also illustrates why perceptual tolerance cannot simply be assumed to follow from cryptographic integrity.

## 8. Questions for cross-paper comparison
- Which prior works provide both signed provenance and transformation-tolerant matching, rather than measuring pHash only as a diagnostic?
- Can a signed registration record commit to regional hashes or embeddings while allowing tolerant matching of transformed query images?
- How should the system report an image that is perceptually close to a registered reference but fails exact-byte verification?
- Can a Merkle commitment authenticate a set of regional descriptors without requiring a blockchain or online ledger?
- How do freshness, revocation, and key rotation affect a long-lived reference-image registry?
- How should the system distinguish a validly signed but staged/fabricated capture from a post-capture alteration?
- What empirical evaluation is needed beyond synthetic byte-level attack trials?

## 9. Overall assessment
A major cryptographic-provenance reference. Its strongest contribution is a formally analyzed, offline-verifiable image object with scoped authorization and carefully separated freshness, revocation, and rollback guarantees. It does not offer perceptual matching or regional tamper localization, and its perceptual hash is not part of verification. The paper reinforces that the dissertation's potential contribution must lie in a clearly specified bridge between cryptographic reference authentication and transformation-tolerant regional forensic analysis—not merely in signing image hashes.
