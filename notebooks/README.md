# FHIR Healthcare Data Pipeline – Databricks

## Overview

This project ingests healthcare data from a FHIR API, stores the raw data, transforms it through Bronze and Silver layers, and creates reporting-ready Gold materialized views.

The pipeline is implemented in Databricks using PySpark, Spark SQL, Delta tables, and Unity Catalog. It follows a Medallion Architecture:

**FHIR API → Bronze → Silver → Gold → Data Validation**

The notebooks cover historical data backfill, regular ingestion, transformations, reporting-layer creation, and data-quality checks.

## Architecture

| Layer / Component | Description |
|---|---|
| FHIR API | Source of Patient, Encounter, Observation, and Condition resources |
| Raw storage | Original paginated FHIR API responses stored in the `fhir_raw` volume |
| Bronze | FHIR resource payloads and ingestion metadata stored in Delta tables |
| Silver | Parsed resource attributes, deduplicated records, and SCD Type 2 history |
| Gold | Reporting-ready Patient 360 and unified Clinical Events materialized views |
| Validation | Checks across layers for schema, completeness, duplicates, reconciliation, and referential integrity |

**Databricks catalog:** `workspace`  
**Schema:** `fhir_demo`

## Notebooks

Run the notebooks in the order below for the initial pipeline setup.

### 00 – Six-Month Historical Backfill

**File:** `00_six_month_fhir_historical_backfill_schema_aligned.ipynb`

Retrieves approximately six months of historical FHIR resources from the HAPI FHIR R4 API and appends unseen resource versions to the existing Bronze tables.

Key activities:
- Checks the existing Bronze table schemas before writing.
- Retrieves historical data using the FHIR `_lastUpdated` search parameter.
- Handles paginated API responses and transient request failures.
- Converts FHIR Bundle entries into the existing Bronze table structure.
- Avoids inserting already-seen versions using resource ID, source update timestamp, and a payload hash.
- Produces a backfill summary and checks inserted records.

This notebook is intended for the initial historical load or a deliberate historical backfill. It is separate from the regular incremental ingestion notebook.

### 01 – FHIR Ingestion

**File:** `01_fhir_ingestion.ipynb`

Ingests recent FHIR resources from the HAPI FHIR R4 API. The configured lookback window is three days.

Resources ingested:
- Patient
- Encounter
- Observation
- Condition

Key activities:
- Calls the FHIR API and follows server-provided pagination links.
- Saves the original API response pages as JSON files in the `fhir_raw` volume.
- Extracts individual resources and appends them to the corresponding Bronze Delta tables.
- Captures ingestion metadata such as resource ID, resource type, source update timestamp, extraction timestamp, save timestamp, API URL, and run ID.
- Records page-level success and failure information in `pipeline_audit`.

The lookback period is configured through `LOOKBACK_DAYS` and can be adjusted as required.

### 02 – Bronze to Silver

**File:** `02_bronze_to_silver_complete.ipynb`

Transforms the raw FHIR JSON resources in Bronze into structured Silver tables.

Resources processed:
- Patient
- Encounter
- Observation
- Condition

Key activities:
- Checks the Bronze table structure and required columns.
- Extracts common metadata and resource-specific attributes from FHIR JSON.
- Parses Patient, Encounter, Observation, and Condition fields.
- Derives patient and encounter references where available.
- Generates record hashes to identify changes in resource payloads.
- Applies Slowly Changing Dimension Type 2 (SCD Type 2) logic.

The Silver tables maintain:
- `valid_from` – start of a record version's validity.
- `valid_to` – end of a record version's validity.
- `is_current` – identifies the current version.
- `record_hash` – helps identify changes in a resource.

The notebook also includes checks for current records, historical records, duplicate current versions, validity intervals, and an optional isolated SCD Type 2 test.

### 03 – Silver to Gold

**File:** `03_silver_to_gold_materialized_views.ipynb`

Creates two Gold materialized views from the current records in the Silver layer.

**1. `gold_patient_360`**

Provides a patient-level reporting view containing current patient demographic information and counts of linked:
- Encounters
- Observations
- Conditions

The Patient table is the driving table, so patients without linked clinical records can still appear with zero counts.

**2. `gold_clinical_events`**

Combines current Encounter, Observation, and Condition records into a unified clinical events structure.

The view standardizes event information such as:
- Patient ID
- Event ID
- Event type
- Event date
- Relevant clinical attributes

Key activities:
- Creates or refreshes the Gold materialized views.
- Uses the current Silver records.
- Checks row counts and duplicate keys.
- Performs referential integrity and count reconciliation checks.
- Includes example queries for reporting.

Refresh Gold after the Silver transformations have completed.

### 04 – Data Validation

**File:** `04_data_validation.ipynb`

Runs data-quality and reconciliation checks across the Bronze, Silver, and Gold layers.

Areas covered:
- Table existence and required schema checks.
- Null and blank value checks.
- Bronze record and resource-version checks.
- Silver current and historical record checks.
- SCD Type 2 metadata and validity checks.
- Patient reference integrity across related resources.
- Gold row counts and duplicate-key checks.
- Gold event count reconciliation against current Silver records.
- Pipeline audit and rejected-record checks, when those tables are available.

Validation results are appended to:

`workspace.fhir_demo.data_validation_results`

Each validation run has a unique run ID, timestamp, check name, layer, entity, status, severity, observed value, expected value, and details.

The notebook is read-only against the source data and Gold views. It writes its own validation results table.

## Execution Order

### Initial setup

1. Run **00 – Six-Month Historical Backfill** to populate the Bronze tables with historical data.
2. Run **01 – FHIR Ingestion** if you also want to execute the recent incremental ingestion.
3. Run **02 – Bronze to Silver** to transform the available Bronze data.
4. Run **03 – Silver to Gold** to create or refresh the reporting materialized views.
5. Run **04 – Data Validation** to check the pipeline outputs.

### Subsequent runs

For a regular pipeline run:

1. Run **01 – FHIR Ingestion**.
2. Run **02 – Bronze to Silver**.
3. Run **03 – Silver to Gold** to refresh the reporting views.
4. Run **04 – Data Validation**.

The six-month backfill is not intended to be part of every regular run.

## Main Data Objects

All objects are under `workspace.fhir_demo`.

| Layer | Object |
|---|---|
| Raw volume | `fhir_raw` |
| Bronze | `bronze_patient` |
| Bronze | `bronze_encounter` |
| Bronze | `bronze_observation` |
| Bronze | `bronze_condition` |
| Operational | `pipeline_audit` |
| Silver | `silver_patient` |
| Silver | `silver_encounter` |
| Silver | `silver_observation` |
| Silver | `silver_condition` |
| Gold | `gold_patient_360` |
| Gold | `gold_clinical_events` |
| Validation | `data_validation_results` |

## Technologies Used

- **Databricks** – notebook execution and data processing.
- **PySpark** – data extraction and transformation.
- **Spark SQL** – querying and materialized view creation.
- **Delta Lake** – Bronze, Silver, and validation table storage.
- **Unity Catalog** – catalog, schema, volume, and data object organization.
- **FHIR R4 API (HAPI FHIR)** – healthcare data source.
- **Python Requests** – API calls and pagination handling.

## Notes and Considerations

- The source is the shared public HAPI FHIR test server. Its data can change, and API throttling or request failures may occur.
- The historical backfill filters on FHIR `_lastUpdated`; this is not necessarily the resource creation date.
- The regular ingestion notebook uses a configurable three-day lookback window.
- Bronze is append-oriented and retains the original FHIR JSON payload along with ingestion metadata.
- The Silver transformation selects the latest available Bronze row per resource ID before applying SCD Type 2. It does not reconstruct every intermediate version when multiple historical versions are already present in a Bronze batch.
- SCD Type 2 history is maintained by comparing incoming resource hashes and source-version timestamps with existing current records.
- Gold materialized views should be refreshed only after the upstream Silver processing has completed.
- The project uses a public test FHIR endpoint; the data should not be treated as production healthcare data.

## Project Scope

This repository documents an end-to-end FHIR data engineering workflow, from API ingestion and historical backfill through structured transformations, reporting-layer creation, and data validation.
