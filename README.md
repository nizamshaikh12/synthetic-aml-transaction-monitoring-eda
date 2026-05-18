# Synthetic AML Transaction Monitoring EDA

Exploratory data analysis and "money logic" analytics on the SAML-D synthetic transaction monitoring dataset for Anti-Money Laundering (AML). The notebook focuses on understanding how suspicious transactions differ from normal activity across amounts, timing, locations, currencies and payment types.

## Project Overview

Using the SAML-D dataset from Kaggle, this project:

- Loads a large synthetic transaction monitoring dataset for AML
- Performs basic inspection (shape, dtypes, missing values)
- Explores the distribution of key features such as amount, time, date, payment currency, received currency, sender/receiver bank locations and payment type
- Compares normal vs laundering transactions using the `Is_laundering` and `Laundering_type` fields
- Applies practical "money logic" checks around:
  - Threshold behaviour and structuring/smurfing
  - Unusual timings (night/weekend activity)
  - High-risk geographies and cross-border flows
  - Currency and location mismatches
- Summarises key patterns and limitations in a short written conclusion

This is an EDA-first project, focused on insight and visualisation rather than building a predictive model.

## Dataset

- **Source:** Kaggle – Synthetic Transaction Monitoring Dataset for AML (SAML-D)
- **Access:** Downloaded programmatically using `kagglehub`
- **File used:** `SAML-D.csv`
- Example columns:
  - `Time`, `Date`
  - `Sender_account`, `Receiver_account`
  - `Amount`
  - `Payment_currency`, `Received_currency`
  - `Sender_bank_location`, `Receiver_bank_location`
  - `Payment_type` (e.g. Cash Deposit, Cross-border, Cheque, ACH)
  - `Is_laundering` (0/1 flag)
  - `Laundering_type` (pattern family such as fan-in, fan-out, cash deposits, etc.)

Refer to the notebook for the exact download path printed by `kagglehub` and any local adjustments.

## Notebook

- `AML-24198170.ipynb`

Main steps inside the notebook:

- Install and import `kagglehub`
- Download the SAML-D dataset
- Load `SAML-D.csv` into a Pandas DataFrame
- Basic data inspection (columns, dtypes, missingness)
- Feature-level EDA for amount, timing, currencies, locations and payment types
- Comparison of suspicious vs non-suspicious transactions using `Is_laundering` and `Laundering_type`
- Short written summary answering:
  - What patterns distinguish suspicious vs normal transactions?
  - Which locations/currencies/payment types appear higher-risk?
  - 2–3 key limitations of the analysis

## Tech Stack

- Python
- Jupyter Notebook
- Pandas
- Matplotlib / Seaborn (for visualisations)
- `kagglehub` for dataset download

## How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/nizamshaikh12/synthetic-aml-transaction-monitoring-eda.git
   cd synthetic-aml-transaction-monitoring-eda
   ```
2. Install dependencies (for example in a virtual environment):
   ```bash
   pip install pandas matplotlib seaborn jupyter kagglehub
   ```
3. Configure Kaggle access if required by `kagglehub`, or adjust the dataset path if you download the CSV manually.
4. Launch Jupyter and open the notebook:
   ```bash
   jupyter notebook AML-24198170.ipynb
   ```
5. Run all cells in order to reproduce the EDA and visualisations.

## Notes

This repository is intentionally focused on **EDA and domain reasoning** ("money logic") rather than training an AML machine learning model. Other AML repos in this portfolio may cover modelling; this project emphasises investigative analytics on synthetic data.