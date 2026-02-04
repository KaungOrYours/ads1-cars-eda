# Data Exploration & Visualisation of Car Prices Dataset

## Module
Applied Data Science 1

## Project Overview
This project focuses on exploratory data analysis (EDA) and visualisation of a used car prices dataset (`cars_price.csv`).  
The objective is to explore key factors that influence car prices and to communicate insights clearly using appropriate visualisation techniques.

The analysis emphasises:
- Data preprocessing and cleaning
- Descriptive statistics
- Exploratory visualisation
- Interpretation of insights rather than predictive modelling

---

## Dataset
The dataset contains information about used vehicles, including:
- Price (target variable)
- Mileage
- Year of manufacture
- Brand
- Fuel type
- Transmission

The dataset is stored in the `data/` directory of this repository.

---

## Data Preprocessing
The following preprocessing steps were applied:
- Removal of rows with missing or invalid price values
- Correction of data types for numerical columns
- Feature engineering to create a `car_age` variable based on the year of manufacture

These steps ensure the dataset is clean and suitable for exploratory analysis.

---

## Visualisations
All visualisations were generated using modular Python functions, with one function dedicated to each plot.

The analysis includes:
- **Relational plot**: Relationship between price and mileage
- **Categorical plot**: Average car price by brand
- **Statistical plot**: Distribution of car prices
- **Correlation analysis**: Relationships between numerical variables

---

## Project Structure
```
ads1-cars-eda/
├── data/
│   └── cars_price.csv
├── ADS1_Cars_EDA.ipynb
└── README.md
```

---

## How to Run
1. Open `ADS1_Cars_EDA.ipynb` using Jupyter Notebook or Google Colab.
2. Ensure the dataset path is correctly specified.
3. Run all cells sequentially to reproduce the analysis and visualisations.

---

## Notes
This project was completed as part of the Applied Data Science 1 module.  
The work focuses on exploratory analysis and visualisation and does not include predictive modelling.
