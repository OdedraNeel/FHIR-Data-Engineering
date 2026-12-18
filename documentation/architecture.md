# Architecture – FHIR Medallion Pipeline

## 1. Purpose

This document describes the architecture of the FHIR healthcare data engineering project implemented in Azure Databricks. The solution retrieves FHIR R4 resources from the public HAPI FHIR test server, retains raw API responses, processes resource data through Bronze and Silver layers, publishes Gold reporting materialized views, and runs data-quality checks.

The design follows a Medallion pattern:

```mermaid
flowchart LR
    API["Public HAPI FHIR R4 API"] --> ING["Databricks ingestion notebook"]
    ING --> RAW["Unity Catalog Volume<br/>fhir_raw"]
    ING --> BR["Bronze Delta tables"]
    BR --> SIL["Silver Delta tables<br/>SCD Type 2"]
    SIL --> GOLD["Gold materialized views"]
    BR --> VAL["Data validation"]
    SIL --> VAL
    GOLD --> VAL
    GOLD --> PBI["Power BI reporting"]
    AUD["pipeline_audit"] --> VAL
    VAL --> RES["data_validation_results"]
```

## 2. Platform and environment

| Component | Configuration |
|---|---|
| Cloud | Microsoft Azure |
| Data platform | Azure Databricks Free Edition |
| Compute | Serverless |
| Governance/catalog | Unity Catalog |
| Catalog | `workspace` |
| Schema | `fhir_demo` |
| Source | Public HAPI FHIR R4 test server |
| Reporting | Power BI |
| Power BI authentication approach | Service principal |
| Workflow execution | Manual |
| Raw volume | `workspace.fhir_demo.fhir_raw` |

All managed tables and the raw volume are organized under the `workspace.fhir_demo` namespace. The ingestion notebook writes raw JSON files to `/Volumes/workspace/fhir_demo/fhir_raw`.

## 3. Source system

The source endpoint configured in the ingestion notebooks is:

```text
https://hapi.fhir.org/baseR4
```

The pipeline ingests four resource types:

- `Patient` – patient demographic and contact-related attributes.
- `Encounter` – healthcare encounters and visit context.
- `Observation` – clinical measurements and observation values.
- `Condition` – conditions and their clinical/verification status.

The source is a shared public test server. Its contents can change, and it should not be treated as a production or authoritative healthcare system.

## 4. Data layers

### Raw landing – Unity Catalog Volume

The ingestion notebook preserves each paginated API response as a JSON file. Files are organized by resource type, ingestion date, and run ID:

```text
/Volumes/workspace/fhir_demo/fhir_raw/
  patient/year=YYYY/month=MM/day=DD/run_id=<run-id>/
  encounter/year=YYYY/month=MM/day=DD/run_id=<run-id>/
  observation/year=YYYY/month=MM/day=DD/run_id=<run-id>/
  condition/year=YYYY/month=MM/day=DD/run_id=<run-id>/
```

This is the raw API response landing area. It is distinct from the Bronze Delta tables.

### Bronze – raw resource records

Four Delta tables hold individual FHIR resources with their original JSON payload and ingestion metadata:

- `bronze_patient`
- `bronze_encounter`
- `bronze_observation`
- `bronze_condition`

Bronze is append-oriented. The ingestion notebook records each extracted resource as a row and uses a run ID to associate records with an ingestion execution. It also stores the source's `meta.lastUpdated` value as `source_last_updated`.

### Silver – structured resources and version history

Four Silver Delta tables contain parsed resource fields and SCD Type 2 metadata:

- `silver_patient`
- `silver_encounter`
- `silver_observation`
- `silver_condition`

The transformation retains the original resource JSON and common ingestion metadata, extracts resource-specific fields, derives patient and encounter IDs from FHIR references, calculates a SHA-256 payload hash, and maintains current and historical versions.

The current version is identified by `is_current = TRUE`. Historical versions are retained with `is_current = FALSE` and an end timestamp in `valid_to`.

### Gold – reporting materialized views

Two materialized views expose reporting-ready data:

- `gold_patient_360` – one row per current patient with demographic attributes and counts of linked encounters, observations, and conditions.
- `gold_clinical_events` – a unified event dataset combining current Encounter, Observation, and Condition records.

Both views use current Silver records. Refresh them after the Silver processing task completes.

### Validation and operational records

- `pipeline_audit` records page-level ingestion outcomes, including success/failure status, record counts, timestamps, and error messages.
- `data_validation_results` stores the results of the validation notebook, including run ID, check, layer, entity, status, severity, observed/expected values, and details.
- `silver_rejected_records` is created when the Silver transformation encounters invalid rows that meet its rejection conditions. It is optional and may not exist if no rejected rows have been written.

## 5. Orchestration architecture

The Databricks Workflow Job is named `FHIR_MEDALLION_PIPELINE`. It runs four tasks in a dependency chain:

```mermaid
flowchart TD
    A["01_fhir_ingestion"] --> B["02_bronze_to_silver_complete"]
    B --> C["03_silver_to_gold_materialized_views"]
    C --> D["04_data_validation"]
```

The six-month historical backfill notebook is not included in this job. It is a separate, manually run bootstrap/backfill activity. The workflow configuration supplied has queue enabled and the `PERFORMANCE_OPTIMIZED` performance target. No recurring schedule is configured; the job is run manually.

## 6. Reporting path

Power BI is the intended reporting client for the Gold layer. The selected authentication approach is a service principal. The report should consume the Gold reporting objects rather than independently recreating Bronze/Silver transformations.

The exact Power BI connection endpoint, service principal application details, workspace grants, and semantic model configuration are environment-specific and are not embedded in this document.

## 7. Architectural considerations and limitations

- The public HAPI FHIR server is suitable for a demonstration or learning project, not a production integration.
- The regular ingestion notebook uses a three-day `_lastUpdated` lookback. Repeated ingestion can therefore encounter records already present in Bronze; Bronze is append-oriented and does not itself enforce version-level uniqueness.
- The historical backfill is append-only and uses a composite comparison of resource ID, source update timestamp, and payload hash to avoid re-adding versions already present in Bronze.
- Silver processing deduplicates the Bronze input to the latest available row per resource ID before applying SCD Type 2. It does not preserve every intermediate version if multiple versions for one ID are present in the same Bronze batch.
- The SCD Type 2 implementation uses separate Delta operations to expire and insert versions. Do not run overlapping Silver jobs for the same resource tables.
- Late-arriving historical versions and FHIR deletion/tombstone handling are not implemented as full historical reconciliation.
- Patient names, contact details, address fragments, and raw JSON are retained in the demonstration data. Do not publish identifiable records or raw payloads in a public repository.
- Gold materialized views must be refreshed after upstream Silver changes.
