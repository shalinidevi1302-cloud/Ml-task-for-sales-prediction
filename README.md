# Superstore Dataset Analysis

## Project Overview

Superstore Dataset Analysis is a data analysis project using Python and Pandas. The project focuses on exploring and understanding the Superstore dataset to gain insights into sales data.

## Objectives

- Load and explore the Superstore dataset.
- Display the first and last few records.
- Understand dataset structure and information.
- Generate statistical summaries.
- Extract and analyze the Sales column.
- Identify the number of rows and columns in the dataset.

## Dataset

**Dataset Name:** Sample - Superstore.csv

The dataset is used to perform basic data exploration and analysis using Pandas.

## Technologies Used

- Python
- Pandas
- Jupyter Notebook
- Visual Studio Code

## Libraries Used

```python
import pandas as pd
```

## Data Loading

```python
df = pd.read_csv("Sample - Superstore.csv", encoding="latin1")
```

## Data Exploration

The following Pandas functions are used in this project:

| Function | Description |
|---|---|
| `df.head()` | Displays the first five rows |
| `df.tail()` | Displays the last five rows |
| `df.info()` | Displays dataset information |
| `df.describe()` | Generates statistical summary |
| `df.shape` | Returns the number of rows and columns |
| `df.columns` | Displays column names |
| `df['Sales'].head()` | Displays the first five Sales values |
| `df['Sales'].shape` | Returns the shape of the Sales column |

## Project Workflow

1. Import Pandas library.
2. Load the Superstore CSV dataset.
3. Explore the dataset using head() and tail().
4. Check dataset information using info().
5. Generate statistical summaries using describe().
6. Extract the Sales column.
7. Check the dataset dimensions using shape.

## How to Run

1. Download or clone the project.
2. Open Visual Studio Code.
3. Open the Jupyter Notebook.
4. Install Pandas if required.

```bash
pip install pandas
```

5. Place the CSV dataset in the project folder.
6. Run the notebook cells one by one.

## Conclusion

This project provides practical experience in using Python and Pandas for basic data analysis. It helps understand dataset loading, data exploration, statistical summaries, and column selection.
