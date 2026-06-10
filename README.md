# DDC TaxDownloader

**Bulk-download Form 26AS, AIS, and TIS** from the [Income Tax e-Filing portal](https://eportal.incometax.gov.in) for all your clients in one click — on **Windows and Mac**.

Maintained by [Dhruv Dua & Co.](https://github.com/dhruvdua88) for internal staff use.
Based on the excellent [AayDocCapio](https://github.com/dkbholusaria/AayDocCapio) by **Deepak Bhholusaria** (MIT licensed) — all credit for the original design and automation engine goes to him. This distribution adds native macOS support and ready-to-use installers.

---

## 📥 Download (for staff — no technical setup needed)

**Visit the download page: https://dhruvdua88.github.io/DDC-TaxDownloader/**

Or grab directly from the [latest release](https://github.com/dhruvdua88/DDC-TaxDownloader/releases/latest):

| Your computer | Download | Then |
|---|---|---|
| Windows 10/11 | `DDC-TaxDownloader-Windows.exe` | Double-click to run |
| Mac (Apple Silicon) | `DDC-TaxDownloader-macOS.dmg` | Open, drag app to Applications |

📖 **Step-by-step instructions with pictures:** [Staff Guide](Documentation/STAFF_GUIDE.md)

> **Google Chrome must be installed** on the computer — AIS/TIS downloads
> use it. 26AS works even without Chrome.

---

## What it does

1. You add clients (PAN + portal password) into a secure, **encrypted** local vault — or bulk-import them from Excel.
2. Select clients, select the year, click download.
3. The app logs into the e-Filing portal for each client, downloads 26AS / AIS / TIS, removes the PDF passwords, and saves everything in neat per-client folders.

Your client passwords **never leave your computer** — they are stored AES-encrypted in a local file, and the app talks only to the official Income Tax portal.

---

## For developers

```bash
git clone https://github.com/dhruvdua88/DDC-TaxDownloader.git
cd DDC-TaxDownloader
bash scripts/setup.sh          # creates .venv, installs deps + Playwright Chromium
source .venv/bin/activate
python app.py
```

- [macOS support notes](Documentation/macos_support.md) — what was changed for Mac and why
- [Windows build guide](Documentation/windows_build.md) — Nuitka / Inno Setup (legacy)
- [Development log](Documentation/DEVELOPMENT_LOG.md) — original design decisions
- Releases are built automatically by [GitHub Actions](.github/workflows/build-release.yml): push a `v*` tag and the Windows `.exe` + macOS `.dmg` appear on the Releases page.

## License & credits

MIT — see [LICENSE](Documentation/LICENSE). Original work © Deepak Bhholusaria ([dkbholusaria/AayDocCapio](https://github.com/dkbholusaria/AayDocCapio)); macOS port and distribution tooling by Dhruv Dua & Co.
