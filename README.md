# Census Data Analysis and Visualization Project

## 📊 Project Overview
This project provides an in-depth examination of communication trends, patterns, and health-related metrics using sophisticated visualization methods and statistical analysis. The analysis focuses on census tract-level data to uncover insights into health trends and disparities throughout the United States.

## 🎯 Project Objectives
- Investigate and showcase significant insights from census data using organized visual displays
- Uncover trends, correlations, and essential performance metrics
- Transform intricate data into clear and visually appealing formats
- Facilitate evidence-based decision-making for public health interventions

## 📁 Dataset
**Source:** Census.csv  
**Records:** 72,337 rows × 81 columns

### Key Variables
- Geographic identifiers (State, County, Tract FIPS)
- Demographic traits (Total Population)
- Chronic condition prevalence rates (Diabetes, Arthritis, Asthma, Cancer, etc.)
- Healthcare access indicators
- Disability measures
- Mental health metrics (Depression, Sleep disorders)
- Lifestyle factors (Obesity, Physical activity, Smoking)

## 🔍 Analysis Performed

### 1. Data Acquisition and Inspection
- Loaded dataset using Pandas
- Inspected structure, data types, and initial statistics
- Identified data cleaning requirements

### 2. Data Cleaning and Preparation
- ✅ Handled missing values (4165 missing values in disability-related columns)
- ✅ Removed duplicates
- ✅ Corrected inconsistencies
- ✅ Performed data type conversions
- ✅ Applied normalization techniques
- ✅ Encoded categorical variables

### 3. Exploratory Data Analysis (EDA)

#### Static Visualizations
- **Histograms:** Distribution of total population and key health metrics
- **Box Plots:** Population distribution by state
- **Scatter Plots:** Relationship between population and diabetes prevalence
- **Correlation Heatmap:** Relationships between numerical health variables
- **Bar Charts:** Average obesity prevalence by state
- **Pair Plot:** Comprehensive view of health metrics relationships

### 4. Statistical Analysis
- **Descriptive Statistics:** Mean, median, standard deviation, quartiles
- **Hypothesis Testing:** T-tests and chi-squared tests
- **Regression Analysis:** Understanding relationships between variables

### 5. Advanced Machine Learning Analysis

#### Models Implemented
1. **Linear Regression**
   - R² Score: 0.693885
   - MSE: 0.407217
   - RMSE: 0.963878

2. **Random Forest**
   - R² Score: 0.853054
   - MSE: 0.257567
   - RMSE: 0.080082

#### Key Techniques
- Cross-validation for model robustness
- Feature engineering
- SHAP (SHapley Additive Explanations) for feature importance
- ARIMA forecasting for diabetes prevalence trends
- K-means clustering for county segmentation

## 📈 Key Findings

### Feature Importance (SHAP Analysis)
Top contributors to Diabetes Prevalence:
1. Mobility (highest impact)
2. Self-care
3. High blood pressure
4. Depression
5. Kidney disease
6. Stroke
7. General health status
8. Obesity
9. Physical health
10. Leisure physical activity

### Clustering Results
- Identified 3 distinct health clusters
- Cluster 0: ~26,000 counties
- Cluster 1: Lower prevalence (minimal representation)
- Cluster 2: ~11,000 counties

## 🛠️ Technologies Used
- **Python 3.x**
- **Libraries:**
  - Pandas - Data manipulation
  - NumPy - Numerical computing
  - Matplotlib - Visualization
  - Seaborn - Statistical visualization
  - Scikit-learn - Machine learning
  - SHAP - Model interpretability
  - Statsmodels - Statistical modeling

## 📊 Visualization Examples

The project includes various visualizations:
- Distribution histograms for all health metrics
- Correlation heatmaps showing inter-variable relationships
- Box plots revealing state-wise population distributions
- Scatter plots demonstrating health outcome relationships
- Bar charts comparing state-level metrics
- Pair plots for multivariate analysis
- SHAP summary plots for model interpretability
- Time series forecasts for diabetes trends

## 🎓 Conclusions

This analysis of census data provides:
- Comprehensive understanding of health disparities across census tracts
- Identification of key factors influencing chronic disease prevalence
- Evidence-based insights for targeted public health interventions
- Predictive models for future health trend forecasting
- Segmentation of communities for personalized health strategies

The Random Forest model outperformed Linear Regression, achieving an R² score of 0.85, indicating strong predictive capability for diabetes prevalence based on socio-demographic and health factors.

## 🚀 Getting Started

### Prerequisites
```bash
python 3.x
pip install pandas numpy matplotlib seaborn scikit-learn shap statsmodels
```

### Installation
```bash
git clone https://github.com/yourusername/census-data-analysis.git
cd census-data-analysis
pip install -r requirements.txt
```

### Usage
```python
# Load and analyze the data
python analysis.py
```

## 📂 Project Structure
```
census-data-analysis/
│
├── data/
│   └── census.csv
├── notebooks/
│   └── analysis.ipynb
├── src/
│   ├── data_cleaning.py
│   ├── visualization.py
│   └── modeling.py
├── images/
│   ├── histogram.png
│   ├── correlation_heatmap.png
│   └── shap_summary.png
├── README.md
└── requirements.txt
```

## 📝 Future Work
- Spatial statistics analysis for geographic patterns
- Time-series analysis for temporal trends
- Integration of additional socioeconomic variables
- Development of interactive dashboards
- Real-time data pipeline implementation

## 🤝 Contributing
Contributions, issues, and feature requests are welcome!

---
**Northeastern University | IE6600 Computation and Visualization | 2024**
