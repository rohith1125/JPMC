
## Overview
This project solves two marketing-focused data science objectives using **weighted
Census Current Population Survey (CPS) data from 1994–1995**:

1. **Objective 1 — Classification**
   Train and validate a supervised model to predict whether an individual earns
   **≤ $50,000 or > $50,000** using demographic and employment-related variables.

2. **Objective 2 — Segmentation**
   Build an unsupervised segmentation model to group individuals into meaningful
   population segments and demonstrate how these segments differ and how a retail
   client can use them for targeted marketing.

Survey **weights are used to ensure population-representative evaluation and interpretation**, consistent with CPS stratified sampling.

---

## Data Description
- The dataset contains **40 demographic and employment-related variables**, plus:
  - `weight`: survey weight indicating population representation
  - `label`: income group (≤ $50k or > $50k)
- Files are **comma-delimited** with **no header**.
- Column names are provided separately and aligned by index.

---

## Project Files
- `census-bureau.data`  
  CPS data file (comma-delimited, no header)

- `census-bureau.columns`  
  Column names aligned by index with the data file

- `classification_and_segmentation.ipynb`  
  Jupyter notebook containing **both Objective 1 and Objective 2**

- `requirements.txt`  
  Python dependencies required to run the notebook

- `README.md`  
  This file

---

## Environment Setup

### 1. Create and activate a virtual environment (recommended)
```bash
python3 -m venv venv
source venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

---

## How to Run the Project

1. Place the following files in the project root directory:

   * `census-bureau.data`
   * `census-bureau.columns`
   * `requirements.txt`
   * `classification_and_segmentation.ipynb`

2. Activate the virtual environment and install dependencies:

```bash
pip install -r requirements.txt
```

3. Launch Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `classification_and_segmentation.ipynb`.

5. Run all cells **from top to bottom** to reproduce:

   * Data loading and exploration
   * Objective 1 (classification)
   * Objective 2 (segmentation)

---

## Objective 1 — Classification Details

* Target: Income group (≤ $50k vs > $50k)
* Model: Logistic Regression (interpretable baseline)
* Preprocessing:

  * Numeric scaling
  * One-hot encoding for categorical features
* Validation:

  * Out-of-time split by year when available
  * Otherwise, stratified random split
* Metrics (weighted):

  * ROC-AUC
  * PR-AUC
  * Lift@K for marketing targeting
* Survey weights are used as `sample_weight` during training and evaluation.

---

## Objective 2 — Segmentation Details

* Method: Unsupervised learning (KMeans)
* Preprocessing:

  * One-hot encoding for categorical features
  * Standardization for numeric features
  * Dimensionality reduction using Truncated SVD
* Number of segments selected using silhouette score
* Income label is **excluded from clustering** to prevent leakage
* Survey weights are used for:

  * Segment size estimation
  * Income propensity and profile interpretation
* Outputs include:

  * Weighted segment share
  * Income rate by segment
  * Numeric feature differentiation (means and z-scores)
  * Categorical over-indexing (lift)
  * Segment personas with recommended marketing strategies

---

## Outputs

### Objective 1

* Weighted ROC-AUC and PR-AUC
* Lift@K tables for marketing prioritization
* Interpretation of performance under class imbalance

### Objective 2

* Selected number of segments
* Weighted segment summaries
* Numeric and categorical differentiators
* Actionable segment personas for marketing use

---

## Notes

* Survey weights reflect stratified sampling and are critical for population-level conclusions.
* Income labels are strictly validated to avoid silent errors.
* The focus of this project is **methodological rigor, interpretability, and business relevance** rather than model complexity.

---

## References

* U.S. Census Bureau — Current Population Survey Documentation
* scikit-learn Documentation
* Hastie, Tibshirani, Friedman — *The Elements of Statistical Learning*

```