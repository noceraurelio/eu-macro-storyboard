# EU Macro Storyboard

**Live report: https://noceraurelio.github.io/eu-macro-storyboard/** (last built 04 December 2026)

> This is a showcase repository: it contains the published report and a description of the data and methods. The source code (Python package, configuration, tests and the automated build) is **available on request** - LinkedIn: https://www.linkedin.com/in/aurelio-nocera/.

A storyboard of euro area developments in nine chapters - **inflation**, **inflation expectations**, the
**real economy**, the **labour market**, the **credit cycle**, **banks' performance**, **households**,
**real estate** and **climate** - for the euro area, Germany, France, Italy and Spain. Python rewrite of my earlier R project EU-MacroStoryboard (flexdashboard).

The page follows the layout of the inflation report: key numbers for the euro area at the top, then one chapter
per theme with, for each chart, a paragraph **generated from the data at every run** (latest value, change on the
year, comparison with the target or long-term average, peak or low since the start of the chart, highest and
lowest country) and a **definition** of the indicator under the chart. Nothing is written by hand between
releases.

## How it works

`config.yaml` declares every chart: where the data come from, what is done to them, the chart labels, the text
settings and the definition. `build_storyboard.py` only walks through that list.

```yaml
- id: ccob_nfc
  kind: panel                                    # euro area + countries, one line each
  title: Cost of borrowing for firms
  ecb: "MIR.M.{areas}.B.A2I.AM.R.A.2240.EUR.N"   # {areas} -> DE+FR+IT+ES, then U2
  ea: [U2]
  chart: {title: ..., ytitle: "% per annum", source: ...}
  text: {what: the composite cost of borrowing for firms, unit: "%", decimals: 2}
  definition: Average interest rate on new bank loans ...
```

* `kind: panel` - one concept for the euro area and the countries (ECB, Eurostat or BIS).
* `kind: lines` - several labelled series, usually euro area only (e.g. the four Bank Lending Survey lines).
* `kind: builtin` - charts with their own code: inflation contributions and components, policy uncertainty,
  ECB climate indicators.
* `transform` - applied in order: `yoy`, `real_yoy` (with a `deflator`), `quarterly`, `rolling:N`,
  `shift_q:N`, `scale:x`.
* A list of keys is a list of fallbacks: the first that returns data is used. A section whose data cannot be
  downloaded is skipped and listed at the bottom of the page under "Not shown in this run".

## Data sources

| Chapter | Chart | Provider and code |
|---|---|---|
| Inflation | Contributions | Eurostat `prc_hicp_ctr` (ECOICOP 2), fallback `prc_hicp_ctrb` |
| | Components | ECB `HICP.M.U2.N.{000000,XEF000,SERV00,FOOD00,IGXE00,NRGY00}.4D0.ANR` |
| | Negotiated wages | ECB `INW.Q.U2.N.INWR.000000.4F0.GY.IX`, wage tracker `EWT.Q.U2.N.WT.{INWS,INWX}._T.4F0.GY` |
| Inflation expectations | Consumers (CES) | ECB `CES.M.Z18.ALL.T.{C1020,C1120,C1220,E2020}.NUM_VAR.WM` |
| | Consumers (EC survey, quantitative) | EC via ECB `ECS.Q.I10.N.4D1.{CNS051_50,CNS061_50}.TT` |
| | Longer term | ECB SPF `SPF.Q.U2.HICP.POINT.LT.Q.AVG`; CES 5 years ahead |
| Real economy | Sentiment, manufacturing | Eurostat `ei_bssi_m_r2`, `sts_inpr_m` |
| | Financial stress | ECB `CLIFS.M.{cc}._Z.4F.EC.CLIFS_CI.IDX` |
| | Policy uncertainty | Baker, Bloom & Davis via FRED |
| Labour market | Unemployment, productivity | Eurostat `une_rt_m`, `namq_10_lp_ulc` |
| Credit cycle | Loans | ECB `BSI.M.U2.Y.U.A20T.A.I.U2.{2240,2250}.Z01.A` |
| | Cost of borrowing | ECB `MIR.M.{cc}.B.A2I.AM.R.A.2240.EUR.N` |
| | Bank Lending Survey | ECB `BLS.Q.U2.ALL.{O.E.Z,Z.H.H}.B3.{ST.S,ZZ.D}.WFNET` (shifted to the reference quarter) |
| | Credit-to-GDP gap | BIS `WS_CREDIT_GAP`, `Q.{cc}.P.A.C` (euro area = XM) |
| Banks | ROE, CET1, NPL, cost-to-income, NIM | ECB `SUP.Q.{B01,cc}.W0._Z.{I2003,I4008,I7005,I2100,I2120}._T.SII._Z._Z._Z.PCT.C` |
| Households | Confidence | Eurostat `ei_bssi_m_r2` |
| | Saving rate, real income | Eurostat `nasq_10_ki` (`SRG_S14_S15`, `B7G_R_HAB_GR`) |
| | Debt | Eurostat `tipspd22` |
| Real estate | House prices (nominal, real) | ECB `RESR.Q.{cc}._T.N._TR.TVAL.4F0.TB.N.IX`, deflated with HICP |
| | Valuation | ECB `RESV.Q.{cc}._T.N._TR.RVAV.4F0._Z._Z.PT` |
| | Mortgage rates | ECB `MIR.M.{cc}.B.A2C.AM.R.A.2250.EUR.N` |
| | Building permits | ECB `STBS ... BPER.CC1109` |
| | Commercial property | ECB `RESC.Q.{cc}._T.N._TC.TVAL.4F0.TH.N.IX` (experimental) |
| Climate | Greenhouse gas emissions | Eurostat `env_ac_aigg_q` (EU, no euro area aggregate) |
| | Carbon intensity and financed emissions | ESCB climate change-related indicators, `CarbonEmissions.zip` on the ECB website |

### To check on the first live run

* **ECB climate indicators** are distributed as a ZIP of CSV files, not through the Data Portal API, and the
  technical annex lists the column names but not the codes. The parser matches codes loosely (holder sectors
  S122, S124, S128; Scope 1) and logs what it chose. Run `--list-climate-codes` and send the output if the
  chart looks wrong.
* **Wage tracker labels**: `INWS` is read as "one-off payments smoothed" and `INWX` as "excluding one-off
  payments", following the order in the ECB press releases.
* **CES 5 years ahead** (`E2020`) and **EC quantitative expectations** for the euro area 21 (`I10`): the code falls
  back to `Z17`/`I9` if these keys are missing.

## Code and reproducibility

* Python 3 - pandas, Plotly, Jinja2, requests; data pulled from official APIs at every build, with a disk cache and retries.
* Everything configurable from a YAML file (countries, series, titles, charts) - no hard-coded dates or numbers.
* Offline demo mode with synthetic data (clearly watermarked), a pytest suite (formulas, API parsers, end-to-end build) and a GitHub Actions workflow, in the code repository, for scheduled rebuilds.
* Shared toolkit across all my reports: one data layer, one chart style (colour-blind-safe palette), one HTML report engine.

Full code available on request - LinkedIn: https://www.linkedin.com/in/aurelio-nocera/.
