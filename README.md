# Final_project

Titanic Survival Analysis
Project Overview
This project performs Exploratory Data Analysis (EDA) on the Titanic passenger dataset to understand which factors were associated with passenger survival.
The project uses Pandas, Matplotlib, and Seaborn for data handling and visualization.
Objectives
Load and inspect the Titanic dataset.
Identify and handle missing values.
Remove duplicate records.
Calculate the overall survival rate.
Compare survival by gender and passenger class.
Explore age, ticket fare, family size, and embarkation point.
Visualize numerical correlations with a heatmap.
Export the cleaned dataset as a CSV file.
Technologies and Libraries
Library                             Purpose
Pandas                              Loading, cleaning, filtering, grouping, and analyzing data
Matplotlib                          Creating and displaying charts
Seaborn                             Creating statistical visualizations such as count plots, bar plots, histograms, box plots, and heatmaps
pathlib                             Checking whether the dataset file exists
Project Files
Keep the following files in the same folder:
Titanic_Survival_Analysis/
│
├── main.py
├── train.csv
└── 2019.csv             # Created after successful execution
train.csv should be the Kaggle Titanic training dataset. The code also attempts to load Seaborn's built-in Titanic dataset if train.csv is not found and an internet connection is available.
Installation
Install Python 3 and open the project folder in VS Code.
Open the VS Code terminal and run:
python -m pip install pandas matplotlib seaborn
How to Run
Save the Python program as main.py.
Place the Titanic dataset file named train.csv in the same folder as main.py.
Open the project folder in VS Code.
Open the terminal and run:
python main.py
The program prints dataset information and analysis results. It also opens the visualizations one after another.
Analysis and Visualizations
The program includes:
Dataset overview -- displays the first five rows, dataset dimensions, column information, and statistical summary.
Data cleaning -- fills missing age and fare values with their medians, fills missing embarkation values with the mode when possible, and removes duplicate rows.
Overall survival -- counts passengers who survived and did not survive, and calculates the overall survival percentage.
Gender-wise survival -- compares survival rates for female and male passengers.
Passenger class analysis -- compares survival rates across passenger classes.
Age analysis -- displays age statistics and an age distribution chart grouped by survival.
Fare analysis -- uses a box plot to compare ticket fares by survival outcome.
Family size analysis -- calculates family size from siblings/spouses and parents/children aboard, then compares survival rates.
Embarkation analysis -- compares passenger counts and survival outcomes by embarkation point.
Gender and class comparison -- compares survival rates by both passenger class and gender.
Correlation heatmap -- visualizes correlations between numeric columns.
Output
After the program runs successfully, it saves the cleaned dataset to:
2019.csv
The output file name is 2019.csv because that is the filename used in the supplied Python code. To save it as titanic_cleaned.csv instead, change:
df.to_csv("2019.csv", index=False)
to:
df.to_csv("titanic_cleaned.csv", index=False)
Important Notes and Troubleshooting
Dataset error: If the program reports missing columns, check that train.csv is the Titanic dataset and includes columns such as Survived, Pclass, Sex, Age, and Fare. The code converts column names to lowercase before analysis.
Syntax error near the heatmap: In the supplied code, there is an extra standalone a immediately after plt.figure(figsize=(11, 8)). Delete that a; otherwise Python will raise a NameError.
Seaborn errorbar error: If your installed Seaborn version does not recognize errorbar=None, update Seaborn with python -m pip install --upgrade seaborn. Alternatively, in the affected sns.barplot() calls, replace errorbar=None with ci=None when using an older Seaborn version.
Charts do not appear: Run the program in a Python environment that supports Matplotlib windows, or use a Jupyter Notebook and execute the cells there.
Dataset fallback: Seaborn's built-in dataset loading may require internet access, depending on your Seaborn version and cache.
Conclusion
This project demonstrates how Python data-analysis libraries can be used to explore the Titanic passenger dataset. It investigates survival patterns across several passenger characteristics and presents the findings through statistical summaries and visualizations.
The results describe associations in the dataset; they do not by themselves prove that any one factor caused survival.
