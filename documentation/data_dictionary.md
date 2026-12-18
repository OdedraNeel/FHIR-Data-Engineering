# Data Dictionary – FHIR Medallion Pipeline

## 1. Scope and conventions

This document describes the table schemas supplied from Databricks `DESCRIBE TABLE` exports for catalog `workspace`, schema `fhir_demo`.

The dictionary documents the columns and data types visible in those exports. Descriptions explain the implemented pipeline usage; they are not a substitute for the formal FHIR R4 specification.

**Namespace:** `workspace.fhir_demo`

**Versioning convention in Silver:** current rows use `is_current = TRUE` and `valid_to = NULL`; historical rows use `is_current = FALSE` and have an end timestamp in `valid_to`.

## 2. Bronze layer

All four Bronze tables share the same eight-column schema. `resource_json` retains the FHIR resource payload as a string. `source_last_updated` is kept as a string at this layer and parsed in Silver.


### `bronze_patient`

| Column | Type | Description |
|---|---|---|
| `api_url_or_params` | `string` | API request URL or request context associated with the ingested page/resource. |
| `data_saved_at` | `timestamp` | Timestamp when the raw response or extracted data was saved. |
| `extraction_timestamp` | `timestamp` | Timestamp when the API page/resource was extracted. |
| `resource_id` | `string` | FHIR resource identifier. |
| `resource_json` | `string` | Serialized FHIR resource JSON payload. |
| `resource_type` | `string` | FHIR resource type, such as Patient or Observation. |
| `run_id` | `string` | Identifier for the ingestion run associated with the API page. |
| `source_last_updated` | `string` | Source version timestamp exposed in the Gold event output. |

### `bronze_encounter`

| Column | Type | Description |
|---|---|---|
| `api_url_or_params` | `string` | API request URL or request context associated with the ingested page/resource. |
| `data_saved_at` | `timestamp` | Timestamp when the raw response or extracted data was saved. |
| `extraction_timestamp` | `timestamp` | Timestamp when the API page/resource was extracted. |
| `resource_id` | `string` | FHIR resource identifier. |
| `resource_json` | `string` | Serialized FHIR resource JSON payload. |
| `resource_type` | `string` | FHIR resource type, such as Patient or Observation. |
| `run_id` | `string` | Identifier for the ingestion run associated with the API page. |
| `source_last_updated` | `string` | Source version timestamp exposed in the Gold event output. |

### `bronze_observation`

| Column | Type | Description |
|---|---|---|
| `api_url_or_params` | `string` | API request URL or request context associated with the ingested page/resource. |
| `data_saved_at` | `timestamp` | Timestamp when the raw response or extracted data was saved. |
| `extraction_timestamp` | `timestamp` | Timestamp when the API page/resource was extracted. |
| `resource_id` | `string` | FHIR resource identifier. |
| `resource_json` | `string` | Serialized FHIR resource JSON payload. |
| `resource_type` | `string` | FHIR resource type, such as Patient or Observation. |
| `run_id` | `string` | Identifier for the ingestion run associated with the API page. |
| `source_last_updated` | `string` | Source version timestamp exposed in the Gold event output. |

### `bronze_condition`

| Column | Type | Description |
|---|---|---|
| `api_url_or_params` | `string` | API request URL or request context associated with the ingested page/resource. |
| `data_saved_at` | `timestamp` | Timestamp when the raw response or extracted data was saved. |
| `extraction_timestamp` | `timestamp` | Timestamp when the API page/resource was extracted. |
| `resource_id` | `string` | FHIR resource identifier. |
| `resource_json` | `string` | Serialized FHIR resource JSON payload. |
| `resource_type` | `string` | FHIR resource type, such as Patient or Observation. |
| `run_id` | `string` | Identifier for the ingestion run associated with the API page. |
| `source_last_updated` | `string` | Source version timestamp exposed in the Gold event output. |

## 3. Silver layer

Silver tables retain the original FHIR JSON and ingestion metadata, add parsed resource attributes, and carry SCD Type 2 history columns.

### Common Silver columns

The following columns are shared by all four Silver resource tables:

| Column | Type | Description |
|---|---|---|
| `resource_id` | `string` | FHIR resource identifier. |
| `resource_type` | `string` | FHIR resource type. |
| `resource_json` | `string` | Original serialized FHIR resource JSON. |
| `source_last_updated` | `string` | Source `meta.lastUpdated` value as received. |
| `source_version_ts` | `timestamp` | Parsed source update timestamp used for version ordering. |
| `extraction_timestamp` | `timestamp` | API extraction timestamp. |
| `data_saved_at` | `timestamp` | Data save timestamp. |
| `api_url_or_params` | `string` | API request URL/context. |
| `run_id` | `string` | Ingestion run identifier. |
| `subject_reference` | `string` | Original FHIR subject reference. |
| `encounter_reference` | `string` | Original FHIR encounter reference. |
| `status` | `string` | Resource status extracted from JSON. |
| `code_display` | `string` | Display/text for the resource code. |
| `subject_id` | `string` | Parsed patient/subject ID from the FHIR reference. |
| `encounter_id` | `string` | Parsed encounter ID from the FHIR reference. |
| `record_hash` | `string` | SHA-256 payload hash for change detection. |
| `processed_at` | `timestamp` | Silver processing timestamp. |
| `valid_from` | `timestamp` | Start of this SCD Type 2 version. |
| `valid_to` | `timestamp` | End of this version; NULL for current version. |
| `is_current` | `boolean` | Indicates the current version. |
| `created_at` | `timestamp` | Timestamp when the version row was inserted. |


### `silver_patient`

| Column | Type | Description |
|---|---|---|
| `resource_id` | `string` | FHIR resource identifier. |
| `resource_type` | `string` | FHIR resource type, such as Patient or Observation. |
| `resource_json` | `string` | Serialized FHIR resource JSON payload. |
| `source_last_updated` | `string` | Source version timestamp exposed in the Gold event output. |
| `source_version_ts` | `timestamp` | Parsed source version timestamp used for version ordering. |
| `extraction_timestamp` | `timestamp` | Timestamp when the API page/resource was extracted. |
| `data_saved_at` | `timestamp` | Timestamp when the raw response or extracted data was saved. |
| `api_url_or_params` | `string` | API request URL or request context associated with the ingested page/resource. |
| `run_id` | `string` | Identifier for the ingestion run associated with the API page. |
| `subject_reference` | `string` | Original FHIR subject reference string. |
| `encounter_reference` | `string` | Original FHIR encounter reference string. |
| `status` | `string` | Resource status extracted from the FHIR payload. |
| `code_display` | `string` | Human-readable code text/display extracted from the resource. |
| `patient_name` | `string` | Patient name derived from the first available FHIR name representation. |
| `gender` | `string` | Patient gender value from the FHIR resource. |
| `birth_date` | `string` | Patient birth date as represented in the FHIR payload. |
| `active` | `boolean` | Patient active flag. |
| `address_city` | `string` | City from the first address entry. |
| `address_state` | `string` | State from the first address entry. |
| `address_country` | `string` | Country from the first address entry. |
| `telecom_value` | `string` | Value from the first telecom entry. |
| `subject_id` | `string` | Identifier parsed from the subject reference, when available. |
| `encounter_id` | `string` | Encounter identifier associated with the clinical event, where available. |
| `record_hash` | `string` | SHA-256 hash used to detect changes in the resource payload. |
| `processed_at` | `timestamp` | Timestamp when the Silver transformation processed the row. |
| `valid_from` | `timestamp` | Start timestamp for this SCD Type 2 version. |
| `valid_to` | `timestamp` | End timestamp for this SCD Type 2 version; NULL for current versions. |
| `is_current` | `boolean` | Boolean flag identifying the current SCD Type 2 version. |
| `created_at` | `timestamp` | Timestamp when this Silver version row was inserted. |

### `silver_encounter`

| Column | Type | Description |
|---|---|---|
| `resource_id` | `string` | FHIR resource identifier. |
| `resource_type` | `string` | FHIR resource type, such as Patient or Observation. |
| `resource_json` | `string` | Serialized FHIR resource JSON payload. |
| `source_last_updated` | `string` | Source version timestamp exposed in the Gold event output. |
| `source_version_ts` | `timestamp` | Parsed source version timestamp used for version ordering. |
| `extraction_timestamp` | `timestamp` | Timestamp when the API page/resource was extracted. |
| `data_saved_at` | `timestamp` | Timestamp when the raw response or extracted data was saved. |
| `api_url_or_params` | `string` | API request URL or request context associated with the ingested page/resource. |
| `run_id` | `string` | Identifier for the ingestion run associated with the API page. |
| `subject_reference` | `string` | Original FHIR subject reference string. |
| `encounter_reference` | `string` | Original FHIR encounter reference string. |
| `status` | `string` | Resource status extracted from the FHIR payload. |
| `code_display` | `string` | Human-readable code text/display extracted from the resource. |
| `encounter_class` | `string` | FHIR Encounter class code. |
| `class_display` | `string` | Display label for the Encounter class. |
| `encounter_start` | `string` | Encounter period start value. |
| `encounter_end` | `string` | Encounter period end value. |
| `service_provider` | `string` | Display name of the Encounter service provider. |
| `participant_name` | `string` | Display name of the first Encounter participant individual. |
| `subject_id` | `string` | Identifier parsed from the subject reference, when available. |
| `encounter_id` | `string` | Encounter identifier associated with the clinical event, where available. |
| `record_hash` | `string` | SHA-256 hash used to detect changes in the resource payload. |
| `processed_at` | `timestamp` | Timestamp when the Silver transformation processed the row. |
| `valid_from` | `timestamp` | Start timestamp for this SCD Type 2 version. |
| `valid_to` | `timestamp` | End timestamp for this SCD Type 2 version; NULL for current versions. |
| `is_current` | `boolean` | Boolean flag identifying the current SCD Type 2 version. |
| `created_at` | `timestamp` | Timestamp when this Silver version row was inserted. |

### `silver_observation`

| Column | Type | Description |
|---|---|---|
| `resource_id` | `string` | FHIR resource identifier. |
| `resource_type` | `string` | FHIR resource type, such as Patient or Observation. |
| `resource_json` | `string` | Serialized FHIR resource JSON payload. |
| `source_last_updated` | `string` | Source version timestamp exposed in the Gold event output. |
| `source_version_ts` | `timestamp` | Parsed source version timestamp used for version ordering. |
| `extraction_timestamp` | `timestamp` | Timestamp when the API page/resource was extracted. |
| `data_saved_at` | `timestamp` | Timestamp when the raw response or extracted data was saved. |
| `api_url_or_params` | `string` | API request URL or request context associated with the ingested page/resource. |
| `run_id` | `string` | Identifier for the ingestion run associated with the API page. |
| `subject_reference` | `string` | Original FHIR subject reference string. |
| `encounter_reference` | `string` | Original FHIR encounter reference string. |
| `status` | `string` | Resource status extracted from the FHIR payload. |
| `code_display` | `string` | Human-readable code text/display extracted from the resource. |
| `observation_category` | `string` | Display label from the first Observation category coding. |
| `observation_code` | `string` | Code from the first Observation code coding. |
| `effective_datetime` | `string` | Observation effectiveDateTime value. |
| `value_num` | `double` | Numeric value from Observation valueQuantity.value, where present. |
| `value_unit` | `string` | Unit from Observation valueQuantity.unit, where present. |
| `value_text` | `string` | Text value from Observation valueString, where present. |
| `subject_id` | `string` | Identifier parsed from the subject reference, when available. |
| `encounter_id` | `string` | Encounter identifier associated with the clinical event, where available. |
| `record_hash` | `string` | SHA-256 hash used to detect changes in the resource payload. |
| `processed_at` | `timestamp` | Timestamp when the Silver transformation processed the row. |
| `valid_from` | `timestamp` | Start timestamp for this SCD Type 2 version. |
| `valid_to` | `timestamp` | End timestamp for this SCD Type 2 version; NULL for current versions. |
| `is_current` | `boolean` | Boolean flag identifying the current SCD Type 2 version. |
| `created_at` | `timestamp` | Timestamp when this Silver version row was inserted. |

### `silver_condition`

| Column | Type | Description |
|---|---|---|
| `resource_id` | `string` | FHIR resource identifier. |
| `resource_type` | `string` | FHIR resource type, such as Patient or Observation. |
| `resource_json` | `string` | Serialized FHIR resource JSON payload. |
| `source_last_updated` | `string` | Source version timestamp exposed in the Gold event output. |
| `source_version_ts` | `timestamp` | Parsed source version timestamp used for version ordering. |
| `extraction_timestamp` | `timestamp` | Timestamp when the API page/resource was extracted. |
| `data_saved_at` | `timestamp` | Timestamp when the raw response or extracted data was saved. |
| `api_url_or_params` | `string` | API request URL or request context associated with the ingested page/resource. |
| `run_id` | `string` | Identifier for the ingestion run associated with the API page. |
| `subject_reference` | `string` | Original FHIR subject reference string. |
| `encounter_reference` | `string` | Original FHIR encounter reference string. |
| `status` | `string` | Resource status extracted from the FHIR payload. |
| `code_display` | `string` | Human-readable code text/display extracted from the resource. |
| `clinical_status` | `string` | Condition clinical status code. |
| `verification_status` | `string` | Condition verification status code. |
| `onset_datetime` | `string` | Condition onsetDateTime value. |
| `recorded_date` | `string` | Condition recordedDate value. |
| `subject_id` | `string` | Identifier parsed from the subject reference, when available. |
| `encounter_id` | `string` | Encounter identifier associated with the clinical event, where available. |
| `record_hash` | `string` | SHA-256 hash used to detect changes in the resource payload. |
| `processed_at` | `timestamp` | Timestamp when the Silver transformation processed the row. |
| `valid_from` | `timestamp` | Start timestamp for this SCD Type 2 version. |
| `valid_to` | `timestamp` | End timestamp for this SCD Type 2 version; NULL for current versions. |
| `is_current` | `boolean` | Boolean flag identifying the current SCD Type 2 version. |
| `created_at` | `timestamp` | Timestamp when this Silver version row was inserted. |

## 4. Gold layer

Gold materialized views expose current-state data for analytics and reporting. They filter Silver records to `is_current = TRUE`.

### `gold_patient_360`

One row per current patient. It includes demographic attributes and counts of linked current clinical resources. Patients with no linked resources remain in the output with zero counts.


| Column | Type | Description |
|---|---|---|
| `patient_id` | `string` | Patient identifier used by the reporting model. |
| `gender` | `string` | Patient gender value from the FHIR resource. |
| `birth_date` | `string` | Patient birth date as represented in the FHIR payload. |
| `active` | `boolean` | Patient active flag. |
| `total_encounters` | `bigint` | Count of distinct current Encounter resources linked to the patient. |
| `total_observations` | `bigint` | Count of distinct current Observation resources linked to the patient. |
| `total_conditions` | `bigint` | Count of distinct current Condition resources linked to the patient. |

### `gold_clinical_events`

A unified event view built from current Encounter, Observation, and Condition records. `event_type` plus `event_id` is the logical uniqueness key because resource IDs can overlap across FHIR resource types.


| Column | Type | Description |
|---|---|---|
| `event_id` | `string` | FHIR resource ID used as the event identifier. |
| `event_type` | `string` | Event resource type: Encounter, Observation, or Condition. |
| `patient_id` | `string` | Patient identifier used by the reporting model. |
| `encounter_id` | `string` | Encounter identifier associated with the clinical event, where available. |
| `event_status` | `string` | Status or condition clinical/verification status mapped to the common event field. |
| `event_datetime` | `timestamp` | Normalized event timestamp mapped from the resource-specific date field. |
| `event_code` | `string` | Normalized code value for the event. |
| `event_description` | `string` | Human-readable description selected from resource-specific display fields. |
| `value_num` | `double` | Numeric value from Observation valueQuantity.value, where present. |
| `value_unit` | `string` | Unit from Observation valueQuantity.unit, where present. |
| `value_text` | `string` | Text value from Observation valueString, where present. |
| `source_last_updated` | `timestamp` | Source version timestamp exposed in the Gold event output. |

## 5. Operational and validation tables

### `pipeline_audit`

One row per API page attempt, recording successful and failed page processing.


| Column | Type | Description |
|---|---|---|
| `run_id` | `string` | Identifier for the ingestion run associated with the API page. |
| `resource_name` | `string` | FHIR resource name processed by the ingestion task. |
| `api_url` | `string` | URL called for the API page. |
| `api_called_at` | `timestamp` | Timestamp when the API request was made. |
| `data_saved_at` | `timestamp` | Timestamp when the raw response or extracted data was saved. |
| `records_received` | `bigint` | Number of resource entries received on the page. |
| `page_number` | `int` | Page sequence number within the resource ingestion. |
| `status` | `string` | Resource status extracted from the FHIR payload. |
| `error_message` | `string` | Error text recorded when a page failed. |

### `data_validation_results`

One row per validation check result. Multiple rows are written for each validation run.


| Column | Type | Description |
|---|---|---|
| `validation_run_id` | `string` | Unique identifier for a validation notebook execution. |
| `validated_at` | `timestamp` | Timestamp when the validation result was generated. |
| `check_name` | `string` | Name of the validation rule/check. |
| `layer` | `string` | Data layer or validation domain associated with the check. |
| `entity` | `string` | Resource, table, or entity being checked. |
| `status` | `string` | Resource status extracted from the FHIR payload. |
| `severity` | `string` | Severity assigned to the check result. |
| `observed_value` | `string` | Observed result/value captured by the check. |
| `expected_value` | `string` | Expected value or condition for the check. |
| `details` | `string` | Additional context or diagnostic information. |

## 6. Optional rejected-record table

`workspace.fhir_demo.silver_rejected_records` is written by the Bronze-to-Silver notebook when source rows fail basic validation (for example, missing resource ID, missing JSON, or invalid JSON/missing `resourceType`). The supplied schema exports do not include this table, so its full persisted schema is not documented here. The notebook adds `rejected_resource`, `rejection_reason`, and `rejected_at` to rejected source rows and writes them with schema evolution enabled.

## 7. Relationships and grain

| Object | Grain | Relationship / key |
|---|---|---|
| Bronze resource tables | One row per extracted resource occurrence | `resource_id`, `run_id`, and source metadata identify ingestion occurrences; Bronze is append-oriented. |
| Silver resource tables | One row per resource version | `resource_id` identifies the resource; `is_current` identifies its current version. |
| `gold_patient_360` | One row per current patient | `patient_id` corresponds to Patient `resource_id`. |
| `gold_clinical_events` | One row per current clinical resource event | Logical key is `(event_type, event_id)`; `patient_id` and `encounter_id` are references where available. |
| `pipeline_audit` | One row per API page attempt | `run_id`, `resource_name`, and `page_number` provide run/page context. |
| `data_validation_results` | One row per validation check | `validation_run_id` groups checks from one validation execution. |

### Relationship overview

```mermaid
erDiagram
    SILVER_PATIENT ||--o{ SILVER_ENCOUNTER : subject_id
    SILVER_PATIENT ||--o{ SILVER_OBSERVATION : subject_id
    SILVER_PATIENT ||--o{ SILVER_CONDITION : subject_id
    SILVER_ENCOUNTER ||--o{ SILVER_OBSERVATION : encounter_id
    SILVER_ENCOUNTER ||--o{ SILVER_CONDITION : encounter_id
    SILVER_PATIENT ||--|| GOLD_PATIENT_360 : patient_id
    SILVER_ENCOUNTER ||--o{ GOLD_CLINICAL_EVENTS : event
    SILVER_OBSERVATION ||--o{ GOLD_CLINICAL_EVENTS : event
    SILVER_CONDITION ||--o{ GOLD_CLINICAL_EVENTS : event
```

The diagram expresses logical relationships used by the pipeline. FHIR references may be absent or may point to resources outside the loaded date window; the validation notebook reports such findings rather than assuming every reference must resolve.

## 8. Data interpretation notes

- FHIR fields are often optional. A NULL in a parsed Silver column does not automatically mean a corrupt resource; inspect `resource_json` and the FHIR resource's supported choice types.
- `birth_date`, `effective_datetime`, encounter dates, and condition dates are represented as strings in the supplied Silver schemas. Gold applies timestamp conversion to event date fields where required.
- Observation `value_num` only captures `valueQuantity.value`; `value_text` captures `valueString`. Other FHIR `value[x]` variants may not populate either field.
- `gold_clinical_events.event_datetime` can be NULL if the source date is missing or cannot be parsed.
- Patient name, address fragments, telecom values, and raw FHIR JSON can contain identifying data. Restrict access and do not publish real or identifiable records in a public repository.
