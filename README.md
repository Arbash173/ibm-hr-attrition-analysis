# Employee Attrition Exploratory Data Analysis

## Project Overview

This repository contains the Python implementation for an exploratory data analysis (EDA) of employee attrition using the **IBM HR Analytics Employee Attrition & Performance dataset**.
The objective of this analysis is to identify demographic, compensation-related, and job-specific factors associated with employee attrition.

The code and visualisations produced by this project support the analysis presented in the accompanying academic report/dissertation and are provided to ensure transparency and reproducibility.

---

## Repository Structure

```
employee-attrition-analysis/
│
├── data/
│   └── WA_Fn-UseC_-HR-Employee-Attrition.csv
│
├── src/
│   └── attrition_analysis.py
│             
│
├── requirements.txt
└── README.md
```

---

## Dataset

* **Name:** IBM HR Analytics Employee Attrition & Performance Dataset
* **Source:** IBM Analytics
* **Description:**
  The dataset contains employee-level records including demographic information, job roles, income, job satisfaction, work-life balance, and attrition status.

No missing values are present in the dataset.

---

## Tools and Technologies

* **Programming Language:** Python 3.x
* **Version Control:** Git
* **Code Hosting:** GitHub

### Libraries Used

* `pandas` – data loading, preprocessing, and aggregation
* `numpy` – numerical operations
* `matplotlib` – data visualisation
* `seaborn` – statistical visualisation
* `scipy` – statistical testing (t-tests, chi-square tests)

All dependencies are listed in `requirements.txt`.

---

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/username/employee-attrition-analysis.git
cd employee-attrition-analysis
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

---

## How to Run the Analysis

Run the script **from the project root directory**:

```bash
python src/attrition_analysis.py
```

The script automatically resolves file paths, ensuring it runs correctly across different operating systems.

---

## Output

The script generates:

* Descriptive statistics for employee attrition
* Department-wise attrition rates
* Age group and income-level distributions
* Attrition proportion visualisations
* Data completeness checks
* High-resolution figures suitable for academic publication

Figures are saved as `.png` files with 300 DPI resolution.

---

## Reproducibility

This project is fully reproducible.
All file paths are resolved programmatically, and all required dependencies are explicitly listed.

---

## License

This project is provided for academic and educational purposes.
You may reuse or adapt the code with appropriate attribution.

---

## Author

*STU230500*
*Arden University / Msc Data Science*
