# Setup and Execution – FHIR Medallion Pipeline

## 1. Environment prerequisites

The project environment supplied for this documentation is:

| Requirement | Configuration |
|---|---|
| Cloud | Microsoft Azure |
| Databricks edition | Free Edition |
| Compute | Serverless |
| Governance | Unity Catalog |
| Catalog | `workspace` |
| Schema | `fhir_demo` |
| Source API | Public HAPI FHIR R4 |
| Reporting client | Power BI |
| Power BI authentication approach | Service principal |
| Workflow trigger | Manual |

You need access to the Databricks workspace and permission to use the `workspace` catalog and `fhir_demo` schema. Permissions to create volumes/tables/materialized views and to grant access may require additional privileges.

## 2. Required project objects

The notebooks expect the following namespace:

```text
workspace.fhir_demo
```

Main objects:

```text
Volumes/
  fhir_raw/

Tables:
  bronze_patient
  bronze_encounter
  bronze_observation
  bronze_condition
  pipeline_audit
  silver_patient
  silver_encounter
  silver_observation
  silver_condition
  gold_patient_360              (materialized view)
  gold_clinical_events          (materialized view)
  data_validation_results
```

`silver_rejected_records` is optional and is written when rejected rows are produced.

The ingestion notebook uses this volume path:

```text
/Volumes/workspace/fhir_demo/fhir_raw
```

Confirm the volume is available to the notebook identity. If the volume has not been created, create it in Unity Catalog using an identity with the required privileges. Do not create a second volume if the expected one already exists.

## 3. Notebook files

The project uses these notebooks:

| Notebook | Purpose | In workflow? |
|---|---|---|
| `00_six_month_fhir_historical_backfill_schema_aligned` | One-time six-month historical backfill | No |
| `01_fhir_ingestion` | Three-day incremental FHIR ingestion | Yes |
| `02_bronze_to_silver_complete` | Structured transformations and SCD Type 2 | Yes |
| `03_silver_to_gold_materialized_views` | Gold materialized view creation/refresh | Yes |
| `04_data_validation` | Cross-layer validation and reconciliation | Yes |

Place the four workflow notebooks at the paths configured in the Databricks job, or update the job task paths to match the workspace location where you deploy them.

## 4. Initial setup and bootstrap

### Step 1 – Confirm catalog and schema

In Databricks, verify that `workspace` and `workspace.fhir_demo` exist and that the job's run identity can use them.

Example inspection:

```sql
SHOW CATALOGS;
SHOW SCHEMAS IN workspace;
SHOW TABLES IN workspace.fhir_demo;
```

### Step 2 – Confirm raw volume

Confirm the Unity Catalog volume exists:

```sql
DESCRIBE VOLUME workspace.fhir_demo.fhir_raw;
```

The raw response files are written beneath `/Volumes/workspace/fhir_demo/fhir_raw`.

### Step 3 – Run historical backfill once

Run `00_six_month_fhir_historical_backfill_schema_aligned` separately when establishing the initial historical dataset or when a deliberate backfill is required.

The backfill:
- Queries the six-month `_lastUpdated` window.
- Uses server-driven pagination.
- Retries transient request failures.
- Aligns records to the existing Bronze schema.
- Appends unseen versions using resource ID, source timestamp, and JSON payload hash.

It is append-only and should not be treated as a routine step in every regular run.

### Step 4 – Run the regular workflow

Run `FHIR_MEDALLION_PIPELINE` after the historical backfill (or whenever incremental processing is required).

## 5. Databricks Workflow configuration

The job is named:

```text
FHIR_MEDALLION_PIPELINE
```

Its configured task sequence is:

```mermaid
flowchart TD
    A["execute_01_fhir_ingestion"] --> B["execute_02_bronze_to_silver"]
    B --> C["execute_03_silver_to_gold"]
    C --> D["04_data_validation"]
```

| Setting | Value |
|---|---|
| Queue | Enabled |
| Performance target | `PERFORMANCE_OPTIMIZED` |
| Task source | `WORKSPACE` |
| Trigger | Manual, based on the supplied configuration and user confirmation |

Task dependencies are sequential. The backfill notebook is not included in this job.

### Run the job

1. Open the Databricks workspace.
2. Select **Workflows**.
3. Open `FHIR_MEDALLION_PIPELINE`.
4. Review the task graph and verify notebook paths.
5. Select **Run now**.
6. Open the run details to inspect task status, duration, output, and errors.

## 6. Regular operating procedure

For a regular manual run:

1. Start `FHIR_MEDALLION_PIPELINE`.
2. Confirm `execute_01_fhir_ingestion` succeeds.
3. If ingestion fails, inspect the task output and `pipeline_audit`.
4. Confirm Bronze-to-Silver completes and review its SCD2 summary.
5. Confirm the Gold materialized views refresh after Silver.
6. Review the validation task summary and persisted findings.

The incremental notebook uses a three-day `_lastUpdated` lookback and a page size of 100. Repeated ingestion can create repeated Bronze occurrences; Silver selects the latest available row per resource ID before SCD2 processing.

## 7. Power BI connection

Power BI is the intended reporting client, with service principal authentication selected for the connection approach.

For the connection, the Databricks administrator/workspace owner must provide the correct workspace/SQL endpoint details and configure the service principal permissions. These environment-specific values are intentionally not included in source control.

At a minimum, the identity used by Power BI needs access to the catalog/schema and read access to the Gold materialized views. Follow your organization's credential management process for client secrets/certificates; never place credentials in notebooks, Markdown files, Git, or report source files.

Recommended reporting objects:

- `workspace.fhir_demo.gold_patient_360`
- `workspace.fhir_demo.gold_clinical_events`

Use the Gold layer as the reporting contract rather than connecting a report directly to raw JSON.

## 8. Validation and useful SQL

### Latest validation runs

```sql
SELECT
    validation_run_id,
    MAX(validated_at) AS latest_validation_time,
    COUNT(*) AS checks,
    SUM(CASE WHEN status = 'FAIL' THEN 1 ELSE 0 END) AS failed_checks,
    SUM(CASE WHEN status = 'WARN' THEN 1 ELSE 0 END) AS warning_checks
FROM workspace.fhir_demo.data_validation_results
GROUP BY validation_run_id
ORDER BY latest_validation_time DESC;
```

### Review failed and warning checks

```sql
SELECT *
FROM workspace.fhir_demo.data_validation_results
WHERE status IN ('FAIL', 'WARN')
ORDER BY validated_at DESC, severity, layer, entity, check_name;
```

### Review ingestion audit

```sql
SELECT
    run_id,
    resource_name,
    status,
    COUNT(*) AS pages,
    SUM(records_received) AS records_received
FROM workspace.fhir_demo.pipeline_audit
GROUP BY run_id, resource_name, status
ORDER BY run_id DESC, resource_name, status;
```

### Check current and historical Silver versions

```sql
SELECT
    is_current,
    COUNT(*) AS row_count
FROM workspace.fhir_demo.silver_patient
GROUP BY is_current;
```

Repeat for the other Silver resource tables as needed.

## 9. Troubleshooting

| Symptom | What to inspect |
|---|---|
| API request fails or times out | Ingestion task output, endpoint availability, request timeout, and `pipeline_audit.error_message`. The public server may throttle or change. |
| Raw file not written | Volume existence, Unity Catalog privileges, and the `/Volumes/workspace/fhir_demo/fhir_raw` path. |
| Bronze table missing | Confirm ingestion completed and the notebook identity can create/write Delta tables in the schema. |
| Silver table has fewer IDs than Bronze | Review invalid JSON, missing required fields, missing source timestamps, rejected rows, and latest-row deduplication behavior. |
| SCD2 duplicate current rows | Inspect resource ID grouping and ensure overlapping Silver runs did not occur. |
| Unexpected SCD2 history | Compare `record_hash`, `source_version_ts`, `valid_from`, and `valid_to`; remember same-batch intermediate versions are collapsed before SCD2. |
| Gold data is stale | Refresh Gold materialized views after Silver processing; confirm the Silver task succeeded first. |
| Gold count reconciliation warning | Check current Silver counts, missing/blank patient references, and materialized view refresh state. |
| Unmatched patient/encounter references | The referenced resource may be outside the three-day incremental window or absent from the loaded source data. Review before treating as a defect. |
| Power BI cannot see Gold objects | Check the selected service principal, catalog/schema usage, object SELECT privileges, and the configured Databricks connection endpoint. |

## 10. Security and data handling

- The project retains raw FHIR JSON and patient-related attributes such as names, addresses, and telecom values.
- Treat the data as sensitive even though the source is a public test server.
- Do not commit API credentials, service principal secrets, tokens, or identifiable extracts to source control.
- Restrict access to the raw volume and Bronze/Silver layers.
- Grant reporting identities only the access required to consume Gold outputs.
- Do not use this public test-server pipeline as a production clinical system without appropriate security, privacy, reliability, and compliance controls.

## 11. Known limitations

- The HAPI FHIR endpoint is a shared public test service and is not a production-grade source.
- The regular ingestion notebook uses a rolling three-day lookback and appends to Bronze.
- The historical backfill uses `_lastUpdated`, not resource creation time, and does not guarantee every prior version is returned.
- Silver deduplicates to the latest available Bronze row per resource ID before SCD Type 2 processing.
- Late-arriving versions and FHIR deletes/tombstones are not fully reconciled.
- Silver SCD2 expire/insert operations are separate Delta transactions; avoid concurrent runs.
- The job is manually triggered; no recurring schedule is defined in the supplied configuration.
- Compute sizing, retry policies, notifications, and timeout policies are not documented because they were not present in the supplied job definition.
