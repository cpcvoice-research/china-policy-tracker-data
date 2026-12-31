# China Policy Tracker Data (2026–2027) — Open Regulatory Datasets by CPCVoice

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25443326.svg)](https://doi.org/10.5281/zenodo.25443326) [![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

> **Publisher**: [CPCVoice](https://www.cpcvoice.com/?utm_source=github&utm_medium=dataset&utm_campaign=china-policy-tracker-data) — Independent English-language China policy research and business intelligence publication providing primary-source `.gov.cn` regulatory tracking for multinational compliance, trade, tax, and legal teams. **Not affiliated with any government or political organization.**  
> **Permanent Archival DOI (Zenodo / CERN)**: [`10.5281/zenodo.25443326`](https://doi.org/10.5281/zenodo.25443326)  
> **Mirrors**: [GitHub](https://github.com/cpcvoice-research/china-policy-tracker-data) · [Zenodo / CERN](https://zenodo.org/records/25443326) · [Kaggle](https://www.kaggle.com/datasets/cpcvoice/china-policy-tracker-data-2026-2027) · [Hugging Face](https://huggingface.co/datasets/cpcvoice/china-policy-tracker-data)  
> **License**: [CC BY 4.0 (Creative Commons Attribution 4.0 International)](./LICENSE) — Free to reuse in commercial compliance models, academic research, legal briefings, and AI pipelines with attribution to `CPCVoice (https://www.cpcvoice.com)`.  
> **Last Primary-Source Verification**: `2026-12-31`

---

## Available Structured Datasets

All datasets are extracted and verified directly from official PRC government portals (`.gov.cn`) and linked back to CPCVoice's canonical bilingual analyses and Policy Tracker records.

| Dataset File | Format | Scope & Highlights | Key Official Document Numbers |
| :--- | :---: | :--- | :--- |
| [`data/export-controls/2026-china-export-control-hs-codes.csv`](./data/export-controls/2026-china-export-control-hs-codes.csv) | CSV | China dual-use export control parameters, 10-digit HS reference codes (`8479897010`, `8479909040`), hardware vs. software/tech scope (`2D905` / `2E905.a–j`), mandatory customs remarks clause, and Export Control List delisting precedent (`No. 63` Effective `2026-12-29`) | `MOFCOM & GACC Announcement No. 63 [2026]` · `MOFCOM Announcement No. 68 [2026]` |
| [`data/trade-tax/2026-2027-china-tariff-and-consumption-tax.csv`](./data/trade-tax/2026-2027-china-tariff-and-consumption-tax.csv) | CSV | 2027 Tariff Adjustment Plan headline provisional cuts (`936` items) & new sodium-ion battery HS code (`8507.8010`), producer-level anti-dumping duty tables (`HS 39119000` PPS `23.3%–220.9%` + `HS 40027010`/`40027090` EPDM `12.5%–222.0%`, UK excluded), Jan 1, 2027 retail consumption tax schedule (cars/EVs `≥RMB 900k`, yachts `>5m`, jewelry `5%`), battery export VAT rebate zeroing, and Hainan FTP Year-1 zero-tariff rules | `CTC No. 7 [2026]` · `MOFCOM No. 62 [2026]` · `MOFCOM No. 69 [2026]` · `MOF/GACC/STA No. 31 [2026]` · `STA No. 25 [2026]` · `MOF/STA No. 2 [2026]` · `Cai Guan Shui [2025] 12/13` · `Cai Guan Shui [2026] 6` · `Qiong Cai Shui [2026] 986` |
| [`data/cross-border-data/2026-china-cbdt-pathways-and-ftz-lists.json`](./data/cross-border-data/2026-china-cbdt-pathways-and-ftz-lists.json) | JSON | Side-by-side comparison of China's 3 statutory cross-border data transfer (CBDT) pathways (CAC Security Assessment, China SCC, PI Protection Certification), CAC Order No. 16 exemptions, Shanghai/Beijing/Hainan/GBA FTZ lists, and NDA draft AI data rules status | `PIPL Art. 38` · `CAC Order No. 16` · `Shanghai/Beijing/Hainan/GBA FTZ Negative Lists` · `NDA Draft AI Data Rules (2026)` |
| [`data/deadlines/2026-2027-china-regulatory-deadlines.json`](./data/deadlines/2026-2027-china-regulatory-deadlines.json) | JSON | Master compliance timeline of major PRC regulatory effective dates, consultation cutoffs, and transitional deadlines spanning Dec 2026 – Dec 2031 (updated `2026-12-31` with `China Essentials #9`, `MOF/STA No. 33 [2026]` land deed tax, `NIA No. 10 [2026]` 102-city online renewal, `NDRC/MOF Circular No. 1897 [2026]` 2027 trade-in/upgrade subsidies effective `2027-01-01`, `NDA Data Infrastructure Action Plan` **969** public comments collected, and `CTC No. 7 & No. 8 [2026]` 2027 Tariff Plan) | `MOF/STA No. 33 [2026]` · `NIA No. 10 [2026]` · `NDRC/MOF No. 1897 [2026]` · `CTC No. 7/8 [2026]` · `MOFCOM/GACC No. 63` · `MOFCOM No. 66` · `MOFCOM No. 69` · `NDA Action Plan (969 Comments)` · `MOF/GACC/STA No. 31` · `NDRC 1741` · `NDRC/NEA 1770` · `Cai Guan Shui [2026] No. 35` · `GACC 167/168` · `State Council Order 853` · `NDRC Order 52` · `SAFE Hui Fa [2026] No. 53` · `PBOC/SAFE Yin Fa [2026] No. 163` |

---

## Schema Standards & Data Integrity Rules

Every record across these datasets strictly adheres to CPCVoice's editorial verification protocol:

1. **Bilingual Document Identifiers**: Includes both standardized English citation (`document_number_en`) and exact Chinese primary document number (`document_number_zh`).
2. **Lifecycle Clarity**: Strictly distinguishes `Draft for Comment`, `Issued (Pending Effective)`, `Effective`, and `Repealed`.
3. **ISO-8601 Dates & Verification Stamping**: All dates follow `YYYY-MM-DD`, accompanied by `last_verified` against official `.gov.cn` portals.
4. **Canonical Links**: `primary_gov_url` points to official PRC ministry portals/notices; `cpcvoice_analysis_url` and `cpcvoice_tracker_url` use clean canonical `https://www.cpcvoice.com/en/...` URLs (without UTM parameters) for direct citation and machine readability.

---

## How to Cite CPCVoice

If you use these datasets in a newsletter, client briefing, academic paper, compliance dashboard, or AI/RAG system, please cite:

**Plain Text:**
> CPCVoice Research Desk (2026). *China Policy Tracker Data (2026–2027): Primary-Source PRC Regulatory Datasets* (Version v2026.12) [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.25443326 — Canonical portal: https://www.cpcvoice.com (CC BY 4.0).

**BibTeX:**
```bibtex
@dataset{cpcvoice_china_policy_tracker_2026,
  author       = {{CPCVoice Research Desk}},
  title        = {China Policy Tracker Data (2026--2027): Primary-Source PRC Regulatory Datasets},
  year         = {2026},
  version      = {v2026.12},
  publisher    = {Zenodo / CPCVoice},
  doi          = {10.5281/zenodo.25443326},
  url          = {https://doi.org/10.5281/zenodo.25443326},
  note         = {Canonical analyses and bilingual trackers at https://www.cpcvoice.com; GitHub: https://github.com/cpcvoice-research/china-policy-tracker-data; CC BY 4.0}
}
```

---

## Disclaimer & Editorial Standards

CPCVoice is an independent policy research and business intelligence publication and is **not affiliated with any government or political organization**. These structured datasets represent unofficial English translations and operational summaries compiled for commercial and research reference only, and do **not** constitute legal, customs, or tax advice. Only the official Chinese statutory texts and annexes published on `.gov.cn` portals carry legal force.

- Editorial Standards & Methodology: https://www.cpcvoice.com/en/about#editorial-standards
- 48-Hour Corrections Policy: https://www.cpcvoice.com/en/about#corrections
- Machine-Readable Site Index (`/llms.txt`): https://www.cpcvoice.com/llms.txt
- Contact / Corrections: `editorial@cpcvoice.com`
