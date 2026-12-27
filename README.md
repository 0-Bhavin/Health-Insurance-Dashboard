# Health Insurance Claim Rejections: Power BI Dashboard

**A settled claim is not always a fully paid claim.** This dashboard compares health insurers in India by the share of claims they settle and the share of money they pay.

## Business problem

A health insurance broker runs a claims support desk for policyholders. It needs to know which insurers reject most, which pay short, and where to check a claim before filing it. *The broker is a portfolio scenario, not a real client.*

## Dashboard

### Page 1: Who says no
<img width="4150" height="2400" alt="Health_Insurance_Dashboard_page-0001" src="https://github.com/user-attachments/assets/475f77f0-761a-40e0-9c69-49bdb979dd22" />


### Page 2: The money gap
<img width="4150" height="2400" alt="Health_Insurance_Dashboard_page-0002" src="https://github.com/user-attachments/assets/42d7ebfe-cfc3-4d55-839c-9242208a7852" />


### Page 3: Insurer scorecard
<img width="4150" height="2400" alt="Health_Insurance_Dashboard_page-0003" src="https://github.com/user-attachments/assets/b6b1b4c9-ffd7-4c74-88ea-5cfde622073e" />


## Key findings

| Finding | Action for the claims desk |
|---|---|
| ManipalCigna settled 95.87% of claims by count but 73.16% by amount (2025-26) | Review estimates and likely deductions before filing |
| Universal Sompo settled 84.77% by count and 72.11% by amount (2025-26) | Run both checks on every claim |
| Five insurers have a gap of 5 points or more (2025-26) | Explain a possible shortfall to the client early |
| Star Health repudiated 13.58% of decided claims (2024-25) | Prioritise pre-checks for its policyholders |

**Gap** = share of claims settled minus share of money settled.

## Data sources

| File | Contents | Source |
|---|---|---|
| `health_claims_insurer_year.csv` | Settlement ratios, incurred claims ratio and complaints, 2023-24 to 2025-26 | [HappyInsurance: India health insurance claims](https://github.com/happyinsurance/india-health-insurance-claims) (CC BY 4.0) |
| `health_repudiations_2024_25.csv` | Claims decided and repudiated, five standalone health insurers | IRDAI Handbook 2024-25, via [Rakshit Insurance](https://www.rakshitinsurance.com/insurer-claim-settlement-ratio) |

## Model and tools

- Power BI Desktop (PBIP project), Power Query and DAX
- `Claims` table with `Insurer` and `Year` dimensions; `Repud` linked to `Insurer`
  <img width="810" height="467" alt="Screenshot 2026-12-27 100928" src="https://github.com/user-attachments/assets/b810e8e8-aae2-4efe-9650-f96e53f071e7" />

- Drillthrough to an insurer scorecard and a synced year slicer

## Limitations

- Data is annual and covers 24 insurers, not the whole market.
- 2025-26 figures are unaudited filings, and some insurers lack amount figures.
- Repudiation data covers only five standalone insurers, for 2024-25.
- Averages treat small and large insurers equally.
- A shortfall can come from co-payments, room rent limits or non-payable items, so it does not prove unfair rejection.

## About me

**Bhavin Prajapati**, B.Tech student in AI & Data Science (2023–2027) at K. J. Somaiya Institute of Technology, Mumbai.
- [GitHub](https://github.com/0-Bhavin) · [LinkedIn](https://www.linkedin.com/in/bhavin-prajapati-8b3b5a351)
