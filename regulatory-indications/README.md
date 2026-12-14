# Regulatory oncology indications vs the OHDSI Oncology OnRamp

Interactive explorer of FDA (2000 to 2026) and EMA oncology indications, mapped to the OHDSI Oncology OnRamp. For each indication it shows the data elements needed to identify the patient population (diagnosis, stage, metastasis, disease dynamic, biomarkers, prior treatment, eligibility) and whether OMOP can represent each one today.

Live page: https://ohdsi.github.io/OncologyWG/regulatory-indications/

## What is counted

- FDA: 656 indications from the oncology and hematologic malignancy approval notices, January 2000 to December 2026. Conversions from accelerated to regular approval are not counted as new indications.
- EMA: 629 indications from centrally authorised oncology products (EPAR data, read December 8, 2026).

## Readiness

- Ready now: every data element the indication needs is available in OMOP.
- Ready with work: nothing is missing, but at least one element needs a convention, a derivation in the analysis, or is only partly captured.
- Not yet possible: at least one element cannot be represented in OMOP today.

| | Ready now | Ready with work | Not yet possible |
|---|---|---|---|
| FDA | 60/656 (9%) | 468/656 (71%) | 128/656 (20%) |
| EMA | 87/629 (14%) | 525/629 (83%) | 17/629 (3%) |

Definitions of the six element statuses, the approval programs and abbreviations are in the glossary on the page.

## Files

- `index.html`: the explorer (a single page, no build step).
- `indications.json`, `biomarkers.json`, `omop_gaps.json`, `conversions.json`: the data the page loads.

## Sources

- FDA oncology and hematologic malignancy approval notifications
- FDA list of authorized companion diagnostic devices
- EMA medicines data (EPAR) and product SmPCs
- OHDSI Oncology OnRamp (wiki revision of October 27, 2026)

## Contact

OHDSI Oncology Working Group. Lead: Asieh Golozar.
