# Open Law India judgments

Public collection for [Open Law India](https://openlawindia.org/laws/courts/). Website builds import this repository and generate [recent judgments](https://openlawindia.org/laws/courts/recent/) with source links. Collection and site publication run separately.

## Schedule and recovery

GitHub Actions runs at 01:47, 07:47, 13:47 and 19:47 IST. Actual starts can be delayed. Use Actions → Collect Indian court judgments → Run workflow on main for a manual refresh. A change to the workflow file also triggers collection. A failed run can still commit valid records. Check the job logs for missing sources and errors before retrying.

## Sources and coverage

- [Supreme Court of India](https://www.sci.gov.in/) supplies the rolling homepage list. The courts/supreme-court directory preserves the decision date, diary number, title and official viewer URL. A listing is not proof that the full text is available.
- [Indian Supreme Court Judgments](https://registry.opendata.aws/indian-supreme-court-judgments/) and [Indian High Court Judgments](https://registry.opendata.aws/indian-high-court-judgments/) were accessed on 27 December 2026 via AWS Open Data. The courts index files count upstream metadata rows by partition. These counts are not local document totals.
- documents contains JSON records with source URL, upload timestamp, object key, PDF SHA-256 and extracted text. Object paths determine local IDs. Changed object ETags trigger reprocessing within the rolling window. Different paths may contain the same judgment. Verify quotations against the original PDF. Scans with no extracted text are flagged for OCR.

## Limits

Each run considers the newest 150 PDF uploads per High Court prefix and the newest 150 English Supreme Court uploads. It processes up to 30 changed or missing files per court level per year, rotating across High Court prefixes. The previous year is included for the first 45 days of January and February combined. Upload time can differ from decision date. Bulk updates can exceed this window. This is not a complete historical archive. PDFs over 30 MB are excluded. No binary PDFs are committed.

Monitor repository size and Actions usage. Report privacy concerns through Open Law India without repeating sensitive details in a public issue.
