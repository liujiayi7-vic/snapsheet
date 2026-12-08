# SnapSheet — Webpage Table & ARIA Grid to Excel (.xlsx) Chrome Extension

> **Free, ~30 KB, zero-permission Chrome extension that exports any HTML `<table>` or React ARIA grid to clean, formula-ready Excel (`.xlsx`), CSV, Google Sheets TSV, or Markdown — 100% offline in your browser.**

- **Official Website:** [https://snapsheet.liujiayi.org/](https://snapsheet.liujiayi.org/)
- **Chrome Web Store:** [Install SnapSheet Free on Chrome](https://chromewebstore.google.com/detail/ibaaechofnkedpeknijmegbhkcmcfafn)
- **Microsoft Edge Add-ons:** [Install SnapSheet Free on Edge](https://microsoftedge.microsoft.com/addons/detail/okkajinpopdcnkaiffkkoghelbdnmmeo)
- **Privacy Policy:** [https://liujiayi7-vic.github.io/snapsheet-privacy/](https://liujiayi7-vic.github.io/snapsheet-privacy/)

---

## Key Features

- **Classic HTML + Modern React/ARIA Grids:** Extracts both standard `<table>` (handling `colspan`/`rowspan`) and `[role="table"]`, `[role="grid"]`, `[role="treegrid"]` components.
- **Hover to Highlight & Locate:** Hover any detected table in the popup to visually outline and scroll straight to it on the page.
- **Smart Numbers Toggle:** Merges split `$` / `%` / `(` / `)` columns and converts accounting negatives like `($1,234)` into real Excel numeric `-1234` while protecting years (`2026`) and ZIP codes.
- **4 Export Formats:** Multi-sheet styled `.xlsx` (with frozen headers, auto-column widths, and an Index tab), UTF-8 CSV, 1-click TSV copy for Google Sheets, and Markdown tables.
- **Privacy-First (`activeTab` only):** Zero `<all_urls>` host permissions, zero external dependencies, zero network requests, zero login.

---

## Companion Extension for SEC Filings

Working with SEC EDGAR 10-K / 10-Q / Inline XBRL filings? Try **[SecSheet](https://secsheet.liujiayi.org/)** ([Chrome Web Store](https://chromewebstore.google.com/detail/jbmgjamjdfbnjipkoebmbbbaoeihiegi)) for direct `FilingSummary.xml` parsing, automatic math reconciliation, and instant financial ratios.
