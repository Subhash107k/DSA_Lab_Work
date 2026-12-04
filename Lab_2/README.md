# 📈 Lab 2 – Data Visualization & Student Results Analysis

[← Back to Main README](../README.md)

This folder contains the second laboratory exercise of **DSA Lab Work**, focusing on core **Matplotlib** visualizations and end-to-end **student results analysis** with **Pandas** and **NumPy**.

---

## 🎯 Objective

Learn how to create and customize common statistical charts using Matplotlib, export publication-quality figures, and analyze multi-subject student performance data to extract actionable insights.

---

## 📂 Folder Contents

| File | Description |
| --- | --- |
| [`Lab_2.ipynb`](Lab_2.ipynb) | Jupyter Notebook containing Matplotlib visualization exercises and student performance analysis |
| [`figure.png`](figure.png) | Exported high-resolution (300 DPI) subject-wise marks pie chart |
| [`Lab_Report_02_Data_Visualization_and_Student_Analysis.pdf`](Lab_Report_02_Data_Visualization_and_Student_Analysis.pdf) | Compiled Lab Report 02 (PDF) with objectives, theory, source code, outputs, and conclusion |
| [`README.md`](README.md) | Documentation and summary of Lab 2 |

---

## 📘 Topics & Code Breakdown

### Part 1: Core Matplotlib Visualizations

- **Line Plot & Bar Chart:** Visualizing monthly sales (`Jan`–`Jun`: `120, 150, 180, 140, 200, 230`) using `plt.plot()` (with circle markers, axis labels, legend, and `tight_layout()`) and `plt.bar()`.
- **Histogram:** Plotting the frequency distribution of marks with `plt.hist(marks, bins=10, edgecolor="black")`.
- **Scatter Plot:** Comparing student ages (`18–23`) against scores (`55–90`) using `plt.scatter()`.
- **Pie Chart & Figure Export:** Plotting subject-wise marks (`Math: 85`, `Physics: 75`, `Chemistry: 80`, `Computer: 90`) with percentage labels (`autopct="%1.1f%%"`) and saving the plot to [`figure.png`](figure.png) at `300 DPI`.

### Part 2: Student Results Analysis

- **Dataset Creation:** Constructing an 8-student DataFrame across three subjects (`Mathematics`, `Statistics`, `Computer`).
- **Feature Computation:** Computing each student's `Total` and `Average` marks across subjects (`axis=1`) and classifying `Result` (`"pass"` / `"Fail"`) via `np.where(df["Average"] >= 40, "pass", "Fail")`.
- **Summary Metrics:** Calculating subject-wise class means, overall class average, and identifying the top and bottom performers using `.idxmax()` and `.idxmin()`.
- **Analytical Charts:**
  - Bar chart of individual student average performance.
  - Bar chart of subject-wise class averages using Pandas `.plot(kind="bar")`.
  - Histograms showing the distribution of students' average marks (3-bin distribution and 4-bin sorted distribution).

---

## 📊 Student Results Summary

| Student | Mathematics | Statistics | Computer | Total | Average | Result |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Sita | 90 | 85 | 95 | 270 | 90.00 | pass |
| Kiran | 80 | 90 | 85 | 255 | 85.00 | pass |
| Hari | 85 | 80 | 75 | 240 | 80.00 | pass |
| Ram | 75 | 70 | 80 | 225 | 75.00 | pass |
| Rita | 70 | 65 | 80 | 215 | 71.67 | pass |
| shyam | 65 | 75 | 70 | 210 | 70.00 | pass |
| Gita | 55 | 60 | 65 | 180 | 60.00 | pass |
| Mohan | 60 | 55 | 60 | 175 | 58.33 | pass |

### Key Analytical Findings

- **Overall Class Average:** `73.75`
- **Subject-wise Averages:** Computer (`76.25`), Mathematics (`72.50`), Statistics (`72.50`)
- **Highest Performer:** `Sita` (`90.00` average, `270` total)
- **Lowest Performer:** `Mohan` (`58.33` average, `175` total)
- **Pass Rate:** `100%` (8 / 8 students scored `>= 40` average)

---

## 🖼️ Generated Visualization

Exported from [`Lab_2.ipynb`](Lab_2.ipynb) (`300 DPI`):

![Subjects-wise Marks Pie Chart](figure.png)

- **Computer:** 27.3% (`90`)
- **Math:** 25.8% (`85`)
- **Chemistry:** 24.2% (`80`)
- **Physics:** 22.7% (`75`)

---

## 🛠️ Libraries Used

| Library | Role in Lab 2 |
| --- | --- |
| **Matplotlib** | Line, bar, histogram, scatter, and pie charts; saving high-DPI PNG figures |
| **Pandas** | Student marks DataFrame creation, aggregations, sorting, and quick bar plotting |
| **NumPy** | Conditional pass/fail classification using `np.where()` |
| **LaTeX** | Academic lab report formatting compiled to [`Lab_Report_02_Data_Visualization_and_Student_Analysis.pdf`](Lab_Report_02_Data_Visualization_and_Student_Analysis.pdf) |

---

## ▶️ How to Run

1. Install dependencies (if not already installed):

   ```bash
   pip install matplotlib pandas numpy jupyter
   ```

2. Launch the notebook from this folder:

   ```bash
   jupyter notebook Lab_2.ipynb
   ```
