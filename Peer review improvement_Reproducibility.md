# Peer Review and Improvement – Reproducibility

**Course:** CISC7204 – Data Science and Data Visualization  
**Class:** F  
**Team:** 01  
**Project:** Exploring the Correlation Between Temperature and Ozone Pollution: A Case Study of Hong Kong (2020–2024)

---

## 1. Peer Feedback

*Illustrative peer review scenario – to be validated through actual peer review.*

The reviewer suggested that the project's reproduction instructions could be clearer. Although the repository contains the Jupyter Notebook and requirements.txt, users may not know exactly how to obtain the original datasets, configure the data directory, and run the analysis successfully.

**Feedback:**

"The project provides useful analysis and visualisations. However, the instructions for reproducing the results could be more detailed. It would be helpful to explain where to download the datasets, how to configure the file paths, and how to execute the notebook."

## 2. Identified Problem

The original README provided general reproduction instructions but did not explain the data directory configuration in sufficient detail.

This could make it difficult for other students to reproduce the analysis on their own computers.

## 3. Improvement Implemented

Based on this feedback, the Reproduction Instructions section in the project's README.md was expanded.

The revised instructions include:

1. Installing the required Python libraries using requirements.txt.
2. Downloading the temperature data from the Hong Kong Observatory (HKO).
3. Downloading the air-quality data from the Environmental Protection Department (EPD).
4. Placing the downloaded CSV files in an accessible local directory.
5. Updating the `base_path` variable in the Jupyter Notebook.
6. Checking that the input filenames match those expected by the notebook.
7. Running the notebook cells sequentially.

## 4. Revised README Content

The following instructions were added to the Reproduction Instructions section of README.md:

### Reproduction Instructions

**Step 1. Install Python**

Python 3.10 or a compatible version is recommended.

**Step 2. Install Dependencies**

Run the following command:

```bash
pip install -r requirements.txt
```

**Step 3. Obtain the Original Datasets**

Download the required datasets from the official sources:

- Hong Kong Observatory: https://data.weather.gov.hk/
- Environmental Protection Department: https://cd.epic.gov.hk/EPICDI/air/station/?lang=en

The raw datasets are not included in this repository.

**Step 4. Configure the Data Directory**

Place the downloaded CSV files in a local directory.

Update the `base_path` variable in the notebook to point to that directory.

Ensure that the filenames match the input filenames expected by the notebook.

**Step 5. Run the Notebook**

Open `cisc7204-class-f-team-01-code.ipynb` and execute the cells in order.

The notebook performs data preprocessing, exploratory analysis, statistical testing, and visualisation.

## 5. Expected Improvement

The revised documentation provides clearer instructions for obtaining the datasets, configuring the local environment, and executing the analysis.

This makes the project easier to understand and potentially easier for other students to reproduce.

## 6. Scope of Modification

Only one existing project file was selected for improvement:

**Modified file:** README.md

**Modified section:** Reproduction Instructions

No changes were required to the personal portfolio README, index.md, or the analysis methodology.

## 7. Reflection

This feedback helped identify that completing an analysis is not enough; the work should also be understandable and reproducible by others. By improving the reproduction instructions, I made the project documentation more practical and accessible. This experience also reminded me that clear documentation is an important part of communicating data science work.

---

**Improvement Area:** Reproducibility  
**Related File:** README.md  
**Status:** Improvement documented; actual peer feedback and execution verification to be confirmed.
