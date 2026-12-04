# Titanic Survival Analysis

A Python Exploratory Data Analysis (EDA) project that analyzes the Titanic dataset to understand survival patterns based on gender, passenger class, age, fare, and other numeric features.

## Project Overview

This project uses Object-Oriented Programming and a menu-driven interface. The `TitanicAnalysis` class loads a Titanic CSV dataset and performs data exploration, missing-value analysis, survival analysis, fare analysis, correlation analysis, and visualization.

## Features

- Load a Titanic CSV dataset
- Display dataset shape, columns, data types, and sample rows
- Check and visualize missing values
- Analyze survival counts
- Analyze survival by gender
- Analyze survival by passenger class
- Analyze survival by age group
- Analyze fare distribution and average fare by survival
- Calculate survival and non-survival percentages
- Create a correlation heatmap
- Display final conclusions
- Exit the program

## Requirements

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn
```

## Required CSV Columns

The program expects the Titanic dataset to include at least these columns:

| Column | Data Type | Description |
|---|---|---|
| `survived` | Integer | `0` means not survived, `1` means survived |
| `sex` | Text | Passenger gender, usually `male` or `female` |
| `pclass` | Integer | Passenger class: `1`, `2`, or `3` |
| `age` | Float | Passenger age |
| `fare` | Float | Ticket fare |

Example CSV structure:

```csv
survived,pclass,sex,age,fare
0,3,male,22.0,7.25
1,1,female,38.0,71.2833
1,3,female,26.0,7.925
```

## How to Run

1. Save the Python code in a file, for example:

   ```bash
   titanic_analysis.py
   ```

2. Save the Titanic CSV dataset in the same folder or provide its full path.

3. Open a terminal or command prompt.

4. Run the program using:

   ```bash
   python titanic_analysis.py
   ```

   On some systems, you may need to use:

   ```bash
   python3 titanic_analysis.py
   ```

## Main Menu

| Option | Description |
|---|---|
| `1` | Load Titanic dataset |
| `2` | Show basic information |
| `3` | Check missing values |
| `4` | Show survival count |
| `5` | Analyze survival by gender |
| `6` | Analyze survival by passenger class |
| `7` | Analyze survival by age |
| `8` | Analyze fare |
| `9` | Show survival percentage |
| `10` | Perform correlation analysis |
| `11` | Show final conclusion |
| `12` | Exit |
| Any other value | Shows an invalid-choice message |

## Libraries Used

| Library | Purpose |
|---|---|
| `pandas` | Loads and analyzes the CSV dataset |
| `numpy` | Supports numerical operations |
| `matplotlib.pyplot` | Creates charts and visualizations |
| `seaborn` | Creates statistical charts such as count plots, box plots, and heatmaps |

Pandas reads CSV files into a DataFrame using `read_csv()`, supports statistical calculations, grouping, cross-tabulation, and plotting integration with Matplotlib. [81][82][87]

## Load Data

Select option `1` and enter the CSV file path.

Example:

```text
Enter Titanic CSV file path: titanic.csv
```

The program loads the file using:

```python
pd.read_csv(file_path)
```

It then displays:

- The first five rows
- Dataset shape
- Number of rows and columns

If the file is not found, the program displays an error message using exception handling. [81][82]

## Basic Information

This option displays:

- Dataset shape
- Column names
- Data types
- First five rows
- Statistical summary using `describe(include="all")`

The `describe()` function provides summary statistics such as count, mean, standard deviation, minimum, maximum, and percentiles for numeric columns.

## Missing Values

The program calculates missing values using:

```python
self.df.isnull().sum()
```

It displays:

- Missing values in each column
- Total missing values
- A heatmap showing where missing values appear

The heatmap is created using:

```python
sns.heatmap(self.df.isnull(), cbar=False)
```

## Survival Count

The program counts how many passengers survived and how many did not survive.

```text
survived
0    549
1    342
```

It also creates a count plot using:

```python
sns.countplot(data=self.df, x="survived")
```

## Survival by Gender

The program creates a cross-tabulation between gender and survival using:

```python
pd.crosstab(self.df["sex"], self.df["survived"])
```

It also creates a grouped count plot showing survival results for male and female passengers.

`crosstab()` calculates a frequency table for two or more categorical factors. [83][84][88]

## Survival by Passenger Class

The program analyzes survival by passenger class:

```text
Passenger Class 1, 2, and 3
```

It creates a cross-tabulation and count plot using:

```python
pd.crosstab(self.df["pclass"], self.df["survived"])
sns.countplot(data=self.df, x="pclass", hue="survived")
```

## Survival by Age

The program divides passengers into age groups:

| Age Range | Age Group |
|---|---|
| `0-12` | Child |
| `12-18` | Teenager |
| `18-30` | Young Adult |
| `30-50` | Adult |
| `50-100` | Senior |

It uses:

```python
pd.cut()
```

The `cut()` function converts continuous values, such as age, into discrete categories or bins. [83][84]

## Fare Analysis

The program calculates:

- Average fare
- Minimum fare
- Maximum fare
- Average fare for survived passengers
- Average fare for non-survived passengers

It also creates a box plot using:

```python
sns.boxplot(data=self.df, x="survived", y="fare")
```

The box plot helps show the fare distribution, median, spread, and possible outliers.

## Survival Percentage

The program calculates:

- Total passengers
- Number of survivors
- Number of non-survivors
- Survival percentage
- Non-survival percentage

The formulas are:

\[
\text{Survival Percentage} = \frac{\text{Survived}}{\text{Total Passengers}} \times 100
\]

\[
\text{Non-Survival Percentage} = \frac{\text{Not Survived}}{\text{Total Passengers}} \times 100
\]

It also creates a pie chart showing the survival and non-survival distribution.

## Correlation Analysis

The program selects numeric columns and calculates correlation using:

```python
numeric_data = self.df.select_dtypes(include=np.number)
correlation = numeric_data.corr()
```

It then displays a heatmap:

```python
sns.heatmap(correlation, annot=True, cmap="coolwarm", fmt=".2f")
```

The heatmap shows how strongly numeric columns are related to each other.

## Final Conclusion

The program provides general conclusions about Titanic survival:

- Gender had a strong influence on survival.
- Female passengers generally had a higher survival rate than male passengers.
- Passenger class influenced survival.
- First-class passengers generally had better survival chances.
- Age influenced survival, with children often having better chances.
- Fare was related to passenger class.
- Overall, more passengers did not survive than survived.

## Important Notes

- The program expects lowercase column names: `survived`, `sex`, `pclass`, `age`, and `fare`.
- If the CSV column names are different, the program may show a `KeyError`.
- Missing age values may affect the age-group analysis.
- The program displays charts using `plt.show()`.
- The dataset must be loaded before selecting options `2` to `11`.

## Future Improvements

- Add an option to handle missing age values
- Save charts as PNG files
- Add survival analysis by embarked location
- Add family-size analysis
- Add machine-learning survival prediction
- Export analysis results to a CSV or Excel file

## License

This project is for educational purposes.
