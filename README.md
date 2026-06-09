# IDEAS Summer Internship 2026 - EDA & K-Means Clustering Project

## About This Project

This repository contains my summer internship project at **IDEAS (Institute of Data Engineering, Analytics and Science Foundation)**, ISI Kolkata, completed in June 2026. The project involves exploratory data analysis on retail sales data and K-Means clustering on handwritten digit images.

**Author**: Tamohar Das  
**Program**: Tech Innovation Hub (TIH) Summer Internship  
**Duration**: May 18 - June 14, 2026  
**Institution**: VIT Chennai (B. Tech CSE, Cyber Physical Systems, Batch 2024–2028)

## Project Overview

### Part 1: Exploratory Data Analysis on Retail Sales Data

Analyzed store-wise revenue patterns, department performance, holiday impacts, and seasonal trends from a retail sales dataset.

**Key Findings**:
- **Store Performance**: Store 32 leads with 303.22M revenue, while Store 2 is lowest at 27.38M
- **Holiday Impact**: Holiday weeks see ~60% higher sales compared to non-holiday weeks
- **Seasonal Trends**: November recorded highest average sales; May recorded lowest
- **Department Stability**: Department 13 most consistent (CV: 0.771), Department 17 most volatile (CV: 0.799)
- **Top Performer**: Store 5 + Department 20 combination generates maximum revenue

### Part 2: K-Means Clustering on Handwritten Digits

Applied unsupervised K-Means clustering to the Scikit-Learn Digits dataset (1,797 handwritten digit images).

**Results**:
- Successfully clustered 1,797 digit images into 10 clusters (one per digit class)
- Achieved **Macro F1 Score of 0.7895** after cluster label mapping
- Demonstrated effective pattern recognition without labeled training data

## Repository Structure

```
├── README.md                                          # This file
├── 14-Exploratory_data_analysis_with_sales_data_Summer_2026.ipynb  # Main Jupyter notebook
├── sales.csv                                          # Retail sales dataset
└── Summer Internship Report 2026.pdf                 # Formal project report
```

## Tools & Libraries Used

- **Python 3.14.5**
- **Pandas**: Data manipulation, grouping, aggregation
- **NumPy**: Numerical computations and array operations
- **Matplotlib & Seaborn**: Data visualization and statistical plots
- **Scikit-learn**: K-Means clustering, dataset loading, F1 score evaluation
- **Jupyter Notebook**: Interactive development environment

## Project Methodology

### Data Preparation
- Loaded retail sales CSV with store ID, department ID, week info, sales, and holiday flag
- Converted date columns to proper datetime format
- Extracted month information to analyze seasonal patterns
- Checked for missing values and data types

### EDA Analysis Performed
1. **Store Analysis**: Grouped by store to calculate total revenue and identify top/bottom performers
2. **Department Analysis**: Calculated coefficient of variation to measure sales consistency
3. **Holiday Impact**: Compared average sales for holiday vs. non-holiday weeks
4. **Seasonal Trends**: Extracted monthly data and visualized year-round patterns
5. **Store-Department Combinations**: Identified which combinations generate peak revenue

### K-Means Clustering Workflow
1. Loaded digits dataset (1,797 images, 8×8 pixel grids = 64 features)
2. Applied K-Means with k=10 clusters (corresponding to digits 0-9)
3. Mapped predicted cluster labels to actual digit labels
4. Evaluated performance using Macro F1 Score

## Key Results & Insights

### Store Performance
| Rank | Top Store | Revenue (M) | Bottom Store | Revenue (M) |
|------|-----------|-------------|--------------|-------------|
| 1 | Store 32 | 303.22 | Store 2 | 27.38 |
| 2 | Store 41 | 301.81 | Store 8 | 31.36 |
| 3 | Store 5 | 300.06 | Store 12 | 38.61 |

### Department Stability (Coefficient of Variation)
| Most Stable | CV | Most Volatile | CV |
|-------------|-----|---------------|-----|
| Dept 13 | 0.771 | Dept 17 | 0.799 |
| Dept 1 | 0.774 | Dept 20 | 0.795 |
| Dept 2 | 0.776 | Dept 16 | 0.789 |

### Holiday Impact
- **Holiday weeks average sales**: ~80,000 units
- **Non-holiday weeks average sales**: ~51,000 units
- **Difference**: ~59.87% increase during holidays

### Monthly Patterns
- **Highest**: November (peak year-end shopping)
- **Lowest**: May
- **Trend**: Q4 consistently outperforms mid-year quarters

### K-Means Performance
- **Macro F1 Score**: 0.7895
- **Interpretation**: Good agreement between learned clusters and actual digit labels

## How to Use This Repository

### 1. Clone the Repository
```bash
git clone https://github.com/Tamohar20/IDEAS-TIH-Summer-Internship-2026.git
cd IDEAS-TIH-Summer-Internship-2026
```

### 2. Install Required Packages
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 3. Run the Jupyter Notebook
```bash
jupyter notebook "14-Exploratory_data_analysis_with_sales_data_Summer_2026.ipynb"
```

### 4. Explore the Analysis
- Open the notebook and run cells sequentially
- EDA section provides store, department, holiday, and seasonal analysis
- K-Means section demonstrates clustering on digit images
- Visualizations are generated inline for immediate viewing

### 5. Read the Report
View `Summer Internship Report 2026.pdf` for formal documentation of findings and methodology.

## Project Structure

### Notebook Contents
The main Jupyter notebook is organized as follows:

1. **Data Loading & Preprocessing**
   - Load sales.csv into Pandas DataFrame
   - Data type conversions and cleaning
   - Feature engineering (month extraction, etc.)

2. **Exploratory Data Analysis**
   - Store-wise revenue analysis with visualizations
   - Department stability and volatility analysis
   - Holiday vs. non-holiday sales comparison
   - Seasonal trends and monthly patterns
   - Store-department combination analysis

3. **K-Means Clustering**
   - Load digits dataset from Scikit-Learn
   - Apply K-Means with k=10
   - Visualize cluster centers
   - Evaluate using Macro F1 Score
   - Interpret clustering results

## Files Explained

| File | Purpose |
|------|---------|
| `14-Exploratory_data_analysis_with_sales_data_Summer_2026.ipynb` | Complete analysis code with outputs and visualizations |
| `sales.csv` | Retail sales transaction dataset (store ID, dept ID, week, sales, holiday flag) |
| `Summer Internship Report 2026.pdf` | Formal 11-page report with methodology, findings, and conclusions |
| `README.md` | This documentation file |

## Learning Outcomes

Through this internship project, I gained hands-on experience with:

- **Data Exploration**: Understanding data structure, types, and distributions
- **Data Cleaning**: Handling missing values and format conversions
- **Statistical Analysis**: Computing descriptive statistics and variation metrics (coefficient of variation)
- **Data Visualization**: Creating meaningful charts and plots (bar, line, scatter plots)
- **Unsupervised Learning**: Implementing K-Means clustering algorithm from scratch
- **Model Evaluation**: Using Macro F1 Score to assess clustering performance
- **Business Insights**: Extracting actionable findings from raw retail data
- **Technical Communication**: Documenting analysis and results professionally

## Internship Training Covered

The internship included comprehensive training on:
- Python Basics and Programming Concepts
- Data Structures and NumPy
- Pandas for Data Manipulation
- Matplotlib & Seaborn for Visualization
- Machine Learning Fundamentals
- Regression and Classification
- Clustering Algorithms
- Principal Component Analysis (PCA)
- Large Language Models (LLMs)
- Communication Skills

## Important Notes

- **Scope**: This project deliberately focuses on beginner-level tools and techniques suitable for foundational learning
- **Code Quality**: All code is well-commented with step-by-step explanations
- **Educational Purpose**: Designed to demonstrate practical application of learned concepts
- **Timeline**: Completed within the internship period (May 18 - June 14, 2026)

## Future Extensions

Potential improvements and extensions:
- Develop predictive sales forecasting models
- Incorporate external factors (weather, promotions, economic indicators)
- Build interactive dashboards for real-time monitoring
- Explore advanced clustering techniques (DBSCAN, Hierarchical Clustering)
- Apply dimensionality reduction (PCA) before clustering

## Contact & References

**Author**: Tamohar Das  
**GitHub**: [@Tamohar20](https://github.com/Tamohar20)  
**Organization**: IDEAS (Institute of Data Engineering, Analytics and Science Foundation)  
**Host Institution**: Indian Statistical Institute (ISI), Kolkata  
**Academic Institution**: Vellore Institute of Technology (VIT), Chennai

### Resources & Documentation
- [Pandas Documentation](https://pandas.pydata.org/docs/) – Data manipulation
- [NumPy Documentation](https://numpy.org/doc/) – Numerical computing
- [Scikit-Learn Documentation](https://scikit-learn.org/) – Machine learning
- [Matplotlib Documentation](https://matplotlib.org/) – Visualization
- [Python Official Documentation](https://docs.python.org/3/) – Python reference

---

**Project Status**: ✅ Completed & Submitted  
**Submission Date**: June 14, 2026

*This repository represents the culmination of the IDEAS Summer Internship 2026. All project deliverables—Jupyter notebook, formal report, dataset, and documentation—are included. The project successfully demonstrates practical application of exploratory data analysis and unsupervised machine learning concepts.*
