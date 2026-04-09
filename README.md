# Used Car Price Analysis (CRISP-DM)

## Overview

This project analyzes a large dataset of used cars to identify the key factors that influence vehicle prices. Using the CRISP-DM framework, the goal is to generate actionable insights for a used car dealership to optimize inventory selection and pricing strategy.

---

## Business Objective

A used car dealership wants to understand what features drive vehicle prices so they can:

* Stock high-value inventory
* Price vehicles effectively
* Improve profitability

---

## CRISP-DM Approach

This project follows the CRISP-DM (Cross-Industry Standard Process for Data Mining) methodology:

1. **Business Understanding** – Define pricing drivers problem
2. **Data Understanding** – Explore dataset and identify quality issues
3. **Data Preparation** – Clean data and prepare features
4. **Modeling** – Build regression models
5. **Evaluation** – Assess model performance and insights
6. **Deployment** – Provide business recommendations

---

## Dataset

* Source: Kaggle (Used Cars Dataset)
* Size: ~426,000 records
* Features include:

  * Price (target variable)
  * Year
  * Odometer (mileage)
  * Manufacturer
  * Fuel type
  * Transmission
  * Condition

---

## Tools & Technologies

* Python
* Pandas
* Scikit-learn
* Matplotlib / Seaborn
* Jupyter Notebook

---

## Modeling

Two regression models were built:

### Linear Regression

* RMSE: ~9907
* R²: ~0.52

### Ridge Regression

* RMSE: ~9907
* R²: ~0.52

Both models showed similar performance, explaining ~52% of price variation.

---

## Key Findings

### 1. Brand Drives Price

* Luxury brands (Ferrari, Tesla, Porsche) significantly increase price
* Lower-tier brands (Fiat, Mitsubishi, Kia) reduce value

### 2. Vehicle Condition Matters

* Poor or salvage condition significantly reduces price

### 3. Fuel Type Influence

* Diesel vehicles tend to have higher prices

### 4. Mileage and Age Impact

* Lower mileage and newer vehicles generally command higher prices

---

## Business Recommendations

### Inventory Strategy

* Prioritize premium brands (Tesla, Porsche, Land Rover)
* Maintain a mix of mid-range vehicles for steady sales

### Pricing Strategy

* Price based on brand strength and condition
* Adjust pricing for lower-value vehicles to ensure turnover

### Data Strategy

* Collect additional data such as:

  * Vehicle history
  * Trim level
  * Optional features

---

## Conclusion

Used car pricing is driven by a combination of brand, condition, and vehicle characteristics. By aligning inventory and pricing strategies with these insights, dealerships can improve profitability and competitiveness.

---

## Project Structure

* `prompt_II.ipynb` → Main analysis notebook
* `data/vehicles.csv` → Dataset
* `README.md` → Project summary

---
