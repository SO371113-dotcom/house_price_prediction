# House price per aana Prediction in kathmandu valley

This is a machine learning project that predicts house prices per aana in kathmandu .

## What This Project Does
- Performs EDA , Cleans and processes house price data 
- Converts different area units (Ropani, Aana, Sqft) to standard Aana
- Extracts neighborhoods from addresses
- Encodes categories (City, Amenities, etc.)
- Trains 3 machine learning models (Linear Regression, Random Forest, XGBoost)
- Compares model performance

## Note 1 -
Some preprocessing steps (median imputation, neighbourhood frequency counts, encoders) were fitted on the full dataset before splitting; they use no target information, so the effect is expected to be small, but scores may be slightly optimistic. Rows were also filtered by price per Aana before splitting.
## Note 2-
The dataset consisted of 94.5 % kathmandu valley data and terai data was too small. Therefore, only kathmandu valley data is being worked here in this code. Although, Code and config.py contains terai component code blocks and terai conversions respectively , it remains inactive in overall code , and code explicitly works for kathmandu valley.    

## Files in This Project

- .gitignore – Specifies files and directories that Git should ignore, such as unnecessary files and local configuration files.

- Dataset – The original dataset is not included in this repository. You can download it from https://www.kaggle.com/datasets/sagyamthapa/nepali-housing-price-dataset

- config.py – Contains project settings, configuration parameters, and constants.

- house_price_prediction.ipynb – Main Jupyter Notebook containing the data analysis, preprocessing, and machine learning workflow.

- requirements.txt – Lists the Python libraries required to run the project.

- README.md – Provides project information and instructions for setup and execution.

## How to Use

- Clone or download this repository.

- Install the required Python libraries:

- pip install -r requirements.txt

- Download the original dataset from the Kaggle link provided above.

- Place the dataset in the appropriate project directory and ensure its file path matches the path specified in the project   configuration.

- Open house_price_prediction.ipynb in Jupyter Notebook or JupyterLab.

- Run the note

## Results
- Linear Regression: 14.9% R^2 score
- Random Forest: 36.5% R^2 score
- XGBoost: 30.8% R^2 score 

## Author
Dipesh Pandey
