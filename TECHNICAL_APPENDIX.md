<div align="center">

# 📘 PRISM Technical Appendix

Team **Trio Zuma** · Universitas Sebelas Maret<br>
Peak Re Sponsored ARECA Case Competition 2026 · Round 1 · Supplement to the report, December 2026

[![Back to README](https://img.shields.io/badge/←_Back_to-README-24292f?style=for-the-badge&logo=github)](README.md)
[![Interactive simulator](https://img.shields.io/badge/▶_Interactive_Simulator-Open_live_demo-2ea44f?style=for-the-badge&logo=netlify&logoColor=white)](https://glowing-naiad-4cd1ad.netlify.app)

</div>

---

## Contents

| | Section | | Section |
|---|---|---|---|
| A | [Model structure and formulas](#a-model-structure-and-formulas) | G | [Results by country and by vendor](#g-results-by-country-and-by-vendor) |
| B | [Portfolio and policy terms](#b-portfolio-and-policy-terms) | H | [Pricing, reserving, reinsurance and underwriting detail](#h-pricing-reserving-reinsurance-and-underwriting-detail) |
| C | [Country legal parameters](#c-country-legal-parameters) | I | [Validation, convergence and sensitivity](#i-validation-convergence-and-sensitivity) |
| D | [Frequency, severity, vendor and decision parameters](#d-frequency-severity-vendor-and-decision-parameters) | J | [Independent replication in R](#j-independent-replication-in-r) |
| E | [Vendor event catalogue](#e-vendor-event-catalogue) | K | [Assumption governance and limitations](#k-assumption-governance-and-limitations) |
| F | [Results by scenario](#f-results-by-scenario) | L | [Full source list](#l-full-source-list) |

---

## Purpose and scope

This appendix holds the formulas, parameters, scenario results and validation evidence behind the 8-page Round 1 report *PRISM: Pricing, Reinsurance Structuring and Integrated Stochastic Modeling of Vendor-Correlated AI-Agent Liability in Asia-Pacific* (Team Trio Zuma, Universitas Sebelas Maret). It adds no new conclusions; every figure comes from the model outputs and the assumption register v07.

All results use 100,000 simulated years with random seed 2026, after policy deductibles and limits and before reinsurance, unless stated otherwise. Amounts are in US dollars.

| Material | Where |
| --- | --- |
| Round 1 report (8 pages) | [`ARECA2026_PRISM_report.pdf`](ARECA2026_PRISM_report.pdf) |
| Notebooks with code and saved outputs, Stages 3 to 14b | This repository; see the [notebook table](README.md#notebooks) |
| Interactive simulator (simplified model, runs in a browser) | [glowing-naiad-4cd1ad.netlify.app](https://glowing-naiad-4cd1ad.netlify.app) |
| Assumption register v07, Excel workbooks, R scripts | Kept by the team; the values they hold are reproduced in sections B to E, H and J |

## A. Model structure and formulas

The model simulates two claim channels for each year and adds them per policy: independent breaches at single insureds, and vendor events in which one compromised AI-agent vendor exposes many of its clients at once.

1. **Exposure.** 10,000 policies with country, segment, lognormal revenue, an AI-agent flag (Bernoulli with country adoption rate a\_c; mid-market rate = 1.5 × a\_c) and, for AI-agent users, one of 20 vendors drawn with Zipf shares (s = 1).
2. **Independent frequency.** Claims per policy follow a Poisson law with rate λ\_i; accident dates are uniform over the 2027 policy year.
3. **Severity.** Each claim is built from three policy sections (A response, B liability, C regulatory), then the deductible and per-claim limit are applied.
4. **Vendor channel.** Vendor compromises, hit clients and their claims are simulated with a common shock that creates attack waves.
5. **Aggregation.** Independent and vendor claims are summed per policy-year; if the sum exceeds the annual aggregate limit, all claims of that policy-year are scaled down pro rata.
6. **Risk measures.** Expected loss (EL), VaR 99.5% (the 1-in-200 annual loss) and TVaR 99.5% (the mean of years at or above VaR 99.5%) of the annual portfolio loss.

**Independent claim rate** for policy i:

```math
\lambda_i = \lambda_{0,s} \, r_c \, (1 - s_v) \, \left[ 1 + a_i (m_{AI} - 1) \right] \cdot \text{trend} \cdot \text{IBNR}
```

The factor (1 − s\_v) = 0.85 removes the supply-chain share already in historical claim counts, so vendor-driven breaches are not counted twice. a\_i = 1 for an AI-agent user.

**Severity of one claim.** N records exposed is lognormal (median by segment, σ = 2.0); F\_A, the fixed response cost, is lognormal with mean by segment and σ = 1.0; ν, π, q and p\_fine are the probabilities that the breach is publicly known, that a civil claim follows, that the regulator investigates and that a fine is imposed.

```math
A = k_c \left( F_A + u \, N \, \mathbf{1}_{\nu} \right), \qquad B = \mathbf{1}_{\nu}\mathbf{1}_{\pi} \left( \tau_c \, c_c \, N + D_B \right), \qquad C = \mathbf{1}_{q} D_C + \mathbf{1}_{\nu}\mathbf{1}_{p_{fine}} \min(F, f_c) \, I_c
```

```math
X_{net} = \min\left( \max(A + B + C - d, \, 0), \, L \right)
```

Here k\_c scales response cost by country, u is the cost per record, τ\_c the claimant participation rate, c\_c the compensation per claimant, D\_B and D\_C defence costs, F the fine (lognormal, σ = 1.0), f\_c the legal cap limited to the 25% section C sub-limit, I\_c the share of fines that is insurable, d the deductible and L the policy limit. Before a country's fine regime starts (India 13 May 2027, Indonesia 16 January 2027) its investigation and fine probabilities use the pre-regime values.

**Vendor channel.** For vendors v = 1…20, events j and hit clients m:

```math
S_{vendor} = \sum_{v=1}^{20} \sum_{j=1}^{K_v} \sum_{m=1}^{M_{v,j}} X_{v,j,m}, \quad G \sim \text{Gamma}(k, 1/k), \quad K_v \mid G \sim \text{Poisson}(\mu_v G), \quad M_{v,j} \mid H_{v,j} \sim \text{Bin}(n_v, H_{v,j}), \quad H_{v,j} \sim \text{Beta}(\alpha, \beta)
```

The common shock G has mean 1 and shape k = 2. The compromise rate μ\_v is 1% a year, times 1.5 for the 30% of vendors with broad data scopes. n\_v is the vendor's number of insured clients and H the hit fraction (Beta(0.5, 3.5), mean 12.5%). Vendor claims use the same severity, with ν = 1 (a mass vendor breach is always public). All hit clients of one event share the same H, which is what correlates their losses.

**Capital allocation** (used in pricing): portfolio capital K = VaR 99.5% − EL is shared among rating cells by each cell's co-TVaR contribution.

```math
K_i = K \, \frac{c_i^{+}}{\sum_j c_j^{+}}, \qquad c_i = \mathbb{E}\left[ L_i \mid L \ge \text{VaR}_{0.995}(L) \right] - \mathbb{E}[L_i]
```

Cells with a negative Euler share receive zero capital, and the shares are renormalised.

<sub>[↑ Contents](#contents) · [← README](README.md)</sub>

## B. Portfolio and policy terms

The illustrative portfolio has 10,000 standalone privacy policies, 85% SME and 15% mid-market, of which 2,214 (22.1%) belong to AI-agent users.

| Country | SME policies | Mid-market policies | AI-agent users (SME / mid) | Realised AI-agent rate (SME / mid) |
| --- | --- | --- | --- | --- |
| Singapore | 2,125 | 375 | 574 / 150 | 27.0% / 40.0% |
| Hong Kong | 2,125 | 375 | 503 / 136 | 23.7% / 36.3% |
| India | 1,700 | 300 | 351 / 77 | 20.6% / 25.7% |
| Thailand | 1,275 | 225 | 174 / 38 | 13.6% / 16.9% |
| Indonesia | 1,275 | 225 | 171 / 40 | 13.4% / 17.8% |
| **Total** | **8,500** | **1,500** | **2,214** | **22.1%** |

Revenue is lognormal with median USD 2m for SMEs (truncated below USD 10m) and USD 50m for mid-market firms (truncated to USD 10–500m); it is used only for turnover-based fine caps.

| Policy term | SME | Mid-market |
| --- | --- | --- |
| Annual aggregate limit (sections A + B + C) | USD 1,000,000 | USD 5,000,000 |
| Deductible per claim | USD 10,000 | USD 50,000 |
| Section C fines sub-limit (25% of limit) | USD 250,000 | USD 1,250,000 |
| Deductible for AI-agent users after underwriting action U4 | USD 20,000 | USD 100,000 |

Covered: response costs (A), privacy liability including defence within the limit (B), and regulatory defence and fines where insurable by law (C). Excluded: criminal fines, intentional acts, business interruption, ransomware extortion, funds-transfer fraud and purely contractual liability.

**Vendor market.** Twenty anonymised vendors (V01–V20) serve the AI-agent users with Zipf shares (s = 1). The largest, V01, has 27.8% of users (643 clients); the top three have 51.0%; the Herfindahl index is 1,233. Six vendors have broad data scopes and a 1.5× compromise rate.

<sub>[↑ Contents](#contents) · [← README](README.md)</sub>

## C. Country legal parameters

Country law sets most of the difference in severity: the same breach is almost fine-free in Hong Kong, fined often but modestly in Singapore, and fined only after the regime starts in India and Indonesia. Korea is not in the portfolio; its values are the upper-tail anchor and the source of the KSHOCK stress.

**Regulatory fines (section C).** Base values; low–high range in brackets where it differs.

| Country | Maximum administrative fine | Fine probability if notifiable | Median fine if fined, SME / mid (USD) | Fine insurable (I\_c) | Regulator investigation probability | Regime start |
| --- | --- | --- | --- | --- | --- | --- |
| Singapore | 10% of SG turnover if above S\$10m, else S\$1m (USD 0.78m) | 45% (30–60%) | 13,600 / 60,000 | 1 (0–1) | 60% (40–80%) | in force |
| Hong Kong | none; criminal sanctions only | 0% (0–30% if PDPO reform) | 0 / 0 | not relevant | 20% (10–35%) | no administrative fines |
| India | INR 250 crore per breach (USD 26.9m) | 0% before start; 10% after (2–30%) | 30,000 / 150,000 | 1 (0–1) | 0% before; 15% after (5–30%) | 13 May 2027 |
| Thailand | THB 5m per violation (USD 0.15m) | 10% (5–15%) | 15,000 / 60,000 | 0.5 (0–1) | 20% (10–35%) | in force |
| Indonesia | 2% of related annual revenue | 5% (1–10%) | 30,000 / 150,000 | 0.5 (0–1) | 10% (5–20%) | 16 January 2027 (PP 33/2026) |
| Korea (anchor) | 3% of total revenue; up to 10% for serious or repeated breaches | 70% (60–80%) | 1% of revenue (0.5–2%) | 0 (0–0.2) | 90% (70–98%) | in force |

Fines are lognormal around the median (σ = 1.0) and capped at the lower of the legal maximum and the section C sub-limit. For vendor events the fine probability can be raised by a mass-event multiplier (base 1.0, high 1.5).

**Liability and response cost (sections A and B).**

| Country | Breach publicly known (ν) | Civil or collective claim (π) | Claimant participation (τ) | Compensation per claimant (USD) | Response cost scale (k\_c) | Frequency relativity (r\_c) |
| --- | --- | --- | --- | --- | --- | --- |
| Singapore | 0.90 (0.80–1.00) | 0.10 (0.05–0.15) | 0.343 (0.10–0.60) | 20 (0–40) | 1.10 | 1.00 |
| Hong Kong | 0.60 (0.40–0.80) | 0.05 (0.02–0.10) | 0.343 (0.10–0.60) | 5 (0–20) | 1.10 | 1.00 |
| India | 0.80 (0.60–0.95) | 0.07 (0.05–0.10) | 0.343 (0.10–0.60) | 2 (0–10) | 0.68 | 1.28 |
| Thailand | 0.80 (0.60–0.90) | 0.15 (0.10–0.20) | 0.343 (0.10–0.60) | 30 (10–100) | 0.80 | 0.96 |
| Indonesia | 0.70 (0.50–0.90) | 0.20 (0.15–0.30) | 0.343 (0.10–0.60) | 20 (5–50) | 0.70 | 0.88 |
| Korea (anchor) | 0.95 (0.90–1.00) | 0.65 (0.50–0.80) | 0.30 (0.10–0.60) | 78 (39–78) = KRW 100,000 | 0.74 | 1.00 |

The participation rate τ = 0.343 is the v03 calibration that brings section B to 25–26% of gross loss, inside the 20–30% benchmark. India's response-cost scale (0.68) and Korea's (0.74) are IBM breach-cost ratios to the ASEAN average; the frequency relativities for India, Thailand and Indonesia come from the number of threat types per respondent in the Peak Re SME survey. **KSHOCK** applies Korea's π, τ and compensation to Hong Kong and Singapore.

<sub>[↑ Contents](#contents) · [← README](README.md)</sub>

## D. Frequency, severity, vendor and decision parameters

Most parameters are judgment (J) anchored to published proxies; a few are data (D) taken directly from a source. Each is tested at its low and high value in the sensitivity analysis (section I).

**Exposure and frequency**

| Parameter | Low | Base | High | Label | Basis |
| --- | --- | --- | --- | --- | --- |
| AI-agent adoption, SME (SG / HK / IN / TH / ID) | 18 / 15 / 12 / 8 / 8% | 28 / 24 / 20 / 14 / 13% | 40 / 35 / 30 / 22 / 22% | J | AI use by Singapore SMEs × share at advanced stage, grown to 2027, scaled by country |
| Mid-market adoption multiplier | 1.3× | 1.5× | 1.7× | J | Larger firms adopt earlier |
| Base privacy-claim frequency, SME | 0.10% | 0.20% | 0.50% | J | ANZ 0.29% and US 1.39% all-peril SME rates × privacy share 0.4 |
| Base privacy-claim frequency, mid-market | 0.40% | 0.70% | 1.50% | J | ANZ 1.34% and US 5.22% × 0.4 |
| Supply-chain share of historical claims (s\_v) | 10% | 15% | 20% | D | Supply-chain compromise share of breaches, IBM India |
| Frequency multiplier for AI-agent users (m\_AI) | 1.1 | 1.3 | 1.5 | J | No AI claim data yet |
| Frequency trend 2025→2027 | 1.00 | 1.06 | 1.15 | J | Coalition +3% a year |
| IBNR multiplier on latest claim counts | 1.00 | 1.15 | 1.30 | J | Reporting lag in latest-year counts |

**Severity**

| Parameter | Low | Base | High | Label | Basis |
| --- | --- | --- | --- | --- | --- |
| Median records exposed, SME / mid (lognormal σ = 2.0) | 1,000 / 10,000 | 3,000 / 30,000 | 10,000 / 100,000 | J | IBM India 39,500 records per breach for large firms |
| Mean fixed response cost, SME / mid (USD) | 25,000 / 80,000 | 40,000 / 120,000 | 60,000 / 200,000 | J | NetDiligence crisis services for nano firms USD 88,000 (US) |
| Response cost per record (USD) | 0.3 | 1.0 | 1.5 | J | Notification and monitoring about USD 1.2 per person (US) |
| Liability defence, SME / mid (USD) | 30,000 / 100,000 | 50,000 / 150,000 | 80,000 / 250,000 | J | Defence costs 15–30% of liability loss |
| Regulatory defence, SME / mid (USD) | 10,000 / 30,000 | 20,000 / 60,000 | 40,000 / 100,000 | J | Assumption |

**Vendor channel** (LOW means lower losses, so the vendor count runs from 40 to 10)

| Parameter | Low | Base | High | Label | Basis |
| --- | --- | --- | --- | --- | --- |
| Number of AI-agent vendors | 40 | 20 | 10 | J | "A handful of vendors" premise |
| Zipf exponent of vendor shares | 0.8 | 1.0 | 1.2 | J | Base gives top-1 27.8%, top-3 51% |
| Compromise rate per vendor-year (μ) | 0.5% | 1.0% | 2.0% | J | 3–4 OAuth or AI supply-chain events a year across hundreds to thousands of vendors |
| Multiplier for broad-scope vendors | 1.0 | 1.5 | 2.0 | J | Context.ai and Klue patterns |
| Share of vendors with broad scopes | 20% | 30% | 50% | J | Assumption |
| Common-shock shape k (lower = more clustered) | 5 | 2 | 1 | J | Cl0p: 5 campaigns in about 5 years; ShinyHunters: 3 waves in about 10 months |
| Hit fraction H \~ Beta(α, β), mean | (0.3, 4.5), 6.2% | (0.5, 3.5), 12.5% | (0.8, 2.4), 25% | J | Observed hit shares 0.7%–33% |
| Probability a vendor-event claim is public (ν) | 1 | 1 | 1 | J | Mass vendor compromises are announced |

**Pricing, reinsurance and underwriting decisions** (ratified by the team, register v07)

| Parameter | Low | Base | High |
| --- | --- | --- | --- |
| Expense ratio | 25% | 30% | 35% |
| Cost of capital | 8% | 10% | 12% |
| Target loss ratio | 60% | 55% | 50% |
| Quota share cession / ceding commission | 20% / 25% | 40% / 30% | 60% / 35% |
| Per-vendor-event XoL retention / limit (USD m), one free reinstatement | 1 / 10 | 2 / 15 | 3 / 20 |
| Stop-loss attachment / limit (× gross premium) | 0.8 / 1 | 1.0 / 1 | 1.2 / 1 |
| Reinsurer capital factor d / cost of capital / brokerage | 0.3 / 8% / 5% | 0.5 / 10% / 10% | 0.7 / 12% / 15% |
| Vendor cap (share of AI-agent clients per vendor) | 5% | 10% | 15% |
| Reduction in hit fraction from security conditions | 15% | 30% | 50% |
| Vendor-event sub-limit (share of policy limit) | 25% | 50% | 75% |
| Deductible multiplier for AI-agent users | 1.5× | 2× | 3× |
| Risk appetite: 1-in-200 / largest vendor event (× gross premium) | 1.5 / 0.75 | 2.0 / 1.0 | 2.5 / 1.5 |

<sub>[↑ Contents](#contents) · [← README](README.md)</sub>

## E. Vendor event catalogue

Twelve "one vendor, many victims" events from 2020 to 2026 anchor the vendor compromise rate μ and the hit fraction H. Large events rose from about 1–2 a year in 2020–2022 to about 4–7 a year in 2023–2026, and theft of SaaS and AI integration tokens appeared as a new vector from August 2025.

| Disclosed | Event | Vector | Downstream organisations affected | Hit share H (affected ÷ customers) | Use in the model |
| --- | --- | --- | --- | --- | --- |
| Oct 2026 | ConnectWise / ARTEX | Application credentials and a multi-agent AI framework used as attack tool | Attempts on more than 2,250 tenants; most unsuccessful | low | Separates attempts from successful compromises |
| Jun 2026 | Klue | Dormant integration credentials → OAuth tokens | 195 organisations | not known | Stale credentials as an underwriting factor |
| Apr 2026 | Context.ai → Vercel | Infostealer → OAuth token of an AI-agent platform with an "Allow All" scope | Vercel and some of its customers | not known | Broad scope as a multiplier on μ |
| Mar 2026 | LiteLLM / Trivy | Poisoned AI-gateway package | about 1,000+ environments (not verified) | not known | AI software supply chain |
| Nov 2025 | Gainsight | Third-party OAuth tokens | more than 200 Salesforce instances | not known | Repeat actor cluster |
| Aug 2025 | Salesloft Drift | OAuth tokens stolen from a chatbot integration, used to query customers' Salesforce data (8–18 Aug) | more than 700 organisations | about 0.14 (denominator not verified) | Anchor case for the risk; litigation against platform, vendor and data controllers |
| Jun 2025 | Asana MCP | Logic flaw in an AI connector (not an attack) | about 1,000 customers | about 0.007 | Non-malicious, low-severity class |
| Apr–Jun 2024 | Snowflake | Credential stuffing on accounts without MFA | about 165 organisations | about 0.017 (denominator not verified) | Identity controls as an underwriting factor |
| May 2023 | MOVEit | Zero-day in file-transfer software (Cl0p) | 2,773 organisations, 95.8m individuals; PCS cyber catastrophe | not computable | Tail of affected counts; settlements per person; subrogation against the vendor |
| Mar 2022 | Okta via contractor | Support contractor's laptop | about 2.5% of customers | about 0.025 | Hit share with an official denominator |
| Jul 2021 | Kaseya VSA | Zero-day in remote-management software | about 60 managed service providers → up to 1,500 businesses | low; fan-out about 25× | Fourth-party effects |
| Dec 2020–Feb 2021 | Accellion FTA | Zero-day in file-transfer appliance | fewer than 100 of about 300 customers; fewer than 25 with significant theft | ≤ 0.33; significant ≤ 0.08 | Hit share with an official denominator |

Four patterns from the catalogue set the vendor parameters:

- **Affected organisations per event are heavy-tailed:** median about 200, range 50 to 2,773.
- **AI and integration vectors are new and rising:** none before 2025, 2–3 events in 2025 and about 2–4 in 2026; the trend is real but the count is small.
- **Asia-Pacific victims are a small share of global events:** MOVEit victims were about 92% in the US and Canada, so 3–10% of a global event's victims is a reasonable APAC share.
- **Per-person settlements outside Korea are small:** MOVEit settlements for downstream data controllers were about USD 8–13 per individual, which caps the compensation assumptions for non-Korean markets.

No catastrophe modeller has published a loss scenario specific to OAuth-integration or AI-agent accumulation, so this calibration is original and not externally validated. Vendors are anonymised as V01–V20 to avoid implying anything about real companies.

<sub>[↑ Contents](#contents) · [← README](README.md)</sub>

## F. Results by scenario

In every scenario the vendor channel is a small share of expected loss but the dominant share of the tail; Korean-level liability (KSHOCK) more than doubles both EL and the 1-in-200, while the 2027 regulatory-regime scenarios move results by less than 2%.

| Scenario | What changes | EL (USD m) | 1-in-100 (USD m) | 1-in-200 (USD m) | TVaR 99.5% (USD m) | Vendor share of EL | Vendor share of TVaR 99.5% | Largest vendor event, 1-in-200 (USD m) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BASE | Central assumptions | 4.86 | 14.80 | 17.79 | 26.47 | 7.6% | 74.8% | 11.40 |
| LOW | All parameters at low | 0.36 | 1.41 | 1.77 | 2.58 | 2.9% | 11.7% | 0.44 |
| HIGH | All parameters at high | 74.76 | 319.45 | 426.06 | 570.43 | 19.8% | 89.6% | 338.69 |
| KSHOCK | Korean liability in HK and SG | 10.84 | 31.92 | 41.43 | 65.83 | 8.8% | 82.3% | 28.79 |
| IN\_LATE | India enforces no fines in 2027 | 4.78 | 14.67 | 17.65 | 26.21 | 7.6% | 74.6% | 11.29 |
| ID\_AGENCY | Indonesia's agency active | 4.89 | 14.88 | 17.86 | 26.60 | 7.6% | 74.9% | 11.46 |
| REGIME\_ON | Higher fine probabilities in IN and ID | 4.96 | 14.97 | 18.07 | 26.84 | 7.6% | 75.0% | 11.58 |
| BASE\_WALT | Countries weighted by premium (SG 37%) | 5.26 | 15.94 | 19.95 | 30.03 | 8.1% | 78.6% | 13.57 |

BASE in more detail: 31.5 independent claims and 3.0 vendor claims a year; 0.23 vendor events a year, hitting 13 policies on average and at most 492. The 1-in-200 is 3.66× EL for the whole portfolio against 3.04× for independent claims alone (USD 13.63m). The largest simulated annual vendor loss is USD 65.4m. HIGH moves every parameter to its adverse value at once and is shown as an outer bound only; the one-at-a-time sensitivity in section I is the better guide to uncertainty.

<sub>[↑ Contents](#contents) · [← README](README.md)</sub>

## G. Results by country and by vendor

Singapore carries 37% of portfolio EL with 25% of policies, because fines are frequent and liability claims more likely; in Thailand and Indonesia liability is 41–45% of the loss, while Hong Kong's loss is almost all response cost.

| Country | Policies | EL (USD m) | Pure premium per policy (USD) | Vendor share of EL | Section mix A / B / C |
| --- | --- | --- | --- | --- | --- |
| Singapore | 2,500 | 1.81 | 725 | 8.6% | 66 / 18 / 17% |
| Hong Kong | 2,500 | 1.04 | 416 | 9.7% | 91 / 5 / 4% |
| India | 2,000 | 0.74 | 369 | 5.7% | 83 / 8 / 9% |
| Thailand | 1,500 | 0.71 | 472 | 5.1% | 55 / 41 / 4% |
| Indonesia | 1,500 | 0.56 | 372 | 6.3% | 52 / 45 / 3% |
| **Portfolio** | **10,000** | **4.86** | **486** | **7.6%** | **66 / 26 / 8% (gross)** |

Country section mixes are of net loss; the portfolio mix is of gross loss.

**By vendor (BASE, 100,000 years).** The largest vendor drives the tail: V01 alone accounts for a quarter of vendor-channel EL, and its worst event costs USD 65.4m.

| Vendor | Market share | Insured clients | Broad scope | Events in 100,000 years | Mean / maximum policies hit | Vendor EL (USD a year) | Largest event (USD m) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| V01 | 27.8% | 643 | no | 959 | 77 / 492 | 92,143 | 65.4 |
| V02 | 13.9% | 279 | no | 989 | 35 / 241 | 40,393 | 32.1 |
| V03 | 9.3% | 201 | no | 1,025 | 26 / 170 | 32,010 | 24.0 |
| V04 | 7.0% | 150 | yes | 1,506 | 19 / 130 | 32,974 | 21.5 |
| V05 | 5.6% | 126 | yes | 1,501 | 16 / 111 | 32,051 | 20.2 |
| V06 | 4.6% | 110 | no | 1,003 | 14 / 87 | 20,046 | 17.8 |
| V07–V20 (14 vendors) | 31.9% | 705 | 4 of 14 | 16,158 | 4–11 / 26–86 | 119,391 | 6.8–13.3 |

Across all 23,141 simulated vendor events, the median event costs USD 0.37m, the 99th percentile USD 17.3m and the largest USD 65.4m. About 20% of events exceed USD 2m (the XoL retention) and about 1% exceed USD 17m (the top of the XoL layer).

<sub>[↑ Contents](#contents) · [← README](README.md)</sub>

## H. Pricing, reserving, reinsurance and underwriting detail

### H1. Technical premium by rating cell

AI-agent cells carry almost all the capital, so their implied loss ratio is 32–52% against 66–70% for non-user cells. Premium = (EL + 10% × allocated capital) ÷ 0.70; the 20 cells sum to USD 8,784,099.

| Country | Segment | Policies (non-AI / AI) | EL per policy, USD (non-AI / AI) | Capital share (non-AI / AI) | Premium per policy, USD (non-AI / AI) | Implied loss ratio (non-AI / AI) |
| --- | --- | --- | --- | --- | --- | --- |
| Singapore | SME | 1,551 / 574 | 180 / 354 | 0.1% / 16.8% | 258 / 1,048 | 70% / 34% |
| Singapore | Mid | 225 / 150 | 2,956 / 4,439 | 2.2% / 25.1% | 4,404 / 9,434 | 67% / 47% |
| Hong Kong | SME | 1,622 / 503 | 111 / 230 | 0.0% / 9.4% | 159 / 675 | 70% / 34% |
| Hong Kong | Mid | 239 / 136 | 1,647 / 2,569 | 0.8% / 13.9% | 2,418 / 5,558 | 68% / 46% |
| India | SME | 1,349 / 351 | 97 / 182 | 0.0% / 4.0% | 138 / 470 | 70% / 39% |
| India | Mid | 223 / 77 | 1,614 / 2,379 | 0.5% / 5.0% | 2,345 / 4,603 | 69% / 52% |
| Thailand | SME | 1,101 / 174 | 120 / 250 | 0.1% / 3.3% | 173 / 712 | 69% / 35% |
| Thailand | Mid | 187 / 38 | 2,176 / 3,297 | 1.7% / 6.0% | 3,281 / 7,627 | 66% / 43% |
| Indonesia | SME | 1,104 / 171 | 92 / 207 | 0.0% / 3.2% | 132 / 641 | 70% / 32% |
| Indonesia | Mid | 185 / 40 | 1,686 / 2,725 | 1.6% / 6.1% | 2,569 / 6,725 | 66% / 41% |

Portfolio: EL USD 4.86m, capital USD 12.93m (1-in-200 − EL), capital charge USD 1.29m, expenses USD 2.64m, premium USD 8.78m (USD 878 per policy), implied loss ratio 55.3%, combined ratio 85.3%, return on capital 10%. The target-loss-ratio method gives USD 883 per policy. Without diversification the 20 cells' standalone 1-in-200 losses would sum to USD 64.2m. India and Indonesia SME non-user cells have a slightly negative Euler share and receive zero capital. Expense-ratio test: with 35% for SMEs and 25% for mid-market, the SME premium rises 7.7%, the mid-market premium falls 6.7% and the total falls 2.5%.

### H2. Reserving

Only 42.9% of ultimate loss is paid 12 months after the accident year, because liability and fines settle over four to six years and vendor claims are reported later.

| Section and channel | Paid at end of development year 1 | Year 2 | Year 3 | Year 4 | Year 5 | Reported in year 1 |
| --- | --- | --- | --- | --- | --- | --- |
| A Response, independent | 55% | 90% | 100% | 100% | 100% | 75% |
| A Response, vendor | 41% | 81% | 98% | 100% | 100% | 60% |
| B Liability, independent | 15% | 40% | 65% | 87% | 95% (100% in year 6) | 60% |
| B Liability, vendor | 11% | 34% | 59% | 82% | 93% (99% in year 6) | 45% |
| C Regulatory, independent | 20% | 50% | 80% | 95% | 100% | 50% |
| C Regulatory, vendor | 15% | 43% | 73% | 91% | 99% | 35% |

Vendor patterns are shifted one quarter later and their year-1 reporting is 15 points lower, reflecting the months between initial access and disclosure in the Salesloft Drift and Context.ai cases.

| Reserve at 12 months | Mean | 1-in-200 |
| --- | --- | --- |
| Total reserve | USD 2.77m (57% of EL) | USD 11.51m |
| of which case reserve / IBNR | USD 1.24m / USD 1.53m | USD 4.91m / USD 6.99m |
| of which independent / vendor | USD 2.53m / USD 0.25m | USD 8.63m / USD 8.01m |

Mean payment term is 1.45 years and the steady-state reserve is USD 4.61m (0.95 × EL).

**Method test** (ultimate estimated 12 months after the accident year, 100,000 simulated years):

| Method | Mean error, all years | Mean error, worst 0.5% of years | Mean error, 1% of years with the largest vendor losses |
| --- | --- | --- | --- |
| Chain ladder | +3.0% | −18.2% | −17.7% |
| Bornhuetter-Ferguson | +20.6% | −53.3% | −48.4% |
| BF + per-event reserve | +16.9% | −13.3% | −7.6% |

Chain ladder looks better here than in practice because the model uses fixed payment patterns. The per-event reserve is affected clients × the mean vendor claim (USD 122,450); in the first weeks, affected clients = the portfolio's clients of that vendor × 12.5%.

### H3. Reinsurance structures

Gross premium USD 8.78m, gross capital USD 12.93m; the reinsurer prices each layer as (EL + 10% × 0.5 × (VaR 99.5% − EL)) ÷ 0.9.

| Structure | Net EL (USD m) | Net 1-in-200 (USD m) | Net TVaR 99.5% (USD m) | Capital released | Reinsurance premium (USD m) | Expected recovery (USD m) | Value to cedant (USD m) | Reinsurer return on capital |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| S0 No reinsurance | 4.86 | 17.79 | 26.47 | 0% | – | – | 0 | – |
| S1 Quota share 40%, 30% commission | 2.91 | 10.67 | 15.88 | 40% | 2.46 | 1.94 | 0.00 | 20% |
| S2 Per-vendor-event XoL 15m xs 2m, 1 reinstatement | 4.68 | 14.31 | 18.35 | 26% | 0.71 | 0.17 | −0.21 | 10% |
| S3 Aggregate stop-loss 1×–2× premium | 4.63 | 9.01 | 17.69 | 66% | 0.73 | 0.23 | +0.36 | 10% |
| S4 XoL + stop-loss | 4.54 | 8.78 | 8.94 | 67% | 1.18 | 0.32 | +0.01 | 15% |

The XoL is hit in 4.5% of years (about 1 in 22); its rate on line is 2.4% and its loss ratio at the base price 24%. It creates value for the cedant when the reinsurer's capital factor d is below 0.30.

**Stress at BASE prices** (reinsurer loss ratio):

| Scenario | Per-vendor-event XoL | Aggregate stop-loss | Cedant gross loss ratio |
| --- | --- | --- | --- |
| BASE | 24% | 31% | 55% |
| KSHOCK | 71% | 359% | 123% |
| BASE\_WALT | 29% | 40% | 60% |
| HIGH | 445% | 1,211% | 851% |

### H4. Underwriting actions

Risk appetite: 1-in-200 ≤ 2.0 × gross premium and largest vendor event at 1-in-200 ≤ 1.0 × gross premium (base premium USD 8.77m in the underwriting re-run).

| Action | EL | 1-in-200 | TVaR 99.5% | Largest vendor event, 1-in-200 | Vendor share of TVaR | Required premium | 1-in-200 ÷ premium | Largest event ÷ premium |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| U0 No action | USD 4.84m | USD 17.81m | USD 26.53m | USD 11.40m | 74% | – | 2.03 (breach) | 1.30 (breach) |
| U1 Vendor cap 10% | +0.3% | −4.6% | −22.3% | −7.4% | 61% | −1.1% | 1.94 | 1.20 (breach) |
| U2 Security conditions (H −30%) | −2.3% | −9.5% | −12.9% | −21.4% | 64% | −4.4% | 1.84 | 1.02 (breach) |
| U3 Vendor-event sub-limit 50% | −0.6% | −4.0% | −7.2% | −9.7% | 70% | −1.6% | 1.95 | 1.17 (breach) |
| U4 Deductible 2× for AI-agent users | −5.2% | −6.3% | −9.0% | −11.3% | 69% | −5.5% | 1.90 | 1.15 (breach) |
| **U5 All four combined** | **−7.5%** | **−18.5%** | **−36.2%** | **−41.0%** | **33%** | **−10.7%** | **1.65** | **0.77** |

The vendor cap moves the largest vendor's share of AI-agent clients from 29.0% to 10.8% (643 to 239 clients) without changing the number of AI-agent users (2,214).

**Adverse selection test** (one flat SME rate of USD 296 instead of differentiated rates):

| Group | Policies | EL per policy (USD) | Technical premium (USD) | Flat-rate error |
| --- | --- | --- | --- | --- |
| SME non-user | 6,727 | 122 | 175 | overcharged by 69% |
| SME AI-agent user | 1,773 | 260 | 755 | undercharged by 61% |

If the overcharged non-users left, the SME loss ratio would rise from 51% to 88% and the rate would need to rise by 155%.

<sub>[↑ Contents](#contents) · [← README](README.md)</sub>

## I. Validation, convergence and sensitivity

The model passes its frequency, accumulation and convergence checks; three benchmark gaps remain and are explained below. Monte Carlo error is 0.18% on EL and 0.65% on the 1-in-200.

**Benchmark comparison** (the register holds 32 market benchmarks; these 12 model outputs are tested against them):

| Area | Model output | Model | Benchmark | Result | Comment |
| --- | --- | --- | --- | --- | --- |
| Frequency | Privacy claims per policy-year, SME | 0.227% | 0.116%–0.556% | within | Range = ANZ (low) and US (high) all-peril rates × privacy share |
| Frequency | Privacy claims per policy-year, mid-market | 0.815% | 0.536%–2.088% | within | Same basis |
| Severity | Mean gross claim, SME | USD 73,719 | USD 116,000–302,000 | below | US all-peril benchmark; APAC claims are cheaper and only privacy is modelled |
| Severity | Mean gross claim, mid-market | USD 405,915 | USD 142,000–759,000 | within |  |
| Severity | Largest net claim, 1-in-100 | USD 1.79m | up to USD 10.4m | within | Capped by policy limits |
| Composition | Section A share of gross loss | 65.5% | 45–55% | above | Response cost is the largest driver in APAC, where liability is weaker |
| Composition | Section B share of gross loss | 26.4% | 20–30% | within | After the v03 calibration (12% before) |
| Composition | Section C share of gross loss | 8.1% | 5–15% | within |  |
| Composition | Third-party share vs Munich Re global | 26.4% | 38% | for information | Global claims are dominated by the US |
| Liability | τ × c, mean of 5 countries (USD per exposed record, if a claim is filed) | 5.28 | 8–13 | below | MOVEit settlement proxy (US); the APAC assumption stays conservative-low |
| Accumulation | Mean hit fraction E\[H\] | 12.5% | 2.5–33% | within | Okta 2022 (low) and Accellion (high) data points |
| Accumulation | Maximum policies hit in one event | 492 | up to 700 | within | Salesloft Drift: about 700 organisations worldwide |

**Monte Carlo convergence** (10 batches of 10,000 years):

| Measure | Full run (USD m) | Lowest batch | Highest batch | Standard error |
| --- | --- | --- | --- | --- |
| EL | 4.86 | 4.80 | 4.91 | 0.18% |
| 1-in-100 | 14.80 | 14.28 | 15.34 | 0.70% |
| 1-in-200 | 17.79 | 17.40 | 18.58 | 0.65% |
| TVaR 99.5% | 26.47 | 25.09 | 28.26 | 1.18% |

**One-at-a-time sensitivity** (each group at its low and high value, all others at base; 20,000-year runs with common random numbers, base 1-in-200 USD 18.31m and EL USD 4.85m). Report Figure 3 draws the top eight.

| Parameter group | 1-in-200 at low (USD m) | 1-in-200 at high (USD m) | EL at low (USD m) | EL at high (USD m) |
| --- | --- | --- | --- | --- |
| Records exposed N (median) | 12.34 | 30.75 | 3.25 | 8.71 |
| Response cost (F\_A, u) | 12.10 | 24.13 | 2.90 | 6.90 |
| AI-agent adoption a\_c (+ mid multiplier) | 15.33 | 26.09 | 4.52 | 5.36 |
| Civil liability (π, τ, c) | 15.36 | 25.61 | 4.08 | 6.93 |
| Base frequency λ0 (SME, mid) | 15.49 | 25.66 | 2.86 | 10.37 |
| Hit fraction H (α, β) | 15.40 | 25.05 | 4.68 | 5.24 |
| Vendor compromise rate μ (+ scope) | 15.72 | 23.43 | 4.66 | 5.41 |
| Vendor concentration (V, Zipf) | 16.09 | 21.87 | 4.87 | 4.86 |
| Attack waves k | 17.96 | 19.87 | 4.85 | 4.90 |
| Frequency trend + IBNR | 17.28 | 19.02 | 4.04 | 5.86 |
| Breach publicly known ν | 17.40 | 19.08 | 4.24 | 5.39 |
| Defence costs (D\_B, D\_C) | 17.83 | 19.26 | 4.62 | 5.24 |
| Fines and investigation (p\_fine, q) | 17.83 | 18.96 | 4.62 | 5.19 |
| AI-agent frequency uplift m\_AI | 17.36 | 18.28 | 4.59 | 5.09 |
| Fines insurable I\_c | 17.63 | 18.32 | 4.62 | 4.87 |
| Vendor share in historical data s\_v | 18.17 | 17.52 | 5.06 | 4.57 |
| Mass-event fine multiplier | 18.31 | 18.44 | 4.85 | 4.86 |

The AI-agent frequency uplift moves the 1-in-200 by less than USD 1m, while adoption, hit fraction, compromise rate and concentration each move it by USD 6–11m: AI changes the shape of the loss distribution more than its average.

**What-if tests** (same 20,000-year basis):

| Test | EL change | 1-in-200 change | Vendor share of TVaR | Section mix A / B / C |
| --- | --- | --- | --- | --- |
| BASE | – | – | 74% | 66 / 25 / 8% |
| W1 Old model: vendor-event claims use country ν instead of 1 | −1.1% | −7.4% | 67% | 67 / 25 / 8% |
| W2 Fines not insurable (I\_c = 0) | −4.9% | −3.8% | 72% | 69 / 26 / 5% |
| W3 Vendor-event sub-limit 50% of limit | −0.6% | −5.9% | 68% | 66 / 25 / 8% |
| W4 No attack waves (G = 1) | +0.3% | +1.9% | 77% | 67 / 25 / 8% |
| W5 Civil liability at HIGH (π, τ, c) | +42.8% | +39.8% | 76% | 29 / 68 / 4% |
| W6 Calibrate section B to 25% (τ × 0.98) | −0.3% | −0.1% | 74% | 67 / 25 / 8% |

W6 confirms that the v03 calibration already sits at the target: a further adjustment of only 0.98 × τ would be needed.

<sub>[↑ Contents](#contents) · [← README](README.md)</sub>

## J. Independent replication in R

An R version of the model, written from the formulas and the parameter file rather than translated from the Python code, reproduces all 12 comparison measures of the final calibration. It reads the same parameters and the same 10,000-policy portfolio but uses R's own random number generator and 50,000 simulated years.

**Final calibration (register v03 and later), script `replikasi_R.R`:**

| Measure | R | Python | Difference |
| --- | --- | --- | --- |
| Independent claims per year | 31.563 | 31.545 (model expectation) | +0.1% |
| Vendor claims per year | 3.109 | 3.062 (model expectation) | +1.5% |
| Mean section A per claim (USD) | 132,556 | 132,699 | −0.1% |
| Mean section B per claim (USD) | 52,641 | 53,390 | −1.4% |
| Mean section C per claim (USD) | 16,475 | 16,403 | +0.4% |
| Net EL, independent (USD) | 4,495,146 | 4,486,387 | +0.2% |
| Net EL, vendor (USD) | 378,890 | 369,009 | +2.7% |
| Net EL, total (USD) | 4,874,036 | 4,855,395 | +0.4% |
| 1-in-100 total (USD) | 14,947,095 | 14,799,961 | +1.0% |
| 1-in-200 total (USD) | 18,066,692 | 17,790,133 | +1.6% |
| TVaR 99.5% (USD) | 28,737,971 | 26,471,632 | +8.6% |
| Vendor share of TVaR 99.5% | 77.2% | 74.8% | +3.2% |

The R run also gives a gross section mix of 66 / 26 / 8% and a pure premium of USD 487 per policy, against 66 / 26 / 8% and USD 486 in Python. The larger TVaR gap reflects tail averages over only 250 years in a 50,000-year run.

**Earlier full replication (register v02), script `05_r/replicate_model.R`.** This version also compares R's analytic expectations with Python's simulation, with a tolerance set for each measure; all 12 passed:

| Measure | Difference | Tolerance |
| --- | --- | --- |
| Independent claims per year (R analytic vs Python simulated) | +0.12% | 1% |
| Vendor claims per year (R analytic vs Python simulated) | +1.60% | 3% |
| E\[A\] / E\[B\] / E\[C\] per claim | +0.11% / −0.95% / +0.21% | 2% / 5% / 3% |
| EL total / EL vendor | +0.44% / +3.51% | 2% / 10% |
| 1-in-100 / 1-in-200 | +0.39% / +3.19% | 5% / 6% |
| TVaR 99.5% | +8.48% | 10% |
| Vendor share of EL / of TVaR 99.5% | +3.05% / +3.59% | 10% / 10% |

Both scripts run from RStudio with the Source button.

<sub>[↑ Contents](#contents) · [← README](README.md)</sub>

## K. Assumption governance and limitations

All 186 parameters live in one Excel register; no number is typed into the Python or R code, which read the register's exported parameter files. 168 parameters are documented judgment (J) and 18 are data (D) taken directly from a source.

| Parameter block | Count | Content |
| --- | --- | --- |
| LEG | 60 | Fines, fine probabilities, liability, insurability and regime dates by country |
| EXP | 29 | Portfolio size, country weights, revenue, AI-agent adoption |
| SEV | 24 | Records exposed, response and defence costs, investigation probabilities |
| RES | 20 | Payment and reporting patterns |
| FREQ | 12 | Base frequency, country relativities, AI-agent uplift, trend, IBNR |
| RI | 10 | Reinsurance structures and reinsurer pricing |
| VEN | 9 | Vendor count, concentration, compromise rate, hit fraction, clustering |
| POL | 8 | Limits, deductibles, sub-limits |
| UW | 6 | Underwriting actions and risk appetite |
| PRC | 5 | Expense ratio, cost of capital, target loss ratio |
| MC | 3 | Simulated years, seed, policy-year start |

Governance controls in the register:

- Each row holds low, base and high values, a direction (whether higher means more loss), a D or J label, source codes and the basis for the value.
- A Checks sheet blocks export unless country weights sum to 100%, payment patterns are increasing, every row satisfies low ≤ base ≤ high in its direction, proportions lie in \[0, 1\] and parameter IDs are unique.
- A Scenarios sheet maps BASE, LOW, HIGH, KSHOCK, IN\_LATE, ID\_AGENCY and REGIME\_ON to parameter values, so every scenario is a set of register values rather than a code change.
- A Change log records every change since v01 with date, old and new value, reason and decision owner; for example, the v03 calibration of τ and the new parameter ν = 1 for vendor events (3 December 2026), and the ratification of all reinsurance and underwriting parameters (4 December 2026).
- A Verify sheet tracks checks of legal facts against primary sources: the DPDP penalty schedule and start date, Singapore's notification rule, Korea's 2026 PIPA amendment, Thailand's penalty caps, the PP 33/2026 effective date and Hong Kong breach statistics are confirmed.
- Verification status in the register: 74 parameters are marked as checked and 112 are still open; 8 of 18 Verify items are open.

**Limitations**

1. The portfolio is illustrative, not an insurer's book; country weights, segment mix and adoption rates are judgment.
2. Only privacy breaches through AI-agent integrations are modelled; ransomware, business interruption, funds-transfer fraud and physical damage are excluded.
3. There are no published Asian cyber claim frequencies or development triangles; frequency is borrowed from ANZ and US data and most severity benchmarks are from the US.
4. Compensation per claimant, collective-claim probabilities and AI-agent adoption have no country-level data and are expressed as ranges.
5. The vendor calibration rests on twelve events and has not been validated by a commercial catastrophe model.
6. Payment patterns are fixed, so reserve variability is understated and chain ladder looks better than it would in practice.
7. Underwriting actions are modelled mechanically; changes in insured behaviour are not.
8. Exchange rates are taken at 30 November 2026 (INR at 27 November 2026).

<sub>[↑ Contents](#contents) · [← README](README.md)</sub>

## L. Full source list

Codes S01–S55 are the sources cited in the assumption register (column “Source” of the Params sheet); the second table lists the references of the Round 1 report.

**Assumption register sources**

| Code | Source |
| --- | --- |
| S01 | [Baker McKenzie (Jan 2026) Singapore PDPC fines several organizations](https://www.bakermckenzie.com/en/insight/publications/2026/01/singapore-pdpc-fines-several-organizations) |
| S02 | [The Star (26 Nov 2026) Singapore law firm fined S$247,000; PDPA 10% cap](https://www.thestar.com.my/aseanplus/aseanplus-news/2026/11/26/top-singapore-law-firm-fined-s247000-for-data-breach-cybersecurity-staff-brushed-off-warnings) |
| S03 | [AWS/Strand (May 2026) Singapore SME AI adoption research](https://www.aboutamazon.sg/news/aws/singapore-smes-have-adopted-ai-new-aws-research-maps-the-maturity-gap-that-follows) |
| S04 | [Tilleke & Gibbins (Aug 2025) Eight serious fines in Thai data protection cases](https://www.tilleke.com/insights/more-than-a-warning-eight-serious-fines-imposed-in-thai-data-protection-cases/) |
| S05 | [Tilleke & Gibbins (Aug 2024) Landmark fine under Thailand PDPA](https://www.tilleke.com/insights/landmark-fine-imposed-under-thailands-personal-data-protection-act/) |
| S06 | [xpnd.co.id (Oct 2026) UU PDP 27/2022 and PP 33/2026 status](https://xpnd.co.id/regulatory/uu-pdp-27-2022-indonesia/) |
| S07 | [Peak Re Consumer Survey 2025, SME Commercial Cyber section (PDF pp. 42–47)](https://www.peak-re.com/media/djaovx5s/sme-commercial-cyber.pdf) |
| S08 | [Peak Re Knowledge Hub: SME Cyber Risk, protection gaps and insurance opportunity](https://peak-re.com/en/knowledge-hub-insights/sme-cyber-risk-understanding-protection-gaps-and-the-insurance-opportunity/) |
| S09 | [Cyber Insurance News (Oct 2026) Insurability of cyber fines in APAC (Aon / Wotton Kearney)](https://cyberinsurancenews.org/insurability-of-cyber-fines-apac-aon-wotton-kearney/) |
| S10 | [UpperSetup (2026) PDPO Cap 486 in 2026: the reform that never came](https://uppersetup.com/en/blog/pdpo-cap-486-in-2026-the-reform-that-never-came-and) |
| S11 | [The Privacy Labs (Oct 2026) DPDP 13 November 2026: what starts](https://theprivacylabs.com/blogs/dpdp-13-november-2026-what-starts) |
| S12 | [IBM India newsroom (Aug 2026) Cost of a Data Breach India 2026](https://in.newsroom.ibm.com/India-Records-its-Highest-Average-Cost-of-a-Data-Breach-2026) |
| S13 | [CRN Asia (Aug 2026) IBM: ASEAN data breach costs hit record US$4.12m](https://www.crnasia.com/news/2026/cybersecurity/ibm-asean-data-breach-costs-hit-record-us-4) |
| S14 | [Kim & Chang: PIPA amendment (fine cap up to 10%)](https://www.kimchang.com/en/insights/detail.kc?sch_section=4&idx=34177) |
| S15 | [Korea JoongAng Daily (11 Jun 2026) Coupang record fine](https://www.koreajoongangdaily.com/business/coupang-faces-record-high-fine-of-409-million-over-last-years-data-breach/12703730) |
| S16 | [Korea JoongAng Daily (31 Jul 2026) Coupang told to pay KRW 100,000 per person](https://www.koreajoongangdaily.com/business/coupang-told-to-pay-data-breach-damages-in-first-compensation-ruling/12802193) |
| S17 | [Korea Times (Dec 2025) Consumer agency orders SK Telecom to pay per user](https://www.koreatimes.co.kr/amp/business/companies/20251221/consumer-agency-orders-sk-telecom-to-pay-67-per-user-over-data-leak) |
| S18 | [Chubb Cyber Claims Report 2026 (ANZ / US frequency and severity)](https://www.chubb.com/content/dam/chubb-sites/chubb-com/au-en/business/cyber/chubb-cyber-claims-report-2026.pdf) |
| S19 | [NAIC (2026) Report on the cybersecurity insurance market](https://content.naic.org/sites/default/files/2026-report-cybersecurity-insurance-market.pdf) |
| S20 | [NetDiligence Cyber Claims Study 2025](https://risc.nlc.org/wp-content/uploads/2025/09/NetDiligence-Cyber-Claims-Study-2025-Report-.pdf) |
| S21 | [Coalition (Mar 2026) Cyber Claims Report](https://www.coalitioninc.com/blog/cyber-insurance/2026-cyber-claims-report) |
| S22 | [Munich Re (Mar 2026) Cyber insurance: risks and trends 2026](https://www.munichre.com/en/insights/cyber/cyber-insurance-risks-and-trends-2026.html) |
| S23 | [Microsoft Work Trend Index APAC (Apr 2025) agent adoption](https://news.microsoft.com/apac/2025/04/30/apac-emerges-as-global-ai-frontrunner-regions-businesses-lead-worldwide-intelligent-agent-adoption/) |
| S24 | [Swiss Re (Aug 2026) Building a sustainable cyber market in the AI era](https://www.swissre.com/risk-knowledge/advancing-societal-benefits-digitalisation/building-a-sustainable-cyber-market-in-the-AI-era.html) |
| S25 | [Cloud Security Alliance (Jul 2026) ShinyHunters OAuth SaaS abuse research note](https://labs.cloudsecurityalliance.org/research/csa-research-note-shinyhunters-oauth-saas-abuse-20260716-csa/) |
| S26 | [The Hacker News (Aug 2025) Salesloft OAuth breach via Drift AI](https://thehackernews.com/2025/08/salesloft-oauth-breach-via-drift-ai.html) |
| S27 | [Emsisoft: Unpacking the MOVEit breach statistics](https://emsisoft.com/en/blog/44123/unpacking-the-moveit-breach-statistics-and-analysis/) |
| S28 | [Kiteworks / Accellion FTA incident update (Mandiant findings)](https://www.kiteworks.com/company/security-updates/accellion-provides-update-to-fta-security-incident-following-mandiants-preliminary-findings/) |
| S29 | [Okta (2022) Updated statement on LAPSUS$](https://www.okta.com/en-gb/blog/company-and-culture/updated-okta-statement-on-lapsus/) |
| S30 | [Law360: MOVEit downstream settlements (e.g., Nuance USD 8.5m)](https://www.law360.com/cases/651dbd74a3fd2002686bfd25/articles) |
| S31 | [Insurance Journal (26 Feb 2026) 1 in 5 insurance professionals report client AI loss](https://www.insurancejournal.com/news/national/2026/02/26/859658.htm) |
| S32 | [Securiti: Coupang breach PIPC fine analysis (effective rates)](https://securiti.ai/blog/coupang-data-breach-pipc-fine-data-access/) |
| S33 | [Law.com (27 Nov 2026) PDPC fines Rajah & Tann (USD conversion)](https://www.law.com/international-edition/2026/11/27/singapore-pdpc-fines-rajah--tann-192000-over-cybersecurity-protocol-failings/) |
| S34 | [Intelligent Insurer (May 2026) Fewer than 5% of Asia small businesses have cyber insurance](https://www.intelligentinsurer.com/fewer-than-5-of-asia-small-businesses-have-cyber-insurance) |
| S35 | [VERIS Community Database (GitHub)](https://github.com/vz-risk/VCDB) |
| S36 | [American Academy of Actuaries / CAS (May 2025) cyber presentation (cession share)](https://actuary.org/wp-content/uploads/2025/05/casualty-presentation-cas-spring-cyber.pdf) |
| S37 | [Gallagher Re: Are cyber development patterns changing again? (qualitative only)](https://www.ajg.com/gallagherre/news-and-insights/are-cyber-development-patterns-changing-again/) |
| S38 | [Peak Re Annual Report 2025 (GIFT City branch, business mix)](https://peak-re.com/media/5whh2yu5/peak-re-annual-report-2025-en.pdf) |
| S39 | [PIPC Korea – amendment to PIPA, effective 11 Sep 2026 (official notice)](https://pipc.go.kr/eng/user/ltn/new/noticeDetail.do?bbsId=BBSMSTR_000000000001&nttId=3005) |
| S40 | [India MeitY – Digital Personal Data Protection Act 2023 (official PDF)](https://www.meity.gov.in/static/uploads/2024/02/Digital-Personal-Data-Protection-Act-2023.pdf) |
| S41 | [Government of India Gazette – Digital Personal Data Protection Rules 2025 (13 Nov 2025)](https://egazette.gov.in/WriteReadData/2025/267650.pdf) |
| S42 | [Singapore Statutes Online – PDPA ss.26A–26D (breach notification)](https://sso.agc.gov.sg/Act/PDPA2012?ProvIds=pr26A-%2Cpr26B-%2Cpr26C-%2Cpr26D-) |
| S43 | [Singapore Statutes Online – Personal Data Protection Regulations 2021 (prescribed threshold)](https://sso.agc.gov.sg/SL/PDPA2012-S64-2021?DocDate=20241014&WholeDoc=1) |
| S44 | [Singapore Statutes Online – PDPA s.48O (private right of action)](https://sso.agc.gov.sg/Act/PDPA2012?ProvIds=pr48O-) |
| S45 | [Korea Legislation Research Institute – Personal Information Protection Act (English)](https://elaw.klri.re.kr/eng_mobile/subjectViewer.do?hseq=75275&key=korean&pCode=26&pName=Teenage+Access+to+Internet&type=subject) |
| S46 | [Thailand MDES – Personal Data Protection Act B.E. 2562 (2019), English translation](https://mdes.go.th/law/detail/1909-Personal-Data-Protection-Act--B-E--2562--2019-) |
| S47 | [NXT Consulting – Thailand PDPA trend data, underlying update 19 Nov 2026](https://www.nxtconsultinggroup.com/en/research/thailand-horizon-scan-2026/trends/personal-data-protection) |
| S48 | [Government of Indonesia – PP 33/2026 full text](https://pemerintahdigital.id/assets/resources/PP33_2026-PeraturanPelaksanaanUU27_2022_PerlindunganDataPribadi.pdf) |
| S49 | [ELSAM – Indonesia's personal data protection authority not yet formed (4 Nov 2026)](https://elsam.or.id/kebebasan-dasar/otoritas-pdp-belum-terbentuk--siapa-awasi-kebocoran-data-pribadi-) |
| S50 | [Hong Kong TID – SME statistics (as of June 2026)](https://success.tid.gov.hk/english/aboutus/what_are_sme.html) |
| S51 | [Hong Kong PCPD – 2025 data breach notifications statistics](https://www.pcpd.org.hk/english/news_events/events_programmes/legislative/legistative_20260213.html) |
| S52 | [Reserve Bank of India – reference rate archive](https://www.rbi.org.in/?id=12656) |
| S53 | [Bank Central Asia – eRate foreign exchange quotations](https://www.bca.co.id/en/informasi/kurs) |
| S54 | [Hindustan Times – DPDP Board appointments not finalized as of 14 Nov 2026 (16 Nov report)](https://www.hindustantimes.com/india-news/six-months-on-digital-data-protection-board-of-india-still-without-chairperson-members-101794806826963-amp.html) |
| S55 | [National Student Clearinghouse – MOVEit settlement FAQ (alternative USD 100 payment or documented-loss reimbursement)](https://www.nscsettlement.com/Home/FAQ) |
| TIM | Team judgment documented in the Stage 1 calibration report; no public source |

**Round 1 report references**

| No. | Reference |
| --- | --- |
| \[1\] | Casualty Actuarial Society. Statement of Principles Regarding Property and Casualty Insurance Ratemaking (1988; reinstated 2021 for reference). casact.org |
| \[2\] | Actuarial Standards Board. ASOP Nos. 12, 23, 38, 39, 43, 53, 56 and 58. actuarialstandardsboard.org |
| \[3\] | Insurance Authority (Hong Kong). An overview of the risk-based capital regime (2024). ia.org.hk |
| \[4\] | Cloud Security Alliance. The Salesloft Drift OAuth supply chain attack: cross-industry lessons in third-party access visibility (25 Sep 2025). cloudsecurityalliance.org |
| \[5\] | Reddy, P. and Gujral, A. S. EchoLeak: the first real-world zero-click prompt injection exploit in a production LLM system. arXiv:2509.10540 (Sep 2025). |
| \[6\] | IBM Cost of a Data Breach Report 2026, as reported by CRN Asia, “IBM: ASEAN data breach costs hit record US$4.12m” (17 Aug 2026). crnasia.com |
| \[7\] | Monetary Authority of Singapore. Consultation paper on Guidelines for Artificial Intelligence Risk Management (13 Nov 2025). mas.gov.sg |
| \[8\] | Marsh. Asia Insurance Market Index, Q1 2026. marsh.com |
| \[9\] | AWG Insurance Brokers, quoted in “Cyber insurance gains ground in Singapore as coverage widens, premiums fall”, The Star (14 Sep 2026). |
| \[10\] | Korea Times. Consumer agency orders SK Telecom to pay $67 per user over data leak (21 Dec 2025). koreatimes.co.kr |
| \[11\] | Sitorus, R. E., Aizawa, N. and Sempena, S. Safeguarding ASEAN’s Digital Resilience through Cyber Insurance. ERIA Policy Brief 2026-5 (Jul 2026). eria.org |
| \[12\] | Peak Re SME commercial cyber survey, as reported by Intelligent Insurer, “False confidence tops cyber risk as Asia SME insurance barrier” (26 Jun 2026). |
| \[13\] | Shen, E. (Peak Re). Peak Re expands cyber support. The Insurer, sponsored viewpoint (21 Oct 2025). theinsurer.com |
| \[14\] | Khaitan & Co. Digital Personal Data Protection Rules 2025: highlights. Mondaq (20 Nov 2025); maximum penalty per YourStory, “Govt notifies DPDP Rules 2025” (Nov 2025). |

---

<div align="center"><sub><a href="#contents">↑ Contents</a> · <a href="README.md">← Back to README</a></sub></div>
