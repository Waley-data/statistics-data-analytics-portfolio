# Nigerian Macroeconomic Indicators Analysis Using Principal Component Analysis (PCA)

## 1. Project Overview

This project applies Principal Component Analysis (PCA) to selected Nigerian macroeconomic indicators to identify underlying economic patterns and examine the major dimensions of the country's macroeconomic environment.

The study explores relationships among key economic variables and uses dimensionality reduction to simplify the dataset while retaining as much of its original information as possible.

## 2. Project Objectives

The main objectives of this project are to:

- Examine relationships among selected Nigerian macroeconomic indicators.
- Apply Principal Component Analysis to reduce dataset dimensionality.
- Identify the principal components that explain the largest proportion of variation in the data.
- Interpret the economic significance of the extracted components.
- Demonstrate the application of statistical techniques in analysing real-world economic data.

## 3. Variables Analysed

The analysis covers six macroeconomic indicators:

- GDP Growth Rate (%)
- Inflation Rate (%)
- Official Exchange Rate (NGN per USD)
- Money Supply (M2)
- Real Interest Rate (%)
- Foreign Direct Investment (% of GDP)

## 4. Tools and Technologies

- **R:** Data analysis, statistical computing and visualisation.
- **Microsoft Excel:** Data organisation and preparation.
- **Principal Component Analysis (PCA):** Statistical dimensionality reduction.

## 5. Methodology

The analysis followed these major steps:

1. Data collection and preparation.
2. Data transformation where necessary.
3. Standardisation of variables.
4. Correlation analysis.
5. Assessment of PCA suitability using the Kaiser-Meyer-Olkin (KMO) measure and Bartlett's Test of Sphericity.
6. Extraction and interpretation of principal components.
7. Visualisation and presentation of findings.

## 6. Key Findings

The PCA results showed that:

- The first principal component (PC1) explained approximately **45.06%** of the total variation.
- The second principal component (PC2) explained approximately **16.81%**.
- Together, the first two components accounted for approximately **61.87%** of the total variation.

The extracted components revealed important patterns associated with monetary expansion, currency depreciation and inflationary pressure within the Nigerian economy.

## 7. Data Visualisations

The following visualisations were generated during the analysis.

### Correlation Heatmap
![Correlation Heatmap](visualisations/correlation_heatmap.png)

### Scree Plot
![Scree Plot](visualisations/scree_plot.png)

### PCA Biplot
![PCA Biplot](visualisations/pca_biplot.png)

### Explained Variance
![Explained Variance](visualisations/explained_variance.png)

## 8. Project Structure

```text
01-nigerian-macroeconomic-analysis/
│
├── data/
│   └── PROJECT DATA.xlsx
│
├── scripts/
│   └── PCA_Analysis.R
│
├── report/
│   └── Nigerian_Macroeconomic_PCA_Anonymous.pdf
│
├── visualisations/
│   ├── correlation_heatmap.png
│   ├── scree_plot.png
│   ├── pca_biplot.png
│   └── explained_variance.png
│
└── README.md
```

## 9. Project Status

**Status:** Completed

This project was completed as an undergraduate research project in Statistics.

## 10. Author

Statistics Graduate  
University of Ilorin

**Area of Interest:** Data Analytics and Statistical Analysis
