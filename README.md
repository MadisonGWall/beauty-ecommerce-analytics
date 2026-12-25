# Beauty E-commerce Analytics

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?logo=duckdb&logoColor=black)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)

An end-to-end analysis of customer shopping behavior, cart abandonment, and delayed conversion across **20.7 million e-commerce events**. I built a reproducible analytical workflow to investigate whether session-level conversion metrics overlook later purchasing activity.

[Full case study](https://madison-portfolio-sepia.vercel.app/work/beauty-ecommerce/)

## Technologies

- **Data processing and storage:** Python, DuckDB, SQL
- **Analysis and visualization:** pandas, Matplotlib
- **Development:** Jupyter Notebook

## Dataset

| 20.7M raw events | 4.54M sessions | 5 months | 3.73M session-product records |
| --- | --- | --- | --- |

Five monthly CSV files of behavioral events from a cosmetics retailer, including cart additions, removals, purchases, customer identifiers, session identifiers, timestamps, and product information.

## The Process

### Data engineering and modeling

I integrated the raw CSVs into DuckDB, audited event and session integrity, and constructed analytical tables at the session and session-product levels before measuring conversion.

```mermaid
flowchart LR
    A[Five source CSVs] --> B[DuckDB ingestion]
    B --> C[Audit and clean events]
    C --> D[Session model]
    C --> E[Session-product model]
    D --> F[Temporal purchase attribution]
    E --> F
    F --> G[KPI analysis and visualization]
```

### Key technical decisions

| Challenge | Decision |
| --- | --- |
| Duplicate events | Identified and removed 5.4% duplicate events prior to analysis. |
| Session ID collisions | Used composite session keys to distinguish shopping sessions across customers. |
| Different analytical grains | Built separate session and session-product models to distinguish customer journey metrics from product-level behavior. |
| Purchases across multiple visits | Used temporal SQL joins to match later purchases to earlier non-purchasing cart sessions without dropping non-converting sessions. |
| Incomplete follow-up | Excluded initial sessions with fewer than seven observable days to avoid understating delayed conversion. |

### SQL implementation

The analysis links later paid purchase events to the original session within a seven-day observation window. A left join retains sessions without a subsequent purchase.

```sql
LEFT JOIN cleaned_events AS e
    ON s.user_id = e.user_id
    AND s.user_session <> e.user_session
    AND e.event_type = 'purchase'
    AND e.price > 0
    AND e.event_time > s.session_end
    AND e.event_time <= s.session_end + INTERVAL '7 days'
```

### KPI development

Defined conversion at the session level and constructed the eligible cohort:

- 985,813 cart sessions
- 859,529 non-purchasing cart sessions
- 820,463 eligible non-purchasing cart sessions with seven days of follow-up

Seven-day delayed conversion is the proportion of eligible non-purchasing cart sessions followed by a purchase within seven days of session end. Same-session and delayed conversion use different denominators and are not additive.

## Key Findings

| Finding | Result |
| --- | --- |
| Seven-day delayed conversion | **25.7%** of eligible sessions |
| Conversion timing | **61.1%** of seven-day conversions occurred within 24 hours |
| Cart removal | **+9.2 percentage points** higher delayed conversion associated with removal |
| Product recovery | **94.7%** of later-converting sessions involved products outside the original cart |

## Proposed Experiment

Based on the observed behavior, I designed a customer-level randomized A/B/n experiment to compare:

- **Holdout:** No message
- **Control:** Cart reminder
- **Treatment:** Cart reminder plus product recommendations

The primary KPI is seven-day customer conversion. Secondary metrics include revenue per customer and original-product recovery. Guardrails include unsubscribe rates and gross profit per customer (requires additional cost data).

The experiment is proposed, not executed.

## Repository Structure

<!-- PROVISIONAL -->

```text
beauty-ecommerce-analytics/
├── notebooks/
│   ├── data_audit.ipynb
│   └── analysis.ipynb
├── sql/                    # SQL queries, if extracted into standalone files
├── figures/                # Selected analytical visualizations
├── data/
│   └── README.md           # Source data and placement instructions
├── requirements.txt
├── .gitignore
└── README.md
```

## Running the Project

1. Clone the repository.
2. Create a Python virtual environment and install the dependencies from `requirements.txt`.
3. Obtain the five monthly source CSVs and place them in the documented data directory.
4. Run the data audit notebook, then the analysis notebook.

## Limitations & Future Work

- The observational dataset covers one retailer and cannot establish causality or campaign effectiveness.
- Multiple initial sessions can correspond to the same subsequent purchase.
- Missing event identifiers and product metadata constrain analytical precision.
- A future randomized experiment could validate the re-engagement strategy at the customer level.

## Preview

<!-- Add one existing conversion timing chart here after verifying its relative path. -->

[View the visual analysis and technical deep dive](https://madison-portfolio-sepia.vercel.app/work/beauty-ecommerce/)

