# asl-non-manual-marker-research


# ASL Non-Manual Marker Research

## 1. Overview

This research project investigates Non-Manual Markers (NMMs) in American Sign Language (ASL) using the American Sign Language Linguistic Research Project (ASLLRP) dataset.

The project aims to develop a reproducible research pipeline for continuous sign language analysis, linguistic annotation processing, multimodal feature extraction, and experimental evaluation of a proposed research model using real-world ASL data.

## 2. Problem Statement

American Sign Language relies on both manual and non-manual signals to communicate linguistic and grammatical information.

While manual signals involve hand movements and gestures, non-manual markers include facial expressions, eyebrow movements, head orientation, eye gaze, and body posture.

Sign language systems that fail to adequately incorporate these signals may lose important grammatical and contextual information.

This research investigates how real-world ASL data can be used to analyse, model, and evaluate these linguistic features.

## 3. Research Objectives

- Explore the complete ASLLRP continuous signing corpus.
- Analyse manual and non-manual linguistic markers.
- Extract linguistic and temporal annotations from XML files.
- Synchronise video frames with ground-truth annotations.
- Develop a reusable data preprocessing pipeline.
- Investigate multimodal feature representations.
- Implement the proposed research model.
- Evaluate model performance using real-world data.
- Conduct comparative analysis and document research findings.

## 4. Dataset

### Primary Dataset

American Sign Language Linguistic Research Project (ASLLRP)

https://dai.cs.rutgers.edu/dai/s/dai

### Dataset Acquisition Plan

| Component | Requirement |
|---|---|
| Primary Dataset | ASLLRP SignStream 3 Corpus |
| Collections in Download Cart | 123 |
| Expected ZIP Archives | 123 |
| Continuous Signing Videos | All available |
| XML Annotations | All available |
| SignStream Files | All available |
| Participants | All available |
| Grammatical Categories | All available |

The complete intended corpus will be acquired before experimental evaluation.

Collection coverage, utterance counts, participant counts, annotation counts, and dataset size will be verified after extraction.

### Dataset Components

- Continuous ASL signing videos
- Frontal and facial video recordings, where available
- SignStream annotations
- XML linguistic annotations
- Manual sign glosses
- Non-manual markers
- Grammatical constructions
- Temporal annotations
- Participant metadata
- English translations

## 5. Grammatical Categories

The dataset exploration will include:

| Category | Typical Non-Manual Marker |
|---|---|
| Yes/No Questions | Raised eyebrows |
| WH Questions | Furrowed eyebrows |
| Negation | Head shaking |
| Conditional Statements | Raised eyebrows |
| Topic and Focus | Eyebrow and head movements |
| Rhetorical Questions | Facial expressions |
| Role Shift | Body and head orientation |
| Relative Clauses | Context-dependent markers |

These associations are illustrative. Actual labels and temporal boundaries will be obtained from the dataset annotations.

## 6. Proposed System Architecture

The system follows a modular research architecture consisting of dataset acquisition, data engineering, feature processing, model execution, and experimental evaluation layers.

```mermaid
flowchart TD
    A[ASLLRP Dataset] --> B[Dataset Acquisition]

    B --> C[ZIP Extraction and Validation]

    C --> D[Video Processing]
    C --> E[XML Annotation Processing]

    D --> F[Frame Extraction]
    E --> G[Linguistic Label Extraction]

    F --> H[Temporal Synchronisation]
    G --> H

    H --> I[Exploratory Data Analysis]

    I --> J[Model Input Preparation]

    J --> K[Facial Features]
    J --> L[Head Movement Features]
    J --> M[Hand and Body Features]

    K --> N[Multimodal Representation]
    L --> N
    M --> N

    N --> O[Dataset Splitting]

    O --> P[Training Dataset]
    O --> Q[Validation Dataset]
    O --> R[Test Dataset]

    P --> S[Proposed Research Model]
    Q --> S

    S --> T[Model Predictions]
    R --> T

    T --> U[Ground Truth Comparison]

    U --> V[Performance Evaluation]
    U --> W[Error Analysis]
    U --> X[Baseline Comparison]

    V --> Y[Research Findings]
    W --> Y
    X --> Y

    Y --> Z[Final Research Report]
```

The architecture is preliminary. Feature extraction, training requirements, model inputs, and outputs will be adapted to the proposed research model.

## 7. System Design Components

### Layer 1: Dataset Acquisition

Responsible for downloading and organising all available ASLLRP collections.

Functions:

- Authenticated dataset downloading
- ZIP archive management
- Download progress tracking
- Missing collection identification
- File integrity verification

Output:

- Raw dataset archives
- Download logs
- Dataset inventory

### Layer 2: Data Engineering

Responsible for transforming raw dataset files into structured research data.

Functions:

- ZIP extraction
- XML parsing
- Video metadata extraction
- Annotation cleaning
- Missing data identification
- Participant identification
- Dataset validation

Output:

- Structured annotation tables
- Video metadata
- Dataset statistics
- Validated dataset manifest

### Layer 3: Temporal Synchronisation

Responsible for aligning linguistic annotations with their corresponding video segments.

Functions:

- Extract annotation start and end timestamps.
- Map timestamps to corresponding video frames.
- Associate utterances with grammatical labels.
- Identify overlapping non-manual markers.
- Preserve participant and collection information.

Output:

- Temporally aligned video segments
- Frame-level or segment-level annotations
- Ground-truth labels

### Layer 4: Feature Extraction

Responsible for generating visual feature representations where required by the proposed model.

Facial features:

- Eyebrow position
- Eye movements
- Mouth movements
- Facial landmarks

Head movement features:

- Head rotation
- Head tilt
- Head nodding
- Head shaking

Manual and body features:

- Hand landmarks
- Finger movements
- Shoulder orientation
- Upper-body posture

Proposed tools:

- MediaPipe
- OpenCV
- NumPy

Output:

- Numerical feature vectors
- Temporal feature sequences
- Multimodal model inputs

### Layer 5: Model Implementation

Responsible for implementing the proposed research architecture.

Functions:

- Model configuration
- Input representation
- Feature processing
- Temporal modelling, if required
- Training or inference
- Prediction generation
- Experiment logging

The exact model architecture will follow the confidential research methodology provided by the research supervisor.

### Layer 6: Experimental Evaluation

Responsible for evaluating the model using real-world ASL data.

Functions:

- Ground-truth comparison
- Performance measurement
- Baseline comparison
- Category-wise evaluation
- Error analysis
- Ablation studies, where applicable
- Computational performance analysis

Output:

- Evaluation metrics
- Experimental results
- Comparison tables
- Research visualisations

## 8. Data Processing Pipeline

```text
Raw ASLLRP Dataset
        |
        v
ZIP Extraction
        |
        v
Video Files + XML Annotations
        |
        v
Data Validation and Cleaning
        |
        v
Annotation Parsing
        |
        v
Video-Annotation Synchronisation
        |
        v
Feature Extraction
        |
        v
Structured Research Dataset
        |
        v
Proposed Research Model
        |
        v
Model Predictions
        |
        v
Ground Truth Comparison
        |
        v
Experimental Results
        |
        v
Final Research Findings
```

## 9. Expected Processed Dataset

The preprocessing pipeline will generate a structured representation of the original dataset.

Illustrative schema:

| Video ID | Signer ID | Marker | Category | Start Time | End Time |
|---|---|---|---|---:|---:|
| V001 | P01 | Eyebrow Raise | Yes/No Question | 0.5 | 2.8 |
| V002 | P02 | Head Shake | Negation | 1.2 | 3.5 |
| V003 | P03 | Brow Furrow | WH Question | 0.8 | 4.1 |
| V004 | P04 | Eyebrow Raise | Conditional | 1.0 | 3.2 |

The above records are illustrative examples, not actual dataset observations.

Expected file formats:

- CSV
- JSON
- NumPy arrays
- Parquet
- PyTorch tensors, if required

## 10. Dataset Splitting Strategy

A preliminary experimental allocation is:

| Dataset Split | Proposed Allocation |
|---|---:|
| Training | 70% |
| Validation | 15% |
| Testing | 15% |

Signer-independent evaluation will be preferred where feasible.

The splitting strategy will ensure:

- No overlapping video segments between splits.
- No unintended participant leakage.
- Reproducible experimental configurations.
- Appropriate grammatical category coverage.
- Preservation of the held-out test dataset.

All eligible collections will contribute to the overall experimental protocol.

Final split proportions will depend on participant availability and the research methodology. Cross-validation may be used to evaluate the complete corpus across multiple folds.

## 11. Evaluation Metrics

For a non-manual marker recognition experiment, potential metrics include:

| Metric | Purpose |
|---|---|
| Accuracy | Overall prediction correctness |
| Precision | Correct positive predictions |
| Recall | Detection of actual markers |
| Macro F1-Score | Performance across marker categories |
| Micro F1-Score | Overall classification performance |
| Temporal IoU | Temporal localisation accuracy |
| Confusion Matrix | Category-wise error analysis |
| Inference Time | Computational efficiency |

If the proposed model focuses on sign language generation rather than recognition, appropriate generation and linguistic evaluation metrics will be selected instead.

## 12. Final Research Output

The expected research deliverables include:

### 12.1 Dataset Analysis Report

- Total collections
- Total videos
- Total participants
- Total utterances
- Total annotations
- Grammatical category distribution
- Non-manual marker distribution
- Video duration analysis
- Dataset quality assessment

### 12.2 Processed Research Dataset

- Structured linguistic annotations
- Temporally aligned video segments
- Extracted visual features, where applicable
- Ground-truth labels
- Reproducible dataset splits
- Dataset metadata

### 12.3 Research Model

- Implemented model architecture
- Model configuration files
- Training or inference scripts
- Model checkpoints, where applicable
- Experimental configurations

### 12.4 Experimental Results

- Model performance metrics
- Category-wise performance
- Ground-truth comparisons
- Baseline comparison
- Ablation study results, where applicable
- Computational performance measurements
- Failure-case analysis

### 12.5 Research Visualisations

- Dataset distribution graphs
- Non-manual marker frequency charts
- Confusion matrices
- Precision and recall graphs
- Model performance comparisons
- Temporal annotation visualisations
- Training and validation curves, where applicable

### 12.6 Final Research Report

A comprehensive report documenting:

- Problem statement
- Literature review
- Dataset methodology
- System architecture
- Experimental methodology
- Model implementation
- Quantitative results
- Qualitative analysis
- Limitations
- Future research directions

The final report will provide empirical evidence regarding the effectiveness and limitations of the proposed model on real-world ASL data.

## 13. Proposed Technology Stack

| Technology | Purpose |
|---|---|
| Python | Research implementation |
| PyTorch | Model development |
| OpenCV | Video processing |
| MediaPipe | Visual feature extraction |
| NumPy | Numerical processing |
| Pandas | Dataset analysis |
| Scikit-learn | Experimental evaluation |
| Matplotlib | Research visualisations |
| ElementTree / lxml | XML annotation parsing |
| Jupyter Notebook | Exploratory analysis |
| Git | Research version control |

## 14. Repository Structure

```text
asl-non-manual-marker-research/
│
├── dataset/
│   ├── raw/
│   ├── extracted/
│   ├── processed/
│   ├── features/
│   └── splits/
│
├── scripts/
│   ├── download_dataset.py
│   ├── extract_dataset.py
│   └── validate_dataset.py
│
├── preprocessing/
│   ├── xml_parser.py
│   ├── video_processor.py
│   ├── temporal_alignment.py
│   └── feature_extractor.py
│
├── notebooks/
│   ├── dataset_exploration.ipynb
│   ├── annotation_analysis.ipynb
│   └── results_analysis.ipynb
│
├── models/
│   ├── architecture.py
│   ├── train.py
│   └── inference.py
│
├── evaluation/
│   ├── metrics.py
│   ├── evaluate.py
│   └── error_analysis.py
│
├── experiments/
│   ├── configs/
│   ├── baselines/
│   └── logs/
│
├── results/
│   ├── metrics/
│   ├── figures/
│   └── comparisons/
│
├── reports/
├── tests/
├── requirements.txt
├── .gitignore
└── README.md
```

The repository structure represents the proposed implementation plan. Files will be created progressively during research.

## 15. Research Roadmap

| Phase | Timeline | Expected Deliverable |
|---|---|---|
| Phase 1 | Week 1 | Complete dataset acquisition |
| Phase 2 | Week 1 | Dataset extraction and validation |
| Phase 3 | Week 2 | Exploratory data analysis |
| Phase 4 | Week 2 | Annotation processing |
| Phase 5 | Week 3 | Model input preparation |
| Phase 6 | Week 3-4 | Model implementation |
| Phase 7 | Week 4-5 | Experimental evaluation |
| Phase 8 | Week 5-6 | Comparative analysis |
| Phase 9 | Week 6 | Final research report |

The timeline is provisional and subject to research complexity, computational resources, and supervisor guidance.

## 16. Research Reproducibility

- Version-controlled implementation
- Fixed random seeds
- Documented hyperparameters
- Dataset integrity verification
- Reproducible dataset splitting
- Experiment configuration management
- Performance logging
- Dependency version management
- Documented experimental limitations

## 17. Research Progress

- [x] Initial literature review
- [x] Dataset exploration
- [x] Preliminary system design
- [ ] Complete dataset acquisition
- [ ] Dataset extraction
- [ ] Dataset validation
- [ ] Exploratory data analysis
- [ ] XML annotation parsing
- [ ] Temporal synchronisation
- [ ] Feature extraction
- [ ] Dataset splitting
- [ ] Model implementation
- [ ] Experimental evaluation
- [ ] Baseline comparison
- [ ] Error analysis
- [ ] Research visualisations
- [ ] Final research report

## 18. References

1. Towards AI-driven Sign Language Generation with Non-manual Markers, ACM CHI 2025.

   https://doi.org/10.1145/3706598.3713855

2. American Sign Language Linguistic Research Project (ASLLRP).

   https://dai.cs.rutgers.edu/dai/s/dai

## 19. Confidentiality

This repository is intended exclusively for academic research and authorised collaboration.

Unpublished manuscripts, confidential model architectures, restricted datasets, experimental results, and research materials must not be publicly distributed without prior permission.

Raw datasets and confidential documents must not be committed to the repository.

## 20. Project Status

Active Research

Current Phase: Dataset Acquisition and Preliminary Analysis

Research methodology and experimental architecture will be refined under supervisor guidance.
