# Exploring the Correlation Between Temperature and Ozone Pollution: A Case Study of Hong Kong (2020–2024)

**Course:** CISC7204 – Data Science and Data Visualization
**Class:** F
**Team:** 01
**Project Period:** 2020–2024
**Project Type:** Environmental Data Science

---

## 1. Project Overview

This project investigates the relationship between daily maximum temperature and daily mean ozone (O₃) concentration in Hong Kong from 2020 to 2024.

Our research explores whether higher temperatures are associated with higher ozone concentrations and whether this relationship varies across seasons.

We combined publicly available weather data from the Hong Kong Observatory (HKO) and air-quality data from the Environmental Protection Department (EPD).

The project applies data cleaning, exploratory data analysis, statistical hypothesis testing, seasonal analysis, lag correlation, and Generalised Additive Modelling (GAM).

## 2. Research Questions

Our main research question is:

**To what extent is daily maximum temperature associated with daily ozone (O₃) concentration in Hong Kong (2020–2024), and is this association nonlinear and season-dependent?**

We investigate three sub-questions:

1. Do heatwave days (daily maximum temperature above 33°C) differ from normal days in ozone levels?
2. Does the temperature–ozone association differ across seasons?
3. Is temperature from 0 to 3 days earlier associated with ozone concentration?

## 3. Dataset Sources and Permissions

### 3.1 Hong Kong Observatory (HKO)

Daily maximum temperature data from 2020 to 2024.

Source: https://data.weather.gov.hk/

The data were used to:
- Examine daily temperature patterns.
- Identify heatwave days.
- Investigate temperature–ozone relationships.
- Create lagged temperature variables.

### 3.2 Environmental Protection Department (EPD)

Air-quality monitoring data, including:

- Ozone (O₃)
- Fine Suspended Particulates (PM2.5)
- Nitrogen Dioxide (NO₂)

Source: https://cd.epic.gov.hk/EPICDI/air/station/?lang=en

The data were used to:
- Examine daily ozone concentrations.
- Compare ozone with PM2.5 and NO₂.
- Investigate seasonal air-quality patterns.

### 3.3 Data Permissions

Both datasets were obtained from publicly accessible Hong Kong government data sources.

The data are used for academic and educational analysis. Users should consult the original providers' terms of use and attribution requirements before redistributing the data.

Raw datasets are not included as separate repository uploads. Users can obtain the required data directly from the official sources.

## 4. Methods and Tools

### 4.1 Data Collection and Processing

The workflow includes:

1. Loading daily maximum temperature data from 2020–2024.
2. Loading air-quality monitoring data.
3. Handling missing values and converting measurement columns into numeric values.
4. Aggregating monitoring-station observations into daily averages.
5. Merging temperature and air-quality data by date.
6. Creating year, month, and season variables.
7. Defining heatwave days using a temperature threshold of 33°C.
8. Creating temperature lag variables for 1, 2, and 3 days.

### 4.2 Exploratory Data Analysis

The analysis covers:

- Spatial ozone distribution.
- Monthly temperature and ozone trends.
- Correlations between temperature, O₃, and PM2.5.
- Heatwave versus normal-day ozone distributions.
- Seasonal ozone distributions.
- Seasonal temperature–ozone relationships.
- Seasonal ozone exceedance patterns.

### 4.3 Statistical Methods

| Method | Purpose |
|---|---|
| Pearson Correlation | Examine linear relationships |
| Mann–Whitney U Test | Compare heatwave and normal-day ozone distributions |
| Seasonal Analysis | Investigate seasonal differences |
| Lag Correlation | Examine delayed temperature associations |
| Generalised Additive Model (GAM) | Explore nonlinear relationships |

The statistical significance level is 0.05.

### 4.4 Tools and Libraries

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Folium
- pygam
- Jupyter Notebook

## 5. Key Findings

### 5.1 Overall Temperature–Ozone Relationship

The Pearson correlation between temperature and ozone was:

**r = -0.16**

This indicates a weak negative linear association.

The correlation between temperature and PM2.5 was:

**r = 0.54**

### 5.2 Heatwave versus Normal Days

Heatwave days were defined as days with daily maximum temperature above 33°C.

The Mann–Whitney U test produced:

| Metric | Result |
|---|---:|
| U statistic | 234,583.50 |
| p-value | 3.77 × 10⁻⁹ |
| Significance level | 0.05 |

Since the p-value is below 0.05, there is a statistically significant difference between the two ozone distributions.

Normal days had a higher median ozone concentration than heatwave days.

### 5.3 Seasonal Differences

The seasonal analysis showed:

- Summer had the highest temperatures but the lowest median ozone concentration, approximately 30 μg/m³.
- Positive temperature–ozone associations appeared in Autumn and Winter.
- The Summer relationship was flat or slightly negative.
- Winter and Spring showed stronger positive delayed temperature associations than Summer.

### 5.4 Ozone Exceedance

For ozone concentrations above 70 μg/m³, the seasonal shares of all exceedance days were:

| Season | Share |
|---|---:|
| Autumn | 40.6% |
| Spring | 32.4% |
| Summer | 5.2% |

These percentages represent the share of all exceedance days contributed by each season, not the within-season exceedance rate.

### 5.5 Nonlinear GAM Results

The unadjusted Generalised Additive Model estimated a peak predicted ozone concentration of approximately:

- Temperature: 25.21°C
- Predicted ozone: 65.3 μg/m³

The predicted ozone concentration declined at higher temperatures beyond this estimated peak.

The findings suggest that the temperature–ozone relationship is not simply linear.

## 6. Data Visualisations

The project includes 11 visualisations and one interactive Folium map.

All static figures are stored in the `Project\_Documents/` directory.

### Figure 1. Interactive Ozone Distribution Map

[Open the interactive Folium map](Project_Documents/01_Folium_Map_O3.html)

Static preview:

![Ozone Distribution Map](Project_Documents/01_Folium_Map_O3.jpg)

### Figure 2. Monthly Temperature and Ozone Trends

![Monthly Temperature and Ozone Trends](Project_Documents/02_Line_Temp_O3.png)

### Figure 3. Correlation Heatmap

![Correlation Heatmap](Project_Documents/03_Correlation_Heatmap.png)

### Figure 4. Heatwave versus Normal-Day Ozone Distribution

![Heatwave Ozone Violin Plot](Project_Documents/04_Violin_Heatwave_O3.jpg)

### Figure 5. Seasonal Ozone Boxplot

![Seasonal Ozone Boxplot](Project_Documents/05_Boxplot_Season_O3.png)

### Figure 6. Seasonal Temperature–Ozone Scatter Plots

![Seasonal Ozone Scatter Plots](Project_Documents/06_Season_O3_Scatter.png)

### Figure 7. Seasonal Lag Correlation

![Seasonal Lag Correlation](Project_Documents/07_Seasonal_Lag_Correlation.png)

### Figure 8. Seasonal Ozone Exceedance

![Ozone Exceedance by Season](Project_Documents/08_Pie_Exceedance_Season.png)

### Figure 9. Nonlinear GAM Relationship

![GAM Nonlinear Fit](Project_Documents/09_GAM_Nonlinear_Fit.jpg)

### Figure 10. Monthly Temperature, Ozone and NO₂

![Monthly Temperature Ozone and NO2](Project_Documents/10_Monthly_Temp_O3_NO2.png)

### Figure 11. Smoothed Ozone and PM2.5 Trends

![Smoothed Ozone and PM2.5 Trends](Project_Documents/11_Area_Smoothed_O3.png)

## 7. Limitations

The project has several limitations:

1. The study covers only 2020–2024.
2. COVID-19-related anomalies were not explicitly controlled.
3. Daily aggregation may hide hourly ozone peaks.
4. The GAM is not adjusted for all meteorological variables.
5. NO₂ is used as a proxy when discussing the possible NOₓ titration effect.
6. Correlation does not establish causation.
7. The findings may not generalise to other geographical regions.

Future research could incorporate longer observation periods, wind speed, humidity, rainfall, solar radiation, and MDA8 ozone sensitivity analysis.

## 8. Repository Structure

```text

Semester-Project-data-science-project/
│
├── README.md
├── requirements.txt
├── cisc7204-class-f-team-01-code.ipynb
├── Peer review improvement_Reproducibility.md
│
└── Project\_Documents/
    │
    ├── 01\_Folium\_Map\_O3.html
    ├── 02\_Line\_Temp\_O3.png
    ├── 03\_Correlation\_Heatmap.png
    ├── 04\_Violin\_Heatwave\_O3.jpg 
    ├── 05\_Boxplot\_Season\_O3.png
    ├── 06\_Season\_O3\_Scatter.png
    ├── 07\_Seasonal\_Lag\_Correlation.png
    ├── 08\_Pie\_Exceedance\_Season.png
    ├── 09\_GAM\_Nonlinear\_Fit.jpg
    ├── 10\_Monthly\_Temp\_O3\_NO2.png
    ├── 11\_Area\_Smoothed\_O3.png
    │
    ├── CISC7204\_Meeting\_Minutes\_ClassF\_Team1\_1st.pdf
    ├── cisc7204-Class\_F-Team\_01\_Photos.zip
    ├── cisc7204-Class\_F-Team\_01-WorkPlan01.pdf
    ├── cisc7204-Class\_F-Team\_01-FinalPPT.pptx
    ├── cisc7204-Class\_F-Team\_01-FinalProjectArchive.zip
    ├── cisc7204-Class\_F-Team\_01-FinalReport.pdf
    ├── cisc7204-Class\_F-Team\_01-WorkPlan02.pdf
    ├── ClassF\_Team01\_Introductory\_Video.7z
    └── ClassF\_Team01\_Proposal.pdf

```

The directory contains the project figures and supporting documents. Raw datasets are not required as separate uploads.

## 9. Reproduction Instructions

This section explains how to set up the Python environment, obtain the required datasets, and reproduce the data analysis and visualisations.

### Step 1. Install Python

Install Python 3.10 or a compatible version.

Jupyter Notebook is used to execute the project code.

### Step 2. Install Dependencies

Clone or download this repository and open a terminal in the project directory.

Install the required Python libraries using:

```bash
pip install -r requirements.txt
```

The main dependencies include:

- pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Folium
- pygam
- Jupyter Notebook

### Step 3. Obtain the Original Datasets

The raw datasets are not included in this repository. Users should obtain the required data directly from the original official sources.

**Hong Kong Observatory (HKO)**

Daily maximum temperature data:

https://data.weather.gov.hk/

**Environmental Protection Department (EPD)**

Air-quality monitoring data, including O₃, PM2.5, and NO₂:

https://cd.epic.gov.hk/EPICDI/air/station/?lang=en

The datasets are used for academic analysis. Please follow the original providers' data usage and attribution requirements.

### Step 4. Configure the Data Directory

After downloading the required CSV files:

1. Create a local directory to store the downloaded datasets.
2. Place the required CSV files in that directory.
3. Open the project Jupyter Notebook.
4. Locate the `base_path` variable in the data-loading section.
5. Update `base_path` to the directory containing your downloaded datasets.
6. Ensure that the CSV filenames match the filenames expected by the notebook.

The local directory path may differ depending on your operating system.

### Step 5. Run the Jupyter Notebook

Open the following notebook:

`cisc7204-class-f-team-01-code.ipynb`

Run the notebook cells sequentially from beginning to end.

The notebook covers:

- Data loading and preprocessing.
- Missing-value handling and data cleaning.
- Exploratory data analysis.
- Temperature and ozone correlation analysis.
- Heatwave and normal-day comparisons.
- Seasonal and lag correlation analysis.
- Generalised Additive Model (GAM).
- Statistical analysis and data visualisation.

### Step 6. Check the Results

After running the notebook, check that:

- The datasets are loaded successfully.
- Data preprocessing is completed without errors.
- Statistical results are generated.
- The visualisations are displayed correctly.
- The results are consistent with the findings described in this README.

The static visualisations are also provided in the `Project_Documents/` directory for reference.

### Reproducibility Notes

- Raw datasets are intentionally not uploaded to the repository.
- Users must obtain the datasets independently from the official sources.
- The `base_path` variable must be configured according to the local environment.
- The notebook should be executed in the correct cell order.
- Results may vary slightly depending on data versions, preprocessing environments, and software versions.

## 10. Team Members and Responsibilities

| Name | Student ID | Main Responsibilities |
|---|---|---|
| Chen Yuxin | MC660894 | Coordinator, task assignment, final report integration and presentation |
| Fu Wanting | MC660924 | Liaison, requirement clarification, dataset verification and presentation |
| Tan Yanhua | MC661372 | Progress tracking, code leadership, data cleaning, analysis and modelling |
| Cheng Zhaoyi | MC661221 | Co-leading data cleaning and modelling, mechanism discussion, report writing and references |
| Fei Yue | MC662131 | PPT leadership, slide structure, meeting minutes and decision logs |
| Fei Yuxin | MC663216 | Visualisation standards, figure review and presentation rehearsal |

## 11. Individual Contribution

**Cheng Zhaoyi – MC661221**

I was a member of the Code & Report Group.

My contributions included:

- Co-leading data cleaning and modelling with Tan Yanhua.
- Drafting the mechanism discussion section of the final report.
- Examining the monthly relationship between temperature, O₃, and NO₂.
- Discussing the possible NOₓ titration effect using NO₂ as a proxy.
- Contributing to final report writing and APA 7th edition references.

The mechanism discussion describes a possible explanation of the observed patterns rather than establishing causal evidence.

## 12. References

The complete academic references are provided in the final project report using APA 7th edition formatting.

Official data sources:

- Hong Kong Observatory: https://data.weather.gov.hk/
- Environmental Protection Department: https://cd.epic.gov.hk/EPICDI/air/station/?lang=en

---

**Project Status:** Completed
**Class:** F
**Team:** 01
