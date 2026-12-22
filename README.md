\### House Price Prediction



\## Overview

it is a data-driven house price prediction project that estimates residential property prices in Chennai based on key property features.



The project combines data preprocessing, regression modelling, and an interactive Streamlit interface to provide estimated property prices.



\## Objectives

\- Estimate house prices using property details.

\- Analyze the impact of location on property prices.

\- Understand the relationship between area and price.

\- Build an interactive and user-friendly prediction system.



\## Technologies Used

\- Python

\- NumPy

\- Pandas

\- Streamlit

\- Joblib



\## Dataset Description



The dataset contains 500 Chennai property records with the following features:



| Feature | Description |

|---|---|

| Location | Property location |

| Total\_Area | Property area in sq. ft. |

| Baths | Number of bathrooms |

| Balcony | Balcony availability |

| Price\_INR | Property price in Indian Rupees |



\## Methodology



1\. Data collection and preprocessing.

2\. Handling missing values.

3\. Grouping less frequent locations into an "Other" category.

4\. Encoding categorical variables.

5\. Splitting data into training and testing sets.

6\. Applying logarithmic transformation to house prices.

7\. Training a Linear Regression model using NumPy.

8\. Evaluating model performance.



\## Model Performance



| Evaluation Metric | Result |

|---|---:|

| Mean Absolute Error (MAE) | ₹40,65,513.64 |

| R² Score | 0.5398 |



\*Evaluation is based on one 80/20 train-test split. Predictions are estimates and may differ from actual market prices.\*



\## Key Features



\- Interactive house price prediction.

\- Chennai location selection.

\- Property area and bathroom inputs.

\- Balcony availability selection.

\- Estimated price displayed in Indian Rupees.

\- Simple and attractive user interface.

