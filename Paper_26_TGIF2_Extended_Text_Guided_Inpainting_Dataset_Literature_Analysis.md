# Paper 26 — Literature Analysis

## Bibliographic information
**Title:** TGIF2: Extended Text-Guided Inpainting Forgery Dataset and Benchmark  
**Authors:** Hannes Mareen, Dimitrios Karageorgiou, Paschalis Giakoumoglou, Peter Lambert, Symeon Papadopoulos, and Glenn Van Wallendael  
**Venue:** *Journal on Information Security*, 2026, article 13  
**DOI:** https://doi.org/10.1186/s13635-026-00235-9  
**Received:** 30 September 2025; accepted 24 March 2026  
**Source:** Supplied 20-page open-access article.

## 1. Research objective
The paper introduces TGIF2, an extension of the Text-Guided Inpainting Forgery (TGIF) dataset, to benchmark forensic detection and localization under newer generative inpainting methods. It focuses on a central distinction: **spliced inpainting**, where only the edited region is inserted into the original image, versus **fully regenerated (FR) inpainting**, where the entire image is regenerated even though the semantic change is localized. It also investigates whether forensic methods rely on semantic/object cues and how generative super-resolution affects forensic traces.

## 2. Proposed methodology and techniques
This is primarily a dataset and benchmark contribution rather than a new localization architecture.

TGIF2 extends TGIF with:
- Three FLUX.1 model variants: **FLUX.1 schnell, FLUX.1 dev, and FLUX.1 Fill dev**, alongside SD2, SDXL, and Adobe Firefly/Photoshop.
- Both semantic/object-centric masks and random non-semantic masks, designed to expose models that learn object-boundary shortcuts.
- Both spliced and fully regenerated image variants where supported by the inpainting pipeline.
- Evaluation of image-forgery-localization (IFL) systems that output pixel masks, and synthetic-image-detection (SID) systems that output image-level real/fake scores.
- Fine-tuning experiments for TruFor and MMFusion on fully regenerated images, including semantic-only, random-only, and combined training subsets.
- A generative super-resolution attack experiment to assess whether post-processing can weaken forensic traces.

The article distinguishes forensic localization from synthetic-image detection: a global SID score may indicate that an image is synthetic but does not identify the locally edited area.

## 3. Datasets and experimental setup
- **Source images:** 3,124 authentic images selected from MS-COCO val2017, with category controls and resolution filtering.
- **Inpainting models:** SD2, SDXL, Adobe Firefly/Photoshop, FLUX.1 schnell, FLUX.1 dev, and FLUX.1 Fill dev.
- **Masks:** semantic segmentation/object masks, bounding boxes, and randomly positioned non-semantic masks.
- **Dataset size:** 271,788 manipulated images across 19 subsets; 74,976 are already present in the original TGIF dataset. The split is approximately 80/10/10 for train/validation/test, with category overlap and image leakage controlled.
- **IFL benchmark:** PSCC-Net, SPAN, ImageForensicsOSN, MVSS-Net++, ManTra-Net, CAT-Net, TruFor, and MMFusion. Pixel-level F1 is reported at threshold 0.5; IoU is supplied in the appendix.
- **SID benchmark:** multiple detectors including CNNDetect, DIRE, FreqDetect, UnivFD, GramNet, NPR, RINE, DeFake, PatchCraft, SPAI, and others. AUC is used to avoid threshold-related F1 inflation.
- **Additional experiments:** fine-tuning of TruFor/MMFusion, generative quality analysis, and generative super-resolution.

**Visual evidence:** Figure 1 (page 2) contrasts spliced and fully regenerated edits, showing that pixels outside the semantic mask can change during full regeneration. Figure 3 (page 7) displays semantic and random masks. Tables 3–5 (pages 9–11) report localization results across spliced, fully regenerated, and fine-tuned settings.

## 4. Main findings and results
- On spliced edits, some established methods perform well. CAT-Net achieves an overall average F1 of **0.89**, TruFor **0.75**, and MMFusion **0.64** across the reported spliced subsets (Table 3).
- On fully regenerated edits, original IFL models perform poorly: overall average F1 is **0.14** for TruFor and **0.13** for MMFusion; CAT-Net is approximately **0.02** (Table 4). This reflects the loss of a clear forensic boundary when the entire image is regenerated.
- Fine-tuning improves fully regenerated localization substantially. With combined semantic and random-mask training, TruFor reaches overall average F1 **0.75**, and MMFusion **0.74** (Table 4).
- Fine-tuning on semantic masks alone creates a notable object/semantic bias. Figure 4 (page 12) shows a model locating a semantically salient tennis racket instead of the actual random background edit. Including random masks helps reduce this bias.
- In-domain performance is substantially better than out-of-domain performance when models are fine-tuned on individual generative-model subsets, demonstrating limited transfer between SD2, SDXL, and FLUX.1.
- Both localization and synthetic-image-detection methods degrade on FLUX.1 edits compared with older generators.
- Generative super-resolution weakens forensic traces and reduces the effectiveness of several forensic methods, particularly IFL systems. The paper concludes that common AI enhancement operations can undermine current forensic pipelines.

## 5. Limitations and future work
The paper's main contribution is a benchmark, so its limitations are primarily scope and coverage rather than limitations of a newly proposed detector.

**Limitations evident from the study:**
- TGIF2 is based on MS-COCO images and selected inpainting pipelines; it cannot represent every real-world camera, platform, image genre, or current/future generator.
- Fine-tuning results show strong dependence on the training generator and mask distribution; improved in-domain scores do not guarantee cross-generator robustness.
- Semantic-only training can produce object-level shortcut learning, while random masks are a useful but not exhaustive representation of non-semantic edits.
- The benchmark distinguishes spliced from fully regenerated edits, but neither category alone captures every possible manipulation workflow.
- The study shows generative super-resolution as a forensic-evasion risk; broader combinations of editing, enhancement, compression, and recapture remain open.

The article makes TGIF2 and its code publicly available through the authors' repository.

## 6. Critical assessment
TGIF2 is valuable because it exposes a major evaluation flaw in image-forensics research: a model can appear to localize edits by recognizing salient objects or their boundaries rather than detecting the actual manipulated pixels. Random non-semantic masks provide a useful control. The spliced-versus-fully-regenerated distinction is equally important; when the whole image is regenerated, the forensic traces outside the edited semantic region may also change, making the ground-truth semantic mask different from the footprint of pixel-level regeneration.

The benchmark demonstrates that strong results on traditional splicing do not imply success on fully regenerated inpainting. It also shows that fine-tuning can improve performance but may overfit to a generator or semantic mask style. Consequently, benchmark scores must be interpreted with careful attention to generator, mask type, and whether the edit is spliced or fully regenerated.

For the dissertation, TGIF2 does not propose perceptual hashing, reference retrieval, provenance records, or cryptographic commitments. Its contribution is the evidence and evaluation protocol needed to test whether a reference-conditioned integrity system remains reliable after contemporary generative editing and enhancement.

## 7. Relevance to the current research topic
**Very high relevance to evaluation of regional integrity verification; no direct provenance contribution.** TGIF2 provides an important benchmark direction for evaluating localized AI edits, especially FLUX.1 and non-semantic modifications. It reinforces that regional integrity verification must not rely only on semantic object masks or traditional splice boundaries.

A proposed system should consider at least: benign transformations, spliced edits, fully regenerated edits, random non-semantic edits, cross-generator transfer, and post-edit generative super-resolution. A cryptographically authenticated reference record and a perceptual retrieval stage would address different questions from the forensic localization methods benchmarked here.

## 8. Questions for cross-paper comparison
- How do reference-conditioned hashes or patch embeddings behave on TGIF2 spliced versus fully regenerated images?
- Can a system distinguish semantic edit regions from the wider pixel footprint introduced by full-image regeneration?
- How should random-mask performance be measured to avoid object-boundary shortcut learning?
- How robust are perceptual identity matches after FLUX.1 editing and generative super-resolution?
- Can regional integrity confidence be calibrated separately for spliced and fully regenerated cases?
- Which combinations of benign recompression, resizing, super-resolution, and localized editing should form a realistic evaluation protocol?
- How can cryptographic provenance evidence remain valid while forensic analysis reports that the visual content has changed?

## 9. Overall assessment
TGIF2 is a highly relevant benchmark paper for the dissertation's manipulation-localization and evaluation dimensions. It shows that current localization systems handle spliced edits much better than fully regenerated edits, that fine-tuning can introduce semantic bias, and that FLUX.1 and generative super-resolution challenge current forensic methods. It does not provide a provenance or perceptual-hashing solution, but it should inform the eventual experimental design and prevent overclaiming robustness from older manipulation datasets alone.
