# Hotel Booking Demand — Exploratory Data Analysis & Preprocessing

## Project Overview

This academic project focuses on exploratory data analysis (EDA), data quality assessment, and preprocessing of hotel booking data to better understand booking cancellation patterns and prepare the dataset for future predictive modeling.

The dataset contains **119,390 hotel bookings and 32 features**, covering both city and resort hotels.

## Objectives

- Explore the dataset and understand feature distributions.
- Identify missing values, duplicates, and data inconsistencies.
- Detect and analyze outliers using statistical methods.
- Investigate class imbalance and relationships between variables.
- Perform data cleaning, feature selection, and basic preprocessing.
- Identify potential sources of data leakage.

## Methodology

### Exploratory Data Analysis

- Descriptive statistics and data visualization
- Missing value analysis
- Duplicate and inconsistency detection
- Outlier detection using the Interquartile Range (IQR)
- Class imbalance analysis
- Pearson and Spearman correlation analysis
- Categorical feature analysis

### Data Preprocessing

- Removal of invalid records
- Outlier treatment
- Feature selection
- Stratified train-test splitting
- Missing value imputation
- Data quality verification

## Key Findings

- 37.04% of bookings were canceled, while 62.96% were not canceled.
- Approximately 26.8% of the original records were exact duplicates.
- The `company` and `agent` features contained substantial missing values.
- Booking lead time, deposit type, and previous cancellations showed notable relationships with booking cancellation.
- Several features were identified as potential sources of data leakage.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset

The dataset is publicly available on Kaggle:

[Hotel Booking Demand Dataset](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)

## Getting Started

1. Clone the repository:

   `git clone https://github.com/saidi-djoumana/hotel-booking-demand-analysis.git`

2. Install the required libraries:

   `pip install numpy pandas matplotlib seaborn scikit-learn jupyter`

3. Download `hotel_bookings.csv` from Kaggle and place it in the same directory as the notebook.

4. Open `hotel_booking_demand_analysis.ipynb` using Jupyter Notebook or JupyterLab.

5. Run the notebook cells in order.

## Project Notebook

[View the complete analysis and preprocessing notebook](hotel_booking_demand_analysis.ipynb)

## Academic Context & Contributions

This project was developed collaboratively as part of a Master's-level Data Science course at the University of Constantine 2 – Abdelhamid Mehri.

My individual contributions focused particularly on outlier detection, statistical analysis, and class imbalance assessment.

This repository presents a selected version of the collaborative project, focusing on exploratory data analysis and basic preprocessing rather than model training and evaluation.
