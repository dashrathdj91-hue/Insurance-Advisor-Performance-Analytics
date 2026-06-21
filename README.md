# Insurance Advisor & Channel Performance Analytics

Analysis of insurance agency channel performance — policy sales, premium collection, advisor productivity, and renewal/persistency trends — to surface actionable insights for sales and retention strategy in the BFSI (insurance) sector.

> **Note on data:** This project uses a **synthetically generated dataset** that mirrors the structure of real-world insurance agency operations (advisor-wise policy sales, premiums, renewals, regions). No real customer or company data is used — it is built for portfolio/demonstration purposes only.

## Problem Statement

Insurance companies rely heavily on their agency advisor channel for both new business and long-term policy persistency (renewals). This project analyzes a sample book of **4,200 policies across 180 advisors and 6 regions** to answer:

- Which regions and channels drive the most premium revenue?
- How does advisor tenure affect customer retention?
- What does the current product mix look like, and where's the upsell opportunity?
- Who are the top-performing advisors, and what can be learned from them?

## Tools & Libraries

`Python` • `Pandas` • `NumPy` • `Matplotlib` • `Seaborn`

## Dataset

| Column | Description |
|---|---|
| Advisor_ID | Unique advisor identifier |
| Region | Mumbai, Thane, Pune, Nashik, Nagpur, Surat |
| Channel | Agency, Bancassurance, Online |
| Policy_Type | Term Plan, ULIP, Endowment, Health Rider, Pension Plan |
| Premium_Amount | Annual premium (₹) |
| Sum_Assured | Policy sum assured (₹) |
| Customer_Age / Customer_Gender | Customer demographics |
| Policy_Issue_Year | Year policy was issued |
| Advisor_Tenure_Months | Advisor's tenure with the company |
| Renewal_Status | Renewed / Lapsed |

## Key Insights

- **Advisor tenure is the strongest driver of retention** — renewal rate climbs from ~62% (advisors with <2 yrs tenure) to **89%** (advisors with 6-8 yrs tenure).
- **Thane and Surat** post the healthiest renewal rates (>79%), while **Pune** lags ~5-6 points behind.
- **Term Plans dominate** the product mix (~32% of policies), while higher-ticket ULIP and Pension products are under-represented — an upsell opportunity.
- The **Agency channel contributes ~62% of total premium**, confirming advisor-led sales as the primary revenue engine over Bancassurance and Online.
- **Nashik and Thane** lead in total premium collected despite not being the largest metro markets, suggesting strong per-advisor productivity.

## Business Recommendations

1. Invest in advisor retention and mentorship programs — tenure is directly tied to persistency.
2. Study and replicate Thane/Surat's retention practices in lagging regions like Pune.
3. Push targeted upsell campaigns for ULIP and Pension products.
4. Pair new advisors (0-2 yr tenure) with top performers to accelerate ramp-up.

## Charts

| | |
|---|---|
| ![Region Premium](images/01_region_premium.png) | ![Renewal by Region](images/02_renewal_rate_region.png) |
| ![Policy Mix](images/03_policy_type_distribution.png) | ![Tenure vs Renewal](images/04_tenure_vs_renewal.png) |
| ![Top Advisors](images/05_top_advisors.png) | ![Customer Age](images/06_customer_age_distribution.png) |
| ![Channel Premium](images/07_channel_premium.png) | |

## Repository Structure

```
├── Insurance_Advisor_Performance_Analytics.ipynb   # Full analysis notebook
├── data/
│   └── insurance_advisor_performance.csv           # Synthetic dataset
├── images/                                          # Exported chart images
└── README.md
```

## How to Run

```bash
git clone <your-repo-url>
cd Insurance-Advisor-Performance-Analytics
pip install pandas numpy matplotlib seaborn
jupyter notebook Insurance_Advisor_Performance_Analytics.ipynb
```
