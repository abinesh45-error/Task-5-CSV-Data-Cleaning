# Task 5 – Import and Clean CSV Datasets

## Project Overview
This project demonstrates how to import, clean, and analyze a CSV dataset using Python and Pandas.

## Dataset Details
- **Dataset Name:** Iris Dataset
- **Dataset Source:** [UCI Iris Dataset](https://archive.ics.uci.edu/dataset/53/iris)
- **Total Records:** 150
- **Total Columns:** 5

## Dataset Column Descriptions
| Column Name | Description |
|---|---|
| sepal_length | Length of the flower sepal in cm |
| sepal_width | Width of the flower sepal in cm |
| petal_length | Length of the flower petal in cm |
| petal_width | Width of the flower petal in cm |
| species | Name of the Iris flower species |

## Technologies Used
- Python
- Visual Studio Code
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib

## Tasks Performed
1. Selected and imported the Iris dataset.
2. Displayed the first five rows using `df.head()`.
3. Checked the dataset dimensions using `df.shape`.
4. Handled a different CSV separator using `sep=";"`.
5. Checked column data types.
6. Cleaned the dataset and saved it as `Iris_Cleaned.csv`.
7. Created visualizations using Matplotlib.

## Visualizations
1. Petal Length vs Petal Width – Scatter Plot.
2. Average Petal Length by Species – Bar Chart.

## Key Findings
1. Setosa flowers have the smallest petal length and width.
2. Versicolor flowers have medium petal measurements.
3. Virginica flowers have the largest petal length and width.
4. Petal length and petal width show a positive relationship.
5. Average petal length differs among the three flower species.

## Project Files
- `Task5_CSV_Data_Cleaning.ipynb` – Jupyter Notebook containing the code and outputs.
- `Iris_Cleaned.csv` – Cleaned dataset.
- `Iris_Semicolon.csv` – CSV file used to demonstrate separator handling.

## Conclusion
Successfully imported, cleaned, and analyzed the Iris dataset using Python, Pandas, and Matplotlib.
