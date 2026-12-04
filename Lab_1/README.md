# 🧪 Lab 1 – NumPy and Pandas Fundamentals

[← Back to Main README](../README.md)

This folder contains the first laboratory exercise of **DSA Lab Work**, introducing numerical computing with **NumPy** and tabular data manipulation with **Pandas** in Python.

---

## 🎯 Objective

Build foundational proficiency in creating, inspecting, transforming, filtering, and summarizing numerical arrays and structured datasets using NumPy and Pandas.

---

## 📂 Folder Contents

| File | Description |
| --- | --- |
| [`Lab_1.ipynb`](Lab_1.ipynb) | Jupyter Notebook containing all NumPy and Pandas exercises and outputs |
| [`Lab_Report_01_NumPy_and_Pandas.pdf`](Lab_Report_01_NumPy_and_Pandas.pdf) | Compiled Lab Report 01 (PDF) |
| [`README.md`](README.md) | Documentation and summary of Lab 1 |

---

## 📘 Topics & Code Breakdown

### Part 1: NumPy – Numerical Computing

- **Array Creation:** Building 1D and 2D arrays with `np.array()`, plus built-in constructors (`np.zeros`, `np.ones`, `np.arange`, `np.linspace`, `np.eye`).
- **Array Attributes:** Inspecting dimensions and memory metadata using `.ndim`, `.shape`, `.size`, and `.dtype`.
- **Vectorized Operations vs. Python Lists:** Contrasting Python list repetition (`[1, 2, 3, 4, 5] * 2`) with element-wise NumPy arithmetic (`a * 2`, `a ** 2`, `a + 10`).
- **Boolean Masking & Filtering:** Creating boolean masks (`a > 2`) and filtering marks (`marks >= 50`).
- **Descriptive Statistics:** Computing `np.sum()` (`595`), `np.mean()` (`74.375`), and `np.median()` (`75.0`) on a marks array.
- **Reshaping & Axis Aggregations:** Reshaping a range into a `3×4` matrix (`np.arange(1, 13).reshape(3, 4)`) and computing total, column-wise (`axis=0`), and row-wise (`axis=1`) sums.
- **Linear Algebra & Random Numbers:** Performing matrix addition (`+`), element-wise multiplication (`*`), matrix multiplication (`@`), transpose (`.T`), determinant (`np.linalg.det`), inverse (`np.linalg.inv`), and reproducible random array generation (`np.random.seed(42)`, `np.random.rand(3, 2)`).

### Part 2: Pandas – Data Manipulation & Analysis

- **Series & DataFrame Creation:** Creating a marks `Series` and a 5-student `DataFrame` (`Name`, `Age`, `Marks`).
- **DataFrame Inspection:** Reviewing dataset structure and summary statistics (`head()`, `tail()`, `shape`, `info()`, `describe()`).
- **Indexing & Selection:** Selecting single/multiple columns and slicing rows/columns via `.iloc` and `.loc`.
- **Conditional Filtering:** Extracting high-scoring students (`Marks > 70`).
- **Derived Columns:** Adding a `Result` column (`"pass"` / `"Fail"`) using `np.where(students["Marks"] >= 40, "pass", "Fail")`.
- **Sorting & Aggregation:** Ranking students in descending order of marks (`sort_values("Marks", ascending=False)`) and calculating the class mean (`78.4`).
- **Missing Data Handling:** Detecting `NaN` values in a sample dataset using `df.isna().sum()` and exploring mean imputation with `fillna()`.

---

## 📊 Sample Student Dataset & Results

| Name | Age | Marks | Result |
| --- | :---: | :---: | :---: |
| Mita | 20 | 90 | pass |
| Pritam | 22 | 85 | pass |
| Sita | 19 | 80 | pass |
| MariK | 21 | 72 | pass |
| Ram | 20 | 65 | pass |

- **Mean Marks:** `78.4`
- **Students Scoring Above 70:** 4 out of 5 (`Mita`, `Pritam`, `Sita`, `MariK`)

---

## 🛠️ Libraries Used

| Library | Role in Lab 1 |
| --- | --- |
| **NumPy** | Array creation, vectorization, boolean masking, linear algebra, and random numbers |
| **Pandas** | `Series` and `DataFrame` creation, slicing, filtering, sorting, and missing-value checks |

---

## ▶️ How to Run

1. Install dependencies (if not already installed):

   ```bash
   pip install numpy pandas jupyter
   ```

2. Launch the notebook from this folder:

   ```bash
   jupyter notebook Lab_1.ipynb
   ```
