# Literature Analysis — Paper 28

## Bibliographic details
**Title:** PROVES: Establishing Image Provenance using Semantic Signatures  
**Authors:** Mingyang Xie, Manav Kulshrestha, Shaojie Wang, Jinghan Yang, Ayan Chakrabarti, Ning Zhang, and Yevgeniy Vorobeychik  
**Venue:** IEEE/CVF Winter Conference on Applications of Computer Vision (WACV), 2022, pp. 543–552  
**DOI:** Not stated in the supplied paper.

## 1. Research objective
PROVES aims to preserve the provenance of selected semantic information in an image even when the image undergoes benign editing. It seeks to accept common transformations such as translation, scaling, cropping, and small rotations, while detecting malicious semantic changes such as face replacement, face swapping, removal, or changes to whether a scene is indoors or outdoors.

## 2. Proposed methodology and techniques
- A trusted image contributor device signs the captured image's raw pixel data using SHA-256 and ECDSA.
- A central image notary verifies the device signature and creates a semantic certificate, signed with the notary's private key.
- For face provenance, the certificate stores detected face bounding boxes and face-identity feature vectors. For scene context, it stores an indoor/outdoor classifier label.
- At verification, the notary detects faces in the submitted image, extracts their feature vectors, matches them to the signed identities, and estimates a global scale/translation transformation from corresponding face locations.
- The verifier checks whether each original face remains present and semantically consistent. It distinguishes faces cropped outside the transformed image boundary from faces that should still be present but appear removed or altered.
- Indoor/outdoor classification is repeated and compared with the signed label; uncertain predictions can produce a warning rather than a forced decision.
- A smartphone capture application, HTTPS notary service, and browser extension form the prototype architecture. The notary relies on a trusted-source public-key infrastructure and supports certificate revocation.

## 3. Datasets and experimental setup
For face recognition, the feature extractors are trained using CelebFaces with colour, brightness, and contrast augmentation. The full pipeline is evaluated on 754 Images of Groups (IoG) images containing 3,705 faces. The face detector is MTCNN; the feature extractors are Inception-ResNet (IRN) and Squeeze-and-Excitation Network (SEN), with cosine-similarity threshold 0.7. Benign tests include random scaling in [0.85, 1.15], translation up to 15% of image dimensions, rotation in [−5°, +5°], and photometric adjustments in [0.85, 1.15]. For indoor/outdoor classification, the authors train on Places365-Standard using its indoor/outdoor labels and use WideResNet18. Adversarial tests include black-box and white-box perturbations, face replacement/swap/removal scenarios, and proxy-model attacks.

## 4. Main findings and results
- On the IoG face pipeline, the reported false failure rates are 0.1% for IRN and 0.4–0.8% for SEN, depending on rotation condition. Most faces are verified, including partially cropped faces.
- Signing and verification typically take under 2.5 seconds for images with up to 10 faces.
- Face identity verification is relatively robust to the tested black-box adversarial attacks. The method remains vulnerable to white-box attacks; adversarial training improves this but increases the false-positive rate from 0.1% to 7% and also reduces robustness to some black-box attacks.
- The indoor/outdoor classifier is vulnerable to black-box and white-box adversarial examples when conventionally trained. Adversarial training improves separation between benign and adversarial modifications, but reduces accuracy on benign transformations.
- The authors emphasize that semantic provenance depends on the reliability and robustness of the chosen semantic feature extractors/classifiers.

## 5. Limitations and future work
The paper presents a framework instantiated for two semantic categories: face identities/relative positions and indoor-versus-outdoor scene classification. The authors state that other semantic categories and spatial relationships could be added. Its trust assumptions are substantial: the capture device/contributor and notary are trusted, and the attacker is assumed not to know the deployed semantic models or their training data in the main black-box threat model. The paper does not provide a decentralized ledger or blockchain registry; it uses a central notary and PKI. It also does not provide dense pixel-level manipulation masks. These last points are scope observations based on the described architecture.

## 6. Critical assessment
PROVES is a strong conceptual predecessor to reference-conditioned semantic integrity verification. Unlike global perceptual hashing, it binds signed semantic descriptors and spatial relationships to a trusted capture-time image, then checks whether those semantics survive later edits. Its treatment of benign cropping versus malicious removal is especially relevant. However, the certified semantics are limited to the chosen detectors/classifiers, and the central notary creates a trust and availability dependency. It is not a general pixel-level forensic localization system: its outputs concern face identities, face locations, cropped/failed faces, and scene class. Adversarial robustness is also not uniform across the two tasks.

## 7. Relevance to the dissertation topic
**High relevance to reference-conditioned image provenance and semantic tamper detection.** PROVES already combines cryptographic signatures with transformation-tolerant semantic verification and can flag altered or removed semantic entities. This means the dissertation should not claim novelty merely for combining cryptography with semantic features or for verifying image content after benign transformations. A potential distinction to investigate is dense, reference-conditioned regional integrity analysis across arbitrary image content, coupled with a decentralized, auditable commitment structure. That distinction remains provisional until the full 28-paper comparison is complete.

## 8. Questions for cross-paper comparison
1. Can PROVES-style semantic verification be extended from faces and scene labels to arbitrary regions or objects?
2. How can semantic consistency be combined with low-level forensic traces to detect subtle edits that preserve identity or scene class?
3. Can the central notary be replaced or supplemented with signed Merkle commitments or a decentralized provenance registry?
4. How should a system distinguish a legitimately cropped-out region from malicious removal or inpainting?
5. What happens when face/object detectors fail, semantic embeddings are adversarially manipulated, or edits are fully regenerated?
6. Can the verifier provide precise pixel-level localization and cryptographic evidence for the localized result?

## 9. Overall assessment
PROVES is a highly relevant provenance paper because it already authenticates semantic content against a signed reference while tolerating ordinary transformations. It narrows the potential gap: the defensible direction is not simply “cryptographic image provenance,” but potentially fine-grained regional integrity/localization, broader semantic coverage, stronger adversarial evaluation, and auditable decentralized evidence. This is a provisional observation, not a final novelty claim.
