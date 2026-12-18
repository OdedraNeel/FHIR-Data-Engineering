# FHIR Healthcare Data Pipeline

An end-to-end healthcare data engineering project built with **Azure Databricks**, **PySpark**, **Spark SQL**, **Delta Lake**, and **Unity Catalog**. It ingests FHIR R4 resources from the public HAPI FHIR test server, processes them through Bronze and Silver layers, publishes Gold materialized views, and validates the resulting data.

## Architecture at a glance

```mermaid
flowchart LR
    A["HAPI FHIR R4 API"] --> B["Raw JSON Volume"]
    A --> C["Bronze Delta"]
    C --> D["Silver Delta<br/>SCD Type 2"]
    D --> E["Gold Materialized Views"]
    C --> F["Data Validation"]
    D --> F
    E --> F
    E --> G["Power BI"]
```

## Main capabilities

- Six-month historical FHIR backfill.
- Three-day lookback incremental ingestion.
- Raw API response retention in a Unity Catalog Volume.
- Bronze Delta tables for Patient, Encounter, Observation, and Condition.
- Structured Silver tables with SCD Type 2 version history.
- Gold `gold_patient_360` and `gold_clinical_events` materialized views.
- Cross-layer data-quality, reconciliation, and referential-integrity checks.
- Databricks Workflow orchestration through `FHIR_MEDALLION_PIPELINE`.
- Power BI reporting using a service principal authentication approach.

## Technology and environment

| Area | Configuration |
|---|---|
| Cloud | Microsoft Azure |
| Databricks | Free Edition |
| Compute | Serverless |
| Governance | Unity Catalog |
| Catalog / Schema | `workspace.fhir_demo` |
| Source | Public HAPI FHIR R4 |
| Reporting | Power BI |
| Workflow | Manual Databricks Job |

## Repository documentation

Detailed documentation is maintained in the `documentation/` folder:

| Document | Description |
|---|---|
| [Architecture](architecture.md) | Components, layers, data flow, orchestration, and architecture diagrams. |
| [Pipeline documentation](pipeline_documentation.md) | Notebook-by-notebook processing, SCD Type 2 behavior, Gold transformations, and validation. |
| [Data dictionary](data_dictionary.md) | Actual table columns, data types, descriptions, and logical relationships. |
| [Setup and execution](setup_and_execution.md) | Environment prerequisites, initial backfill, workflow execution, Power BI access, validation SQL, and troubleshooting. |

## Notebook execution

The regular workflow contains four sequential tasks:

1. `01_fhir_ingestion`
2. `02_bronze_to_silver_complete`
3. `03_silver_to_gold_materialized_views`
4. `04_data_validation`

The six-month historical backfill notebook, `00_six_month_fhir_historical_backfill_schema_aligned`, is run separately for initial loading or deliberate backfill. It is not part of the four-task workflow.

## Data objects

All objects are organized under `workspace.fhir_demo`.

**Bronze**
- `bronze_patient`
- `bronze_encounter`
- `bronze_observation`
- `bronze_condition`

**Silver**
- `silver_patient`
- `silver_encounter`
- `silver_observation`
- `silver_condition`

**Gold**
- `gold_patient_360`
- `gold_clinical_events`

**Operational and validation**
- `pipeline_audit`
- `data_validation_results`
- `silver_rejected_records` (optional; created when rejected rows are written)

**Raw storage**
- Unity Catalog Volume: `fhir_raw`

## Important notes

- The source is a shared public test FHIR server. It is intended for demonstration and development, not production clinical use.
- The pipeline retains raw JSON and patient-related fields. Treat extracts as sensitive and do not commit identifiable data to a public repository.
- The incremental ingestion uses a three-day `_lastUpdated` lookback.
- Silver uses SCD Type 2, but the current transformation selects the latest Bronze row per resource ID in a batch; it does not preserve every intermediate version found within that same batch.
- Run the pipeline tasks sequentially. Do not run overlapping Silver SCD2 executions.
- Gold materialized views must be refreshed after Silver processing.

For implementation details and operational instructions, start with [Setup and execution](setup_and_execution.md).
