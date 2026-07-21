# Assignment #1: Introduction to Data Analysis with Python

**Author:** RAHERINIAINA Niriantsoa Francia  
**Environment:** Python / Anaconda / Jupyter Notebook  

## 📖 Overview

This assignment introduces fundamental data analysis techniques using Python, Pandas, and Matplotlib. It focuses on loading, exploring, filtering, and visualizing astronomical datasets. We work with two distinct datasets: a general galaxy dataset to observe luminosity trends, and a sample from the Hipparcos star catalogue to calculate stellar distances and absolute magnitudes.

---

## 📂 Notebook Contents

### 🔹 Exercise 1: Galaxy Dataset Exploration

In this exercise, we perform Exploratory Data Analysis (EDA) on a dataset of galaxies to understand their properties and visualize trends.

**Tasks:**
1. **Data Loading:** Load the `galaxies.csv` dataset and inspect the first few rows.
2. **Data Exploration:** 
   - Use `.info()` to check data types and missing values.
   - Use `.describe()` to generate summary statistics for distance and luminosity.
   - Use `.unique()` to identify the different galaxy morphological types (elliptical, spiral, irregular).
3. **Data Filtering:** Filter the dataset to isolate and count the number of **spiral galaxies**.
4. **Data Visualization:** Create a scatter plot to visualize the relationship between **Distance (Million Light-Years)** and **Luminosity (Solar Units)** specifically for spiral galaxies.

---

### 🔹 Exercise 2: Hipparcos Catalogue Sample

This exercise focuses on data manipulation and astrophysical calculations using a sample from the Hipparcos star catalogue.

**Tasks:**
1. **Setting Up the Environment:** Load the pipe-separated (`|`) text file (`hip_sample.txt`) containing star data.
2. **Data Manipulation:**
   - **Distance Calculation:** Compute the distance in parsecs using the parallax formula ($d = 1 / \pi$) and filter the dataset to keep only nearby stars ($d \le 100$ parsecs).
   - **Absolute Magnitude Calculation:** Derive the absolute magnitude ($M$) using the apparent magnitude ($m$) and parallax ($\pi$) with the formula:  
     $$M = m + 5 \log_{10}(\pi)$$
3. **Data Visualization:** Plot a histogram of the **Absolute Magnitudes** for the nearby stellar population ($d \le 100$ pc) to observe the distribution of stellar brightness.

---

## 🧠 Key Concepts Covered

| Concept | Description |
|---------|-------------|
| **Data Wrangling** | Loading CSV/TXT files, handling delimiters, and filtering data using Pandas. |
| **Exploratory Data Analysis (EDA)** | Using `.info()`, `.describe()`, and `.unique()` to understand dataset structures. |
| **Astronomical Calculations** | Converting parallax to distance and apparent magnitude to absolute magnitude. |
| **Data Visualization** | Creating scatter plots for correlation analysis and histograms for distribution analysis. |
| **Stellar Properties** | Understanding galaxy types, luminosity, and the magnitude scale. |

---

## 🛠️ Requirements & Dependencies

To run this notebook, you need **Python 3.x** and the following libraries:

- `pandas` — For data manipulation, filtering, and statistical summaries.
- `numpy` — For mathematical operations (e.g., logarithms).
- `matplotlib` — For creating scatter plots and histograms.

Install them with:
```bash
pip install pandas numpy matplotlib