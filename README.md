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

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25639562.svg)](https://doi.org/10.5281/zenodo.25639562)

Archived on Zenodo: https://doi.org/10.5281/zenodo.25639562 (all versions: https://doi.org/10.5281/zenodo.25145493).

39 US life sciences and healthcare IPOs and direct listings with final prospectuses filed between 3 July 2025 and 28 September 2026, traced through 410 SEC EDGAR filing records, with offering size and lead program stage read from the prospectus. Also licensing terms disclosed by the same companies, and sale process facts and contingent value right terms from US life sciences acquisitions.

Source site: https://lifesciencesdeals.org/ (the method, the reading rules and the update log are published there). Files as published on the site in December 2026; the filing ledger is version 1.2.0.

## Files

- `data/ipo-evidence-ledger.csv`: One row per issuer and filing: form, date, accession number, EDGAR links and what was read from it. 410 rows. Columns: issuerId, company, cik, sector, form, eventDate, accession, secUrl, documentUrl, evidenceExtracted, verified, status.
- `data/ipo-evidence-ledger.json`: The same filings with issuer level fields and the evidence signals found in each final prospectus (ledger version 1.2.0). It corrects counts that version 1.1.0 got wrong; signalCorrections lists the issuers added, with the prospectus quote, and the issuers dropped, with the reason.
- `data/ipo-offering-stage.json`: Per issuer: shares offered, price, gross proceeds, lead program stage and headquarters state, with prospectus quotes and EDGAR links (version 1.1.0).
- `data/licensing-deal-terms.json`: Licensing and collaboration agreements of the IPO cohort read from 8-K, 10-K and 10-Q filings: upfront and milestone amounts where the filing states them and whether it states a royalty, each agreement with its quote, and the list of filings read (version 1.0.0).
- `data/ma-process.json`: Sale process facts in 70 US life sciences acquisitions read from the Background section of SEC merger filings (version 0.1.0), with quotes.
- `data/cvr-terms.json`: Terms of 25 contingent value rights in US life sciences acquisitions, read from SEC filings on 2026-12-23, with quotes.

## How it was collected

Every row of the ledger links to its filing on SEC EDGAR. In the licensing file each agreement carries the passage its values were read from. In the sale process file each value read from a filing carries its passage, and a value the filing does not give is recorded as not stated. The offering and contingent value right files give supporting passages for each record. Each JSON file states its version or reading date. Nothing in the data is a score, a ranking or a forecast.

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0). Please credit Life Sciences & Healthcare IPO Index and link to https://lifesciencesdeals.org/.

## Citation

Life Sciences & Healthcare IPO Index (2026). Life Sciences & Healthcare IPO Index dataset, December 2026 files, ledger version 1.2.0. https://lifesciencesdeals.org/
