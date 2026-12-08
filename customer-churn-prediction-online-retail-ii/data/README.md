# Data

The raw dataset is not redistributed here. Download Online Retail II from the UCI Machine Learning
Repository: https://archive.ics.uci.edu/dataset/502/online+retail+ii
(licensed under CC BY 4.0; donor: Daqing Chen). Unzip it and place online_retail_II.xlsx in data/
before running notebook 01.

## Derived files in data/processed
The parquet files in data/processed are adaptations of Online Retail II (CC BY 4.0). Changes made:
cleaning and reversal matching, customer-snapshot construction, churn labelling, feature engineering,
temporal splitting, and SHAP values. They keep the numeric CustomerID codes of the original dataset;
no names or contact details are included. Row-level transaction files are not included and can be
rebuilt with notebooks 02 and 03.

## Reference
D. Chen, S. L. Sain, and K. Guo, "Data mining for the online retail industry: A case study of RFM
model-based customer segmentation," Journal of Database Marketing & Customer Strategy Management,
vol. 19, no. 3, pp. 197-208, 2012.
