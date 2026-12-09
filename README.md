# Supervision Upto Now — n8n branch sales report

Public, credential-free n8n templates for FLI Super, Bake Bar, and SS Hot Kitchen branch reports.

## Workflows

- `workflow-template.json`: the 15-minute sales report template with a manual trigger.
- `workflow-with-stock-report-template.json`: the combined sales and balance stock report export, with manual and scheduled triggers.
- Sales reports calculate target, actual, difference, achievement, and totals, then format PNG reports for Telegram.
- Report rows use the achievement bands: 100%+ yellow, 90%+ light blue, 75%+ light pink, below 75% white.

## Import and configure

1. Import the required workflow JSON into n8n.
2. Add credentials in n8n for Google Sheets, ERP HTTP Basic Auth, and Telegram. Credential records and IDs are intentionally excluded from the exports.
3. Replace Google Sheet IDs, sheet tab names, ERP hosts, supplier/company settings, and Telegram chat IDs with your own values.
4. Review the workflow settings and run a manual execution before enabling the schedule.

## Stock report status

The combined stock workflow includes the ERP stock CSV download path, branch stock grouping, and report image creation. The last observed run failed at `Download ERP Stock CSV by Date` with HTTP 401 (ERP authentication required). Configure a valid ERP credential in n8n and verify a manual run before relying on the stock report schedule.

## Security

This repository intentionally excludes bot tokens, ERP passwords, OAuth credentials, spreadsheet IDs, chat IDs, and live sales/target data. Keep all secrets in n8n Credentials or environment variables; do not commit them here.

The report renderer uses QuickChart to produce PNG output. Review the data sent to external services for your own privacy requirements.

No license is granted by this repository unless one is added separately.
