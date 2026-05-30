# Integris Health Data Systems

**Health data infrastructure for value-based care — built by a physician-scientist.**

We build open-source tooling for ACOs, REACH entities, and health systems navigating 
the CMS data landscape: BCDA API, CCLF processing, FHIR R4 normalization, population 
analytics and LEAD model compliance.

## Repositories

| Repo | What it does | Status |
|------|-------------|--------|
| [bcda-client](https://github.com/Integris-Health-Data-Systems/bcda-client) | Python client for CMS Beneficiary Claims Data API | Active |
| [integris-pipeline](https://github.com/Integris-Health-Data-Systems/integris-pipeline) | Airflow + dbt: BCDA → CCLF → gold analytics layer | Active |
| [lead-readiness-toolkit](https://github.com/Integris-Health-Data-Systems/lead-readiness-toolkit) | Free LEAD model readiness assessment for ACOs | Active |
| [cms-population-dashboard](https://github.com/Integris-Health-Data-Systems/cms-population-dashboard) | Population health dashboard (React + synthetic CMS data) | Active |
| [bcda-field-mapping-gap](https://github.com/Integris-Health-Data-Systems/bcda-field-mapping-gap) | Longitudinal BCDA ↔ CCLF attribution concordance study | Research |

## Why this exists

ACO data engineers searching for BCDA solutions find vendor sales pages, not working 
code. We ship working code with sandbox credentials built in, real documentation, and 
tests that run against the live CMS sandbox.

Every tool here is production-tested before it is open-sourced.

## Contact

- 🌐 [integrishealthdata.com](https://integrishealthdata.com)
- 📧 info@integrishealthdata.com
- 💬 [CMS BCDA Google Group](https://groups.google.com/g/bc-api)

---
*Physician-Scientist led · Open-source first · Equity by design*
