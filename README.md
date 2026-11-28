# Animal Core

### Engineering case study: a local short-video production workflow

**Status:** used for a verified personal production batch on macOS.  
**Publication format:** documentation only; implementation and processing rules are not included.

![Verified batch summary](assets/batch-summary.svg)

## Overview

Animal Core is a local workflow for turning long animal-video compilations into consistently formatted vertical releases. It combines Python orchestration, FFmpeg processing, pretrained audio-event inference and editorial review.

The project demonstrates evidence-based recovery of a media workflow after an incomplete operating-system migration, iterative acceptance testing, and delivery of verified media artifacts.

This project is independent of ContentFactory and ClipForge ShortDesk.

## Problem

The available migration artifacts included previous exports, logs and a brand sound, but the original processing implementation was missing. A replacement needed to preserve observable output behavior while addressing several practical issues:

- mixed source aspect ratios and previously embedded side panels;
- clip boundaries that could omit a separator or include an unrelated frame;
- preservation of animal sounds, speech and environmental audio;
- rejection of scenes suspected of containing background music;
- separation of intermediate renders from finished deliverables.

## Solution

The workflow was reconstructed from observable media behavior and operational records. It uses explicit edit plans rather than treating the whole process as autonomous content selection.

Candidate scenes are reviewed, accepted intervals are assembled with consistent branding, and finished exports pass technical checks before being copied to the delivery folder. Audio-event inference is a screening aid: it does not certify that a scene contains no music.

## Architecture

```mermaid
flowchart TD
    A["Local media and reference artifacts"] --> B["Candidate analysis"]
    B --> C["Editorial review"]
    C -->|Reject or revise| B
    C --> D["Approved edit plan"]
    D --> E["Media rendering"]
    E --> F["Technical validation"]
    F -->|Pass| G["Local delivery and record"]
    F -->|Investigate| C
```

The implementation is a set of local CLI scripts and file-based records. It is not a web application, distributed job system or social-media publishing service. Here, “delivery” means copying a completed file to a local output folder.

## Tech Stack

| Layer | Technologies used |
|---|---|
| Orchestration | Python, standard-library CLI and subprocess tools |
| Video and audio processing | FFmpeg, H.264, AAC, PCM intermediates |
| Encoding | libx264 for initial tests; Apple VideoToolbox for the new batch |
| Frame inspection | NumPy, Pillow, FFmpeg |
| Audio screening | PyTorch, Hugging Face Transformers, a pretrained AudioSet audio-event model |
| State and traceability | JSON edit plans, manifests, logs, SHA-256 |
| Verified environment | Intel Mac, macOS; separate Python runtime environments |

Source acquisition was performed with yt-dlp as a separate preparation step. No custom model training is claimed.

## Key Features

- Plan-driven assembly of multiple scenes into vertical video releases.
- Aspect-preserving layout with explicit crop and fit choices for mixed media.
- Original scene audio retained, with output loudness processing.
- Consistent visual separators and a dedicated brand sound effect.
- Audio-screening evidence required before rendering accepted scenes.
- Separate intermediate and delivery directories, with overwrite checks.
- Complete decoding of newly rendered releases before delivery.
- File-level integrity checks and an auditable output registry.
- Continuation based on completed-release records; incomplete renders require investigation rather than an assumed automatic recovery.

## Engineering Challenges

### Recovering behavior without the original implementation

Existing exports and logs served as behavioral references. The replacement reproduces the observed workflow; it is not presented as the recovered original source code or a byte-identical implementation.

### Separating framing from source padding

A portrait scene already placed inside a landscape compilation can become very small when fitted again into a portrait canvas. Acceptance feedback exposed this issue. Explicit active-image crops and appropriate layout modes were added for affected scenes.

### Preserving audio without overstating model reliability

Suspected music-containing scenes are excluded instead of silently muting the original audio. The classifier supports editorial decisions, but no independent music-detection accuracy has been established.

### Delivering complete artifacts

A render and a finished deliverable are treated separately. New files are decoded before delivery; temporary filenames and integrity records reduce the risk of presenting incomplete output as finished work. This is a single-machine workflow, not a claim of transactional or distributed fault tolerance.

## Testing and Evaluation

Evaluation combined real batch processing and acceptance feedback:

- Three initial releases were reviewed by the project owner.
- A missing separator and incorrect portrait framing were identified and corrected.
- New batch outputs underwent complete FFmpeg decoding before local delivery.
- Output format checks and SHA-256 comparisons covered the final 35-file set.
- The same 35 current files were checked against the recorded hashes again on **28 November 2026**.

**Scope of the evidence:** these are functional and artifact-integrity results for a specific batch. They are not an independent audio-classification benchmark, exhaustive visual review, automated-test-suite coverage, or a guarantee that every short musical passage is detected.

No labelled independent audio test set, precision/recall score, CI coverage report or measured end-to-end productivity improvement is claimed.

## Results

| Verified measure | Observed result |
|---|---:|
| Full input processed | Approximately 77 minutes |
| Final delivery set | 35 MP4 files |
| Composition of that set | 3 initial releases + 32 new batch releases |
| Scenes in the 32 new releases | 174 |
| Final format | 1080 × 1920, 29.97 fps, H.264/AAC |
| Final-set duration range | 36.2–51.7 seconds |
| Final-set median duration | 43.2 seconds |
| Final-set technical records and matching hashes | 35 / 35 |
| New batch releases with successful full-decode records | 32 / 32 |

The 35/35 result is an artifact-validation count for this batch, **not model accuracy**. These releases were produced during development and acceptance; they are not a held-out independent quality evaluation.

See [Results and evidence boundaries](docs/results.md).

## Demo

This documentation package includes:

- the high-level architecture diagram above;
- a [sanitized batch summary](assets/batch-summary.svg), authored from verified aggregate records;
- an [acceptance-feedback example](docs/acceptance.md);
- a [demo inventory](docs/demo.md) distinguishing prepared documentation from withheld media.

The summary graphic is documentation, not a screenshot of a graphical application. Original source clips, recognizable people, raw logs, model assets, detailed processing rules and production videos are not redistributed here. A rights-cleared video demonstration has not been included.

## Project Status

**Implemented and used locally:** edit-plan rendering, audio screening, mixed-aspect framing, brand separators, artifact validation and delivery records.

**Experimental / review-assisted:** candidate ranking, framing suggestions and screening decisions. Human/editorial intervention remains part of the workflow.

**Not established:** unattended operation on arbitrary media, independent classifier accuracy, complete Windows/Linux/Apple Silicon compatibility, server deployment, HTTP APIs, automatic social publishing, or production-service reliability metrics.

The core renderer uses project-relative paths, but some batch helpers remain tied to a specific local environment. Packaging and broader portability remain future work, not completed features.

### Role and development approach

This is an **AI-assisted personal engineering project**. The project owner defined the requirements and acceptance criteria, reviewed trial outputs, identified concrete defects, directed revisions and authorized the full batch. AI tooling generated and executed substantial parts of the implementation and diagnostics under that direction.

This case study does not imply that the owner wrote every module unaided or trained the audio model. The work demonstrates requirements ownership, iterative technical acceptance and practical local workflow operation.

### Publication boundaries

This is an intentionally documentation-only case study. No runnable implementation, proprietary selection logic, training data, weights, private configuration or original media is included. The repository is not intended to be installed or run as a software package.
