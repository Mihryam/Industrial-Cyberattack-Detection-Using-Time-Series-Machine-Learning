# Industrial Cyberattack Detection Using Time-Series Machine Learning

**Published Research | Applied Machine Learning | Industrial Cybersecurity | Time-Series Analysis**

## Overview

This repository contains research notebooks associated with a published study investigating machine learning techniques for detecting Man-in-the-Middle (MitM) cyberattacks in industrial process-control networks.

The research focuses on anomaly detection using industrial pressure measurements from a three-phase oil and gas separator monitored through a Supervisory Control and Data Acquisition (SCADA) system.

## Research Publication

**Detection of Man-in-the-Middle (MitM) Cyber-Attacks in Oil and Gas Process Control Networks Using Machine Learning Algorithms**

Journal: Future Internet, 2023, 15(8), 280.

DOI: https://doi.org/10.3390/fi15080280

## Research Objectives

- Investigate machine learning approaches for detecting abnormal industrial sensor readings.
- Compare anomaly detection algorithms using industrial time-series data.
- Assess model performance, false alarms and computational efficiency.
- Identify suitable machine learning approaches for industrial cybersecurity applications.

## Dataset

The published study evaluated 68,722 SCADA pressure observations obtained from an oil and gas facility.

The original dataset is not included in this repository. Access and redistribution permissions must be confirmed before releasing industrial operational data.

## Research Methodology

The broader published study evaluated several approaches, including:

- Isolation Forest
- Long Short-Term Memory (LSTM)
- K-Nearest Neighbors (KNN)
- Local Outlier Factor (LOF)
- Interquartile Range (IQR)
- Support Vector Machines (SVM)
- Decision Tree and ensemble methods

The notebooks currently available in this repository document portions of the research experiments.

## Published Research Findings

The study identified limitations in the ability of several anomaly detection methods to consistently detect abnormal pressure observations.

Among the evaluated approaches, the coarse decision tree demonstrated the strongest overall performance on the facility dataset when detection accuracy and computational efficiency were considered together.

These findings are reported in the associated publication and should not be interpreted as independently reproduced results from this repository.

<img width="568" height="261" alt="image" src="https://github.com/user-attachments/assets/752af07f-3f4b-4b04-a8b7-2843b595c048" />


## My Research Contributions

- Data curation and preparation
- Data visualization
- Research methodology
- Scientific investigation
- Manuscript contribution

## Repository Contents

| Notebook | Description |
|---|---|
| Data Exploration | Exploratory analysis of industrial time-series data |
| Isolation Forest | Isolation Forest experiments |
| Long Short-Term Memory Network | LSTM-based anomaly detection experiments |
| Other Algorithms | Additional machine learning experiments |

## Reproducibility and Limitations

This repository serves as a research archive associated with the published study. Full experimental reproducibility depends on access to the original data, software dependencies and documented experimental configurations.

## Citation

If you reference this research, please cite the original publication:

Detection of Man-in-the-Middle (MitM) Cyber-Attacks in Oil and Gas Process Control Networks Using Machine Learning Algorithms. *Future Internet*, 2023, 15(8), 280.

https://doi.org/10.3390/fi15080280

## Research Areas

Machine Learning · Deep Learning · Applied Mathematics · Anomaly Detection · Industrial Cybersecurity · Time-Series Analysis · Critical Infrastructure
