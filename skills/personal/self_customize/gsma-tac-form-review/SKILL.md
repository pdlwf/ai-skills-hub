---
name: gsma-tac-form-review
description: Review GSMA TAC Band Profile forms (XLSX or XLSM) for errors, inconsistencies, and submission readiness. Recommend evidence-based Yes, No, or TBC answers for GSMA Request TAC and produce an Excel review report. Also known as GSMA_TAC_Form_Review.
---

# GSMA TAC Form Review

## 1. Inspect the source workbook

* Read the uploaded workbook in full, including visible and hidden sheets, the Front Sheet, Abbrevations/definitions, dropdown values, supported bands, configurations, combinations and performance fields. Identify the workbook version and model from available evidence.
* Use programmatic workbook inspection when helpful, preserving exact sheet names, cell addresses, and values. Do not modify the source workbook or execute its VBA macros.
* Identify the applicable template definitions before interpreting fields; do not assume all versions use the same structure.
* Count supported items from the actual workbook. Distinguish explicit Yes, explicit No, blanks, default values, and fields that are not applicable.

## 2. Review for inconsistencies and suspicious data

* Check cross-sheet support consistency for 2G GSM, 3G WCDMA, 4G LTE, LTE CA, 5G RedCap, 5G NR SA, 5G DC/EN-DC, LPWAN, NTN, non-3GPP satellite bands, and additional radio interfaces.
* Check 5G Network Architecture Options against the definitions and declared capabilities (e.g. Option 2 versus SA, Option 3 versus EN-DC). Distinguish SA from NSA: an NR band appearing in NSA does not automatically imply SA support.
* Check that supported SA CA configurations refer to supported SA bands; check LTE CA combinations against their constituent LTE bands and LTE anchors in EN-DC against LTE support. Validate band names and class suffixes against the workbook's definitions.
* Reconcile 4G CA summaries, detailed CA configurations, inter-band/non-contiguous CA combinations, supported bandwidth classes, MIMO, and modulation. Flag missing configurations only after considering template coverage and applicability; do not assume a missing row must be manually added to a fixed GSMA template.
* Check for inconsistent support flags, incorrect labels/sub-band identifiers, mismatched bandwidth class, missing or duplicated entries, blank applicable fields, suspicious default values, and apparent copy/paste errors.
* Check supported bands/combinations for DL/UL MIMO layers, modulation, bandwidth class, power class, and whether performance is the same across constituent sub-bands, where applicable. Treat defaults such as No Layers or No Optional Modulation as review risks, not proof of a hardware error. Consider legitimate differences between single-band and CA/DC modes and SDL/SUL directionality.
* Verify whether negative support declarations are internally consistent. Do not infer unsupported capabilities from a generic chipset specification or from missing data.
* Where necessary, verify technical interpretation against the current official GSMA TAC training guidance and relevant 3GPP documentation. Clearly distinguish workbook observations, external guidance, and inference; cite sources used.

## 3. Recommend TAC Request selections

Create a dedicated decision matrix for the following GSMA questions, plus any additional questions the user provides:

1. Does your device support 2G GSM &/or 3G WCDMA?
2. Does your device support 4G LTE?
3. Does your device support 4G Carrier Aggregation (CA)?
4. Does your device support 5G REDCAP?
5. Does your device support 5G New Radio (NR) Standalone?
6. Does your device support 5G Dual Connectivity (DC)?
7. Does your device support LPWAN?
8. Does your device support NTN?
9. Does your device support Satellite Frequency Bands for non-3GPP-NTN technologies?

For each question, provide recommended Yes/No or TBC if evidence is insufficient or contradictory, supporting sheet/cell references, reasoning, confidence, and required confirmation. Recommend Yes or No only where supported by consistent evidence. Never force a binary answer for unresolved contradictions. Explain what must be confirmed before submitting the TAC request, and keep the selections aligned with the corrected Band Profile.

## 4. Prioritize findings

* P0: blocking or direct internal contradictions requiring resolution before submission, especially architecture-level or mutually incompatible capability declarations.
* P1: material support, performance, or completeness risks requiring confirmation or correction.
* P2: lower-risk labeling, formatting, coverage or potential default-value issues.
* Separately label certainty: confirmed internal inconsistency, likely error, or technical question requiring supplier/GSMA confirmation. Priority is not certainty.
* For each finding, record ID, priority, certainty, issue, exact source sheet and cell(s), current values, cross-check evidence, why it is suspicious, recommended action, decision rule, owner/status, and caveat as applicable. Do not prescribe a replacement value without sufficient evidence.

## 5. Deliver the review

By default generate a separate downloadable Excel review report, following the established review structure. Include:

* Summary: source filename/version/model, review date, scope, actual issue counts by priority, submission readiness and recommended resolution order.
* Issue Register: filterable and traceable findings with exact source cell references, rationale, recommended actions, and supplier response/status tracking columns.
* TAC Request Selections: the nine questions and any additional supplied questions, Yes/No/TBC recommendations, evidence and decision conditions.
* CA Reconciliation: relevant LTE CA summary/detail/combination comparisons.
* Cross-checks: other reviewed areas, including where no obvious inconsistency was found, and limits of each check.
* Vendor Questions: concise actionable questions mapped to issue IDs, with space for supplier response.
* Sheet Inventory: source sheets, visibility, and relevant support counts calculated from appropriate columns and row structures. Do not count template dropdown values as product support.

Use readable columns, wrapped text, frozen headers, filters, and restrained priority formatting. Verify that all reported counts, cell references, and summary totals match the actual workbook and issue register, and that the output file opens successfully. Do not copy earlier model-specific findings or row numbers blindly into a different model or workbook version.

## 6. Review boundary

* This is an internal consistency and pre-submission data quality review, not proof of actual device RF capability or GSMA acceptance.
* If a question depends on unprovided modem/RF capability matrices, device configuration, certification evidence, or GSMA field applicability, identify the missing evidence and ask for confirmation rather than guessing.
* Preserve the original form unchanged. Return the review report and a concise summary of blocking findings and recommended TAC selections, including any TBC items.
