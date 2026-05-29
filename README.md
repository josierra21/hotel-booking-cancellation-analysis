# Hotel Booking Cancellation Analysis

## Overview

This project explores hotel booking cancellation behavior and develops a machine learning model to predict whether a reservation will be canceled before a guest arrives.

Hotel cancellations create significant operational and financial challenges for the hospitality industry. Accurate cancellation predictions can help hotels improve occupancy forecasting, optimize room inventory, reduce revenue loss, and implement more effective customer retention strategies.

Using a hotel booking dataset containing over 119,000 reservation records, this project combines exploratory data analysis, feature engineering, and machine learning to identify the factors most strongly associated with booking cancellations.

---

## Business Problem

The growth of online travel agencies and flexible booking policies has contributed to rising hotel cancellation rates.

Hotels face challenges such as:

- Revenue loss from last-minute cancellations
- Inaccurate occupancy forecasting
- Inefficient staffing and resource allocation
- Difficulty managing room inventory

The objective of this project was to build a predictive model capable of identifying high-risk reservations before cancellation occurs.

---

## Dataset Source

### Hotel Bookings Analysis Dataset

Kaggle Dataset:

https://www.kaggle.com/datasets/thedevastator/hotel-bookings-analysis

Dataset Characteristics:

- Over 119,000 booking records
- City hotel and resort hotel reservations
- Guest demographics
- Booking details
- Reservation history
- Cancellation outcomes

### Target Variable

`is_canceled`

- 0 = Not Canceled
- 1 = Canceled

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Data Preparation

Several preprocessing steps were performed prior to modeling.

### Data Cleaning

- Removed duplicate records
- Removed columns with excessive missing values
- Filled missing values where appropriate
- Encoded categorical variables
- Standardized data formats

### Feature Engineering

Additional variables were created to improve modeling performance, including:

- Total guest count
- Encoded categorical features
- Derived booking characteristics

### Data Splitting

The dataset was divided into:

- 70% Training Data
- 30% Testing Data

Stratified sampling was used to preserve class balance between canceled and non-canceled reservations.

---

## Exploratory Data Analysis

Several visualizations were created to identify patterns associated with booking cancellations.

### Lead Time

Reservations made further in advance were significantly more likely to be canceled.

Lead time emerged as one of the strongest predictors in the final model.

### Special Requests

Guests who submitted multiple special requests were less likely to cancel their reservations.

Higher engagement appeared to indicate stronger booking commitment.

### Market Segment

Online Travel Agency (Online TA) bookings represented the largest booking segment and demonstrated elevated cancellation rates compared to several other booking channels.

### Hotel Type

Both city and resort hotels maintained similar show-up rates, although resort hotels demonstrated slightly more stable attendance patterns.

### Room Assignments

Most guests received the room type they originally reserved, though upgrades and downgrades occurred in certain room categories.

---

## Machine Learning Model

### Model Selection

A Random Forest Classifier was selected due to its:

- Strong classification performance
- Ability to handle mixed data types
- Resistance to overfitting
- Feature importance interpretation

### Model Parameters

- 100 Decision Trees
- Minimum Samples Leaf = 6
- Minimum Samples Split = 6
- Random State = 42

---

## Model Performance

| Metric | Value |
|----------|----------|
| Accuracy | 83% |
| Precision (Canceled) | 78% |
| Recall (Canceled) | 53% |
| F1 Score (Canceled) | 0.63 |

The model performed particularly well at identifying reservations that would not be canceled while still providing useful predictive power for cancellation detection.

---

## Key Findings

- Longer lead times were associated with higher cancellation risk.
- Guests submitting multiple special requests were less likely to cancel.
- Online travel agency bookings accounted for the largest share of reservations and exhibited elevated cancellation rates.
- Most guests received the room type they originally reserved, though room reassignment occurred in certain cases.
- Customer demographics, booking timing, and market segment were important predictors of cancellation behavior.

---

## Most Important Features

Feature importance analysis identified the following variables as the strongest predictors:

1. Lead Time
2. Month-Year
3. Country
4. Market Segment
5. Total Special Requests
6. Average Daily Rate (ADR)
7. Deposit Type
8. Previous Cancellations

These findings suggest that booking timing, customer characteristics, and reservation behavior play major roles in cancellation risk.

---

## Business Impact

The model can help hotels:

- Predict cancellation risk before arrival
- Improve occupancy forecasting
- Optimize room inventory management
- Reduce revenue loss
- Improve overbooking strategies
- Develop targeted customer retention campaigns
- Identify high-risk reservations for proactive intervention

For example, reservations with long lead times could be flagged for follow-up communication, loyalty incentives, or modified cancellation policies.

---

## Future Improvements

Potential enhancements include:

- XGBoost and Gradient Boosting models
- Hyperparameter optimization
- Class imbalance techniques
- Customer segmentation analysis
- Real-time prediction deployment
- Integration with hotel reservation systems

---
