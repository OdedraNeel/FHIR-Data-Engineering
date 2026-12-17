# Power BI – FHIR Analytics Report

## Overview

This folder contains the Power BI report developed for the FHIR Data Engineering assignment. The report provides an analytical view of patient demographics and clinical activities using the Gold-layer datasets created in the Databricks Medallion Architecture.

## Report Objectives

The report is designed to demonstrate data modelling, analytical reporting, and visualization capabilities using healthcare-related FHIR data.

Key reporting areas include:

- Patient 360: Patient demographics and consolidated patient-level information.
- Clinical Events: Analysis of encounters, observations, and conditions.
- Patient activity: Overview of clinical interactions and recorded events.
- Data exploration: Interactive filtering and drill-down capabilities.

## Data Sources

The report uses the following Gold-layer datasets from Databricks:

| Dataset | Description |
|---|---|
| `gold_patient_360` | Patient-level information with associated clinical activity counts. |
| `gold_clinical_events` | Unified clinical events combining encounters, observations, and conditions. |

**Databricks catalog:** `workspace`  
**Schema:** `fhir_demo`

## Report Files

| File / Folder | Description |
|---|---|
| `FHIR_Analytics.pbip` | Power BI Project entry point. |
| `FHIR_Analytics.Report/` | Report definition, pages, visuals, and layout metadata. |
| `FHIR_Analytics.SemanticModel/` | Semantic model definition, including tables, relationships, and measures. |
| `FHIR_Analytics.pbix` | Power BI Desktop report backup, if included. |

## How to Open the Report

### Using Power BI Desktop

1. Clone or download this repository.
2. Navigate to the `powerbi/` folder.
3. Open `FHIR_Analytics.pbip` using Power BI Desktop.
4. Configure the required Databricks connection and credentials if prompted.
5. Refresh the semantic model to retrieve the latest available data.

Alternatively, open `FHIR_Analytics.pbix` if the PBIX backup is available.

## Notes

- The report uses the Gold-layer datasets produced by the Databricks pipeline.
- The PBIP files contain the report and semantic model definitions for source control.
- Data and credentials are not included in this repository.
- Access to the underlying Databricks environment may be required to refresh the report.

---

**Project:** FHIR Data Engineering – Medallion Architecture  
**Reporting Tool:** Microsoft Power BI  
**Data Platform:** Databricks  
**Data Layer:** Gold
