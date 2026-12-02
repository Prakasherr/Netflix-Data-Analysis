# Netflix Data Analysis Using Python

## Project Description

This project focuses on Exploratory Data Analysis (EDA) of the Netflix Movies and TV Shows dataset using Python. The main objective is to analyze Netflix content, identify trends, explore content distribution, and generate meaningful business insights through data analysis and visualization.

The project uses Python libraries such as NumPy, Pandas, Matplotlib, Seaborn, and Statistics to perform data cleaning, data transformation, statistical analysis, and visualization.

## Dataset Information

- **Dataset Name:** Netflix Movies and TV Shows
- **File Name:** `netflix_titles.csv`
- **Total Records:** 8,807
- **Total Columns:** 12

### Dataset Columns

- show_id
- type
- title
- director
- cast
- country
- date_added
- release_year
- rating
- duration
- listed_in
- description

## Technologies and Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Statistics
- SciPy
- Jupyter Notebook

## Project Workflow

### 1. NumPy Analysis
- Created arrays using release years.
- Calculated minimum, maximum, mean, and median.
- Calculated standard deviation.
- Identified titles released after 2015.
- Performed Min-Max normalization.
- Analyzed movie durations.

### 2. Pandas Data Analysis
- Loaded and explored the Netflix dataset.
- Checked rows, columns, and data types.
- Identified and handled missing values.
- Removed duplicate records.
- Converted date columns into datetime format.
- Extracted month and year.
- Analyzed movies, TV shows, countries, directors, and genres.

### 3. Matplotlib Visualization
- Movies vs TV Shows bar chart.
- Yearly content release line chart.
- Top 10 countries horizontal bar chart.
- Movies vs TV Shows pie chart.
- Movie duration histogram.
- Netflix content growth chart.
- Top 10 directors chart.
- Multiple subplot visualizations.

### 4. Seaborn Visualization
- Content type count plot.
- Content rating count plot.
- Top 10 countries bar plot.
- Movie duration histogram with KDE.
- Movie duration box plot.
- Country-wise movie duration violin plot.
- Correlation heatmap.
- Pair plot.
- Content added by year and type.

### 5. Statistical Analysis
- Mean and median.
- Mode.
- Variance and standard deviation.
- Quartiles (Q1, Q2, Q3).
- Interquartile Range (IQR).
- Outlier detection.
- Skewness and kurtosis.
- Random sampling.
- 95% confidence interval.

### 6. Business Analysis
- Compared Movies and TV Shows.
- Identified top content-producing countries.
- Analyzed yearly content growth.
- Identified popular genres.
- Compared recent and older content.
- Analyzed content ratings.
- Studied average movie duration.
- Identified top directors.
- Examined Netflix content trends.
- Provided business recommendations.

## Key Business Questions

1. Is Netflix focusing more on Movies or TV Shows?
2. Which countries contribute the most content?
3. Which years experienced the highest content growth?
4. What are the most popular content genres?
5. Is Netflix adding more recent content or older content?
6. Which content ratings are most common?
7. What is the typical duration of a Netflix movie?
8. Which directors contributed the most titles?
9. How has Netflix's content library changed over time?
10. What recommendations can be given to Netflix?

## Project Structure

```text
Netflix-Data-Analysis/
│
├── netflix_titles.csv
├── Netflix_Data_Analysis.ipynb
├── netflix_cleaned.csv
│
├── netflix_charts/
│   ├── chart1.png
│   ├── chart2.png
│   ├── chart3.png
│   ├── chart4.png
│   ├── chart5.png
│   └── chart6.png
│
└── README.md
```

## How to Run This Project

**Step 1:** Clone this repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2:** Install the required libraries.

```bash
pip install numpy pandas matplotlib seaborn scipy
```

**Step 3:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 4:** Open `Netflix_Data_Analysis.ipynb`.

**Step 5:** Run all cells sequentially.

## Key Learnings

- Data cleaning and preprocessing.
- Working with NumPy arrays.
- Data manipulation using Pandas.
- Data visualization using Matplotlib and Seaborn.
- Descriptive and inferential statistics.
- Exploratory Data Analysis (EDA).
- Business insight generation.

## Conclusion

This project demonstrates how Python can be used to analyze real-world datasets and extract meaningful insights. Through data cleaning, statistical analysis, and visualization, the Netflix dataset provides useful information about content distribution, release trends, countries, genres, and movie durations.

The project helped improve practical skills in Python programming, data analysis, visualization, and statistical interpretation.

## Author

**Prakash G**

**Domain:** Data Analytics

**Tools:** Python | NumPy | Pandas | Matplotlib | Seaborn | Statistics
