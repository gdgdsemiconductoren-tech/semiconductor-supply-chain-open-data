# Semiconductor Supply Chain Open Reference Dataset (US / JP / TW / KR)

An open, primary-filing reference dataset mapping **50 flagship global semiconductor supply chain companies** across the **United States, Japan, Taiwan, South Korea, and Europe/APAC**—spanning wafer fab equipment (WFE), EUV lithography, foundries, HBM/DRAM/NAND memory, ATE & hybrid bonding, OSAT, silicon wafers, EUV photoresists, ABF substrates, EDA/IP, and AI compute silicon.

Maintained by **[SiliconDesk](https://silicondeskdata.com/)** as a clean machine-readable starting point for hardware engineers, supply chain researchers, and quantitative analysts building cross-market semiconductor pipelines.

---

## Why Cross-Market Semiconductor Benchmarking Breaks (and How We Normalize It)

Comparing statutory disclosures across **US SEC EDGAR**, **Japan FSA EDINET**, **Taiwan TWSE/TPEx**, and **South Korea FSS Open DART** introduces three structural distortions:

1. **Offset Fiscal Calendars (March-31 vs. June/October vs. December-31):** Major Japanese WFE leaders (Tokyo Electron, Advantest, DISCO, SCREEN) close their fiscal years on **March 31**, Applied Materials closes in **October**, Lam Research & KLA close in **June**, NVIDIA closes in **January**, and most Taiwan/Korea/European issuers close on **December 31**. Naive "FY2025 vs. FY2025" joins misalign demand cycles by up to 9 months.
2. **Multi-Currency Reporting (`USD`, `JPY`, `TWD`, `KRW`, `EUR`, `HKD`):** Mixing native currencies or applying single-day spot FX rates to full-year income statements distorts YoY revenue trends and cross-border scale rankings.
3. **Filing Cadence & Disclosure Asymmetry:** US SEC Form 10-Q/10-K filings provide standalone quarterly XBRL facts, Japan EDINET provides annual/semi-annual Yuho securities reports, Taiwan TWSE publishes statutory monthly operating revenue alongside quarterly financials, and Korea DART discloses K-IFRS consolidated statements with distinct R&D/CapEx breakout conventions.

### SiliconDesk Normalization Methodology

- **Calendar-Year (CY) & LTM Alignment:** Where quarterly statutory disclosures exist (e.g., SEC Form 10-Q/10-K), standalone quarters are summed to exact Jan–Dec calendar years (or trailing 4-quarter LTM windows) rather than mixing single-quarter and full-year figures. Cumulative 9-month YTD disclosures without standalone Q4 filings remain explicitly labeled as `9M YTD` with zero synthetic annualization.
- **Federal Reserve H.10 FX Conversion:** All margins and intensity ratios (**Operating Margin %**, **R&D / Revenue %**, **CapEx / Revenue %**) are computed strictly in **native reporting currency** prior to any FX translation. Cross-market USD revenue comparisons apply documented **Federal Reserve H.10** period-average exchange rates (e.g., CY2025/FY26 reference averages: `149.63 JPY/USD`, `32.05 TWD/USD`, `1,358.50 KRW/USD`, `1.1300 USD/EUR`, `7.7893 HKD/USD`).
- **Zero Fabrication & Delisting Freeze:** Undisclosed line items remain blank/null rather than estimated, and delisted issuers are frozen at their final public regulatory filing.

---

## Dataset Schema (`data/semiconductor_top50_tickers.csv`)

Full 50-company CSV: **[`data/semiconductor_top50_tickers.csv`](./data/semiconductor_top50_tickers.csv)** (RFC 4180, UTF-8).

| Column | Description |
|---|---|
| `company_name` | Official issuer name aligned with primary regulatory filings |
| `ticker` | Primary exchange ticker / ADR symbol |
| `region` | Market region (`US`, `JP`, `TW`, `KR`, `EU`, `HK`, or `US ADR` qualifier) |
| `subsector` | Controlled semiconductor value-chain subsector taxonomy |
| `primary_filing_source` | Authoritative regulatory source (`SEC EDGAR`, `Japan EDINET`, `Taiwan TWSE`, `Korea DART`, `Official IR (IFRS/HKFRS)`) |
| `fiscal_year_end_month` | Statutory fiscal year-end month |
| `currency` | Native financial statement reporting currency |
| `silicondesk_profile_url` | Direct canonical URL to the issuer's primary-filing profile on SiliconDesk |

### Sample Preview (15 of 50 Flagship Issuers)

| Company | Ticker | Region | Subsector | Primary Source | FY End | Currency |
|---|---|---|---|---|---|---|
| [Taiwan Semiconductor Manufacturing Company Limited](https://silicondeskdata.com/tracker/companies/tsm/) | `TSM` | TW (US ADR) | Logic & Specialty Foundries | SEC EDGAR | December | USD |
| [ASML Holding N.V.](https://silicondeskdata.com/tracker/companies/asml/) | `ASML` | EU/UK (US ADR) | EUV, DUV Lithography & Mask Optics | SEC EDGAR | December | EUR |
| [NVIDIA Corporation](https://silicondeskdata.com/tracker/companies/nvda/) | `NVDA` | US | AI Accelerators, CPUs & Custom ASICs | SEC EDGAR | January | USD |
| [Applied Materials, Inc.](https://silicondeskdata.com/tracker/companies/amat/) | `AMAT` | US | Deposition, Etch, Epitaxy & Wafer Cleaning | SEC EDGAR | October | USD |
| [Lam Research Corporation](https://silicondeskdata.com/tracker/companies/lrcx/) | `LRCX` | US | Deposition, Etch, Epitaxy & Wafer Cleaning | SEC EDGAR | June | USD |
| [KLA Corporation](https://silicondeskdata.com/tracker/companies/klac/) | `KLAC` | US | Process Control, Metrology & Wafer Inspection | SEC EDGAR | June | USD |
| [Tokyo Electron Limited](https://silicondeskdata.com/tracker/companies/8035-t/) | `8035.T` | JP | Deposition, Etch, Epitaxy & Wafer Cleaning | Japan EDINET | March | JPY |
| [Advantest Corporation](https://silicondeskdata.com/tracker/companies/6857-t/) | `6857.T` | JP | Automated Test (ATE), Handlers & Probe Cards | Japan EDINET | March | JPY |
| [DISCO Corporation](https://silicondeskdata.com/tracker/companies/6146-t/) | `6146.T` | JP | Bonding, Dicing, Molding & Wafer Burn-In | Japan EDINET | March | JPY |
| [Samsung Electronics Co., Ltd.](https://silicondeskdata.com/tracker/companies/005930-ks/) | `005930.KS` | KR | DRAM, HBM & 3D NAND Memory Fabs | Korea DART | December | KRW |
| [SK hynix Inc.](https://silicondeskdata.com/tracker/companies/000660-ks/) | `000660.KS` | KR | DRAM, HBM & 3D NAND Memory Fabs | Korea DART | December | KRW |
| [Hanmi Semiconductor Co., Ltd.](https://silicondeskdata.com/tracker/companies/042700-ks/) | `042700.KS` | KR | Bonding, Dicing, Molding & Wafer Burn-In | Korea DART | December | KRW |
| [MediaTek Inc.](https://silicondeskdata.com/tracker/companies/2454-tw/) | `2454.TW` | TW | AI Accelerators, CPUs & Custom ASICs | Taiwan TWSE | December | TWD |
| [Unimicron Technology Corp.](https://silicondeskdata.com/tracker/companies/3037-tw/) | `3037.TW` | TW | ABF/FC-BGA Package Substrates & Ceramics | Taiwan TWSE | December | TWD |
| [BE Semiconductor Industries N.V. (BESI)](https://silicondeskdata.com/tracker/companies/besi-as/) | `BESI.AS` | EU | Bonding, Dicing, Molding & Wafer Burn-In | Official IR (IFRS) | December | EUR |

See **[`data/semiconductor_top50_tickers.csv`](./data/semiconductor_top50_tickers.csv)** for all 50 companies (including AMD, Broadcom, Qualcomm, Intel, Texas Instruments, Analog Devices, NXP, STMicroelectronics, Synopsys, Cadence, Arm, Micron, GlobalFoundries, UMC, Kioxia, SCREEN, Lasertec, KOKUSAI ELECTRIC, Tokyo Seimitsu, Teradyne, ASMPT, ASE, Amkor, KYEC, Shin-Etsu, SUMCO, GlobalWafers, Ibiden, SEMCO, Resonac, Tokyo Ohka Kogyo, Entegris, Onto Innovation, Coherent, and Elite Material).

---

## Quick Start (Python / pandas)

```python
import pandas as pd

df = pd.read_csv("data/semiconductor_top50_tickers.csv")
print(df.groupby("primary_filing_source")["ticker"].count())
print(df[df["fiscal_year_end_month"] == "March"][["company_name", "ticker", "currency"]])
```

---

## Free Interactive Tools & Full 810+ Issuer Coverage

Need live primary financials, R&D/CapEx screening, or FX translation stress tests beyond this 50-company reference table? All SiliconDesk workbenches execute 100% client-side with free CSV export:

- **Full 810+ Company WFE Screener:** https://silicondeskdata.com/tools/wfe-screener/
- **JP/TW/KR FX Sensitivity Simulator:** https://silicondeskdata.com/tools/fx-sensitivity/
- **Interactive Peer Comparison Builder:** https://silicondeskdata.com/compare/
- **Methodology & Data Governance:** https://silicondeskdata.com/methodology/

---

## License & Disclaimer

- **License:** Released under the [MIT License](./LICENSE).
- **Disclaimer:** Objective primary filing reference data only — no estimates, no investment advice.
