<!-- This is a fictional example for the Knowledge-as-Code framework. Meridian Analytics is not a real company. -->

# Foundation: Product — Meridian Platform

**Last validated:** 2026-03-15 by CTO and Head of Product, Meridian Analytics

---

## What Meridian Is

A data observability platform that monitors data pipelines for quality issues, diagnoses root causes, alerts the right team, and tracks data quality SLAs over time. Deployed inside the customer's cloud environment. Connects to their data warehouse and orchestrator to provide end-to-end visibility into pipeline health.

**Simplest framing:** Meridian catches data problems before your stakeholders do, and tells you exactly where to fix them.

## Three Defining Characteristics

1. **Root cause, not just detection.** Most monitoring tools tell you something broke. Meridian traces the failure upstream through the dependency graph to the specific model, source, or transformation where the issue originated. This turns a 3-hour investigation into a 5-minute fix.
2. **Data-team-native workflows.** Alerts route to the right team in Slack or PagerDuty with full context: what broke, when, what downstream assets are affected, and a link to the exact dbt model or query. Engineers can triage without context-switching.
3. **SLA tracking with teeth.** Customers define data quality SLAs (freshness, volume, schema, custom rules) and Meridian tracks compliance over time. This gives data leaders a way to report on reliability to their stakeholders with hard numbers, not anecdotes.

---

## Product Modules

### Monitor

Continuously monitors data assets for anomalies across five dimensions:

- **Freshness:** Is data arriving on schedule? Detects late-arriving tables and partitions.
- **Volume:** Are row counts within expected bounds? Detects unexpected drops, spikes, or empty loads.
- **Schema:** Have columns been added, removed, renamed, or retyped? Detects breaking changes from upstream sources.
- **Distribution:** Are value distributions consistent with historical patterns? Detects drift in categorical and numerical fields.
- **Custom rules:** User-defined SQL-based assertions. Equivalent to dbt tests but with historical tracking, anomaly detection, and alerting built in.

ML-based anomaly detection learns normal patterns per table and adjusts for seasonality (daily, weekly, monthly cycles). No manual threshold configuration required for standard checks, though users can override with fixed thresholds.

**Limitation:** Anomaly detection requires 14 days of history to establish baselines. New tables have no ML-based monitoring until day 15. Users can set manual thresholds for new tables as a workaround.

### Alert

Routes incidents to the right person through the right channel:

- **Integrations:** Slack, PagerDuty, Opsgenie, email, webhooks. No Microsoft Teams integration yet.
- **Routing rules:** Route by schema, tag, owner, severity, or custom rules. Supports on-call rotation alignment with PagerDuty schedules.
- **Context:** Every alert includes: what failed, when it last passed, which downstream tables/dashboards are affected, a direct link to the lineage view, and suggested severity based on downstream impact.
- **Noise reduction:** Groups related failures into a single incident when they share a root cause. Suppresses alerts during known maintenance windows.

**Limitation:** Alert fatigue is a real risk during initial deployment. The first 2-3 weeks typically produce noisy alerts as the system learns. Onboarding includes a tuning phase to reduce false positives.

### Diagnose

Root cause analysis engine:

- **Lineage integration:** Parses dbt manifest files and Airflow/Dagster DAGs to build a full dependency graph. Traces failures upstream to the originating source.
- **Change detection:** Correlates data anomalies with recent code changes (dbt model modifications, schema migrations, source system updates) by connecting to the Git repository.
- **Impact analysis:** Shows all downstream assets affected by a failure — tables, dashboards (Looker, Tableau, Mode), ML models, and reverse ETL syncs.
- **Blast radius estimation:** Quantifies the number of downstream consumers and business processes affected, helping engineers prioritise which failures to fix first.

**Limitation:** Lineage parsing works well for dbt and Airflow/Dagster. Support for Prefect and Mage is in beta. Custom orchestrators require manual lineage configuration via YAML. Lineage accuracy depends on the customer maintaining up-to-date dbt manifest files.

### Track

Data quality SLA management:

- **SLA definitions:** Define freshness, accuracy, and completeness targets per table, schema, or domain.
- **Compliance dashboards:** Track SLA adherence over time with daily/weekly/monthly views. Exportable reports for stakeholder communication.
- **Trend analysis:** Identify whether data quality is improving or degrading over time across the organisation.
- **Accountability:** Tag tables with owners. SLA reports show compliance by team, making data quality a shared responsibility with clear ownership.

**Limitation:** Track module is the newest. Reporting is functional but not yet customisable — customers get a standard dashboard layout. Custom report builder is on the roadmap for Q3 2026.

---

## What Meridian Does NOT Do

- **No data transformation or pipeline execution.** Meridian observes pipelines; it does not run them. It is not a replacement for dbt, Airflow, or Dagster.
- **No streaming pipeline support.** Meridian monitors batch pipelines only. Kafka, Flink, and Spark Streaming are not supported. This is the most frequently requested feature and is on the roadmap for H2 2026.
- **No data cataloguing or discovery.** Meridian tracks lineage and metadata for monitoring purposes but is not a data catalog. It integrates with Atlan and DataHub but does not replace them.
- **No data masking, PII detection, or governance.** Meridian reads metadata and query logs but does not scan data values for sensitive content. Customers needing data governance should use Collibra, Atlan, or similar.
- **No support for on-premise data warehouses.** Meridian requires cloud-native deployment (AWS, GCP, or Azure). On-premise SQL Server, Oracle, or Teradata are not supported.

---

## Technical Characteristics

- **Stack:** Python (FastAPI backend), React (frontend), PostgreSQL (metadata store), Celery + Redis (task queue), Kubernetes (deployment)
- **Deployment:** Runs inside the customer's cloud account (AWS, GCP, Azure). No data leaves the customer's environment. Meridian reads metadata, query logs, and information schema — it does not copy or store the customer's actual data.
- **Data warehouse support:** Snowflake (GA), Databricks (GA), BigQuery (GA), Redshift (beta)
- **Orchestrator support:** Airflow (GA), Dagster (GA), Prefect (beta), Mage (beta)
- **Transformation support:** dbt Core (GA), dbt Cloud (GA via API), SQLMesh (beta)
- **Authentication:** SSO via SAML/OIDC. Role-based access control with schema-level permissions.
- **Scale:** Tested up to 50,000 monitored tables across 200+ data sources. Performance degrades above 100,000 tables — optimisation work planned for Q2 2026.

---

## Deployment Reality

- **Installation:** Helm chart deployed to customer's Kubernetes cluster. Typical setup takes 2-4 hours with a data engineer present. Requires cluster-admin access during installation.
- **Time to first value:** Customers see their first anomaly alerts within 24 hours of connecting a data source. Full ML-based monitoring requires 14 days of baseline collection.
- **Onboarding:** A Meridian engineer runs 3 onboarding sessions over the first 2 weeks: initial setup, alert tuning, and SLA configuration. This is included in the contract.
- **Ongoing maintenance:** Minimal. Meridian auto-updates via Helm. Customers manage their own Kubernetes infrastructure.

---

## Team (as of March 2026)

- **Total headcount:** 15
- **Founders:** 2 (CEO — ex-data engineering lead at Shopify; CTO — ex-infrastructure engineer at Datadog)
- **Engineering:** 7 (3 backend, 2 frontend, 1 infra/DevOps, 1 ML)
- **Product:** 1
- **GTM:** 3 (1 sales lead, 1 solutions engineer, 1 marketing)
- **Customer success:** 2

**Implication of team size:** Cannot support more than 3 concurrent new customer onboardings. Custom integration work competes with product development for engineering time. Every feature request is a prioritisation decision against a small backlog capacity.

---

## Pricing

- **Model:** Per-monitored-table per month. Tiers at 500, 2,000, and 5,000 tables.
- **Entry price:** EUR 2,000/month for up to 500 tables (annual contract)
- **Mid-tier:** EUR 6,000/month for up to 2,000 tables
- **Enterprise:** EUR 12,000/month for up to 5,000 tables, includes dedicated support and custom SLA reporting
- **Above 5,000 tables:** Custom pricing

Pricing is competitive with Monte Carlo and Bigeye but higher than open-source alternatives (Great Expectations, Elementary). The value justification is time-to-value, root cause analysis, and operational workflow — not monitoring coverage alone.

---

## Active Roadmap (March 2026)

| Feature | Module | Target | Why it matters |
|---|---|---|---|
| Streaming pipeline support | Monitor | H2 2026 | Most requested feature. Blocks deals with companies running Kafka-heavy architectures. |
| Custom report builder | Track | Q3 2026 | Enables stakeholder reporting without manual exports. |
| Microsoft Teams integration | Alert | Q2 2026 | Required by ~30% of enterprise prospects. Currently losing deals where Teams is the primary collaboration tool. |
| Prefect/Mage GA | Diagnose | Q2 2026 | Expands addressable market beyond Airflow/Dagster shops. |
| Performance optimisation (100K+ tables) | Platform | Q2 2026 | Unblocks largest enterprise deals. |

---

## Known Gaps

- No customer-facing API documentation (internal API exists but is undocumented for external use) [IN PROGRESS]
- No self-service trial or freemium offering — every deal requires a sales conversation and guided onboarding [DELIBERATE CHOICE for now, revisit at 50 customers]
- No SOC 2 Type II certification yet [IN PROGRESS — expected Q3 2026]
