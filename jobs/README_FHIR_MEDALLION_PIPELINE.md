# FHIR Medallion Pipeline – Databricks Workflow

## Overview

`FHIR_MEDALLION_PIPELINE` is a Databricks Workflow Job that orchestrates the FHIR healthcare data pipeline from ingestion through data validation.

The job runs four notebooks in sequence. Each downstream task starts only after its upstream task completes successfully.

**Workflow:** FHIR Ingestion → Bronze to Silver → Silver to Gold → Data Validation

## Workflow Tasks

| Order | Task key | Notebook | Purpose |
|---:|---|---|---|
| 1 | `execute_01_fhir_ingestion` | `01_fhir_ingestion` | Retrieves FHIR resources and loads them into the Bronze layer. |
| 2 | `execute_02_bronze_to_silver` | `02_bronze_to_silver_complete` | Transforms Bronze data into structured Silver tables. |
| 3 | `execute_03_silver_to_gold` | `03_silver_to_gold_materialized_views` | Creates or refreshes Gold reporting materialized views. |
| 4 | `04_data_validation` | `04_data_validation` | Runs data-quality and reconciliation checks across the pipeline layers. |

## Execution Flow

The job uses task dependencies to enforce the following execution order:

```text
execute_01_fhir_ingestion
          |
          v
execute_02_bronze_to_silver
          |
          v
execute_03_silver_to_gold
          |
          v
04_data_validation
```

Each task depends on the immediately preceding task. This ensures that:

- Silver transformations run after ingestion.
- Gold views are created or refreshed after Silver processing.
- Validation runs after the Gold layer has been processed.

If an upstream task fails, its dependent downstream tasks do not proceed as normal successful executions.

## Job Configuration

| Setting | Configured value |
|---|---|
| Job name | `FHIR_MEDALLION_PIPELINE` |
| Queue | Enabled |
| Performance target | `PERFORMANCE_OPTIMIZED` |
| Task source | `WORKSPACE` |
| Task count | 4 |

The job references notebooks in the Databricks Workspace:

```text
/Workspace/Users/<workspace-user>/01_fhir_ingestion
/Workspace/Users/<workspace-user>/02_bronze_to_silver_complete
/Workspace/Users/<workspace-user>/03_silver_to_gold_materialized_views
/Workspace/Users/<workspace-user>/04_data_validation
```

The configured workspace username is intentionally represented as a placeholder in this README.

## How to Run

1. Open the Databricks workspace.
2. Navigate to **Workflows**.
3. Open the job named `FHIR_MEDALLION_PIPELINE`.
4. Review the task graph and confirm that the notebook paths are valid.
5. Select **Run now** to start the workflow.
6. Open the job run to monitor task status and inspect notebook output or errors.

## Monitoring and Troubleshooting

Use the Databricks Workflow run details to monitor:

- Overall job status.
- Individual task status and duration.
- Task dependency execution.
- Notebook output and error messages.
- The task at which a run failed.

If a task fails, inspect its notebook output and logs, resolve the issue, and rerun the workflow. Confirm that the upstream data is ready before rerunning downstream tasks independently.

## Important Notes

- This job orchestrates the four notebooks; the ingestion and transformation logic is implemented inside those notebooks.
- The job configuration provided does not define a schedule or trigger, so no recurring execution schedule is documented here.
- Compute configuration, retry policies, timeout settings, notifications, and job parameters are not specified in the supplied configuration.
- The historical six-month backfill notebook is not included as a task in this workflow. It should be run separately when an initial historical load or deliberate backfill is required.
- The queue is enabled, allowing job runs to be queued when applicable.
- The `PERFORMANCE_OPTIMIZED` setting is the configured job performance target.

## Pipeline Relationship

This workflow is the orchestration layer for the FHIR Medallion data pipeline:

- **Ingestion:** retrieves source data from the FHIR API.
- **Bronze:** stores ingested FHIR resource data.
- **Silver:** parses and structures resource data and applies the transformation logic.
- **Gold:** prepares reporting-ready materialized views.
- **Validation:** checks the resulting data and records validation outcomes.

Refer to the individual notebook documentation for details of the transformations and data-quality checks.
