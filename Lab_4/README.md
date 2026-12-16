# Lab 4 – Correlation Analysis and Visualization

← [Back to Main README](../README.md)

## 1. Overview

This lab explores relationships between variables using Pandas, SciPy, Matplotlib, and Seaborn. It analyzes a small student-performance dataset and examines the relationship between passenger age and fare in Seaborn's Titanic dataset.

The lab uses scatter plots, regression lines, Pearson and Spearman correlation coefficients, correlation matrices, and heatmaps to understand relationships between variables.

## 2. Objectives

- Inspect a DataFrame's dimensions, data types, and descriptive statistics.
- Visualize relationships using scatter plots and regression lines.
- Calculate Pearson and Spearman correlation coefficients and their p-values.
- Create and interpret correlation matrices and heatmaps.
- Understand positive, negative, and zero correlation.
- Identify limitations of correlation analysis.
- Understand the difference between correlation and causation.

## Variable Types and Method Selection

Choose the analysis based on what a variable represents, not just how it is stored:

| Variable type | Meaning | Example |
| --- | --- | --- |
| Numerical | Measured or counted quantity | Marks, age, rainfall |
| Nominal | Unordered categories | Blood group, colour |
| Ordinal | Ordered categories | Low, medium, high |
| Identifier | Record label, not a measured value | Student roll number |

A value coded as `0` or `1` can still represent a category (for example, `survived`). Avoid averaging arbitrary category codes.

| Variable pair | First step | Method |
| --- | --- | --- |
| Numerical × numerical | Scatter plot | Pearson `r` for linear patterns or Spearman `rho` for monotonic patterns |
| Categorical × categorical | Contingency table | Chi-square independence test; report Cramer's V as effect size |

This notebook performs numerical association analyses; the categorical-pair workflow is introduced as a guide but is not calculated.

## 3. Notebook Contents

### A. Student Performance Analysis

The notebook creates a 10-row dataset containing three variables:

- `Study_Hours`
- `Marks`
- `Attendance`

It displays the dataset shape, data types, and descriptive statistics. It also visualizes study hours versus marks and attendance versus marks.

**Reported correlations with marks:**

| Variable pair | Pearson r | Spearman rho |
| --- | ---: | ---: |
| Study Hours vs Marks | 0.986 | 1.000 |
| Attendance vs Marks | 0.944 | 1.000 |

The Pearson correlation matrix also reports a 0.984 correlation between study hours and attendance.

**Interpretation:**

- Study hours and marks have a very strong positive linear relationship.
- Attendance and marks also have a very strong positive linear relationship.
- Spearman rho of 1.000 indicates a perfect positive rank relationship in the sample.
- These results do not prove that study hours or attendance directly cause higher marks.

**Limitation:** The dataset contains only 10 observations, and the values increase together by construction. Therefore, these results should not be treated as evidence of real-world causation.

### B. Titanic Passenger Age and Fare Analysis

The notebook loads Seaborn's Titanic dataset and selects the following columns:

- `age`
- `fare`
- `survived`
- `embarked`
- `sex`

It removes rows containing missing values in the selected columns using `dropna()`, leaving 712 complete observations from the original 891.

The scatter plot visualizes the relationship between passenger age and fare.

**Reported statistical results:**

| Statistic | Result |
| --- | ---: |
| Complete observations (n) | 712 |
| Pearson correlation (r) | 0.093 |
| P-value | 0.0129 |

**Interpretation:**

- The correlation of 0.093 indicates a very weak positive linear relationship between age and fare.
- The p-value of 0.0129 is below 0.05, indicating statistical significance at the 5% level.
- However, the relationship is extremely weak in practical terms.
- Statistical significance does not mean that age causes a higher fare.

The result applies to the filtered sample, not necessarily every passenger in the original dataset.

### C. Correlation Matrix and Heatmap

A correlation matrix displays correlation coefficients between numerical variables.

A heatmap represents those coefficients using different colours.

**Purpose:**

- Identify positive and negative relationships.
- Compare correlation strength.
- Detect highly correlated variables.
- Understand relationships between multiple numerical variables.

**Limitation of a heatmap:**

- It does not prove causation.
- It may hide nonlinear relationships.
- Outliers can affect correlation values.
- Small samples can produce unreliable results.
- It does not automatically show statistical significance.

Categorical variables such as `sex` and `embarked` are excluded from the ordinary Pearson correlation matrix.

## 4. Libraries Used

| Library | Purpose |
| --- | --- |
| Pandas | DataFrame creation and analysis |
| NumPy | Numerical operations |
| SciPy | Pearson and Spearman correlation tests |
| Matplotlib | Plotting and figure formatting |
| Seaborn | Scatter plots, regression plots, heatmaps, and datasets |

## 5. Important Statistical Concepts

### Pearson Correlation

Measures the strength and direction of a linear relationship between two numerical variables.

Its value ranges from -1 to +1.

### Spearman Correlation

Measures the strength and direction of a monotonic relationship using ranked values.

### P-value

Helps determine whether the observed correlation is statistically significant under the null hypothesis of zero population correlation.

A commonly used significance threshold is 0.05.

### Correlation vs Causation

Correlation means two variables are associated. Causation means a change in one variable produces a change in another.

Correlation alone cannot establish cause and effect.

## 6. Running the Notebook

Install the required libraries:

```bash
pip install pandas numpy scipy matplotlib seaborn jupyter
```

Launch the notebook:

```bash
jupyter notebook lab_4.ipynb
```

Seaborn may require an internet connection to download the Titanic dataset if it is not already cached.

## 7. Notebook Correction

The notebook previously contained a duplicate Titanic analysis cell with unintended indentation, causing:

`IndentationError: unexpected indent`

The invalid duplicate has been removed. The remaining Titanic analysis cell includes the scatter plot, sample size, Pearson correlation, p-value, and heatmap.

## 8. Conclusion

This lab demonstrates how to visualize and measure relationships between variables using scatter plots, Pearson and Spearman correlation, correlation matrices, and heatmaps.

The student-performance dataset demonstrates very strong constructed relationships, while the Titanic dataset shows a very weak positive relationship between age and fare.

Correlation is useful for identifying associations, but it does not establish causation. Results should always be interpreted considering sample size, data quality, outliers, and other influencing factors.

---

## 9. Lab Report

- [LaTeX source](Lab_4_Report.tex)
- [Compiled PDF report](Lab_Report_04_Correlation_Analysis_and_Visualization.pdf)

To recompile the report from this folder with pdfLaTeX:

```bash
pdflatex Lab_4_Report.tex
```

---

# 10. Important Viva and Presentation Questions with Answers

### Q1. What is correlation?

Correlation is a statistical method used to measure the strength and direction of the relationship between two variables.

### Q2. What are the types of correlation?

There are three basic types:

1. Positive correlation: Both variables move in the same direction.
2. Negative correlation: Variables move in opposite directions.
3. Zero correlation: No linear relationship is observed.

### Q3. What is Pearson correlation?

Pearson correlation measures the strength and direction of a linear relationship between two numerical variables.

### Q4. What is Spearman correlation?

Spearman correlation measures the strength and direction of a monotonic relationship using ranked data.

### Q5. What is the difference between Pearson and Spearman correlation?

Pearson measures linear relationships using original numerical values, whereas Spearman measures monotonic relationships using ranks.

### Q6. What does a correlation value of +1 mean?

It indicates a perfect positive correlation.

### Q7. What does a correlation value of -1 mean?

It indicates a perfect negative correlation.

### Q8. What does a correlation value of 0 mean?

It indicates no linear correlation, although a nonlinear relationship may still exist.

### Q9. What is a scatter plot?

A scatter plot is a graph that displays the relationship between two numerical variables using individual data points.

### Q10. What is a heatmap?

A heatmap is a graphical representation of numerical values using different colours. In this lab, it visualizes correlation coefficients.

### Q11. What is a correlation matrix?

A correlation matrix is a table showing correlation coefficients between multiple numerical variables.

### Q12. What is the meaning of p-value?

A p-value measures how compatible the observed result is with the null hypothesis. A small p-value provides evidence against the null hypothesis.

### Q13. What does p < 0.05 mean?

It indicates statistical significance at the 5% significance level, assuming the test's assumptions are satisfied.

### Q14. Can correlation prove causation?

No. Correlation only identifies an association. Additional research methods, such as controlled experiments or appropriate causal analysis, are needed to establish causation.

### Q15. Why should we not blindly trust a heatmap?

Because it can hide outliers, nonlinear relationships, confounding variables, and limitations caused by small sample sizes.

### Q16. Why do we use `dropna()`?

We use `dropna()` to remove rows containing missing values so that statistical calculations can be performed on complete observations.

### Q17. Why do we use `pearsonr()`?

It calculates the Pearson correlation coefficient and its corresponding p-value.

### Q18. Why do we use `spearmanr()`?

It calculates Spearman's rank correlation coefficient and its corresponding p-value.

### Q19. What does r = 0.093 mean in the Titanic dataset?

It indicates a very weak positive linear relationship between passenger age and fare.

### Q20. If the p-value is significant but correlation is weak, what does that mean?

It means there is statistical evidence of an association, but the strength of the relationship is very small.

### Q21. Why do we use Seaborn?

Seaborn is a Python visualization library used to create attractive statistical graphs, including scatter plots, regression plots, and heatmaps.

### Q22. What is the difference between statistical significance and practical significance?

Statistical significance indicates evidence against a null hypothesis, while practical significance describes whether the observed effect is meaningful in real-world situations.

### Q23. Can Pearson correlation detect every type of relationship?

No. Pearson correlation primarily measures linear relationships and may fail to identify nonlinear relationships.

### Q24. What is a confounding variable?

A confounding variable is an additional factor that influences both variables being studied and can create or distort an observed association.

### Q25. What is the main conclusion of this lab?

Correlation analysis helps us identify and measure relationships between variables, but it cannot independently prove cause and effect.

---

## 11. Important Python Functions Used

| Function | Purpose |
| --- | --- |
| `df.shape` | Returns rows and columns |
| `df.info()` | Displays DataFrame information |
| `df.describe()` | Generates descriptive statistics |
| `sns.scatterplot()` | Creates a scatter plot |
| `sns.regplot()` | Creates a scatter plot with regression line |
| `pearsonr()` | Calculates Pearson correlation and p-value |
| `spearmanr()` | Calculates Spearman correlation and p-value |
| `df.corr()` | Creates a correlation matrix |
| `sns.heatmap()` | Visualizes the correlation matrix |
| `dropna()` | Removes missing observations |
| `plt.show()` | Displays the plot |

**End of Lab 4**
