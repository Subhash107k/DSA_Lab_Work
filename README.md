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

---

## 🛠️ Technologies Used

| Technology       | Purpose                                  |
| ---------------- | ---------------------------------------- |
| Python           | Core programming language                |
| NumPy            | Numerical computing and array operations |
| Pandas           | Data manipulation and analysis           |
| Matplotlib       | Data visualization                       |
| Jupyter Notebook | Interactive coding and experimentation   |
| Google Colab     | Cloud-based notebook execution           |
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
pip install numpy pandas matplotlib jupyter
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
├── README.md
├── LICENSE
└── .gitignore
```

---

## 👨‍💻 Author

**Subhash**

- GitHub: [@Subhash107k](https://github.com/Subhash107k)
- Repository: [DSA_Lab_Work](https://github.com/Subhash107k/DSA_Lab_Work)

---

## 📜 License

This project is licensed under the **MIT License**. You are free to use, modify, and distribute the code in accordance with the license terms.

See the [`LICENSE`](LICENSE) file for details.


