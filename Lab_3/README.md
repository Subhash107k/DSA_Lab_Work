🚢 Lab 3 – Titanic Data Analysis and Preprocessing

← Back to Main README

📌 Overview

This laboratory focuses on Exploratory Data Analysis (EDA), Data Cleaning, Data Preprocessing, Feature Engineering, and Data Visualization using the Titanic passenger dataset.

The objective is to understand the dataset, identify data quality issues, handle missing values, transform categorical and numerical features, and visualize meaningful patterns to gain insights into passenger demographics, ticket fares, and survival.

🎯 Objectives
Load and explore a real-world dataset using Pandas.
Understand dataset structure, data types, and descriptive statistics.
Identify and handle missing values and duplicate records.
Analyze numerical and categorical features.
Apply label encoding and one-hot encoding to categorical variables.
Perform feature engineering by creating age groups.
Apply Min-Max Scaling and Standardization to numerical features.
Detect and analyze potential outliers.
Create visualizations to understand distributions and relationships.
Export the processed dataset as a CSV file.
📂 Folder Structure
File	Description
lab.ipynb	Jupyter Notebook containing data exploration, cleaning, preprocessing, feature engineering, and visualization
titanic_final.csv	Exported Titanic dataset containing cleaned and engineered features
README.md	Project documentation and summary of Lab 3
📊 Dataset Information

Dataset: Titanic Passenger Dataset

Source: Data Science Dojo GitHub Dataset

Total passengers: 891
Original columns: 12
Processed dataset: 891 rows × 16 columns

The dataset contains passenger information such as:

PassengerId
Survived
Pclass
Name
Sex
Age
SibSp
Parch
Ticket
Fare
Cabin
Embarked
📘 Topics Covered
1. Data Loading and Inspection

Loaded the Titanic dataset using Pandas and examined its structure.

Functions used:

pd.read_csv()
df.head()
df.tail()
df.shape
df.info()
df.describe()
df.dtypes
2. Missing Value Analysis

Identified missing values in the dataset.

Column	Missing Values
Age	177
Cabin	687
Embarked	2

Techniques used:

df.isnull().sum()
df.isnull().mean()
fillna()
drop()

Missing values were handled as follows:

Age: Filled using the median.
Embarked: Filled using the mode.
Cabin: Dropped due to a high percentage of missing values.
3. Descriptive Statistical Analysis

Calculated statistical measures to understand numerical features.

Measures included:

Mean
Median
Mode
Minimum and Maximum
Variance
Standard Deviation
Quartiles (25%, 50%, 75%)
Unique value counts
Duplicate record counts
4. Data Encoding

Converted categorical variables into numerical representations for machine learning compatibility.

Label Encoding:

Converted Sex into numerical values.
Created a new feature called Sex_Encoded.

One-Hot Encoding:

Converted Embarked into dummy variables.
Created Embarked_Q and Embarked_S.
Used drop_first=True to avoid redundant dummy columns.
5. Feature Engineering

Created additional features to improve the dataset.

Age_Group: Categorized passengers into different age groups.
Age_Normalized: Applied Min-Max Scaling to Age.
Fare_Normalized: Applied Min-Max Scaling to Fare.
Age_Standardized: Applied Standardization to Age.
Fare_Standardized: Applied Standardization to Fare.
6. Feature Scaling

Applied two common numerical scaling techniques.

Technique	Method	Purpose
Min-Max Scaling	MinMaxScaler()	Scales values between 0 and 1
Standardization	StandardScaler()	Transforms features to mean 0 and standard deviation 1
7. Data Visualization

Used Matplotlib and Seaborn to explore passenger distributions and relationships.

Visualizations included:

Age distribution histogram.
Passenger count by sex.
Passenger count by passenger class.
Passenger count by age group.
Age versus Fare scatter plot.
Fare distribution and outlier box plot.
Survival comparison visualizations.
Numerical feature correlation heatmap.
8. Outlier Detection

Explored potential outliers in numerical features, particularly Fare.

Used box plots and statistical techniques to understand unusual observations.

9. Data Export

Exported the processed dataset into CSV format using Pandas.

python
p.to_csv("titanic_final.csv", index=False)

🛠️ Technologies and Libraries
Library	Purpose
Python	Main programming language
Pandas	Data loading, cleaning, and manipulation
NumPy	Numerical computations
Matplotlib	Data visualization
Seaborn	Statistical visualization and correlation heatmaps
Scikit-learn	Label encoding and feature scaling
Jupyter Notebook	Interactive data analysis
⚠️ Known Notebook Issues

The saved notebook currently contains an error in the outlier-filtering section.

Issue 1: KeyError: 'c'

The outlier-filtering code references a column named c, which does not exist in the dataset.

Issue 2: Undefined Variables

Because the filtering operation fails:

The clean DataFrame is not created.
The final_features variable is not defined.
The subsequent clean[final_features] export operation fails.

Recommended Fixes:

Correct the column reference in the outlier-filtering code.
Remove duplicated outlier-filtering operations.
Define the final_features list before using it.
Execute the notebook cells in the correct order.
Verify the final dataset before exporting it.
▶️ How to Run
1. Clone the Repository
bash
git clone <your-repository-url>

2. Navigate to the Lab 3 Folder
bash
cd Lab3

3. Install Dependencies
bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter

4. Launch Jupyter Notebook
bash
jupyter notebook lab.ipynb

5. Execute the Notebook

Run the notebook cells sequentially from top to bottom.

Note: An active internet connection is required to download the original Titanic dataset from GitHub.

📌 Key Learning Outcomes

After completing this laboratory, the following concepts are understood:

Exploratory Data Analysis (EDA).
Missing value detection and treatment.
Descriptive statistical analysis.
Duplicate detection.
Categorical data encoding.
Feature engineering.
Min-Max Normalization.
Z-score Standardization.
Outlier detection.
Data visualization.
Data preprocessing using Scikit-learn.
Exporting processed datasets using Pandas.
🏁 Conclusion

This laboratory demonstrates a complete introductory data analysis and preprocessing workflow using the Titanic dataset.

It provides practical experience in inspecting real-world data, handling missing values, encoding categorical variables, scaling numerical features, detecting outliers, and visualizing patterns.

These techniques form an important foundation for further study in Data Science, Exploratory Data Analysis, and Machine Learning.

Lab 3 Status: Data exploration and preprocessing documented. Outlier-filtering and final feature-export issues remain to be corrected.