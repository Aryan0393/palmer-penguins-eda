# Palmer Penguins – Exploratory Data Analysis (EDA)

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the Palmer Penguins dataset using Python.

The objective is to explore penguin characteristics, identify patterns across different species, handle missing values, and understand relationships between numerical features through statistical analysis and data visualization.

## Dataset

The dataset contains information about three penguin species:

- Adelie
- Chinstrap
- Gentoo

Some of the features explored include:

- Species
- Island
- Bill length and bill depth
- Flipper length
- Body mass
- Sex

## Project Objectives

- Understand the structure and characteristics of the dataset.
- Identify and handle missing values.
- Perform statistical analysis on numerical features.
- Detect potential outliers using the IQR method.
- Explore relationships using correlation analysis.
- Visualize patterns and differences across penguin species.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Analysis Performed

1. **Data Loading and Exploration:** Examined dataset dimensions, column types, descriptive statistics, and missing values.
2. **Data Cleaning:** Explored missing-value handling using row removal and median imputation.
3. **Statistical Analysis:** Examined numerical distributions and summary statistics.
4. **Outlier Detection:** Applied the Interquartile Range (IQR) method to body mass.
5. **Correlation Analysis:** Used correlation coefficients and a heatmap to understand relationships between numerical features.
6. **Data Visualization:** Created visualizations, including distribution plots, comparison plots, and a pair plot.

## Key Findings

- The dataset contains three penguin species: Adelie, Chinstrap, and Gentoo.
- Gentoo penguins generally have higher body mass and longer flippers.
- Flipper length and body mass show a strong positive correlation (approximately 0.87).
- No body-mass observations were flagged as outliers using the 1.5 × IQR rule.
- Physical characteristics vary across the three penguin species.

## Project Structure

```text
palmer-penguins-eda/
│
├── data/
│   └── penguins.csv
│
├── notebooks/
│   └── pandas_analysis_notebook.ipynb
│
├── visualizations/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run This Project

### 1. Clone the repository

```bash
git clone https://github.com/Aryan0393/palmer-penguins-eda.git
cd palmer-penguins-eda
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
```

### 3. Activate the virtual environment

For macOS/Linux:

```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `notebooks/pandas_analysis_notebook.ipynb` and run the notebook cells.

## Learning Outcomes

Through this project, I gained practical experience in:

- Data exploration and cleaning using Pandas.
- Working with missing values.
- Understanding statistical measures and distributions.
- Detecting potential outliers using IQR.
- Interpreting correlation coefficients.
- Creating meaningful visualizations using Matplotlib and Seaborn.

## Future Improvements

- Perform deeper statistical analysis across species.
- Explore additional feature relationships.
- Add more detailed visualizations.
- Build an interactive dashboard to present the findings.