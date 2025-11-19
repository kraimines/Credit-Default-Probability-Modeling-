# Credit Default Probability Modeling

This project focuses on building a machine learning model to predict the probability of credit default for businesses based on their financial and qualitative data. The entire workflow, from data preprocessing to model evaluation, is implemented in the Jupyter Notebook `Credit Default Probability Modeling.ipynb`.

## Project Overview

The primary goal is to develop a robust predictive model that can accurately identify companies at risk of defaulting on their credit obligations. This involves several key stages:

-   **Data Loading and Cleaning:** Importing the dataset from `bdd.xlsx` and performing initial quality checks.
-   **Exploratory Data Analysis (EDA):** Analyzing the distribution of the target variable (`defaut`), visualizing correlations, and understanding the relationships between features.
-   **Feature Engineering:** Creating a comprehensive set of financial ratios to enhance the predictive power of the model. These include liquidity, debt, profitability, efficiency, and growth ratios.
-   **Feature Selection:** Employing statistical methods like Chi-squared tests, ANOVA, and Information Value (IV) to select the most relevant features for prediction.
-   **Data Preprocessing:** Handling outliers, encoding categorical variables, and scaling numerical features to prepare the data for modeling.
-   **Modeling:** Training a Logistic Regression model to predict credit default.
-   **Evaluation:** Assessing the model's performance using metrics like accuracy and the ROC/AUC curve.

## Getting Started

### Prerequisites

-   Python 3.x
-   Jupyter Notebook or JupyterLab

### Installation

1.  Clone the repository or download the source code.
2.  Install the required Python libraries by running the following command in your terminal:

    ```sh
    pip install pandas matplotlib seaborn scikit-learn imbalanced-learn statsmodels openpyxl plotly
    ```

### Usage

1.  Place the dataset `bdd.xlsx` in the same directory as the notebook.
2.  Open the `Credit Default Probability Modeling.ipynb` notebook in Jupyter.
3.  Run the cells sequentially to execute the data analysis, model training, and evaluation pipeline.
