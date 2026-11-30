# CargoSense — AI-Powered Smart Logistics Optimization

## Project Overview

CargoSense is an AI-powered logistics optimization project designed to identify **Partially Loaded Trucks (PTL)** and recommend suitable SKU combinations to improve truck utilization. It combines demand analysis, inventory availability, route compatibility, and predictive modeling to support better truck-loading and dispatch decisions.

## Datasets

1. **Dataset 1 — Supply Chain Dataset:** [https://www.kaggle.com/datasets/amirmotefaker/supply-chain-dataset]
2. **Dataset 2 — Smart Logistics Dataset:** [https://www.kaggle.com/datasets/ziya07/smart-logistics-supply-chain-dataset]

## Project Pipeline

**Source Datasets → Data Cleaning → Product Preparation → Logistics Data by schemas → Ode dataset and pportunity Detection → Opportunity Analysis → Predictive Modeling → Optimization and Recommendations**

## Phase-wise Summary

### Phase 1 — Project Setup and Problem Understanding
Defined the logistics optimization problem, project objectives, and the PTL-to-FTL conversion approach. Established the overall workflow for identifying and evaluating truck-loading opportunities.

### Phase 2 — Data Cleaning and EDA
Cleaned the source datasets, handled missing values and inconsistencies, and performed exploratory data analysis. Prepared structured datasets for subsequent processing.

### Phase 3 — Product Dataset Preparation [Notebook 3]
Prepared the product catalog by assigning physical attributes and warehouse information. Organized product data to support inventory, capacity, and compatibility calculations. 

### Phase 4 — Operational Dataset schemas separated by entities
Created a logistics ecosystem containing products, trucks, routes, orders, shipments, inventory, planning snapshots, and demand history. Validated and analyzed the generated CSV tables to check their consistency and understand the simulated operations.

### Phase 5 — EDA on phase 4. Merged


### Phase 6 — Opportunity Detection Engine (ODE) Dataset [Notebook 4]
Built the opportunity dataset by identifying partially loaded truck shipments and generating feasible candidate SKU combinations. Conditional operational outcomes to create the `Became_FTL` target label for later predictive modeling.

### Phase 7 — Demand, Inventory and Opportunity Analysis [Notebook 7]
Analyzed the generated opportunities using demand, inventory, truck utilization, and candidate SKU features. Compared opportunities that became FTL with those that did not and shortlisted features for baseline machine-learning models.

### Phase 8 — Feature engineering for baseline models [Notebook 8]
Feature engineering for baseline models. 

### Phase 9 — ML Models Training [Individual Notebooks]

1. **Random Forest (RF)**
2. **XGBoost (XG)**
3. **AdaBoost**
4. **Naive Bayes**

### Interactive Streamlit Dashboard

**Model Comparison & Analytics:** Built an interactive Streamlit dashboard featuring performance metrics, evaluation charts, and side-by-side comparisons across all four models (Random Forest, XGBoost, AdaBoost, and Naive Bayes) to identify the optimal model for CargoSense's Opportunity Detection Engine.




