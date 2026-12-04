# Screening & JBI SUMARI Workflow Guide

This document outlines the current dataset status, screening configuration, and workflow in **JBI SUMARI** for our scoping review on hand-tracking and musical interaction in Extended Reality (XR).

## 1. Current Dataset & PRISMA-ScR Status

*Final database searches executed and imported on **4 December 2026**.*

| Stage / Source | Count | Notes |
| :--- | :---: | :--- |
| **Scopus** | 341 | Single query (`TITLE-ABS-KEY`, English, Articles/Conf/Reviews/Chapters) |
| **IEEE Xplore** | 333 | 3 split queries (160 + 98 + 75) to comply with wildcard/term caps |
| **Web of Science** | 169 | Core Collection (`TI`/`AB`/`AK`, English, excluding Retracted) |
| **ACM Digital Library** | 46 | 2 split queries (34 + 12), converted from BibTeX to RIS via Zotero |
| **Total Imported Records** | **889** | 8 `.ris` files uploaded |
| **Duplicates Removed** | **367** | 347 automatic + 20 manually resolved |
| **Ready for Ti/Ab Screening** | **522** | **0** unresolved possible duplicates remaining |

## 2. Eligibility Criteria (PCC Framework)

Every record must satisfy **all three** pillars to pass Title & Abstract screening:

1. **Population / Context (XR):** Virtual Reality (VR), Augmented Reality (AR), Mixed Reality (MR), Extended Reality (XR), or spatial/immersive environments (e.g., HMDs, Oculus/Meta Quest, HoloLens, HTC Vive, CAVE).
2. **Concept 1 (Musical Interaction):** Musical instruments (e.g., piano, drums, percussion, orchestra), NIME/XRMI, composing, improvising, conducting, audio production, spatialisation, sound design/synthesis, or MIDI control.
3. **Concept 2 (Hand-Tracking / Sensing):** Optical/vision-based hand or finger tracking (e.g., Leap Motion, Ultraleap, MediaPipe, Kinect, RGB-D), markerless/freehand gestures, data/haptic gloves, or wearable hand/arm sensing (EMG/sEMG, IMU, flex sensors).

*Note: When in doubt at the Title & Abstract stage, **include** the record for Full-Text review.*

## 3. Standardised Exclusion Reasons (JBI SUMARI)

The following seven exclusion reasons are configured in JBI SUMARI (primarily for documenting Full-Text exclusions in the PRISMA 2020 flow diagram):

* **Duplicate study:** Any residual duplicate not caught during import/deduplication (e.g., extended journal version of an already included conference paper, or retraction notices).
* **Non-English publication:** Full text is not available in English.
* **Ineligible publication type:** Abstracts only, posters/demos without technical detail, editorials, theses, or retracted papers.
* **Not an eligible XR environment:** Standard 2D desktop/mobile applications or physical setups without an XR/immersive environment.
* **No qualifying hand tracking:** Uses standard handheld VR controllers, mouse/keyboard, or full-body/head tracking without dedicated hand or finger tracking/sensing.
* **No qualifying musical interaction:** Non-musical XR hand-tracking (e.g., general UI selection, sign language, gaming, or pure motor rehab where musical interaction is incidental).
* **Insufficient detail for charting:** Paper lacks enough methodological or technical detail on the XR setup, hand-tracking modality, or musical mapping to extract data.

## 4. How to Screen in JBI SUMARI

### Getting Started
1. Log in to [JBI SUMARI](https://app.jbisumari.org/) and open the project.
2. Navigate to the **Screening** tab and select **Title and Abstract** (522 unscreened records).
3. *Reviewer mode (TBC):* JBI SUMARI supports both single-reviewer screening and blinded dual-reviewer screening. If a second reviewer joins, decisions remain blinded until both have voted, and any disagreements automatically route to the **Conflicted** queue for resolution.

### Making Decisions
* **Include:** Clearly meets all three PCC pillars, or is ambiguous and requires Full-Text inspection.
* **Exclude:** Clearly fails at least one PCC pillar or meets one of the exclusion criteria above.

### Colour-Coded Keyword Highlighting
To speed up abstract scanning, single-word keywords are configured in the **Highlighted Keywords** panel:

* **Green (Hand-Tracking & Sensing):** `hand`, `finger`, `gesture`, `glove`, `tracking`, `pose`, `posture`, `myoelectric`, `tapping`, `wearable`, `Leap`, `Kinect`, `MediaPipe`, `EMG`, `IMU`
* **Blue (Musical Interaction):** `music`, `musical`, `piano`, `pianist`, `drum`, `drumkit`, `drumming`, `percussion`, `percussive`, `MIDI`, `orchestra`, `fingering`, `symphony`, `concert`, `NIME`, `XRMI`
* **Purple (XR Context):** `VR`, `AR`, `MR`, `XR`, `virtual`, `augmented`, `mixed`, `immersive`, `metaverse`, `HMD`, `Oculus`, `Quest`, `HoloLens`, `Vive`
* **Red (Hard Exclusions):** `exergaming`, `5G`, `autonomous`, `cloud`, `juggling`, `terrain`, `retracted`
* **Orange (Borderline — Check Carefully):** `rehabilitation`, `stroke`, `Parkinson`, `sclerosis`, `robotic` *(evaluate whether musical interaction is a genuine focus vs. incidental motor therapy)*

## 5. Screening Workflow & Next Steps

1. **Pilot Calibration (First 25 Records):** Screen the first 25 records to test the PCC criteria and keyword highlights, then review any borderline cases (especially VR piano rehabilitation papers) together before proceeding.
2. **Full Title & Abstract Screening:** Complete the remaining 497 records.
3. **Full-Text Screening:** Upload PDFs for all included records and assign one of the seven standardised exclusion reasons to any excluded full texts (automatically tracked for the PRISMA 2020 flow diagram).
4. **Citation Searching:** Perform backward and forward snowballing on the final included set to catch any edge-case studies missed by database queries.
