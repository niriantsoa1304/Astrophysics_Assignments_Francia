# Assignment #3: Stellar Spectra & Blackbody Radiation

**Author:** RAHERINIAINA Niriantsoa Francia  
**Environment:** Python / Anaconda / Jupyter Notebook  

## 📖 Overview

This assignment explores the physics of stellar radiation through computational modeling. Using Python and NumPy, we implement **Planck's Law** to simulate the **Spectral Energy Distribution (SED)** of stars at different temperatures, and analyze how blackbody spectra shift according to **Wien's Displacement Law**.

This work bridges astrophysics and data science by turning fundamental physical equations into visual, interpretable models.

---

## 📂 Notebook Contents

### 🔹 Exercise 1: Modeling Stellar Spectra

In this exercise, we build a Python function to model the spectral energy distribution (SED) of a star based on its temperature and wavelength.

**Tasks:**
1. Implement a `flux(T, lamda)` function that computes the spectral radiance of a blackbody using **Planck's Law**.
2. Use physical constants:
   - Planck constant (*h*) = 6.626 × 10⁻³⁴ J·s
   - Speed of light (*c*) = 2.997925 × 10⁸ m/s
   - Boltzmann constant (*k*) = 1.381 × 10⁻²³ J/K
3. Plot the SED for a star at **3400 K** over a wavelength range of 300 nm to 3000 nm.

**Key Formula:**
$$B(\lambda, T) = \frac{2hc^2}{\lambda^5} \cdot \frac{1}{e^{\frac{hc}{\lambda kT}} - 1}$$

---

### 🔹 Exercise 2: Blackbody Spectrum Analysis

This exercise compares the spectral radiance of blackbodies at multiple temperatures.

**Tasks:**
1. Implement the `blackbody_spectrum(T, lamda)` function.
2. Compute and plot the blackbody spectra for three temperatures:
   - **3000 K** (cool red star)
   - **5000 K** (Sun-like star)
   - **8000 K** (hot blue star)
3. Analyze the observed trends across the wavelength range (100 nm to 1000 nm).

**Discussion Highlights:**
- As temperature increases, the peak of the spectrum shifts toward **shorter wavelengths** (blue/UV region).
- Cooler stars emit more energy in the **red/infrared** region.
- This behavior is described by **Wien's Displacement Law**:
  $$\lambda_{\text{max}} \cdot T = b$$
  where *b* ≈ 2.898 × 10⁻³ m·K.

---

## 🧠 Key Concepts Covered

| Concept | Description |
|---------|-------------|
| **Planck's Law** | Describes the spectral radiance of a blackbody at a given temperature and wavelength. |
| **Spectral Energy Distribution (SED)** | Shows how a star's brightness varies with wavelength. |
| **Wien's Displacement Law** | Hotter objects emit peak radiation at shorter wavelengths. |
| **Blackbody Radiation** | Idealized thermal emission used to model stars. |
| **Stellar Classification** | Temperature determines a star's color and spectral type. |

---

## 🛠️ Requirements & Dependencies

To run this notebook, you need **Python 3.x** and the following libraries:

- `numpy` — For mathematical operations and array handling
- `matplotlib` — For plotting the spectral distributions

Install them with:
```bash
pip install numpy matplotlib