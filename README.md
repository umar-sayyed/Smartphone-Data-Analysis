<h1 align="center">📱 Smartphone Data Analysis</h1>

<p align="center">
  <strong>Exploring smartphone specifications, pricing, and feature relationships through data science.</strong>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white">
  <img alt="Pandas" src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white">
  <img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white">
  <img alt="Matplotlib" src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge">
  <img alt="Seaborn" src="https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge">
  <img alt="Scikit-learn" src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white">
  <img alt="Selenium" src="https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white">
  <img alt="Beautiful Soup" src="https://img.shields.io/badge/Beautiful%20Soup-2F855A?style=for-the-badge">
</p>

<p align="center">
  <a href="#project-overview">Overview</a> •
  <a href="#project-workflow">Workflow</a> •
  <a href="#exploratory-data-analysis">EDA</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#project-structure">Structure</a>
</p>

---

## Project Overview

An end-to-end exploratory data analysis project built around smartphone listings collected from [Smartprix](https://www.smartprix.com/). The project transforms raw, unstructured specifications into a structured dataset suitable for statistical analysis and visualization.

The goal is to investigate how device characteristics — including RAM, storage, processor specifications, display features, connectivity, battery capacity, and ratings — are associated with smartphone prices.

## Project Workflow

```mermaid
flowchart LR
    A["Web scraping"] --> B["Raw dataset"]
    B --> C["Quality cleaning"]
    C --> D["Tidiness and transformation"]
    D --> E["Processed dataset"]
    E --> F["Exploratory analysis"]
    F --> G["Insights and visualization"]
    style A fill:#116b85,color:#fff,stroke:#116b85
    style E fill:#116b85,color:#fff,stroke:#116b85
    style G fill:#176b4c,color:#fff,stroke:#176b4c
```

| Stage | Work performed |
|---|---|
| Data gathering | Collect and parse smartphone listings and specifications using Selenium and Beautiful Soup. |
| Quality cleaning | Address inconsistent values, missing specifications, incorrect types, and data-quality issues. |
| Tidiness | Extract individual specifications from combined fields and standardize units and column formats. |
| EDA | Explore feature distributions, relationships, price outliers, and correlations. |
| Interpretation | Document observations, missing-data limitations, and opportunities for further analysis. |

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Beautiful Soup | HTML parsing and specification extraction |
| Selenium | Browser automation for data collection |
| Pandas | Data manipulation, cleaning, and aggregation |
| NumPy | Numerical computation |
| Matplotlib | Statistical visualization |
| Seaborn | Distribution plots and relationship analysis |
| Scikit-learn | KNN imputation and preprocessing experiment |
| Jupyter Notebook | Interactive analysis and documentation |
| Git & GitHub | Version control and project hosting |

## Dataset

**Source:** Smartprix smartphone listings.

The repository contains raw, intermediate, and processed CSV files. The processed data contains fields such as:

| Category | Example features |
|---|---|
| Identification | Brand, smartphone model |
| Pricing and scores | Listed price (INR), specification rating |
| Connectivity | 5G, NFC, IR blaster |
| Processor | Brand, core count, clock speed |
| Memory | RAM capacity, ROM capacity, expandable storage |
| Battery | Battery capacity (mAh), fast charging |
| Display | Screen size, resolution, refresh rate |
| Cameras | Front and rear camera specifications |
| Software | Operating system |

The dataset represents collected listings, not sales figures or market share. Listed prices and specifications may change over time.

## Exploratory Data Analysis

The [EDA notebook](3_EDA/eda.ipynb) explores:

- Frequency distributions of brands, hardware features, and operating systems.
- Price and rating distributions, descriptive statistics, and skewness.
- Identification and investigation of unusual high-priced devices.
- Price comparisons across brands, processor families, and connectivity features.
- Correlation analysis of numerical specifications.
- An exploratory K-nearest neighbors (KNN) imputation experiment and correlation comparison.

### Visualization Gallery

> The charts below are saved outputs from an earlier EDA run. Regenerate the images after changing the processed dataset to keep them consistent with the latest notebook results.

<table>
  <tr>
    <td align="center" width="45%">
      <strong>Price Distribution</strong><br>
      <img src="assets/price-distribution.png" alt="Histogram of smartphone prices with density estimate" width="100%">
    </td>
    <td align="center" width="55%">
      <strong>Rating and Price</strong><br>
      <img src="assets/rating-vs-price.png" alt="Scatter plot of smartphone rating against listed price" width="100%">
    </td>
  </tr>
</table>

<p align="center">
  <strong>Mean Price by Brand (brands with more than 10 models)</strong><br>
  <img src="assets/brand-price-comparison.png" alt="Bar chart comparing average smartphone price across sufficiently represented brands" width="900">
</p>

### Key Insights

The earlier exploratory results suggested that:

- Smartphone prices are right-skewed, so the median is useful for representing typical prices.
- Storage capacity, processor speed, RAM, and NFC availability show positive associations with price.
- Price comparisons between brands should account for differing sample sizes and premium-model outliers.
- Missing charging wattage or memory expansion limits may indicate an unsupported feature rather than unknown data.
- Correlation describes association and does not establish causation.

These observations should be checked again whenever the input dataset changes.

## Project Structure

```text
Smartphone-Data-Analysis/
├── 1_Gathering/
│   └── smartprix.ipynb
├── 2_Cleaning/
│   ├── 1_quality_cleaning.ipynb
│   ├── 2_tidiness_cleaning.ipynb
│   ├── cleaning_points.txt
│   └── smartphone_cleaned.csv
├── 3_EDA/
│   └── eda.ipynb
├── Data/
│   ├── smartphone_data_raw.csv
│   └── smartphones_processed.csv
├── assets/
│   ├── price-distribution.png
│   ├── rating-vs-price.png
│   └── brand-price-comparison.png
├── .gitignore
├── requirements.txt
├── LICENSE
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/umar-sayyed/Smartphone-Data-Analysis.git
cd Smartphone-Data-Analysis
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell, use `.venv\Scripts\Activate.ps1` instead.

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Open the notebooks

Open the repository in VS Code, select the project's virtual environment as the Jupyter kernel, and run the notebooks in order:

1. [Data Gathering](1_Gathering/smartprix.ipynb)
2. [Quality Cleaning](2_Cleaning/1_quality_cleaning.ipynb)
3. [Tidiness Cleaning](2_Cleaning/2_tidiness_cleaning.ipynb)
4. [Exploratory Data Analysis](3_EDA/eda.ipynb)

To explore the existing processed CSV directly, start with the EDA notebook. Check that its CSV path resolves correctly from the notebook's working directory. The original downloaded HTML is not committed; reproducing data gathering may require obtaining the source HTML again, subject to the source's terms and permitted access.

## Limitations and Future Improvements

- Document the collection period and rating methodology.
- Validate unusual specifications and distinguish missing data from non-applicable values.
- Add price-segment comparisons and multivariate visualizations.
- Build an interactive Streamlit dashboard for exploring devices.
- Experiment with price prediction as a separate machine learning extension.

## License and Data Attribution

The original project code is provided under the [MIT License](LICENSE). Third-party smartphone listings and specifications originate from Smartprix; their use and redistribution are subject to applicable source terms and rights. The code license does not grant rights to third-party data.

## Author

**Umar Iliyas Sayyed**  
Data Science & AI/ML student

[![GitHub](https://img.shields.io/badge/GitHub-umar--sayyed-181717?style=for-the-badge&logo=github)](https://github.com/umar-sayyed)
