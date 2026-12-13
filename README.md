---
license: cc-by-4.0
pretty_name: Life Sciences & Healthcare IPO Index
language:
- en
tags:
- IPO
- biotech
- life sciences
- SEC EDGAR
- 424B4
- healthcare
configs:
- config_name: ipo-evidence-ledger
  data_files: data/ipo-evidence-ledger.csv
---

# Life Sciences & Healthcare IPO Index dataset

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25145494.svg)](https://doi.org/10.5281/zenodo.25145494)

Archived on Zenodo: https://doi.org/10.5281/zenodo.25145494 (all versions: https://doi.org/10.5281/zenodo.25145493).

US life sciences and healthcare IPOs since July 2025 traced through SEC EDGAR: every registration, amendment and pricing filing per issuer, plus offering size, lead program stage and headquarters state read from each final prospectus with the quote that supports it.

Source site: https://lifesciencesdeals.org/ (the method, the reading rules and the update log are published there). Version 2026-12-08.

## Files

- `data/ipo-evidence-ledger.csv`: One row per issuer and filing: form, date, accession number, EDGAR links and what was read from it. 410 rows. Columns: issuerId, company, cik, sector, form, eventDate, accession, secUrl, documentUrl, evidenceExtracted, verified, status.
- `data/ipo-evidence-ledger.json`: The same ledger with issuer level fields.
- `data/ipo-offering-stage.json`: Per issuer: shares offered, price, gross proceeds, lead program stage and headquarters state, each with the verbatim prospectus quote and EDGAR source.
- `data/licensing-deal-terms.json`: Licensing and collaboration agreements of the IPO cohort read from 8-K, 10-K and 10-Q filings: upfront and milestone terms, each with its quote and the list of filings read.
- `data/ma-process.json`: Sale process facts in US life sciences acquisitions read from the Background section of SEC merger filings (version 0.1.0), with quotes.

## How it was collected

The issuer list was fixed from SEC EDGAR before any prospectus was read. Every filing is linked to its EDGAR record, and every offering size and stage reading carries the verbatim prospectus sentence it comes from, checked against the cached filing text by a script. Nothing in the data is a score, a ranking or a forecast.

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0). Please credit Life Sciences & Healthcare IPO Index and link to https://lifesciencesdeals.org/.

## Citation

Life Sciences & Healthcare IPO Index (2026). Life Sciences & Healthcare IPO Index dataset, version 2026-12-08. https://lifesciencesdeals.org/
