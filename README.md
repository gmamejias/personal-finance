# Ledger v2 — personal finance tracker

A standalone, local-first web application. No dependencies, external scripts, bank connections or backend.

## Deploy or update GitHub Pages

1. Export a JSON backup from your current Ledger app before upgrading.
2. Extract the release ZIP. Replace the repository's `index.html` and optionally its `README.md` with these files. Keep the same repository URL to preserve browser storage.
3. Commit the changes. In Settings → Pages, publish the main branch from the root if not already configured.
4. Open the site and refresh. Existing v1 data migrates in the same local-storage key. Check account roles under Accounts; v1 Maya is inferred as emergency, Landbank as salary, locked accounts as investments, others as operating. Add missing accounts manually.
5. For a new installation only, import your separately supplied private v2 setup JSON under Backup & setup. Import replaces all local records. Never upload private JSON to GitHub.

## Workflow

- Home shows remaining flexible budget, commitments and goal progress, not bank balances. This is a budget figure, not a guarantee of available cash. Account balances are masked until revealed.
- Record expenses by category; use Budget month for advance rent or other period attribution. Fixed-category overspending reduces flexible budget. Budgets repeat each month. Edit the plan or add a category as needed.
- Record internal transfers using both accounts. Transfer fees are expenses. Contributions to locked accounts are transfers, not personal consumption.
- Record actual net bank interest or dividends using the account and credited date; optionally assign the earning month. Never duplicate interest already included in opening balances.
- Work advances reduce bank cash but not the personal budget. Match each repayment to its claim; default destination is the salary account. Split a combined deposit into linked repayment entries. Claims can be marked submitted/processing/denied/closed. Status is descriptive: outstanding amounts are calculated from payments, and a denied claim remains outstanding until reconciled manually (delete/reclassify after reviewing linked repayments).
- Recurring templates: fill the transaction form and use Save current form as recurring template below history. Use a saved template and review the date before saving; no automatic entries or bank payments.
- Separate savings goals in one bank can be represented by separate ledger accounts. Set emergency roles only on protected balances; opening balances must not duplicate money. Emergency coverage counts those accounts only. Transfers do not physically move money at the bank.
- Analytics provides selected-month interest, cash flow and contribution totals. Actual MP2 dividends can be entered separately. No automated interest calculation.

## Privacy and limitations

Local storage is device/browser/origin-specific and not encrypted. Masking balances is visual privacy only. Back up regularly, keep exports private, and avoid clearing site data. No automatic syncing, alerts, bank reconciliation, or scheduled payments. The app does not enforce fund restrictions or prevent all overdrafts. Opening balances are a snapshot; record only transactions not already included. Review the provisional SSS and PhilHealth budget amounts yourself.

V2 backups are not compatible with v1. Preserve the original v1 export if you need to roll back. Existing v1 interest entries remain recorded as income; new interest entries should use the dedicated type. The original expense categories and transactions are preserved. The private setup is not part of the public release.

## v2.1 — Balance reconciliation

In Accounts, choose Reconcile on an account (including Cash on hand). Enter the actual balance today, review the difference, and confirm the adjustment. Matching balances need no adjustment. Record known missing transactions first. Adjustments update balances and appear in transaction history, JSON backups, CSV exports, and the analytics cash-flow adjustment line, without changing personal spending or salary totals. To correct an erroneous adjustment, delete that adjustment and reconcile again. The reconciliation form reveals the selected balance only when explicitly opened and closes on leaving Accounts. It is not an encryption feature.

Before upgrading, export a private JSON backup. Keep the same GitHub Pages URL; the browser storage key is unchanged. Do not reimport the initial setup if you already have records. Backups containing new adjustment types require v2.1 or later; older app versions do not understand them.
