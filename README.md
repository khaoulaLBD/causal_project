# National Supported Work (NSW) Causal Evaluation Project

This repository contains a comprehensive, end-to-end causal inference workflow evaluating the causal impact of the National Supported Work (NSW) job training program on participant earnings. Using the classic LaLonde benchmark dataset, this project applies a multi-method causal pipeline—spanning graphical structure learning, parametric estimation, machine learning heterogeneous effects, panel data policy evaluation, and extensive sensitivity stress-testing.

---

## 1. Project Objective

The primary objective of this project is to isolate the true causal effect of the NSW job training program on annual earnings in 1978. In non-experimental observational studies, simply comparing the average earnings of program participants and non-participants introduces severe selection bias, as individuals who choose to participate in training programs typically differ systematically from those who do not (e.g., lower baseline earnings, different education levels). 

By employing modern causal inference methods, this project aims to adjust for all measured confounding and assess the robustness of the results against unmeasured bias, converging on an estimate that matches the experimental Randomized Controlled Trial (RCT) ground-truth benchmark of **~$1,600**.

---

## 2. Problem Statement

Assessing causal effects from observational data is challenging due to:
* **Confounding**: Pre-program variables (such as age, education, race, marital status, and historical earnings in 1974 and 1975) simultaneously influence both program enrollment (treatment assignment) and subsequent earnings (outcome).
* **Ashenfelter's Dip**: Program participants often experience a temporary drop in earnings immediately prior to entering a training program, making simple pre/post comparisons or standard Difference-in-Differences estimates misleading without proper covariate balancing.
* **Lack of Common Support**: The non-experimental comparison group drawn from population surveys (CPS/PSID) is often structurally different from the treated group, causing standard Propensity Score Matching (PSM) without replacement to fail due to poor match quality and lack of overlap.

---

## 3. Causal Inference Methodology Stack

The project is structured into sequentially numbered stages:

### Stage 2: Causal Discovery & Graphical Models
* **Objective**: Formulate the causal DAG (Directed Acyclic Graph) and test structural assumptions using constraint-based and optimization-based structure learning.
* **Algorithms**: PC Algorithm (constraint-based) and NOTEARS (continuous optimization structure learning).
* **Focus**: Defining the adjustment set and identifying causal paths.

### Stage 3: Identification & Average Treatment Effect (ATE)
* **Objective**: Mathematically identify the causal question under the Backdoor Criterion and estimate the Average Treatment Effect (ATE).
* **Methods**: Ordinary Least Squares (OLS) covariate adjustment and Propensity Score Matching (PSM) with replacement and caliper constraints.
* **Primary Estimate**: **+$1,548** (95% CI: $14 to $3,083, p=0.048$).

### Stage 4: CATE Estimation & Machine Learning Heterogeneity
* **Objective**: Evaluate subgroup treatment dynamics (Conditional Average Treatment Effects) to understand who benefited most from the training program.
* **Methods**: Double Machine Learning (DML / LinearDML) and Causal Forest.
* **Findings**: Pre-program earnings drive 58% of treatment heterogeneity. The highest benefit is observed in older workers (36+) with near-zero pre-earnings and no high school degree (estimated CATE of ~$2,500).

### Stage 5: Policy Evaluation (DiD & Synthetic Control)
* **Objective**: Leverage the pre/post-program longitudinal structure of the panel data.
* **Methods**: Difference-in-Differences (DiD) and Synthetic Control Method (SCM).
* **Synthetic Control Balance**: Standardized covariate pre-scaling enables near-perfect matching on all 8 pre-program features, yielding a converged estimate of **+$2,010**.

### Stage 6: Sensitivity Analysis & Robustness Audits
* **Objective**: Stress-test the unconfoundedness assumption against unobserved hidden bias.
* **Methods**: E-value calculation, Rosenbaum Bounds matched-pairs sensitivity analysis, simulated confounder sweeps, and bootstrap stability audits.
* **Robustness Bounds**: E-value of **1.76** and a Rosenbaum tipping point of **Gamma = 1.10** ($p=0.0426$ at baseline $\Gamma=1.00$ after implementing matching with replacement).

---

## 4. Key Causal Estimates and Convergence

All five independent causal estimators successfully converge on a positive treatment effect, aligning closely with the experimental RCT ground truth:

| Stage | Estimation Method | Estimate | Status / Alignment |
| :--- | :--- | :--- | :--- |
| **RCT Benchmark** | **NSW Ground Truth (Experimental)** | **~$1,600** | **Target Benchmark** |
| Stage 3 | OLS Linear Regression (Primary) | **+$1,548** | Statistically Significant ($p = 0.048$) |
| Stage 4 | Double Machine Learning (DML) | **+$1,573** | Confirmed (extremely close to OLS) |
| Stage 4 | Causal Forest | **+$972** | Confirmed (positive) |
| Stage 5 | Difference-in-Differences (DiD) | **+$299** | Confirmed (positive; affected by earnings dip) |
| Stage 5 | Synthetic Control Method (SCM) | **+$2,010** | Confirmed (robust pre-program trend match) |

---

## 5. Repository Structure

```tree
├── data/
│   ├── lalonde.csv                 # Original raw LaLonde dataset
│   └── edge_decision_log.csv       # Audit trail for DAG structure decisions
├── notebooks/
│   ├── 02_causal_discovery.ipynb   # Stage 2: Structure learning and DAG setup
│   ├── 03_identifiability.ipynb    # Stage 3: Backdoor identification and OLS/PSM ATE
│   ├── 04_cate_estimation.ipynb    # Stage 4: Subgroup profiling via Double ML & Causal Forest
│   ├── 05_policy_evaluation.ipynb  # Stage 5: Longitudinal Difference-in-Differences & Synthetic Control
│   └── 06_sensitivity_analysis.ipynb # Stage 6: Rosenbaum Bounds, E-values, and placebos
├── outputs/
│   ├── figures/                    # 21 high-fidelity presentation plots and dashboards
│   ├── lalonde_clean.csv           # Standardized, preprocessed dataset
│   ├── stage3_results.json         # ATE and baseline statistical parameters
│   ├── stage4_results.json         # CATE distributions and heterogeneity parameters
│   ├── stage5_results.json         # Panel evaluation outcomes (DiD, SC)
│   ├── stage6_results.json         # Sensitivity bounds, E-value, and bootstrap metrics
│   └── final_conclusion.txt        # Textual synthesis of the causal findings
├── report/
│   └── 07_final_report.ipynb       # Stage 7: Consolidated report and executive dashboard
├── requirements.txt                # Python library dependencies
└── README.md                       # Project documentation (this file)
```

---

## 6. Setup and Execution

To run this project locally, you will need a Python environment (Python 3.8+ recommended) with standard data science and causal inference packages installed.

### Step 1: Clone the Repository
```bash
git clone https://github.com/khaoulaLBD/causal_project.git
cd causal_project
```

### Step 2: Initialize a Virtual Environment
Create and activate a virtual environment to manage dependencies:
```bash
# Windows (PowerShell)
python -m venv env
.\env\Scripts\Activate.ps1

# macOS / Linux
python -m venv env
source env/bin/activate
```

### Step 3: Install Dependencies
Install all required libraries, including specialized causal libraries like DoWhy and EconML:
```bash
pip install -r requirements.txt
```

### Step 4: Run the Notebooks
You can open and execute the notebooks interactively via Jupyter Lab or VS Code. Run the notebooks sequentially to regenerate all figures and results:
1. `notebooks/02_causal_discovery.ipynb`
2. `notebooks/03_identifiability_estimation.ipynb`
3. `notebooks/04_cate_estimation.ipynb`
4. `notebooks/05_policy_evaluation.ipynb`
5. `notebooks/06_sensitivity_analysis.ipynb`
6. `report/07_final_report.ipynb`
