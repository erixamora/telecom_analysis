# ConnectaTel Customer Analysis

Exploratory data analysis of the customer base of ConnectaTel, a telecommunications company in Latin America (usage data recorded during 2024). Built with Python (pandas, seaborn, matplotlib) as part of the TripleTen Data Analyst program.

> **Resumen (ES):** análisis exploratorio del uso de mensajes, llamadas y minutos por usuario de ConnectaTel: limpieza de datos, perfil de uso por usuario, distribuciones, detección de outliers y segmentación por nivel de uso y edad.

## Objective

- Clean and validate the quality of the available data.
- Build a per-user usage profile (messages, calls, minutes).
- Segment customers by **usage level** and **age**.
- Support recommendations on plan offerings and commercial opportunities.

## Repository Structure

```
telecom_analysis/
├── datasets/
│   ├── plans.csv
│   ├── users_latam.csv
│   └── usage.csv
├── notebooks/
│   └── Project-ConnectaTel_corregido.ipynb
└── README.md
```

| File | Description |
|---|---|
| `plans.csv` | Plan details: price, included minutes and GB, cost per extra unit. |
| `users_latam.csv` | Users: name, age, city, plan, registration date, churn date. |
| `usage.csv` | Usage log: calls (duration) and messages (length), with date and event type. |

## Analysis Stages

1. **Data loading and inspection** (`shape`, dtypes, `.info()`).
2. **Data quality issues**: nulls, sentinel values (`-999` in `age`, `"?"` in `city`) and out-of-range dates.
3. **Basic cleaning**: handling sentinels, standardizing dates, checking nulls in `duration` and `length` by event type.
4. **Per-user usage statistics**: messages, calls and call minutes aggregated by `user_id` and merged with the user profile.
5. **Distributions and outliers**: histograms by plan and boxplots; IQR limits.
6. **Segmentation**: usage groups (`Bajo uso`, `Uso medio`, `Alto uso`) and age groups.

## Results Obtained in the Notebook

- The merged user profile contains **3,999 users**.
- Plan mix: **64.9% Basico** and **35.1% Premium**.
- Age shows no outliers. Messages, calls and call minutes do have outliers under the IQR rule (upper limits: 11.5 messages, 10.5 calls, 61.9 minutes per user).
- Call minutes are right-skewed. Basico-plan users show a higher proportion of messages and call minutes than Premium users in the plots.
- Users were classified into usage and age segments (stage 6).

## Status

The notebook is complete through the outlier analysis and the creation of the segmentation columns. The segment-level comparison and the executive summary for stakeholders (final stage of the template) are **not yet completed**, so this repository does not include business recommendations.

## How to Run

```bash
git clone https://github.com/erixamora/telecom_analysis.git
cd telecom_analysis
pip install pandas seaborn matplotlib numpy notebook
jupyter notebook notebooks/Project-ConnectaTel_corregido.ipynb
```

The notebook loads data from `/datasets/...` (the path used on the TripleTen platform). To run it locally, change those paths to `../datasets/plans.csv`, `../datasets/users_latam.csv` and `../datasets/usage.csv`.

## Author

Eric Zamora — [GitHub](https://github.com/erixamora) · [LinkedIn](https://www.linkedin.com/in/erixamora/)
