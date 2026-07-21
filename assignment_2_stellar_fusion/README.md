# Assignment #2: Stellar Evolution & Light Curves

**Author:** RAHERINIAINA Niriantsoa Francia  
**Environment:** Python / Anaconda / Jupyter Notebook  

## 📖 Overview

This assignment explores the mathematical modeling of stellar physics, focusing on nuclear fusion rates and stellar variability. Using Python and NumPy, we simulate how temperature fluctuations affect energy production in stellar cores and model periodic changes in a star's brightness (light curves) to understand stellar behavior.

---

## 📂 Notebook Contents

### 🔹 Exercise 1: Stellar Evolution - Fusion Rate

In this exercise, we model the relationship between a star's core temperature and its nuclear fusion rate.

**Tasks:**
1. Implement a `fusion_rate(T, k, alpha)` function to calculate energy production.
2. Apply a cubic exponent (`alpha = 3`) to demonstrate the non-linear relationship between temperature and fusion.
3. Plot the fusion rate against a range of temperatures (from $10^7$ to $10^8$ K).

**Key Observation:**
The cubic exponent results in a steeply rising curve, demonstrating why stellar cores are extremely sensitive to thermal fluctuations. Even small linear increases in temperature trigger disproportionately large jumps in energy production.

---

### 🔹 Exercise 2: Simulating a Stellar Light Curve

This exercise focuses on modeling stellar variability by simulating a star's light curve over time.

**Tasks:**
1. Create a `brightness(time)` function using a sinusoidal model:  
   `Brightness = Baseline + Amplitude * sin(2π * time / Period)`
2. Simulate periodic changes in luminosity over a 100-hour timeframe.
3. Plot the resulting light curve (Time vs. Brightness).

**Key Observation:**
The sinusoidal variation mathematically represents periodic changes in a star's luminosity. This models real-world astrophysical phenomena such as regular physical pulsations (e.g., Cepheid variables) or the rotation of a star with asymmetrical surface features like starspots.

---

## 🧠 Key Concepts Covered

| Concept | Description |
|---------|-------------|
| **Nuclear Fusion Rate** | The rate at which a star converts mass into energy, highly dependent on core temperature. |
| **Thermal Sensitivity** | The non-linear (cubic) relationship between temperature and energy production in stellar cores. |
| **Stellar Variability** | Changes in a star's brightness over time due to intrinsic or extrinsic factors. |
| **Light Curves** | Graphs showing the brightness of an object over a specific period. |
| **Sinusoidal Modeling** | Using sine waves to model periodic astronomical events like pulsations or rotational modulation. |

---

## 🛠️ Requirements & Dependencies

To run this notebook, you need **Python 3.x** and the following libraries:

- `numpy` — For mathematical operations and array handling.
- `matplotlib` — For plotting the fusion rate and light curves.

Install them with:
```bash
pip install numpy matplotlib