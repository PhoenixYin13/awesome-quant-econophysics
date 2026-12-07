# Changelog

All notable changes to this list are documented here. Dates are in YYYY-MM-DD.

## v1.0 — 2026-12-07: Expansion to 237 entries + bilingual repo structure

### Added

- **7 new sections (103 entries)**, expanding the list from 134 entries (§1–§8) to **237 entries (§1–§15)**:
  - §9 Chinese-language resources — 14 entries (Chinese books, Tushare / JoinQuant / RiceQuant / MyQuant / BigQuant / Uqer, WeChat media)
  - §10 Interview & career prep — 13 entries (Heard on the Street, the Green Book, Baruch Primer, QuantNet, LeetCode, QuantStart)
  - §11 Podcasts / newsletters / YouTube — 20 entries (Chat With Traders, The Diff, Money Stuff, QuantPy, sentdex)
  - §12 Competitions — 14 entries (Kaggle, Jane Street / Optiver / G-Research competitions, Numerai, WorldQuant BRAIN, IMC Prosperity; Quantopian marked defunct)
  - §13 HFT books — 12 entries (Aldridge, Guéant, Ernest Chan, Bodek, Harris, Cartea et al.)
  - §14 Risk management — 14 entries (Jorion, Taleb, McNeil et al., Bernstein, Mandelbrot, Bookstaber, Hubbard)
  - §15 Statistics & time-series foundations — 16 entries (Tsay, Hamilton, Brockwell & Davis, Box et al., Greene, Wooldridge, Ross, Bertsekas & Tsitsiklis, ESL / ISL / FPP free editions)
- **Repo structure**: `README.md` (full English version), `README.zh-CN.md` (full Chinese version), `CONTRIBUTING.md`, `LICENSE` (CC BY 4.0).
- **Learning-path and how-to-use notes** extended to cover the new sections (§9 for Chinese readers, §10 for interviews, §15 as the foundations-first path).

### Corrected

- Header entry count corrected: the file said "~128 entries" but a recount showed 134 before this expansion; the count now reads 237 and is verified by script.
- Deduplication: Ernest Chan's *Quantitative Trading* and Narang's *Inside the Black Box* appear once (in §9 as Chinese editions), with a cross-reference note in §13 instead of a second listing.
- Unverified claims left out: the "红宝书" nickname for Stefanica's *Primer* (no reliable source found) is explicitly not asserted; the QIML WeChat follower count is omitted (only a 2022 self-reported figure existed).

### Notes

- All links in the 7 new sections were verified by web search on 2026-12-07. Books with no free link list title + author + year only. GitHub star counts are approximate as of Dec 2026.
- Known edition/year ambiguities (kept as commonly cited, flagged here): Chan *Quantitative Trading* first edition Nov 2008 (copyright page 2009); Harris *Trading and Exchanges* first published Sep 2002, commonly cited 2003; Jorion *Value at Risk* 3rd ed. copyright 2007 (some catalogs Nov 2006); Box et al. 5th ed. commonly 2015 (copyright 2016); DeGroot & Schervish 4th ed. commonly 2011 (copyright 2012); Narang *Inside the Black Box* now has a 3rd English edition — this list's Chinese edition is of the 2nd edition.

## v0.1 — 2026-12-07: Initial package

- 134 entries across §1–§8 (textbooks, reviews & seminal papers, frontier topics 2023–2026, GitHub repos, libraries & tools, datasets, courses, journals & conferences), with a "★ Top Picks" section (9 items) and 3 learning paths.
