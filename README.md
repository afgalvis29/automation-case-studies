# Automation & Data Quality Case Studies

**Andrés Felipe Galvis** · Industrial Engineer · Data Analyst / Process Automation
[github.com/afgalvis29](https://github.com/afgalvis29)

> Business problems I solved with Python, SQL and Excel in a regulated services company
> (billing, customer data, compliance reporting). Each case shows the problem, what I built and the measured result.
> Each case links to its repository (anonymized, published with my employer's authorization, synthetic data only).
> The methods are reusable in any company that runs billing, CRM or back-office processes on spreadsheets and legacy systems.

---

## Impact at a glance (Sep–Dec 2026, first 3 months in the role)

| Metric | Result |
|---|---|
| Automation tools built and in daily use | **11** |
| Manual work freed | **≈130 h / month** (≈0.8 full-time person; measured + estimated, see table below) |
| Bulk account load (prepare → validate → fix → load) | **1–2 h → 15 min**, 100 % traceable |
| Monthly external-audit report | **3 h → 20 min** |
| Field-census review | **1 h → 15 min**, 100 % match with manual review on 1,255 records |
| Manual steps in the daily document report | **20 → 1** |
| Standardized-address proposals accepted after human review | **99.9 %** |
| Duplicate-billing control | from **reactive** (complaints) to **weekly** and preventive |
| Automated tests protecting the business rules | **43** |

### Where the hours come from

| Process | Frequency | Before | After | Hours freed / month |
|---|---|---|---|---|
| Bulk account loads (NÚCLEO) | ~12 / month | 1–2 h | 15 min | ≈15 |
| Daily document report (DocFlow) | daily | ~2 h* | ~15 min | ≈37 |
| Case responses, 3 inboxes | daily | ~2.5 h* | ~30 min | ≈42 |
| Daily partner report | daily | ~45 min* | ~5 min | ≈14 |
| Account queries | ~15 / month | ~20 min* | ~2 min | ≈4.5 |
| External-audit report | monthly | 3 h | 20 min | ≈2.7 |
| Field-census review | ~4 / month | 1 h | 15 min | ≈3 |
| Invoice sample, subsidy claim, municipal reports | monthly | ~14 h* | ~2 h | ≈12 |
| **Total** | | | | **≈130** |

\* estimated from the steps each manual process required; the rest are measured.

---

## Case 1 · Duplicate billing detection
**Problem.** The same customer unit could be billed twice: once directly by the company and once by a partner that bills
on its behalf. The partner sends no report of new units, so duplicates were found only when customers complained.

**What I built.** A weekly cross-match of all active direct accounts against partner-billed accounts, keyed on a
standardized address. Each week's snapshot is stored in SQLite, so the tool flags only what is *new* and confirms
which cases were already fixed. Output: a review file plus a notification for Sales and Collections.

**Result.** Double charges are now caught every Monday and classified (confirmed / review / migrated / already fixed). The process moved from reactive (customer complaints) to preventive (every Monday).

`Python` `pandas` `SQLite` `record linkage` `data quality`

## Case 2 · Address standardization at scale
**Problem.** Most directly billed accounts did not meet the address standard (missing separators, inconsistent
abbreviations, merged letters). Bad addresses caused returned invoices and hid duplicates.

**What I built.** A rule-based parser that normalizes Colombian addresses into one canonical format, a diagnosis over
the full customer master, and a bulk-load generator that splits work into batches the core system accepts.

**Result.** Thousands of records corrected in validated batches; after review, **99.9 %** of the proposed changes were
kept unchanged. A one-page address manual was written for all departments.

`Python` `regex` `ETL` `bulk loads`

## Case 3 · Single intake + audit trail for account changes
**Problem.** Every department sent account-change requests in its own spreadsheet. There was no record of who asked
for what, when it was loaded, or why a change was still pending.

**What I built.** One standard request template, an adapter that converts legacy formats, a rules engine that prepares
the bulk file, and a SQLite history with the *before* and *after* of every field. Requests blocked by the billing
calendar are queued with their release date and reprocessed later.

**Result.** Any "what happened to this account?" question is answered in seconds. Example: a field census
validated against business rules (unit totals, usage type) before loading, with blocked items tracked to closure.

`Python` `SQLite` `data governance` `process design`

## Case 4 · Regulatory and partner reporting on autopilot
**Problem.** Daily, monthly and regulatory reports were rebuilt by hand from exports, with formulas that broke.

**What I built.** Report generators that read the raw exports, apply the business rules recovered from past reports,
and leave a ready-to-send **draft** in Outlook (a person always reviews before sending).

**Result.** Monthly regional onboarding reproduced **1:1** against the manually built file; daily partner
report in ~5 minutes and monthly audit tables in **20 minutes instead of 3 hours**.

`Python` `pandas` `openpyxl` `Outlook automation` `python-docx`

## Case 5 · Vendor data-quality gate
**Problem.** A vendor delivers field-census files every week. Each one was checked record by record in Excel, with rules
applied from memory, and errors were found only after they had been loaded.

**What I built.** A review engine that reads any of the vendor's layouts, applies 16 explicit rules against the latest
master data, classifies every record (OK / review / return) and drafts the reply with a ready-to-load sheet.

**Result.** **1 h → 15 min** per delivery and **100 %** agreement with the manual review on 1,255 records.

`Python` `pandas` `data quality` `rules engine`

## Case 6 · Bulk document digitization
**Problem.** Hundreds of field inspection PDFs had to be renamed to a strict convention and packed under a size limit
before they could be attached to customer records.

**What I built.** A one-click script that validates each document against master data, renames it, keeps a rollback
log and splits the upload into packages under the system limit.

**Result.** **100 %** of documents matched to an existing account before upload; zero manual renaming.

`PowerShell` `batch` `validation`

---

## How I work
- **Rules first, then code.** Every rule I learn is written down before it is automated, so the process survives me.
- **Human in the loop.** Tools prepare drafts and files; a person approves anything that leaves the company.
- **Test what matters.** Business rules are covered by automated tests with synthetic data.
- **Privacy by default.** Customer data never leaves the company machine.

## Stack
Python (pandas, openpyxl, python-docx, pdfplumber, Selenium) · SQL / SQLite · Excel, Power Query, Power Automate ·
Power BI · Git

---
*No customer or company data. All repositories use synthetic data.*

## Repositories

| Repository | What it solves |
|---|---|
| [nucleo_account_hub](https://github.com/afgalvis29/nucleo_account_hub) | Customer-master changes, address standardization, duplicate detection, SQLite audit trail |
| [doctflow_automator](https://github.com/afgalvis29/doctflow_automator) | Bulk document download and automated reporting: Outlook → Selenium → PDF extraction → report |
| [account_lookup_assistant](https://github.com/afgalvis29/account_lookup_assistant) | Account lookup, invoice explained line by line, auditor requests with deadlines |
| [case_response_automator](https://github.com/afgalvis29/case_response_automator) | Legal case workflow across shared mailboxes, OCR, safe writes to shared Excel bases |
| [census_review_engine](https://github.com/afgalvis29/census_review_engine) | Vendor field-census review: 16 validation rules, traffic-light review and ready-to-load output |
| [audit_report_builder](https://github.com/afgalvis29/audit_report_builder) | Monthly external-audit report tables filled from source reports |
| [daily_service_report](https://github.com/afgalvis29/daily_service_report) | Daily partner report with business-day rules and Colombian holidays |
| [invoice_sample_qa](https://github.com/afgalvis29/invoice_sample_qa) | Reproducible stratified invoice sample with partial re-runs |
| [subsidy_claim_automator](https://github.com/afgalvis29/subsidy_claim_automator) | Monthly claim to a public entity: checklist, validation, Word/PDF from templates |
| [municipal_subsidy_reports](https://github.com/afgalvis29/municipal_subsidy_reports) | Per-entity reports with document-expiry checks read inside each PDF |
