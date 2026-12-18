# Pipeline Documentation – FHIR Medallion Pipeline

## 1. Pipeline summary

The pipeline ingests four FHIR R4 resource types from the public HAPI FHIR server and processes them into reporting-ready Gold materialized views.

| Stage | Notebook / Job task | Main output |
|---|---|---|
| Historical bootstrap | `00_six_month_fhir_historical_backfill_schema_aligned` (run separately) | Historical rows in Bronze |
| Incremental ingestion | `01_fhir_ingestion` | Raw JSON files, Bronze tables, `pipeline_audit` |
| Bronze to Silver | `02_bronze_to_silver_complete` | Four Silver SCD Type 2 tables; optional rejected-record table |
| Silver to Gold | `03_silver_to_gold_materialized_views` | `gold_patient_360`, `gold_clinical_events` |
| Validation | `04_data_validation` | `data_validation_results` |

All tables use catalog `workspace` and schema `fhir_demo`.

## 2. Historical backfill

**Notebook:** `00_six_month_fhir_historical_backfill_schema_aligned.ipynb`

This notebook is intended for a one-time initial historical load or a deliberate backfill. It queries the HAPI FHIR R4 endpoint for a six-month window using `_lastUpdated` date boundaries and server-driven pagination.

It is aligned to the existing eight-column Bronze schema:

- `api_url_or_params`
- `data_saved_at`
- `extraction_timestamp`
- `resource_id`
- `resource_json`
- `resource_type`
- `run_id`
- `source_last_updated`

The notebook calculates a temporary SHA-256 hash for the JSON payload and uses the combination of resource ID, source last-updated value, and payload hash to identify already-ingested versions. The hash is not added to the Bronze schema.

The backfill is append-only. It does not delete existing Bronze data. The date window is based on FHIR `_lastUpdated`, not resource creation date. A normal FHIR search response does not guarantee retrieval of every prior historical version of a resource.

The backfill is not one of the four tasks in the scheduled Databricks Workflow definition; run it separately when required.

## 3. Incremental ingestion

**Notebook:** `01_fhir_ingestion.ipynb`  
**Workflow task:** `execute_01_fhir_ingestion`

### Configuration in the notebook

| Parameter | Value |
|---|---|
| FHIR base URL | `https://hapi.fhir.org/baseR4` |
| Catalog | `workspace` |
| Schema | `fhir_demo` |
| Raw volume path | `/Volumes/workspace/fhir_demo/fhir_raw` |
| Lookback | 3 days |
| Page size | 100 |
| Resources | Patient, Encounter, Observation, Condition |

The notebook calculates a UTC start time using `LOOKBACK_DAYS` and requests resources whose `_lastUpdated` is greater than or equal to that time.

### Processing steps

1. Creates a unique run ID.
2. Creates `pipeline_audit` if it does not already exist.
3. Calls the FHIR endpoint for each resource type.
4. Requests JSON in FHIR format and follows the server-provided `next` pagination link.
5. Saves each original response page to the raw volume under resource/date/run folders.
6. Extracts each resource from the Bundle entries.
7. Writes the individual resource JSON and metadata to the matching Bronze Delta table in append mode.
8. Appends a `SUCCESS` audit row for a successfully processed page.
9. On an exception, appends a `FAILED` audit row and re-raises the exception.

The incremental notebook uses a request timeout and a short pause between pages. It does not implement the explicit retry loop used in the historical backfill notebook.

### Bronze targets

| FHIR resource | Bronze table |
|---|---|
| Patient | `workspace.fhir_demo.bronze_patient` |
| Encounter | `workspace.fhir_demo.bronze_encounter` |
| Observation | `workspace.fhir_demo.bronze_observation` |
| Condition | `workspace.fhir_demo.bronze_condition` |

## 4. Bronze to Silver transformation

**Notebook:** `02_bronze_to_silver_complete.ipynb`  
**Workflow task:** `execute_02_bronze_to_silver`

For each resource, the notebook:

1. Reads its Bronze table.
2. Selects the raw JSON and common ingestion metadata.
3. Parses `source_last_updated` into `source_version_ts`.
4. Rejects rows missing `resource_id`, `resource_json`, or a readable JSON `resourceType`; rejected rows are appended to `silver_rejected_records`.
5. Deduplicates the available Bronze input to the latest row per `resource_id`, ordering by source version timestamp, saved timestamp, and extraction timestamp.
6. Extracts common and resource-specific attributes from the JSON.
7. Parses FHIR references to derive `subject_id` and `encounter_id`.
8. Calculates a SHA-256 `record_hash` and sets `processed_at`.
9. Applies SCD Type 2 to the corresponding Silver table.

### Resource-specific extraction

| Resource | Extracted attributes |
|---|---|
| Patient | Patient name, gender, birth date, active flag, city, state, country, telecom value |
| Encounter | Class code/display, period start/end, service provider, participant name |
| Observation | Category, observation code, effective date/time, numeric value, unit, text value |
| Condition | Clinical status, verification status, onset date/time, recorded date |

Common fields include FHIR resource metadata, subject/encounter references, status, and code display. Optional or absent FHIR fields can remain `NULL`.

### SCD Type 2 logic

The Silver layer tracks resource versions using `record_hash`, `source_version_ts`, `valid_from`, `valid_to`, and `is_current`.

| Scenario | Behavior |
|---|---|
| First load | Insert the source row as current |
| New resource ID | Insert a new current version |
| Existing ID, same hash | No change |
| Existing ID, changed hash and newer source timestamp | Expire the current version and insert a new current version |
| Older or equal source timestamp | Do not replace the current version |

`valid_from` is based on the source `meta.lastUpdated` timestamp, with extraction timestamp as a fallback. Current rows have `valid_to = NULL` and `is_current = TRUE`. Expired rows have `is_current = FALSE` and `valid_to` set to the newer source version timestamp.

**Important implementation boundaries:**

- The transformation selects only the latest available Bronze row per resource ID in a run. It captures history across successive pipeline executions, but not all intermediate versions in a single Bronze batch.
- The implementation does not insert late-arriving older versions into the middle of an existing history.
- FHIR deletion/tombstone processing is not implemented.
- Expiration and insertion are separate Delta operations. Avoid concurrent runs against the same Silver targets.

## 5. Silver to Gold

**Notebook:** `03_silver_to_gold_materialized_views.ipynb`  
**Workflow task:** `execute_03_silver_to_gold`

The notebook creates or refreshes two Gold materialized views using only Silver rows where `is_current = TRUE`.

### `gold_patient_360`

One row per current Patient, with:

- `patient_id`
- `gender`
- `birth_date`
- `active`
- `total_encounters`
- `total_observations`
- `total_conditions`

The Patient table is the driving dataset. It uses left joins to aggregate clinical resources by `subject_id`. Patients without linked clinical resources remain in the output with zero counts. Clinical resources with blank or null patient references are excluded from patient-level counts.

### `gold_clinical_events`

A unified event dataset created with `UNION ALL` across current Encounter, Observation, and Condition rows.

| Event type | Event date mapping | Event code mapping | Event description mapping |
|---|---|---|---|
| Encounter | `encounter_start` | `encounter_class` | `class_display`, then `code_display`, then `service_provider` |
| Observation | `effective_datetime` | `observation_code` | `code_display` |
| Condition | `onset_datetime`, falling back to `recorded_date` | Code extracted from `resource_json` | `code_display` |

The output standardizes event ID/type, patient ID, encounter ID, status, date/time, code, description, numeric/text value, unit, and source last-updated timestamp.

The event uniqueness key is the combination `(event_type, event_id)` because resource IDs may overlap between FHIR resource types.

### Refresh behavior

After Silver processing completes, the notebook refreshes both materialized views. Do not refresh Gold before Silver has completed successfully.

## 6. Data validation

**Notebook:** `04_data_validation.ipynb`  
**Workflow task:** `04_data_validation`

The validation notebook checks the existing Raw/Bronze, Silver, Gold, and operational objects. It is read-only against source tables and Gold views; it appends its own results to `workspace.fhir_demo.data_validation_results`.

### Validation areas

**Bronze**
- Table existence and required schema.
- Required resource fields and non-empty JSON.
- JSON parse/resource type and metadata checks.
- Duplicate/version and ingestion completeness checks.

**Bronze-to-Silver reconciliation**
- Silver table schema and required common columns.
- Current and historical version counts.
- Null resource IDs, hashes, and `valid_from`.
- Resource type consistency.
- At most one current version per resource ID.
- Validity interval consistency and overlapping SCD2 periods.
- Bronze IDs missing from current Silver and Silver IDs absent from Bronze.

**Resource-specific Silver**
- Expected fields such as Patient gender/birth date and subject/status references.
- Missing or blank optional attributes are reported for review.
- Observation values are interpreted carefully because FHIR `value[x]` can use types other than Quantity or String.

**Referential integrity**
- Encounter, Observation, and Condition patient references against current Patient IDs.
- Observation and Condition encounter references against current Encounter IDs.
- Missing references are reported; they are not automatically treated as fatal because referenced resources may be outside the loaded date window or references can be optional.

**Gold**
- Existence of both Gold materialized views.
- Unique `patient_id` in Patient 360.
- Unique `(event_type, event_id)` in Clinical Events.
- Patient and event row-count reconciliation against current Silver.
- Allowed event types and non-null event IDs.
- Patient-level aggregate reconciliation.
- Missing/unparseable event date findings.

**Operations**
- `pipeline_audit` schema and successful/failed page counts.
- Optional `silver_rejected_records` count and rejection reasons.

### Validation result statuses

The result table includes `PASS`, `FAIL`, `WARN`, `INFO`, and `SKIP` statuses as emitted by individual checks. Severity values include `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, and `INFO`.

A failed check should be investigated before sign-off. Warnings should be reviewed in context; for example, unmatched references can result from resources outside the current ingestion window.

## 7. Workflow orchestration

The Databricks Workflow Job is `FHIR_MEDALLION_PIPELINE`.

| Order | Task key | Depends on |
|---:|---|---|
| 1 | `execute_01_fhir_ingestion` | None |
| 2 | `execute_02_bronze_to_silver` | `execute_01_fhir_ingestion` |
| 3 | `execute_03_silver_to_gold` | `execute_02_bronze_to_silver` |
| 4 | `04_data_validation` | `execute_03_silver_to_gold` |

The job is manually triggered. Queue is enabled and the performance target is `PERFORMANCE_OPTIMIZED`. The six-month historical backfill is outside this four-task workflow.

## 8. Operational sequence

### Initial bootstrap

1. Confirm Unity Catalog objects and the raw volume are available.
2. Run the six-month historical backfill notebook separately.
3. Run the Databricks workflow or execute the four processing notebooks in order.
4. Review the validation run summary and any `FAIL`/`WARN` results.

### Regular manual run

1. Trigger `FHIR_MEDALLION_PIPELINE`.
2. Confirm ingestion succeeded and inspect `pipeline_audit` if needed.
3. Confirm Silver SCD2 processing completed.
4. Confirm Gold materialized views were refreshed.
5. Review the latest validation run.

The six-month backfill is not intended to run as part of every regular pipeline execution.
