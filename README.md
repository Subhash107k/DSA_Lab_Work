# 📊 DSA Lab Work

A hands-on collection of **Data Science and Data Analytics laboratory exercises** using Python. This repository documents my practical learning journey through data manipulation, numerical computing, data visualization, statistical analysis, and real-world problem-solving.

## 📑 Table of Contents

- [About the Project](#-about-the-project)
- [Laboratory Exercises](#-laboratory-exercises)
- [Technologies Used](#-technologies-used)
- [Learning Objectives](#-learning-objectives)
- [Getting Started](#-getting-started)
- [Running the Notebooks](#-running-the-notebooks)
- [Repository Structure](#-repository-structure)
- [Author](#-author)
- [License](#-license)

---

## 🎯 About the Project

**DSA Lab Work** is an academic and practical learning repository focused on developing fundamental skills in Data Science and Data Analytics.

It contains Python-based laboratory exercises implemented using popular data science libraries. Each lab focuses on practical programming, data exploration, analytical techniques, and visualization.

The repository will be updated as I complete additional laboratory exercises and explore new concepts.

## 🧪 Laboratory Exercises

### Lab 1 – NumPy and Pandas

**Objective:** Understand numerical computing and data manipulation using Python.

Topics covered:

- NumPy array creation (`array`, `zeros`, `ones`, `arange`, `linspace`, `eye`) and attributes (`ndim`, `shape`, `size`, `dtype`).
- Vectorized operations, boolean masking, descriptive statistics, reshaping, axis-wise sums, linear algebra (`@`, `.T`, `det`, `inv`), and seeded random generation.
- Pandas `Series` and `DataFrame` creation, inspection, indexing (`iloc`, `loc`), filtering, sorting, and pass/fail classification with `np.where`.
- Missing value detection (`isna().sum()`) and imputation concepts (`fillna`).

**Folder:** [`Lab_1/`](Lab_1/) | **Documentation:** [`Lab_1/README.md`](Lab_1/README.md) | **Notebook:** [`Lab_1/Lab_1.ipynb`](Lab_1/Lab_1.ipynb) | **Report:** [`Lab_Report_01_NumPy_and_Pandas.pdf`](Lab_1/Lab_Report_01_NumPy_and_Pandas.pdf)

### Lab 2 – Data Visualization and Student Results Analysis

**Objective:** Learn data visualization and perform analytical operations on multi-subject student results.

Topics covered:

- Core Matplotlib charts: line plots, bar charts, histograms, scatter plots, and pie charts.
- Exporting high-resolution figures (`300 DPI` pie chart saved to [`Lab_2/figure.png`](Lab_2/figure.png)).
- Computing student total marks, average scores, subject-wise means, overall class average (`73.75`), and pass/fail results.
- Identifying highest (`Sita`, `90.00`) and lowest (`Mohan`, `58.33`) average scores using `idxmax()` and `idxmin()`.
- Visualizing student performance, subject averages, and score distributions.

**Folder:** [`Lab_2/`](Lab_2/) | **Documentation:** [`Lab_2/README.md`](Lab_2/README.md) | **Notebook:** [`Lab_2/Lab_2.ipynb`](Lab_2/Lab_2.ipynb) | **Report:** [`Lab_Report_02_Data_Visualization_and_Student_Analysis.pdf`](Lab_2/Lab_Report_02_Data_Visualization_and_Student_Analysis.pdf)

### Lab 3 – Titanic Data Analysis and Preprocessing

**Objective:** Explore the Titanic passenger dataset, handle missing values, engineer and scale features, and visualize passenger and survival patterns.

Topics covered:

- Dataset inspection, descriptive statistics, duplicate checks, and missing-value analysis.
- Imputing missing `Age` and `Embarked` values, encoding categorical columns, and dropping `Cabin`.
- Creating age groups and standardized/min-max-scaled `Age` and `Fare` features.
- Visualizing passenger distributions, fare patterns, and relationships with survival.
- Exporting the processed dataset to [`Lab_3/titanic_final.csv`](Lab_3/titanic_final.csv).

**Folder:** [`Lab_3/`](Lab_3/) | **Documentation:** [`Lab_3/README.md`](Lab_3/README.md) | **Notebook:** [`Lab_3/lab.ipynb`](Lab_3/lab.ipynb) | **Data:** [`Lab_3/titanic_final.csv`](Lab_3/titanic_final.csv) | **Report:** [`Lab_Report_03_Titanic_Data_Analysis_and_Preprocessing.pdf`](Lab_3/Lab_Report_03_Titanic_Data_Analysis_and_Preprocessing.pdf)

### Lab 4 – Correlation Analysis and Visualization

**Objective:** Explore associations in student-performance and Titanic passenger data using correlation statistics and visualizations.

Topics covered:

- Summarizing a small student dataset and plotting study hours and attendance against marks.
- Calculating Pearson and Spearman correlations and interpreting p-values.
- Visualizing correlation matrices with Seaborn heatmaps.
- Analyzing the relationship between Titanic passenger age and fare.

**Folder:** [`Lab_4/`](Lab_4/) | **Documentation:** [`Lab_4/README.md`](Lab_4/README.md) | **Notebook:** [`Lab_4/lab_4.ipynb`](Lab_4/lab_4.ipynb) | **Report:** [`Lab_Report_04_Correlation_Analysis_and_Visualization.pdf`](Lab_4/Lab_Report_04_Correlation_Analysis_and_Visualization.pdf)

### Lab 5 – Categorical Association Analysis (Chi-Square & Cramér's V)

**Objective:** Evaluate associations between categorical variables using contingency tables, Pearson's Chi-square test of independence, Cramér's $V$ effect size, and stacked proportion charts.

Topics covered:

- Building observed contingency tables and row-wise conditional proportions using `pd.crosstab()`.
- Testing independence between gender and product preference ($n = 100$, $\chi^2 = 9.091$, $p = 0.0026$, Cramér's $V = 0.302$) and visualizing results with a stacked bar chart.
- Previewing Seaborn's `titanic` and `tips` datasets and running automated Chi-square tests across four Titanic pairs (`sex vs survived`, `pclass vs survived`, `embarked vs survived`, `sex vs pclass`).
- Comparing statistical significance ($p$-values) against practical effect sizes (Cramér's $V$, ranging from `0.138` to `0.543`) and checking expected-frequency assumptions.

**Folder:** [`Lab_5/`](Lab_5/) | **Documentation:** [`Lab_5/README/README.md`](Lab_5/README/README.md) ([`Lab_5/README.md`](Lab_5/README.md)) | **Notebook:** [`Lab_5/lab_5.ipynb`](Lab_5/lab_5.ipynb) | **Report:** [`Lab_Report_05_Categorical_Association_Analysis.pdf`](Lab_5/Lab_Report_05_Categorical_Association_Analysis.pdf)

---

## 🛠️ Technologies Used

| Technology       | Purpose                                     |
| ---------------- | ------------------------------------------- |
| Python           | Core programming language                   |
| NumPy            | Numerical computing and array operations    |
| Pandas           | Data manipulation and analysis              |
| Matplotlib       | Data visualization                          |
| Seaborn          | Statistical data visualization              |
| scikit-learn     | Categorical encoding and feature scaling    |
| SciPy            | Statistical correlation and Chi-square tests |
| Jupyter Notebook | Interactive coding and experimentation      |
| Google Colab     | Cloud-based notebook execution              |
| LaTeX            | Formatted academic lab reports (`main.tex`) |

---

## 📚 Learning Objectives

Through these laboratory exercises, I aim to:

- Develop practical Python programming skills.
- Understand numerical data processing.
- Perform data cleaning, manipulation, and exploration.
- Analyze datasets using Pandas and NumPy.
- Create meaningful data visualizations.
- Interpret data and extract useful insights.
- Build a strong foundation for advanced Data Science and Machine Learning.

---

## 🚀 Getting Started

### Prerequisites

Make sure Python 3.x and pip are installed on your system.

### 1. Clone the repository

```bash
git clone https://github.com/Subhash107k/DSA_Lab_Work.git
```

### 2. Navigate to the project directory

```bash
cd DSA_Lab_Work
```

### 3. Install the required libraries

```bash
pip install numpy pandas scipy matplotlib seaborn scikit-learn jupyter
```

---

## ▶️ Running the Notebooks

You can execute the notebooks using any of the following platforms:

**Option 1 – Jupyter Notebook**

```bash
jupyter notebook
```

**Option 2 – JupyterLab**

```bash
pip install jupyterlab
jupyter lab
```

**Option 3 – Google Colab**

Upload the `.ipynb` files to [Google Colab](https://colab.research.google.com/) and run the cells directly in your browser.

---

## 📂 Repository Structure

```text
DSA_Lab_Work/
│
├── Lab_1/
│   ├── Lab_1.ipynb
│   ├── Lab_Report_01_NumPy_and_Pandas.pdf
│   └── README.md
├── Lab_2/
│   ├── Lab_2.ipynb
│   ├── Lab_Report_02_Data_Visualization_and_Student_Analysis.pdf
│   ├── figure.png
│   └── README.md
├── Lab_3/
│   ├── lab.ipynb
│   ├── titanic_final.csv
│   └── README.md
├── Lab_4/
│   ├── lab_4.ipynb
│   ├── Lab_4_Report.tex
│   ├── Lab_Report_04_Correlation_Analysis_and_Visualization.pdf
│   ├── report_assets/
│   └── README.md
├── Lab_5/
│   ├── lab_5.ipynb
│   ├── Lab_5_Report.tex
│   ├── Lab_Report_05_Categorical_Association_Analysis.pdf
│   ├── README/
│   │   └── README.md
│   ├── report_assets/
│   └── README.md
├── README.md
├── LICENSE
└── .gitignore
```

---

## 👨‍💻 Author

**Subhash Thakur**

- GitHub: [@Subhash107k](https://github.com/Subhash107k)
- Repository: [DSA_Lab_Work](https://github.com/Subhash107k/DSA_Lab_Work)

---

## 📜 License

This project is licensed under the **MIT License**. You are free to use, modify, and distribute the code in accordance with the license terms.

See the [`LICENSE`](LICENSE) file for details.
