<!-- This is a fictional example for the Knowledge-as-Code framework. Meridian Analytics is not a real company. -->

# Foundation: Ideal Company Profile — Enterprise

**Last validated:** 2026-03-15 by VP Sales, Meridian Analytics

---

## Company Characteristics

- **Revenue:** EUR 100M-2B
- **Industries:** Financial services, e-commerce, logistics, healthcare, SaaS platforms
- **Data maturity:** Has invested in a modern data stack but has not solved data quality at scale
- **Tech stack:** Snowflake or Databricks as warehouse/lakehouse, dbt for transformations, Airflow or Dagster for orchestration, multiple source systems (Salesforce, Stripe, SAP, internal APIs)
- **Pipeline complexity:** 200+ dbt models or equivalent, 10+ data sources, at least 3 teams consuming data outputs
- **Team structure:** Dedicated data engineering team (5-30 people), at least one analytics engineering or data platform role
- **Data consumers:** Business-critical dashboards, ML models in production, or regulatory reporting that depends on pipeline outputs

## Why These Criteria Matter

- **Revenue floor (EUR 100M):** Below this, data teams are typically 1-3 people and can monitor pipelines manually. The pain is manageable. Above EUR 100M, pipeline complexity outgrows human monitoring capacity.
- **Modern data stack requirement:** Meridian integrates natively with Snowflake, Databricks, and dbt. Companies still running on-premise SQL Server or legacy ETL (Informatica, SSIS) require integration work that extends sales cycles and strains the engineering team.
- **Pipeline complexity threshold (200+ models):** This is where silent data failures start occurring regularly. Below this, teams can usually trace issues manually. Above this, root cause analysis becomes a multi-hour or multi-day investigation.
- **Multiple data consumers:** When only one team uses the data, quality issues are noticed and fixed informally. When multiple teams depend on the same pipelines, data quality failures create cascading downstream impact and political friction between teams.

## Qualifying Signals (Positive)

- Job postings for "data reliability engineer," "analytics engineer," or "data platform engineer" — signals they are trying to solve data quality with headcount
- Recent data warehouse migration (e.g., Redshift to Snowflake) — migration creates a window of instability and heightened awareness of data quality gaps
- Public incident post-mortems or blog posts mentioning data quality issues
- Regulatory requirements for data accuracy (SOX compliance, GDPR right-to-accuracy, financial reporting standards)
- Data team Slack channels with frequent "is this number right?" messages — a signal the prospect will immediately relate to
- Executive-level complaints about "not trusting the dashboards"
- dbt project with 500+ models and no automated testing beyond schema tests
- SLA commitments to internal or external customers that depend on data freshness or accuracy

## Disqualifying Signals (Negative)

- Sub-EUR 50M revenue with fewer than 3 data engineers (pain is real but budget is not)
- No modern data warehouse — still running on MySQL/PostgreSQL for analytics (integration cost too high, sales cycle too long)
- Data team reports into IT rather than a data or engineering leader (procurement process is slow, champion lacks budget authority)
- Company is mid-migration between data platforms (timing is wrong; revisit in 6 months)
- Primary data use case is ad hoc analysis only, no production pipelines (no urgency for monitoring)
- Already deployed Monte Carlo, Bigeye, or Soda with a team that is satisfied (displacement is expensive; focus on greenfield)
- Fewer than 5 dbt models or equivalent — insufficient complexity to justify the platform cost

## Buyer Personas (High Level)

Primary buyer is the **Head of Data Engineering** or **VP of Data/Analytics**. They feel the pain daily: broken dashboards, Slack fires, engineers spending 40% of time on data quality investigations instead of building new pipelines.

Secondary buyer is the **CTO or VP Engineering**. They care about reliability metrics, team velocity, and reducing the on-call burden on data engineers.

Economic buyer is the **CFO or VP Finance** in cases where regulatory reporting accuracy is the trigger. Otherwise, the data leader typically has budget authority for tools under EUR 50K ARR.

Detailed persona definitions belong in a separate `foundation-personas-buyer.md` file.

## Negative Specification

- Meridian is NOT for companies that only need dashboard monitoring (Datadog, Grafana handle this)
- Meridian is NOT for companies without a data warehouse (the product requires warehouse-native deployment)
- Meridian does NOT sell to individual data analysts — the buyer is always a data engineering or data platform leader
- Meridian does NOT compete on price with open-source alternatives (Great Expectations, dbt tests) — it competes on time-to-value, root cause analysis, and operational workflows that open-source tools lack

---

## Known Gaps

- Win/loss analysis data by industry vertical [NEEDS CREATION — only 12 closed deals to date]
- Average sales cycle length by company size segment [UNVALIDATED — estimated at 6-10 weeks but sample size is small]
- Expansion patterns post-landing (which teams adopt after the initial data engineering team) [NEEDS TRACKING]
