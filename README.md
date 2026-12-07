# Supervision Upto Now — n8n branch sales report

Public, credential-free template for the 15-minute FLI Super, Bake Bar, and SS Hot Kitchen branch sales reports.

## Workflow

- Runs every 15 minutes and also supports a manual trigger.
- Reads daily branch targets from Google Sheets and branch actuals from the ERP new sales dashboard.
- Filters SS Hot Kitchen sales using the configured supplier.
- Calculates target, actual, difference, achievement, and totals; formats three PNG reports and sends them to a Telegram chat.
- Report rows use the achievement bands: 100%+ yellow, 90%+ light blue, 75%+ light pink, below 75% white.

## Import and configure

1. Import `workflow-template.json` into n8n.
2. Add credentials in n8n for Google Sheets, ERP HTTP Basic Auth, and Telegram. Credential records and IDs are intentionally excluded from this export.
3. In both Google Sheets nodes, replace `SET_GOOGLE_SHEET_ID_1/2` and `SET_SHEET_TAB_NAME_1/2` with the correct targets and tabs. Target data should have `Date`, `Branch`, and `Target` columns.
4. In the `Code in JavaScript` configuration node, set the ERP hosts, company/user indexes, and the SS Hot Kitchen supplier ID. These values are blanked or set to safe placeholders in this public copy.
5. In the Telegram node, set `SET_TELEGRAM_CHAT_ID` to the intended destination.
6. Review the workflow settings and run a manual execution before enabling the schedule.

The renderer sends the report graph to QuickChart (`quickchart.io`) to produce PNG output. Only workflow-generated report data is sent to that service.

## Security

This repository intentionally excludes bot tokens, ERP passwords, OAuth credentials, spreadsheet IDs, chat IDs, and live sales/target data. Keep all secrets in n8n Credentials or environment variables; do not commit them here.

No license is granted by this repository unless one is added separately.

