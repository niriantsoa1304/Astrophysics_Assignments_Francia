# Astrophysics Data Analysis & Stellar Modeling in Python

**Author:** RAHERINIAINA Niriantsoa Francia  
**Environment:** Python / Anaconda / Jupyter Notebook  

## 📖 Overview
This repository contains a collection of Python-based assignments focused on astrophysics data analysis, stellar evolution, and spectral modeling. Using libraries such as `pandas`, `numpy`, and `matplotlib`, these projects explore real and simulated astronomical data to understand stellar properties, light curves, and blackbody radiation.

---

## 📂 Repository Contents

### 1. Assignment 1: Introduction to Data Analysis (`Assignment1_Francia.ipynb`)
An introduction to handling astronomical datasets using Python and Pandas.
* **Exercise 1: Galaxy Dataset Exploration** 
  * Loading, exploring, and filtering a galaxy dataset.
  * Visualizing the relationship between distance and luminosity for spiral galaxies.
* **Exercise 2: Hipparcos Catalogue Sample**
  * Computing distances from parallax and calculating Absolute Magnitude.
  * Plotting the distribution of absolute magnitudes for nearby stars (≤ 100 parsecs).

### 2. Assignment 2: Stellar Evolution & Light Curves (`py-assignment_02_Francia.ipynb`)
Focuses on the mathematical modeling of stellar physics and variability.
* **Exercise 1: Fusion Rate Modeling**
  * Modeling the nuclear fusion rate as a function of core temperature.
  * Demonstrating the extreme sensitivity of stellar cores to thermal fluctuations.
* **Exercise 2: Simulating a Stellar Light Curve**
  * Generating a sinusoidal light curve to model stellar variability (e.g., pulsations or starspots).
  * Plotting brightness variations over time.

### 3. Assignment 3: Stellar Spectra & Blackbody Radiation (`py-assignment_03_Francia.ipynb`)
Explores the spectral energy distribution (SED) of stars using quantum mechanics principles.
* **Exercise 1: Modeling Stellar Spectra**
  * Implementing the Planck function to compute the spectral radiance of a blackbody.
  * Plotting the SED for a given star temperature.
* **Exercise 2: Blackbody Spectrum Analysis**
  * Comparing blackbody spectra across different temperatures (3000 K, 5000 K, 8000 K).
  * Observing and discussing Wien’s Displacement Law (peak wavelength shift with temperature).

---

## 🛠️ Requirements & Dependencies
To run these notebooks, you will need Python 3.x and the following libraries:
* `numpy` - For numerical computations and mathematical functions.
* `pandas` - For data manipulation and analysis.
* `matplotlib` - For data visualization and plotting.

You can install the required packages using pip:
```bash
pip install numpy pandas matplotlib