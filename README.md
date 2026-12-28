# Gamma-Ray Spectrometry: Data Analysis and Energy Resolution Estimation

## 📌 Project Overview

This project presents a Python-based workflow for the analysis of a synthetic gamma-ray spectrum.

The main objective is to explore fundamental techniques used in gamma-ray spectrometry, including synthetic data generation, energy calibration, automatic peak detection, Gaussian fitting, and energy resolution estimation.

The project also introduces uncertainty propagation and covariance analysis to evaluate the precision of fitted parameters.

**Important:** The dataset used in this project is synthetic. It does not represent measurements acquired using an actual gamma-ray detector.

## 🎯 Objectives

The main objectives are to:

- Generate and explore a synthetic gamma-ray spectrum.
- Perform linear energy calibration.
- Detect spectral peaks using Python.
- Fit Gaussian functions to selected photopeaks.
- Estimate the Full Width at Half Maximum (FWHM).
- Calculate the energy resolution.
- Perform uncertainty propagation and covariance analysis.
- Interpret the results and discuss the limitations of the model.

## 🛠️ Technologies and Libraries

The project uses the following Python libraries:

| Library | Application |
|---|---|
| NumPy | Numerical calculations and array manipulation |
| Pandas | Data processing and CSV file management |
| Matplotlib | Data visualization |
| SciPy | Peak detection and Gaussian curve fitting |

The analysis was developed using Google Colab.

## 📊 Methodology

The project follows several steps:

### 1. Synthetic Spectrum Generation

A simplified spectrum is generated using a linear background and three Gaussian peaks, with Poisson fluctuations added to the expected counts.

### 2. Energy Calibration

A linear calibration model is used to establish the relationship between detector channels and gamma-ray energies:

$$E=a+bC$$

where:
- $E$ is the gamma-ray energy (keV).
- $C$ is the channel number.
- $a$ is the calibration intercept.
- $b$ is the calibration slope.

### 3. Peak Detection and Gaussian Fitting

The `find_peaks` function from SciPy is used to identify local maxima.

A Gaussian function combined with a linear background is then fitted to the selected Region of Interest (ROI).

### 4. FWHM and Energy Resolution

The Full Width at Half Maximum is calculated using:

$$FWHM=2\sqrt{2\ln(2)}\,\sigma$$

The energy resolution is determined from:

$$R=\frac{FWHM_E}{E_{\text{peak}}}\times100$$

### 5. Uncertainty Analysis

The covariance matrix obtained from `curve_fit` is used to estimate parameter uncertainties and examine correlations between fitted parameters.

Uncertainty propagation is applied to evaluate the uncertainty associated with the energy resolution.

## 📈 Main Results

The Gaussian fitting procedure produced the following results for the selected synthetic photopeak:

| Parameter | Estimated value |
|---|---:|
| Amplitude | 796.984 counts |
| Peak centroid | 999.721 channels |
| Standard deviation | 17.880 channels |
| FWHM | 42.103 channels |
| Photopeak energy | 1019.472 keV |
| FWHM in energy | 43.078 keV |
| Energy resolution | 4.225 ± 0.027% |

These values are illustrative results obtained from the synthetic dataset and simplified calibration model.

## ⚠️ Model Limitations

The model relies on several simplifying assumptions:

- The spectral background is represented by a linear function.
- The spectral peaks are modeled using idealized Gaussian functions.
- The dataset is synthetic rather than experimentally acquired.
- Energy calibration uses two reference gamma-ray energies assigned to predefined channel positions.

Consequently, the model does not reproduce the complete response of a real NaI(Tl) detector.

Future developments could include the analysis of experimental spectra, more realistic detector-response simulations, and improved energy calibration procedures.

## 📂 Repository Contents

```text
Gamma-Ray-Spectrometry/
│
├── Gamma_Ray_Spectroscopy_Synthetic_Spectrum_Generation.ipynb
│
└── README.md
```

## 🚀 How to Run the Project

The notebook can be executed using Google Colab.

1. Download or clone this repository.
2. Open the `.ipynb` notebook in Google Colab.
3. Run the cells sequentially.
4. The synthetic dataset can be exported and reloaded in CSV format during the analysis.

## 📚 Learning Outcomes

Through this project, I developed practical experience in:

- Scientific data processing using Python.
- Numerical modeling and data visualization.
- Gamma-ray spectral analysis.
- Gaussian curve fitting and parameter estimation.
- Uncertainty propagation and covariance analysis.
- Scientific interpretation and model limitations.

## 👩‍🔬 Author

**Kantoniavo Rambeloson**

Physicist | M.Sc. Applied Nuclear Physics and Environment

University of Antananarivo, Madagascar

*Exploring the intersection of physics, scientific computing, and data analysis.*
