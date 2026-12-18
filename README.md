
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
- Evaluation of detection accuracy and false alert burden across retrospective and simulated reporting clocks.
- Development of dashboard-ready analytical outputs.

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
| Overall overdose activity | Identify abnormal patterns in overdose events |
| Individual substance monitoring | Detect unusual changes in substance-specific activity |
| Emerging and re-emerging substances | Identify abnormal increases in historically rare or inactive substances |
| Unidentified substances | Monitor explicitly unidentified or unknown substances |
| Polysubstance patterns | Identify changes involving substance combinations, relationships, and activity |
| Multi-horizon forecasting | Forecast overdose activity across 1-, 7-, 14-, and 30-day horizons |
| Geographic hotspots | Detect abnormal spatiotemporal patterns and identify potential hotspots |
| Alert generation | Qualify detection signals and assess threat severity, confidence, and evidence status |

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

Changes to previously evaluated events can raise, revise, or withdraw detection signals while preserving historical event versions and previous analytical assessments.

Incremental processing avoids unnecessary full-dataset recomputation when individual events are updated.

### Dual-Clock Evaluation

The pipeline distinguishes between two analytical perspectives:

- **Event-time retrospective analysis:** Evaluates models using finalized historical records.
- **Receipt-time operational replay:** Evaluates surveillance behavior using information available at each simulated reporting time.

Separate fixed-lag analytical views support benchmarking of reporting delays and information completeness, including comparisons of preliminary and more mature evidence. These benchmarking views are independent of the 1-, 7-, 14-, and 30-day forecasting horizons and do not impose waiting periods on operational threat detection.

Operational receipt-time replay processes incoming reports and subsequent updates as information becomes available. The pipeline is designed to support all eight analytical objectives without requiring finalized toxicology results or a predetermined reporting delay.

This approach supports investigation of the trade-offs between information completeness, detection timeliness, detection accuracy, and false alert burden.

### Alert Qualification and Threat Assessment

Individual detection signals are evaluated using a combined alert qualification framework designed to reduce isolated false alarms while preserving sensitivity to emerging threats.

**Historical Surge Definition:**

- At least 2 standard deviations above the 14-day rolling mean.
- At least 5 daily overdose events.
- The current day is excluded from the rolling baseline.

**Alert Qualification - Rule D:**

- At least 2 detectors across at least 2 signal days; or
- At least 4 signal days.

Qualified alerts incorporate:

- Threat severity assessments.
- Confidence classifications.
- Evidence status: suspected, presumptive, or confirmed.
- Alert history and subsequent revisions.

Severity boundaries are derived from training-period information. Confidence scores are not calibrated real-world threat probabilities.

## Modeling and Evaluation

The pipeline applies objective-specific statistical, machine learning, deep learning, forecasting, and spatiotemporal methods.

### Candidate Model and Method Pools

| Category | Methods |
|---|---|
| Statistical Detection | EWMA, CUSUM, Poisson, Negative Binomial |
| Machine Learning | Logistic Regression, Isolation Forest, XGBoost, CatBoost |
| Deep Learning | Autoencoders, Deep Sets, Graph Convolutional Networks, Temporal Fusion Transformers |
| Natural Language Processing | Dictionary-based extraction, morphological rules, BioBERT |
| Clustering | DBSCAN, HDBSCAN, Hierarchical Clustering |
| Association Rule Mining | Apriori, FP-Growth |
| Change Point Detection | PELT, Bayesian Online Change Point Detection (BOCPD) |
| Probabilistic Modeling | Poisson Hidden Markov Models |
| Time-Series Forecasting | ARIMA, SARIMA, SARIMAX, Holt-Winters, DGLM, GAS, BSTS, Hawkes Processes, Negative Binomial GLM |
| Spatiotemporal Analysis | Spatial Scan, Prospective Space-Time Scan, ST-DBSCAN |
| Model Selection | Multi-objective evaluation, Pareto analysis |

These represent the documented candidate method pools, rather than only the models selected for the final pipeline.

### Selected Models and Methods

| Analytical Objective | Selected Model or Method |
|---|---|
| Overall overdose activity | Autoencoder |
| Individual substance monitoring | CUSUM |
| Emerging and re-emerging substances | Logistic Regression |
| Unidentified substances | EWMA |
| Polysubstance monitoring | CUSUM |
| Multi-horizon forecasting | Holt-Winters, DGLM, ARIMA |
| Geographic hotspots | Prospective Space-Time Scan |
| Alert generation | Combined qualification rule (Rule D) |

Different models were selected for different analytical objectives rather than applying a single modeling approach to every surveillance task.

### Evaluation Framework

| Dataset | Period | Purpose |
|---|---|---|
| Training | Through December 2021 | Model development |
| Validation | January 2022 – December 2023 | Model selection and threshold calibration |
| Holdout | January 2024 onward | Frozen model and threshold evaluation |

Detection models were evaluated using precision, recall, F1, PR-AUC, episode recall, false alert frequency, and detection delay.

Forecasting models were evaluated using MAE, RMSE, signed bias, and WAPE.

Detection and geographic model selection considered Pareto trade-offs between F1, detection delay, and false alert burden. Forecasting models were selected using validation MAE independently for each horizon.

Models and thresholds were frozen before independent retrospective holdout evaluation.

### Data Integrity and Reproducibility

- Chronological training, validation, and holdout partitioning.
- Training-restricted model fitting and reference vocabulary construction.
- Temporal restrictions on spelling-normalization rules to mitigate data leakage.
- Independent threshold-calibration and evaluation scenarios.
- Reproducible simulated reporting using event-specific random seeds.
- Separate retrospective and receipt-time analytical data stores.
- Preservation of source provenance and event evidence history.
- Validation of incremental analytical calculations against full recomputation.

## Evaluation Results

### Combined Alert Qualification

The combined alert qualification rule produced the following results on the frozen historical holdout using injected threat scenarios:

| Metric | Result |
|---|---:|
| Precision | 39.39% |
| Recall | 52.78% |
| F1 Score | 0.4509 |
| False alerts per 30 days | 0.4642 |
| Mean detection delay | 4.75 days |
| Mean lead time before threat peak | 5.43 days |

### Substance Extraction

| Metric | Hybrid Extraction |
|---|---:|
| Precision | 87.31% |
| Recall | 89.14% |
| F1 Score | 88.22% |
| Previously unseen substance name recall | 41.51% |

These extraction results represent validation performance.

The hybrid configuration achieved the highest overall recall among the evaluated extraction configurations, while standalone BioBERT chemical named entity recognition achieved the highest F1 score of 93.56%.

### Event Linkage and Lifecycle Processing

| Metric | Result |
|---|---:|
| Correct simulated second-source event linkage | 98.43% |
| Events with multiple report versions | 99.94% |
| Events with subsequent substance-list changes | 73.92% |
| Events with subsequent polysubstance-status changes | 43.94% |

Incrementally maintained analytical counts matched full recomputation, supporting the consistency of the event-update framework.

Approximately 67.6% of changed analytical outputs involved periods evaluated at least two days earlier, demonstrating the importance of reassessing historical observations as information evolves.

### Reporting Delay Evaluation

| Simulated Reporting Lag | Reference Episodes Detected | Mean Days Gained Relative to Reference |
|---|---:|---:|
| 1 day | 64.4% | 28.33 |
| 7 days | 78.4% | 22.36 |
| 30 days | 100% (reference) | 0 |

These results use the 30-day reporting view as the reference and demonstrate the potential value of preliminary information under simulated reporting conditions. 

### Multi-Horizon Forecasting

| Forecast Horizon | Selected Model | Holdout WAPE |
|---|---|---:|
| 1 day | Holt-Winters | 41.33% |
| 7 days | DGLM | 18.23% |
| 14 days | ARIMA | 14.94% |
| 30 days | ARIMA | 13.27% |

Forecasts target cumulative future event counts over different time horizons. Lower WAPE at longer horizons does not establish better daily prediction accuracy.

All four selected models exhibited positive holdout bias, indicating a tendency toward overforecasting.

### Development Operational Evaluation

Operational receipt-time replay was conducted separately from retrospective evaluation using 180-day training and validation periods.

During validation replay, the shared-library EWMA, Negative Binomial, and CUSUM detectors each achieved precision of 9.09%, recall of 16.67%, and F1 of 0.1176 against the historical surge reference.

These results demonstrate the challenges of transferring retrospective surveillance performance to incomplete, evolving reporting conditions. 

## Technologies

| Category | Technologies and Methods |
|---|---|
| Programming | Python |
| Development Environment | Jupyter Notebook, Google Colab |
| Data Processing | pandas, NumPy |
| Scientific Computing | SciPy |
| Machine Learning | scikit-learn, XGBoost, CatBoost |
| Deep Learning | PyTorch, Transformers, Autoencoders |
| Natural Language Processing | BioBERT, rule-based extraction |
| Statistical Modeling | EWMA, CUSUM, Negative Binomial, Poisson |
| Time-Series Forecasting | ARIMA, Holt-Winters, DGLM, Temporal Fusion Transformers |
| Model Selection | Multi-objective evaluation, Pareto analysis |
| Spatial Analysis | Spatial and space-time scan statistics |

## Limitations

- Independently verified overdose threat labels were unavailable, requiring evaluation using injected threat scenarios.
- Historical research data contain fatal overdose events only.
- Reporting lifecycles, geographic assignments, and certain event times were simulated.
- Previously unseen substance name extraction remains an area for improvement.
- Manually constructed normalization rules were initially developed with full-data visibility, despite subsequent temporal leakage controls.
- Merging multiple jurisdictions can introduce differences in historical activity levels.
- Model generalization from validation to holdout varied across objectives.
- Complete operational candidate comparison and operational holdout evaluation remain outstanding.
- Live reporting feeds, production deployment, and independent public health validation remain outside the current prototype scope.

## Project Status and Future Development

The system was completed as a graduate capstone research prototype.

Potential areas for continued development include:

- Expanded data-source integration, including fatal and nonfatal overdose events.
- Improved novel-substance recognition.
- Further model and threshold optimization.
- Ensemble detection methods.
- Enhanced operational replay and independent operational evaluation.
- Integration of historical and synthetic detector alert streams with the investigation agent.
- Prospective evaluation using independently verified threat events.
- Operational deployment and scalability testing.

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
