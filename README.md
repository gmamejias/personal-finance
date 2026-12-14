# Ledger — personal finance tracker

A standalone, responsive browser app. No dependencies, backend, build, login or analytics. All entries are stored in localStorage in the browser. No data is sent by the app.

## Deploy to GitHub Pages
1. Create a repository, e.g. `personal-finance`.
2. Upload `index.html` and this README into the root of the default `main` branch. Do not upload your personal setup or backup JSON files.
3. Open repository Settings → Pages → Build and deployment → Deploy from a branch → main → /(root) → Save.
4. Visit the site shown in Pages. From Backup & setup, import your private setup file locally if you have one.

You may also open index.html locally, though localStorage behavior for file:// URLs varies by browser. For reliable local testing run `python -m http.server 8000` in this folder and open http://localhost:8000.

## Record your finances
- Enter opening balances once. They are a snapshot; do not enter past transactions already reflected in them. Start recording immediately after the snapshot, or update the opening balances to your actual starting-day balances before recording transactions.
- Record salaries and bank interest as income; spending, SSS, PhilHealth and tax as expenses. Record MP2 and Pag-IBIG Regular contributions as transfers from your bank to the corresponding savings account. Do not double-count bank withdrawals: transfer to Cash on hand first, then record cash expenses from that account.
- Use the optional budget month to assign advance rent to the month it covers. Actual account balances and cash-flow dates follow payment dates. If a payment is already in your opening balance, do not record it again.
- Budget and goals are editable recurring planning assumptions, not historical monthly snapshots. The flexible pool covers all expense categories without individual budgets (including occasional spending), so interpret overspending in context.
- Dashboard asset balances are current, even when viewing historical monthly transactions. Interest and dividends are not automatically accrued. Record actual credits manually. MP2 balance is not a forecast.
- Set emergency and operating targets separately. The emergency progress estimate is current liquid assets less the operating target, not a bank restriction. Reserve additional cash for known bills or taxes as needed.
- Export JSON backups regularly, including before clearing browser data or changing devices. CSV export covers all transactions. Restore replaces current records. Keep backups private: they contain unencrypted data. Browser data does not automatically sync across devices or URLs. There is no encryption, authentication, or automatic connection to banks.

The GitHub Pages site serves only the application code. Never commit personal data or backups. Anyone with access to your browser profile can potentially access local records.
