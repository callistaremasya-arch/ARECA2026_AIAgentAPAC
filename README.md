# ARECA 2026 — AI Agent APAC

This repository contains the actuarial analysis, risk modeling, and visualization notebooks for the **ARECA 2026** competition (`ARECA2026_AIAgentAPAC`).

## Notebook Pipeline

All notebook files are located in the main repository directory in the following stage sequence:

| Code | File | Stage Summary |
| :--- | :--- | :--- |
| **T03** | `T03_exposure.ipynb` | Risk exposure mapping and analysis |
| **T04** | `T04_frequency.ipynb` | Claim/event frequency modeling |
| **T05** | `T05_severity.ipynb` | Loss severity modeling |
| **T06** | `T06_vendor_accumulation.ipynb` | Vendor-based risk accumulation analysis |
| **T07** | `T07_validation.ipynb` | Model validation and performance testing |
| **T07b** | `T07b_rerun_v03.ipynb` | Model validation rerun / iteration v03 |
| **T08** | `T08_pricing.ipynb` | Risk pricing |
| **T09** | `T09_reserving.ipynb` | Reserve estimation |
| **T10** | `T10_reinsurance.ipynb` | Reinsurance program structuring and evaluation |
| **T11** | `T11_underwriting.ipynb` | Underwriting analysis and rules |
| **T11b** | `T11b_underwriting_v07.ipynb` | Underwriting update / iteration v07 |
| **T14** | `T14_figures.ipynb` | Report figure generation saved to `06_outputs/figures` |
| **T14b** | `T14b_figures_tornado.ipynb` | Stage 14b figure generation (`update_tahap14b.zip`), outputting `F1_transmission.png` and `F2_exceedance.png` in `06_outputs/figures` |

## How to Run
1. Open the repository on GitHub or clone it to your local environment.
2. Run the `.ipynb` files in stage order using Jupyter Notebook, JupyterLab, VS Code, or Google Colab (if running in Google Drive/Colab with `update_tahap14b.zip`, ensure the project path and dependencies from `requirements.txt` are set up as configured in the notebook).
3. Adjust data paths or environment configurations as needed before executing code cells.

## Contributors
- Callista Remasya Hendy (`@callistaremasya-arch`)
- ARECA 2026 team members *(add team member names if desired)*
