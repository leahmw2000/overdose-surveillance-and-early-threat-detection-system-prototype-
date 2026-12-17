
# Overdose Surveillance & Early Threat Detection System Prototype

**M.S. in Data Science Capstone | University of Texas at Arlington | Fall 2026**

[Complete Team Repository](https://github.com/mvinai/overdose-surveillance-capstone) | [My Pipeline Implementation](https://github.com/mvinai/overdose-surveillance-capstone/tree/main/leah_historical)

## Project Overview

A proof-of-concept surveillance system designed to detect emerging overdose threats, monitor substance activity, forecast overdose trends, and generate qualified alerts as information becomes available.

The project addresses a significant public health challenge: detecting emerging threats despite delays in toxicology results, incomplete initial reports, and evolving event information. Rather than relying exclusively on finalized records, the system explores how preliminary evidence can support earlier threat detection while balancing detection accuracy and false alert burden.

## My Contributions

I developed the historical data surveillance and modeling pipeline, including:

- Historical data acquisition, cleaning, preprocessing, and integration of medical examiner datasets from three jurisdictions.
- Data quality assessment, missing-value handling, demographic harmonization, substance normalization, and duplicate resolution.
- Feature engineering, event-level schema development, data validation, and chronological dataset partitioning.
- Simulated reporting streams representing progressive evidence availability.
- Open-vocabulary substance extraction using rule-based methods and BioBERT.
- Event linkage, deduplication, versioning, and incremental data updates.
- Statistical modeling, machine learning, and deep learning for threat detection.
- Multi-horizon time-series forecasting.
- Geographic hotspot detection using simulated locations.
- Alert qualification and evaluation of detection accuracy and false alert burden across retrospective and simulated reporting clocks.

## Data Sources

Historical fatal overdose records were obtained from medical examiner datasets representing:

- Allegheny County, Pennsylvania
- State of Connecticut
- San Diego County, California

The datasets were cleaned, standardized, and integrated into a common event-level schema.

Finalized historical records supported model development and retrospective evaluation, while a separately generated reporting stream supported operational replay and investigation of reporting delays.

Geographic assignments and reporting lifecycles were simulated for methodological evaluation. Private event-level research data are not included in the public repository.

## Historical Surveillance Pipeline Architecture

```mermaid
flowchart TD
    A[Historical Medical Examiner Records] --> B[Data Cleaning, Preprocessing and Integration]
    B --> C[Standardized Historical Dataset]

    C --> D[Finalized Event Records]
    C --> E[Simulated Reporting Stream]

    subgraph HIST[Retrospective Pipeline]
        D --> F[Substance Extraction and Normalization]
        F --> G[Feature Engineering]
        G --> H[Historical Analytical Views]
        H --> I[Eight Analytical Objectives]
        I --> J[Model Comparison and Threshold Calibration]
        J --> K[Final Model Selection]
        K --> L[Independent Holdout Evaluation]
    end

    subgraph OPER[Operational Pipeline]
        E --> M[Substance Extraction and Normalization]
        M --> N[Event Linkage and Versioning]
        N --> O[Feature Engineering and Incremental Updates]
        O --> P[Receipt-Time Analytical Views]
        P --> Q[Eight Analytical Objectives]
        Q --> R[Development Operational Evaluation]
        Q --> S[Alert Reassessment and Revision History]
        O --> T[Fixed-Lag Analytical Views]
        T --> U[Reporting Delay Evaluation]
    end
```

## Analytical Objectives

| Objective | Purpose |
|---|---|
| Overall overdose activity | Identify abnormal increases in overdose events |
| Individual substance monitoring | Detect unusual changes in specific substances |
| Emerging and re-emerging substances | Identify abnormal increases in historically rare or inactive substances |
| Unidentified substances | Monitor explicitly unidentified or undetermined substances |
| Polysubstance patterns | Identify changes involving multiple substances |
| Multi-horizon forecasting | Forecast overdose activity across 1- to 30-day horizons |
| Geographic hotspots | Identify abnormal spatial and temporal activity |
| Alert generation | Qualify detection signals into actionable research alerts |

## Key System Capabilities

### Open-Vocabulary Substance Recognition

The substance extraction pipeline combines dictionary-based methods, morphological rules, normalization, and biomedical named entity recognition.

Unlike a closed-vocabulary approach, the pipeline preserves previously unseen substance names so they can be monitored from their first appearance.

The system distinguishes between:

- Previously unseen named substances
- Emerging or re-emerging substance threats
- Explicitly unidentified substances

### Dynamic Event Processing

The prototype accounts for the evolving nature of overdose reporting by processing preliminary reports, toxicology results, corrections, and duplicate reports.

An event linkage and versioning framework maintains evidence history and incrementally updates affected analytical series as new information becomes available.

Changes to previously evaluated events can raise, revise, or withdraw detection signals.

### Dual-Clock Evaluation

The pipeline distinguishes between two analytical perspectives:

- **Event-time retrospective analysis:** Evaluates models using finalized historical records.
- **Receipt-time operational replay:** Evaluates surveillance behavior using information available at each simulated reporting time.

This approach supports investigation of the trade-offs between information completeness, detection timeliness, detection accuracy, and false alert burden.

### Alert Qualification

Individual detection signals are evaluated using a combined alert qualification framework designed to reduce isolated false alarms while preserving sensitivity to emerging threats.

**Historical Surge Definition:**

- At least 2 standard deviations above the 14-day rolling mean.
- At least 5 daily overdose events.

**Alert Qualification:**

- At least 2 detectors across at least 2 signal days; or
- At least 4 signal days.

## Modeling and Evaluation

The pipeline applies objective-specific statistical, machine learning, deep learning, forecasting, and spatiotemporal methods.

### Methods

- Exponentially Weighted Moving Average (EWMA)
- Cumulative Sum (CUSUM)
- Negative Binomial models
- Logistic Regression
- Isolation Forest
- Autoencoders
- ARIMA
- Holt-Winters
- Dynamic Generalized Linear Models
- Space-Time Scan Statistics
- BioBERT Named Entity Recognition
- Pareto-based model selection

### Evaluation Framework

| Dataset | Period | Purpose |
|---|---|---|
| Training | Through December 2021 | Model development |
| Validation | January 2022 – December 2023 | Model selection and threshold calibration |
| Holdout | January 2024 onward | Frozen model and threshold evaluation |

Detection models were evaluated using precision, recall, F1, PR-AUC, false alert frequency, and detection delay.

Forecasting models were evaluated using MAE, RMSE, signed bias, and WAPE.

Model selection considered the trade-offs between detection performance, timeliness, and false alert burden.

## Evaluation Results

### Combined Alert Qualification

The combined alert qualification rule produced the following results on the frozen historical holdout using injected threat scenarios:

| Metric | Result |
|---|---:|
| Precision | 39.39% |
| Recall | 52.78% |
| F1 Score | 0.4509 |
| False alerts per 30 days | 0.4642 |
| Mean lead time before threat peak | 5.43 days |

### Substance Extraction

| Metric | Hybrid Extraction |
|---|---:|
| Precision | 87.31% |
| Recall | 89.14% |
| F1 Score | 88.22% |
| Previously unseen substance name recall | 41.51% |

These extraction results represent validation performance.

### Event Linkage and Lifecycle Processing

| Metric | Result |
|---|---:|
| Correct simulated second-source event linkage | 98.43% |
| Events with multiple report versions | 99.94% |
| Events with subsequent substance-list changes | 73.92% |
| Events with subsequent polysubstance-status changes | 43.94% |

Incrementally maintained analytical counts matched full recomputation, supporting the consistency of the event-update framework.

### Multi-Horizon Forecasting

| Forecast Horizon | Holdout WAPE |
|---|---:|
| 1 day | 41.33% |
| 30 days | 13.27% |

These forecasting horizons represent different aggregation periods and should not be interpreted as directly equivalent prediction tasks.

## Technologies

| Category | Technologies and Methods |
|---|---|
| Programming | Python |
| Data Processing | pandas, NumPy |
| Scientific Computing | SciPy |
| Machine Learning | scikit-learn |
| Deep Learning | PyTorch, Transformers, Autoencoders |
| Natural Language Processing | BioBERT, rule-based extraction |
| Statistical Modeling | EWMA, CUSUM, Negative Binomial |
| Time-Series Forecasting | ARIMA, Holt-Winters, DGLM |
| Model Selection | Multi-objective evaluation, Pareto analysis |
| Spatial Analysis | Space-time scan statistics |

## Limitations

- Independently verified overdose threat labels were unavailable, requiring evaluation using injected threat scenarios.
- Historical research data contain fatal overdose events only.
- Reporting lifecycles and geographic assignments were simulated.
- Previously unseen substance name extraction remains an area for improvement.
- Model generalization from validation to holdout varied across objectives.
- Retrospective alert performance does not establish equivalent real-world operational performance.

## Project Status and Future Development

The system was completed as a graduate capstone research prototype.

Potential areas for continued development include:

- Expanded data-source integration
- Improved novel-substance recognition
- Further model and threshold optimization
- Ensemble detection methods
- Integration of historical and synthetic detector alert streams with the investigation agent
- Prospective evaluation using independently verified threat events
- Operational deployment and scalability testing

## Project Team

| Contributor | Responsibilities |
|---|---|
| **Leah Dotson** | Historical data preparation, surveillance pipeline, statistical and machine learning modeling, forecasting, event processing, evaluation, and alert qualification |
| **Vinai Modem** | Synthetic data generation, detector development, and benchmarking |
| **Alex J. Thomas** | AI investigation agent, backend, and dashboard |

## Project Resources

- [Complete Collaborative Repository](https://github.com/mvinai/overdose-surveillance-capstone)
- [Historical Surveillance and Modeling Pipeline](https://github.com/mvinai/overdose-surveillance-capstone/tree/main/leah_historical)
- [Shared System Architecture](https://github.com/mvinai/overdose-surveillance-capstone/blob/main/docs/ARCHITECTURE.md)
The complete collaborative codebase is available in the [original team repository](https://github.com/mvinai/overdose-surveillance-capstone).
