# Supervision Upto Now — n8n branch sales report

Public, credential-free n8n templates for FLI Super, Bake Bar, and SS Hot Kitchen branch reports.

## Workflows

- `workflow-template.json`: the 15-minute sales report template with a manual trigger. It renders a branded HTML/CSS PNG through HTML/CSS to Image.
- `workflow-with-stock-report-template.json`: the combined sales and balance stock report export, with manual and scheduled triggers.
- Reports calculate target, actual, difference, achievement, and totals for Telegram.
- Report rows use the achievement bands: 100%+ yellow, 90%+ light blue, 75%+ light pink, below 75% white.

## Weekly target achievement


- `weekly-target-achievement-workflow-template.json`: weekly target-vs-actual reports for FLI Super, Bake Bar, and SS Hot Kitchen. Uses monthly blocks (1–7, 8–14, 15–21, 22–month-end), runs at 00:00, 06:00, 12:00, and 18:00 Asia/Colombo, and includes a manual trigger.

The weekly template sums target rows and actual net sales for the active date block, then reports the difference and achievement percentage. Configure company, group, user, supplier, sheet, ERP, and Telegram settings before use.

## Import and configure

1. Import the required workflow JSON into n8n.
2. Add Google Sheets, ERP HTTP Basic Auth, and Telegram credentials.
3. Add an HTTP Basic Auth credential for HTML/CSS to Image. Use your HCTI API ID as the username and API key as the password, then select it on `Render Report with HTML/CSS to Image`.
4. Replace Google Sheet IDs, sheet tab names, ERP hosts, supplier/company settings, and Telegram chat IDs with your own values.
5. Run a manual execution and confirm the PNG arrives in Telegram before enabling the schedule.

HCTI renders the HTML/CSS into a hosted PNG URL. The generated sales report HTML/data is sent to HCTI, and the returned image is downloaded by the workflow for Telegram.

## Stock report status

The combined stock workflow includes the ERP stock CSV download path, branch stock grouping, and report image creation. The last observed run failed at `Download ERP Stock CSV by Date` with HTTP 401 (ERP authentication required). Configure a valid ERP credential in n8n and verify a manual run before relying on the stock report schedule.

## Security

This repository intentionally excludes bot tokens, ERP passwords, OAuth credentials, spreadsheet IDs, chat IDs, and live sales/target data. Keep all secrets in n8n Credentials or environment variables; do not commit them here.

No license is granted by this repository unless one is added separately.
