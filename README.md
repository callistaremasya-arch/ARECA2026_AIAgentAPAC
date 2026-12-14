<div align="center">

# 🔺 P.R.I.S.M.

### Pricing, Reinsurance Structuring and Integrated Stochastic Modeling<br>of Vendor-Correlated AI-Agent Liability in Asia-Pacific

**ARECA 2026 Case Competition (sponsored by Peak Re) · Round 1**<br>
**Trio Zuma** Team · Universitas Indonesia

[![Interactive simulator](https://img.shields.io/badge/▶_Interactive_Simulator-Open_live_demo-2ea44f?style=for-the-badge&logo=netlify&logoColor=white)](https://glowing-naiad-4cd1ad.netlify.app)
[![Technical appendix](https://img.shields.io/badge/📘_Technical_Appendix-Formulas%2C_parameters%2C_validation-0969da?style=for-the-badge)]([TECHNICAL_APPENDIX.md](https://drive.google.com/file/d/1K_UR2Hl0PFheonWTF46A9Jt4msrv4c0D/view?usp=sharing))

[![Python](https://img.shields.io/badge/Python-Monte_Carlo_engine-3776AB?logo=python&logoColor=white)](TECHNICAL_APPENDIX.md#a-model-structure-and-formulas)
[![R](https://img.shields.io/badge/R-independent_replication-276DC3?logo=r&logoColor=white)](TECHNICAL_APPENDIX.md#j-independent-replication-in-r)
[![Excel](https://img.shields.io/badge/Excel-cross--check_workbooks-217346?logo=microsoftexcel&logoColor=white)](TECHNICAL_APPENDIX.md#h-pricing-reserving-reinsurance-and-underwriting-detail)
[![Colab](https://img.shields.io/badge/Google_Colab-13_notebooks-F9AB00?logo=googlecolab&logoColor=white)](#notebooks)
<br>
[![Simulation](https://img.shields.io/badge/simulated_years-100%2C000-blueviolet)](TECHNICAL_APPENDIX.md#f-results-by-scenario)
[![Validation](https://img.shields.io/badge/validation-32_benchmarks-success)](TECHNICAL_APPENDIX.md#i-validation-convergence-and-sensitivity)
[![Assumptions](https://img.shields.io/badge/assumptions-186_documented-orange)](TECHNICAL_APPENDIX.md#k-assumption-governance-and-limitations)
[![Sources](https://img.shields.io/badge/sources-55_cited-lightgrey)](TECHNICAL_APPENDIX.md#l-full-source-list)

<sub>Every badge is clickable: tool badges open the matching section of the technical appendix, the Colab badge jumps to the notebooks.</sub>

</div>

---

## 📌 The question in one line

> **When many small firms connect the same third-party AI agent to their customer data, one compromised vendor becomes hundreds of privacy-liability claims at once.**
> How should a non-life (re)insurer price, reserve, underwrite and reinsure that risk?

We model an illustrative portfolio of **10,000 SME and mid-market cyber policies** in **Singapore, Hong Kong, India, Thailand and Indonesia** (Korea is used as a severity stress anchor) over **100,000 simulated years**.

---

## 🎯 Headline results (final BASE, register v07)

<table>
<tr>
<td align="center" width="25%"><h2>7.6% → 74.8%</h2>Vendor events: share of <b>expected loss</b> vs share of the <b>1-in-200 tail</b> (TVaR 99.5%)</td>
<td align="center" width="25%"><h2>22% → 93%</h2>AI-agent users: share of <b>policies</b> vs share of <b>capital</b></td>
<td align="center" width="25%"><h2>−48% → −8%</h2>Reserve error in the worst vendor years: <b>Bornhuetter-Ferguson</b> vs <b>BF + per-event reserve</b></td>
<td align="center" width="25%"><h2>d &lt; 0.30</h2>Reinsurer capital factor at which a <b>per-vendor-event XoL</b> creates value for the cedant</td>
</tr>
</table>

| Metric (after policy terms, before reinsurance) | Value |
|---|---|
| Expected annual loss | **USD 4.86m** |
| 1-in-200 annual loss (VaR 99.5%) | **USD 17.8m** |
| TVaR 99.5% | **USD 26.5m** |
| Technical premium | **USD 8.78m** (USD 878 per policy, implied loss ratio 55%) |
| SME premium, AI-agent user vs non-user | **USD 755 vs 175** (4.3×) |
| KSHOCK stress (Korean-level liability in SG and HK) | 1-in-200 rises to **USD 41.4m** |

---

## 🧭 Quick links

| | |
|---|---|
| 🖥️ **Interactive simulator** (runs in any browser, no installation) | **https://glowing-naiad-4cd1ad.netlify.app** |
| 📄 **Round 1 report** | [`ARECA2026_PRISM_report.pdf`](ARECA2026_PRISM_report.pdf) |
| 📘 **Technical appendix** (formulas, all parameters, results by scenario, country and vendor, validation, sources) | [`TECHNICAL_APPENDIX.md`](TECHNICAL_APPENDIX.md) |
| 📓 **Notebooks** | 13 Colab notebooks, Stage 3 to Stage 14b ([table below](#notebooks)) |

---

## ⚙️ How the model works

```mermaid
flowchart LR
    A["🏢 Exposure<br/>10,000 policies<br/>5 countries · 20 AI vendors"] --> B["📈 Frequency<br/>independent breaches<br/>per policy"]
    A --> C["🔗 Vendor events<br/>one vendor compromise<br/>hits many clients"]
    B --> D["💰 Severity<br/>A response · B liability<br/>C regulatory fines"]
    C --> D
    D --> E["📊 Portfolio loss<br/>100,000 years<br/>EL · VaR · TVaR"]
    E --> F["🏷️ Pricing"]
    E --> G["🗂️ Reserving"]
    E --> H["🛡️ Reinsurance"]
    E --> I["✅ Underwriting"]
```

Full formulas: [Technical appendix, section A](TECHNICAL_APPENDIX.md#a-model-structure-and-formulas).

The vendor channel is a compound sum over vendors, events and hit clients. A common shock **G ~ Gamma(k = 2)** creates attack waves, each vendor is compromised at **1% a year** (1.5× for vendors with broad data scopes), and a compromise exposes a random share **H ~ Beta(0.5, 3.5)** of that vendor's clients (mean 12.5%).

---

<a name="notebooks"></a>

## 📓 Stage-by-stage notebooks

| Stage | Notebook | What it answers | Key result | Open |
|:---:|---|---|---|:---:|
| **3** | [`T03_exposure`](T03_exposure.ipynb) | Who is insured, and who uses which AI vendor? | 2,214 AI-agent users (22.1%); top vendor serves 643 clients | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/callistaremasya-arch/ARECA2026_AIAgentAPAC/blob/main/T03_exposure.ipynb) |
| **4** | [`T04_frequency`](T04_frequency.ipynb) | How often does a single insured suffer a breach? | 31.5 independent claims a year (0.32% per policy) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/callistaremasya-arch/ARECA2026_AIAgentAPAC/blob/main/T04_frequency.ipynb) |
| **5** | [`T05_severity`](T05_severity.ipynb) | How large is each claim, country by country? | Same breach, very different bill: law drives severity | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/callistaremasya-arch/ARECA2026_AIAgentAPAC/blob/main/T05_severity.ipynb) |
| **6** | [`T06_vendor_accumulation`](T06_vendor_accumulation.ipynb) | What happens when one vendor is compromised? | Up to 492 policies hit in a single event | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/callistaremasya-arch/ARECA2026_AIAgentAPAC/blob/main/T06_vendor_accumulation.ipynb) |
| **7** | [`T07_validation`](T07_validation.ipynb) | Can the model be trusted? | 32 benchmarks, tornado, what-ifs, R replication 12/12 | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/callistaremasya-arch/ARECA2026_AIAgentAPAC/blob/main/T07_validation.ipynb) |
| **7b** | [`T07b_rerun_v03`](T07b_rerun_v03.ipynb) | Final calibration and full re-run | EL USD 4.86m · 1-in-200 USD 17.8m | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/callistaremasya-arch/ARECA2026_AIAgentAPAC/blob/main/T07b_rerun_v03.ipynb) |
| **8** | [`T08_pricing`](T08_pricing.ipynb) | What should each policy cost? | USD 878 per policy; AI users pay 4.3× | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/callistaremasya-arch/ARECA2026_AIAgentAPAC/blob/main/T08_pricing.ipynb) |
| **9** | [`T09_reserving`](T09_reserving.ipynb) | How much must be held for unpaid claims? | BF misses worst vendor years by 48% | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/callistaremasya-arch/ARECA2026_AIAgentAPAC/blob/main/T09_reserving.ipynb) |
| **10** | [`T10_reinsurance`](T10_reinsurance.ipynb) | Which reinsurance structure adds value? | Vendor XoL pays off when d < 0.30 | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/callistaremasya-arch/ARECA2026_AIAgentAPAC/blob/main/T10_reinsurance.ipynb) |
| **11** | [`T11_underwriting`](T11_underwriting.ipynb) | Which underwriting actions cut the tail? | Combined actions: −21.1% on 1-in-200 | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/callistaremasya-arch/ARECA2026_AIAgentAPAC/blob/main/T11_underwriting.ipynb) |
| **11b** | [`T11b_underwriting_v07`](T11b_underwriting_v07.ipynb) | Final underwriting package (register v07) | −18.5% on 1-in-200; both appetite limits met | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/callistaremasya-arch/ARECA2026_AIAgentAPAC/blob/main/T11b_underwriting_v07.ipynb) |
| **14** | [`T14_figures`](T14_figures.ipynb) | Report figures 1–4 | Transmission, loss curve, reserving, underwriting | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/callistaremasya-arch/ARECA2026_AIAgentAPAC/blob/main/T14_figures.ipynb) |
| **14b** | [`T14b_figures_tornado`](T14b_figures_tornado.ipynb) | Report figure 5 | Sensitivity tornado | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/callistaremasya-arch/ARECA2026_AIAgentAPAC/blob/main/T14b_figures_tornado.ipynb) |

> Each notebook is saved with its outputs, so every result can be read on GitHub without running anything. Click a stage below for the full summary.

<details>
<summary><b>Stage 3 · Exposure model</b> (building the 10,000-policy portfolio)</summary>

<br>

**Purpose.** Create the synthetic book of business that every later stage uses.

**What it does**
- Allocates 10,000 policies: Singapore 2,500 · Hong Kong 2,500 · India 2,000 · Thailand 1,500 · Indonesia 1,500.
- Splits each country into 85% SME (revenue below USD 10m, limit USD 1m) and 15% mid-market (USD 10–500m, limit USD 5m); revenues are lognormal.
- Flags AI-agent users with country-specific adoption rates (e.g. Singapore SME 28%, mid-market 42%).
- Assigns AI users to 20 anonymised vendors (V01–V20) with Zipf market shares (s = 1); 6 vendors have broad data scopes.

**Key results (BASE)**
| Item | Value |
|---|---|
| AI-agent users | 2,214 policies (22.1%) |
| Largest vendor V01 | 27.8% share, 643 clients |
| Top-3 vendors | 51.0% of AI users · HHI 1,233 |
| Expected vendor events | 0.23 a year |
| Policies hit per V01 event | about 80 on average |

**Insight.** From LOW (40 vendors) to HIGH (10 vendors), the policies hit per top-vendor event rise from 16 to 432: market concentration is what turns a breach into a catastrophe.

</details>

<details>
<summary><b>Stage 4 · Frequency model</b> (breaches at a single insured)</summary>

<br>

**Purpose.** Simulate claims that happen to one insured at a time (prompt injection or leaked tokens at the insured itself).

**Formula.** λ = base frequency × country relativity × (1 − vendor share) × AI-agent uplift × trend × IBNR.
The factor (1 − s_v) = 0.85 removes the vendor-driven claims already in historical data, so they are not counted twice when Stage 6 models them explicitly.

**What it does**
- Base frequency: 0.20% (SME) and 0.70% (mid-market) per policy-year, borrowed from ANZ and US claim data.
- Draws an accident date for each claim, so that fines apply only after India's DPDP penalties start (13 May 2027) and after Indonesia's PP 33/2026 takes effect (mid-January 2027).

**Key results (BASE)**
| Item | Value |
|---|---|
| Independent claims a year | 31.5 (SME 0.23%, mid-market 0.81% per policy) |
| AI-agent users vs non-users | 0.42% vs 0.29% per policy |
| Extra claims from AI-agent use | +7.3% of the portfolio |
| Claims in a 1-in-200 year | 47 (only 1.5× the mean) |

**Insight.** Independent claims diversify away and cannot create a catastrophe year on their own. Any fat tail must come from vendor accumulation.

</details>

<details>
<summary><b>Stage 5 · Severity model</b> (how much each claim costs, by country)</summary>

<br>

**Purpose.** Price each claim bottom-up through the three policy sections.

| Section | Covers | Driver |
|---|---|---|
| **A · Response** | forensics, breach coach, notification, call centre, monitoring | fixed cost + cost per record exposed |
| **B · Privacy liability** | individual and collective claims, settlements, defence | claimant participation × compensation per person × records |
| **C · Regulatory** | investigation defence, fines where insurable | fine probability, legal cap, insurability, 25% sub-limit |

**What it does**
- Applies country law: Hong Kong has no administrative fines; Singapore fines up to 10% of local turnover; India fines from May 2027; Thailand fines vendors directly; Indonesia caps fines at 2% of revenue.
- Applies deductibles (USD 10k SME, USD 50k mid-market) and per-claim limits.
- Runs 8 scenarios, including **KSHOCK** (Korean-level liability in SG and HK) and regulatory-regime tests (IN_LATE, ID_AGENCY, REGIME_ON).

**Key results (first calibration, register v02)**
| Item | Value |
|---|---|
| Mean net claim | USD 129,451 (median USD 43,502) |
| Annual net loss, independent channel | USD 4.08m mean; USD 12.1m at 1-in-200 |
| KSHOCK | annual loss more than doubles (USD 9.6m) |

**Insight.** For the same breach, the bill is set by the country's law, not by the sophistication of the attack. The liability share was later recalibrated in Stage 7b.

</details>

<details>
<summary><b>Stage 6 · Vendor accumulation</b> (one compromise, many claims)</summary>

<br>

**Purpose.** Add the correlated channel: when an AI-agent vendor is compromised, a share of its clients suffer a breach at the same time.

**What it does**
- Draws a yearly common shock **G ~ Gamma(k = 2)** so that compromises cluster in attack waves (as with Cl0p and ShinyHunters campaigns).
- For each vendor, draws compromises **Poisson(1% × scope multiplier × G)**; each event hits a fraction **H ~ Beta(0.5, 3.5)** of its clients.
- Combines independent and vendor claims per policy and applies the annual aggregate limit.

**Key results (register v02)**
| Item | Value |
|---|---|
| Vendor events | 0.23 a year; 13 policies hit on average, up to 492 |
| Vendor share of expected loss | 6.7% |
| Vendor share of TVaR 99.5% | **68.9%** |
| Portfolio 1-in-200 | USD 15.1m |

**Insight.** Vendor events are almost invisible in the average loss but dominate the catastrophe years. This is the core message of the project.

</details>

<details>
<summary><b>Stage 7 · Validation, sensitivity and R replication</b> (can we trust it?)</summary>

<br>

**What it does**
- Compares model outputs with **32 market benchmarks** (frequency, severity, section mix, liability per record, hit fractions).
- Checks Monte Carlo convergence over 10 batches of 10,000 years: standard error 0.17% on EL and 0.71% on the 1-in-200.
- Runs a **tornado** of 17 parameter groups and six **what-if** tests (W1–W6).
- Re-builds the model independently in **R** with a different random generator: **12 of 12 checks within tolerance**.

**Key findings**
- Records exposed per breach and response cost move the 1-in-200 the most (USD 10.7m–26.0m and 9.3m–20.9m).
- The AI-agent frequency uplift moves it by less than USD 1m: **AI changes the shape of the loss, not its average.**
- Validation flagged a liability share of only 12% against a 20–30% benchmark, which led to the v03 recalibration.

</details>

<details>
<summary><b>Stage 7b · Register v03 re-run</b> (final calibration)</summary>

<br>

**What changed**
- **W6:** claimant participation τ × 3.43, which lifts the liability share from 12% to **26%**, inside the 20–30% benchmark.
- **W1:** `VEN_NU = 1`: mass vendor breaches are always publicly known.

**Final BASE results**
| Metric | v02 | **v03 (final)** |
|---|---|---|
| Expected loss | USD 4.37m | **USD 4.86m** |
| 1-in-200 | USD 15.07m | **USD 17.79m** |
| TVaR 99.5% | USD 21.73m | **USD 26.47m** |
| Vendor share of EL / of TVaR | 6.7% / 68.9% | **7.6% / 74.8%** |
| Section mix A / B / C | 78 / 12 / 10 | **66 / 26 / 8** |

All 24 automated tests pass, and the R replication matches again (1-in-200: R USD 18.07m vs Python USD 17.79m, +1.6%).

</details>

<details>
<summary><b>Stage 8 · Pricing</b> (what each policy should cost)</summary>

<br>

**Formula.** Technical premium = (expected loss + cost of capital × allocated capital) ÷ (1 − expense ratio), with cost of capital 10% and expense ratio 30%.
Portfolio capital = 1-in-200 − EL = **USD 12.9m**, allocated to 20 rating cells (country × segment × AI use) by their share of the worst 0.5% of years (co-TVaR).

**Key results**
| Item | Value |
|---|---|
| Total technical premium | USD 8.78m (USD 878 per policy) |
| Implied loss ratio / combined ratio | 55.3% / 85.3% |
| AI-agent users | 22% of policies, 39% of EL, **93% of capital** |
| SME premium, non-user vs AI user | USD 175 vs USD 755 (**4.3×**) |
| Mid-market premium, non-user vs AI user | USD 3,003 vs USD 6,994 (2.3×) |

**Insight.** A flat market rate under-prices AI-agent users: for a Singapore SME user, the model premium for this single peril is 135% of a typical full cyber premium. The Excel workbook matches Python on 9 of 9 checks.

</details>

<details>
<summary><b>Stage 9 · Reserving</b> (holding enough for slow claims)</summary>

<br>

**What it does**
- Uses payment patterns by section: response is paid fast (55% in year 1), while liability (15%) and fines (20%) take four to six years; vendor claims are reported later still.
- Tests three methods 12 months after the accident year across 100,000 simulated years: chain ladder, Bornhuetter-Ferguson (BF), and BF plus a dedicated reserve for each public vendor event.

**Key results**
| Item | Value |
|---|---|
| Paid at 12 months | 42.9% of ultimate |
| Expected reserve | USD 2.77m (57% of EL), of which 55% IBNR |
| 1-in-200 reserve | USD 11.5m |
| Error in the worst 1% vendor years | BF **−48%** · BF + per-event reserve **−8%** |

**Insight.** BF is the standard method for a new line, but its prior cannot see a vendor event. Because vendor compromises are public, the actuary can reserve each one immediately (affected clients × average vendor claim).

</details>

<details>
<summary><b>Stage 10 · Reinsurance and capital</b> (which structure creates value?)</summary>

<br>

**Value test.** Value to cedant = cost of capital × capital released − (reinsurance premium − expected recovery). The reinsurer prices each layer on diversified capital (factor d = 0.5).
One event = **one compromise of one AI-agent vendor**.

| Structure | Capital released | Value to cedant | Reinsurer return |
|---|---|---|---|
| Quota share 40%, 30% commission | 40% | 0.00 | 20% |
| Per-vendor-event XoL USD 15m xs 2m | 26% | −0.21m (positive if d < 0.30) | 10% |
| Aggregate stop-loss 1×–2× premium | 66% | +0.36m | 10% |
| XoL + stop-loss | 67% | +0.01m | 15% |

**Insight.** The stop-loss looks best but absorbs systemic and parameter risk (reinsurer loss ratio 359% under KSHOCK vs 71% for the XoL). Recommended: a quota share while data are thin, a per-vendor-event XoL as the core cover with a diversified reinsurer, and capital-market capacity above USD 17m. The Excel workbook matches Python on 17 of 17 checks.

</details>

<details>
<summary><b>Stage 11 · Underwriting and portfolio management</b> (cutting the tail at source)</summary>

<br>

**Risk appetite (illustrative).** 1-in-200 loss ≤ 2× gross premium, and largest vendor event ≤ 1× gross premium. Without action the portfolio breaches both.

| Action | 1-in-200 | Largest vendor event |
|---|---|---|
| U1 · Cap any vendor at 10% of AI clients | −4.6% | −7.4% |
| U2 · Security conditions (least-privilege OAuth, token rotation, admin MFA) | −9.5% | −21.4% |
| U3 · 50% sub-limit on vendor-event claims | −4.0% | −9.7% |
| U4 · Doubled deductible (all policies) | −9.0% | −11.3% |
| **U5 · All four combined** | **−21.1%** | **−41.0%** |

**Insight.** No single action meets both limits; the combination does.

</details>

<details>
<summary><b>Stage 11b · Final underwriting package (register v07)</b></summary>

<br>

**What changed.** The doubled deductible now applies **to AI-agent users only**, so other SMEs keep an attractive product. All reinsurance (RI_*) and underwriting (UW_*) parameters were ratified by the team.

| Item | Value |
|---|---|
| U4 · AI-user deductible only | −6.3% on 1-in-200 |
| **U5 · Combined package** | **−18.5%** on 1-in-200 (1.65× premium) · **−41%** largest event (0.77× premium) |
| Premium impact | −10.7% |
| Risk appetite | **both limits met** |

**Adverse selection check.** With one flat SME rate of USD 296, non-users would pay 69% too much and AI users 61% too little; if non-users left, the loss ratio would rise from 51% to 88%. The Excel workbook matches Python on 19 of 19 checks.

</details>

<details>
<summary><b>Stage 14 / 14b · Report figures</b></summary>

<br>

| Figure | Content |
|---|---|
| F1 | How one compromised AI-agent vendor becomes many claims |
| F2 | Annual loss by return period (independent, vendor, total) |
| F3 | Reserve estimation error by method |
| F4 | Underwriting actions against the risk-appetite limits |
| F5 | One-at-a-time sensitivity of the 1-in-200 loss (tornado) |

</details>

---

## 🧪 Scenarios

| Code | What changes |
|---|---|
| `BASE` | Central assumptions (register v07) |
| `LOW` / `HIGH` | All parameters at their low / high values |
| `KSHOCK` | Korean-level liability and compensation in Hong Kong and Singapore |
| `IN_LATE` | India enforces no fines in 2027 |
| `ID_AGENCY` | Indonesia's data-protection agency becomes active |
| `REGIME_ON` | Higher fine probabilities in India and Indonesia |
| `BASE_WALT` | Country mix weighted by premium instead of policy count |

Results for every scenario: [Technical appendix, section F](TECHNICAL_APPENDIX.md#f-results-by-scenario). Country and vendor breakdowns: [section G](TECHNICAL_APPENDIX.md#g-results-by-country-and-by-vendor).

---

## 🔁 Reproducibility

- **Seed 2026**, 100,000 simulated years; every number in the code is read from the assumption register (no hard-coded values).
- **186 documented assumptions**, each labelled as data or judgment, with low / base / high values ([parameter tables](TECHNICAL_APPENDIX.md#d-frequency-severity-vendor-and-decision-parameters), [governance](TECHNICAL_APPENDIX.md#k-assumption-governance-and-limitations), [55 sources](TECHNICAL_APPENDIX.md#l-full-source-list)).
- **Automated tests** at every stage, plus an **independent replication in R** ([validation](TECHNICAL_APPENDIX.md#i-validation-convergence-and-sensitivity), [R replication](TECHNICAL_APPENDIX.md#j-independent-replication-in-r)).
- The notebooks run in Google Colab with the project folder `ARECA2026_AIAgentAPAC` (model code and assumption register) in Google Drive.

## ⚠️ Limitations

1. The portfolio is illustrative, not an insurer's actual book.
2. Only privacy breaches through AI-agent integrations are modelled; ransomware, business interruption and physical damage are excluded.
3. Most parameters are judgment anchored to proxies, and most severity benchmarks come from the US.
4. Payment patterns are fixed, so reserve variability is understated.
5. Underwriting actions are modelled mechanically; behavioural effects are not.
6. The browser simulator is a simplified version; report figures come from the main model only.

Full list: [Technical appendix, section K](TECHNICAL_APPENDIX.md#k-assumption-governance-and-limitations).

---

## 🐸🐸🐸 Trio Zuma Team

| Member | University| Email |
|---|---|---|
| **Salsabila Siahaan** | Universitas Indonesia | salsabilasiahaan.productive07@gmail.com |
| **Callista Remasya Hendy** | Universitas Indonesia | callistaremasya@gmail.com |
| **Dominique Samantha Suniadji** | Universitas Indonesia | domonique.samantha@ui.ac.id |

<div align="center">

<sub>Prepared for the Peak Re Sponsored ARECA Case Competition 2026 (Casualty Actuarial Society · Asia Region Casualty Actuaries).</sub>

</div>
