# Global & China Quantitative Trading Compliance Rules (`global-quant-compliance-rules`)

**English** | **[简体中文 (README.zh-CN.md)](./README.zh-CN.md)**

Machine-readable regulatory thresholds, direct-obligor boundaries, statutory deadline datasets, and pre-launch operational checklists for **quantitative hedge funds, proprietary trading firms, algorithmic execution desks, and cross-border R&D hubs** across **Chinese Mainland, the United States, the United Kingdom, the European Union, India, South Korea, Japan, Hong Kong SAR (China), Singapore, and offshore fund venues**.

Maintained by **[Lumark Advisory | 灼铭咨询](https://lumarkadvisory.com)** — compiled from our 22 public quantitative trading compliance guides ([Global Multi-Asset Quant Series (EN)](https://lumarkadvisory.com/en/insights/#series-quant-gl) · [中国境内标的量化合规系列 (ZH)](https://lumarkadvisory.com/zh/insights/#series-quant-cn) · [全球多资产量化合规系列 (ZH)](https://lumarkadvisory.com/zh/insights/#series-quant-gl)) with illustrative threshold evaluators and execution checklists.

* **Language Layout**: Bilingual READMEs and checklist headings; English-primary JSON datasets and operational checklist bodies (note that the underlying guides for Chinese Mainland domestic rules and China-origin onshore R&D coordination are Chinese-language originals on `lumarkadvisory.com`).
* **Source Guides Verified Through**: `2026-12-06` · **Repo Rechecked**: `2026-12-18` (every JSON rule entry directly carries `source_verified_date`, `canonical_guide_urls`, `direct_obligor`, and `legal_status`, overriding top-level `defaults`).
* **Normative Clarity**: Explicitly separates enacted statutes/regulations, exchange/self-regulatory rules, voluntary codes (`FX Global Code`), deferred/vacated rules (`Form SHO`, `SEC 2024 Dealer Rule`), and consultation drafts (`draft_consultation`) so automated risk engines never conflate drafts with live blocks.
* **License**: [CC BY 4.0](./LICENSE) (covers this repository's original compilation, structured extracts, and documentation; exchange rulebooks, official statutes, trademarks, and linked texts remain subject to their respective rights).
* **Legal Notice**: Informational and engineering reference only — read [DISCLAIMER.md](./DISCLAIMER.md) before production use.

---

## Repository Map

| File | Format | What It Covers | Source Guide Verified / Repo Rechecked | Canonical Full Guides |
| :--- | :--- | :--- | :---: | :--- |
| [`data/china-domestic-quant-rules.json`](./data/china-domestic-quant-rules.json) | JSON | **Chinese Mainland** securities (`CSRC Notice [2024] No. 8`, SSE 5 vs. CB 4 triggers, `300/sec \| 20,000/day` HFT per exchange / Northbound BCAN), **six domestic futures venues** (`CSRC Notice [2025] No. 12`, CFA clauses, physical isolation, 20-yr tests, `SHFE 232` & `2026-10-20` actual control, draft Oct 2026 penalty rules), **AMAC private funds** (`Art. 4` NAV state machine, `Art. 15/17` leverage/OTC, `Art. 21` 20-yr post-liquidation archive, `CSRC Order No. 233`, `Art. 14` foreign `>= 25%` routing ban), alt-data headcount, `SAMR Order No. 126`, AMAC 2026 hiring slots & criminal/admin redlines | `2026-12-06` / `2026-12-18` | [ZH: 境内总纲](https://lumarkadvisory.com/zh/insights/qntcn-00-china-domestic-quant-trading-compliance-master-guide/) · [A股/可转债/北向](https://lumarkadvisory.com/zh/insights/qntcn-01-china-equities-programmatic-hft-300-20000-northbound-bcan/) · [六大期货](https://lumarkadvisory.com/zh/insights/qntcn-02-china-futures-programmatic-csrc-12-actual-control-fees/) · [量化私募](https://lumarkadvisory.com/zh/insights/qntcn-03-china-quant-private-fund-dma-20yr-records-order-233/) · [另类数据](https://lumarkadvisory.com/zh/insights/qntcn-04-china-alt-data-mnpi-market-feeds-outbound-headcount/) · [代码与雇佣](https://lumarkadvisory.com/zh/insights/qntcn-05-quant-code-trade-secrets-hiring-registration-noncompete/) · [刑行底线](https://lumarkadvisory.com/zh/insights/qntcn-06-china-quant-rat-trading-it-manipulation-managed-accounts/) |
| [`data/us-eu-uk-quant-rules.json`](./data/us-eu-uk-quant-rules.json) | JSON | **U.S.** `Form 13F`, `Rule 13h-1`, `Schedule 13D/G`, `Reg SHO` & `SEC 34-106971` (`2027-11-23`), `Rule 15c3-5`, `FINRA 2360`, vacated `2024 Dealer Rule`, deferred `Form SHO` (`2028-02-14`) & `2026-12-11` SEC `S7-2026-43` proposal; **Global Futures** `CME Rule 575/534`, `MEP/EMT`, `Eurex ESU` (`Circular 078/26` `2027-01-01`), `CFTC Part 150` & OCR obligor split, `LME 26/049 & 26/150`; **UK–EU Dual Track** `UK SSR 2025` (`2027-01-15` MM re-notification / `2027-01-29` transition end) vs. `EU SSR` bidirectional crossings, `MiFIR` clock sync (`<= 100 us`), `RTS 6`, `DORA RoI`, French `0.4%` FTT & UK `0.5%` SDRT; **U.S. Tax & IAA** `IRC § 871(m)` / `Notice 2026-61` (`2028-12-31`), `§ 864(b)(2)/(c)` waterfall & `IAA § 203(b)(3)` vs. `§ 203(m)` | `2026-12-06` / `2026-12-18` | [EN: Global Master](https://lumarkadvisory.com/en/insights/qntgl-00-global-multi-asset-quant-compliance-master-guide/) · [U.S. Equities/Options](https://lumarkadvisory.com/en/insights/qntgl-01-us-equities-options-reg-sho-13h-15c3-5-dealer-rules/) · [Global Futures](https://lumarkadvisory.com/en/insights/qntgl-02-global-futures-cme-rule-575-spoofing-cftc-limits-otr/) · [EU/UK Dual Track](https://lumarkadvisory.com/en/insights/qntgl-03-eu-uk-quant-ssr-2025-divergence-mifid-rts6-dora/) · [Tax & Vehicles](https://lumarkadvisory.com/en/insights/qntgl-05-global-quant-tax-871m-864b2-safe-harbor-prop-vs-fund/) |
| [`data/apac-and-cross-border-quant-rules.json`](./data/apac-and-cross-border-quant-rules.json) | JSON | **APAC Core Venues** (India `RBI USD 5M`, `SEBI` retail vs. institutional, `NSE/SURV/77779`; South Korea daily `NSDS` vs. `Art. 208-7`; Japan 3-prong `HST`; Hong Kong SAR `Cap. 571AJ` excluding A-shares, `SFC Schedule 7` & Type 9; Singapore `SGX-ST 4.10` & `MAS SPRS`), **Alt-Data `28 CFR Part 202`** (`§ 202.222` zero-threshold first), **Spot FX vs. NDF** (separate IM/VM) & voluntary `FX Global Code`, **Offshore Crypto Perpetuals** & `OFAC 31 CFR § 501.601`, and **China-Origin R&D Hub** (`Notices 28 & 42`, `CSRC No. 1`, `2026 VAT` 36-month window, Cayman-HK PE, `2027-12-31` Stock Connect IIT) | `2026-12-06` / `2026-12-18` | [EN: APAC Venues](https://lumarkadvisory.com/en/insights/qntgl-04-apac-quant-india-sebi-korea-nsds-japan-hft-hk-sgx/) · [EN: Alt-Data, FX & Crypto](https://lumarkadvisory.com/en/insights/qntgl-06-global-alt-data-mnpi-fx-code-offshore-crypto-venues/) · [ZH: 专题七 境内研发协同](https://lumarkadvisory.com/zh/insights/qntgl-07-china-origin-global-quant-rd-hub-notice-28-42-vat-pe/) |
| [`checklists/pre-launch-trading-controls.md`](./checklists/pre-launch-trading-controls.md) | Markdown (EN body / ZH headings) | Actionable OMS/EMS/Kill-Switch, Direct Obligor mapping, China equities/futures physical isolation, U.S./CME/Eurex/LME controls, UK–EU dual-track SSR & clock sync, APAC core venues, FX/NDF separate IM/VM, and crypto product-first gates | `2026-12-06` / `2026-12-18` | [EN: Global Master](https://lumarkadvisory.com/en/insights/qntgl-00-global-multi-asset-quant-compliance-master-guide/) · [ZH: 境内总纲](https://lumarkadvisory.com/zh/insights/qntcn-00-china-domestic-quant-trading-compliance-master-guide/) |
| [`checklists/alt-data-ip-and-hiring-controls.md`](./checklists/alt-data-ip-and-hiring-controls.md) | Markdown (EN body / ZH headings) | MNPI & `28 CFR Part 202` zero-threshold/bulk screening, China deduplicated headcount, AMAC private fund governance & 4-zone least privilege, `SAMR Order No. 126` & AMAC 2026 hiring slots, U.S. `§ 871(m)`/`§ 864(b)(2)` ring-fencing, and China-origin R&D hub firewall | `2026-12-06` / `2026-12-18` | [EN: Alt-Data & Crypto](https://lumarkadvisory.com/en/insights/qntgl-06-global-alt-data-mnpi-fx-code-offshore-crypto-venues/) · [ZH: 代码与雇佣](https://lumarkadvisory.com/zh/insights/qntcn-05-quant-code-trade-secrets-hiring-registration-noncompete/) · [ZH: 刑行底线](https://lumarkadvisory.com/zh/insights/qntcn-06-china-quant-rat-trading-it-manipulation-managed-accounts/) · [ZH: 境内研发协同](https://lumarkadvisory.com/zh/insights/qntgl-07-china-origin-global-quant-rd-hub-notice-28-42-vat-pe/) |

---

## Runnable Verification Examples

> **Scope Boundary**: The snippets below illustrate programmatic threshold lookup and boundary checks against structured reference files. They do **not** replace venue-specific legal sign-off, prime-brokerage agreement checks, or full surveillance logic (e.g., actual-control aggregation, option delta adjustments, or tax treaty LOB reviews).

### 1. Evaluate Key Multi-Market Thresholds Programmatically (Node.js 18+)

```js
// Run from repo root: node --input-type=module -e "<paste>"
import fs from 'node:fs';

const cn = JSON.parse(fs.readFileSync('data/china-domestic-quant-rules.json', 'utf8'));
const apac = JSON.parse(fs.readFileSync('data/apac-and-cross-border-quant-rules.json', 'utf8'));

// A. Chinese Mainland Equities / Northbound BCAN HFT check (SSE & SZSE counted separately; NEVER port to futures)
const hftCfg = cn.equities_cb_northbound.framework_anchors
  .find((r) => r.rule_id === 'cn_equities_hft_300_20000_threshold').numeric_thresholds;
const isCnEquitiesHft = (peakPerSec, dailyOrdersPlusCancels) =>
  peakPerSec >= hftCfg.peak_orders_plus_cancels_per_second_min_inclusive ||
  dailyOrdersPlusCancels >= hftCfg.daily_orders_plus_cancels_min_inclusive;

// B. Hong Kong SAR Cap. 571AJ specified-shares threshold (EXCLUDE non-HKEX A-shares for A+H issuers; CIS uses fixed HKD 30M)
const hkCfg = apac.apac_core_venues
  .find((r) => r.rule_id === 'hk_sfc_schedule7_cap571aj_and_va_licensing').numeric_thresholds;
const hkShortThresholdHkd = (hkexClassMarketCapHkd, isCis = false) =>
  isCis
    ? hkCfg.cap571aj_specified_shares_and_cis_cap_hkd
    : Math.min(
        hkexClassMarketCapHkd * hkCfg.cap571aj_specified_shares_ratio_of_hk_class_market_cap,
        hkCfg.cap571aj_specified_shares_and_cis_cap_hkd
      );

// C. China Private Fund AMAC Art. 4 NAV state machine (strict input validation + separate pre-halt / post-halt counters;
// exact CNY 5,000,000 is NOT counted as below CNY 5,000,000)
const navCfg = cn.quant_private_funds_and_governance.rules
  .find((r) => r.rule_id === 'cn_pf_amac_art4_nav_state_machine').numeric_thresholds;
const evalPrivateFundNavState = (input) => {
  if (!input || typeof input !== 'object') {
    return { status: 'INDETERMINATE', reason: 'Missing NAV input object' };
  }
  const {
    priorYearAvgCny,
    preHaltConsecutiveDaysBelow5M,
    postHaltConsecutiveDaysBelow5M,
    alreadyHalted,
  } = input;
  const validNums = [priorYearAvgCny, preHaltConsecutiveDaysBelow5M, postHaltConsecutiveDaysBelow5M]
    .every((n) => typeof n === 'number' && Number.isFinite(n) && n >= 0);
  if (!validNums || typeof alreadyHalted !== 'boolean') {
    return { status: 'INDETERMINATE', reason: 'Missing or invalid required numeric/boolean NAV fields' };
  }
  if (alreadyHalted) {
    if (postHaltConsecutiveDaysBelow5M >= navCfg.post_halt_mandatory_liquidation_consecutive_trading_days_below_5m) {
      return { status: 'MANDATORY_LIQUIDATION', newDisclosureEvent: 'LIQUIDATION_PROCEDURE_TRIGGERED' };
    }
    return { status: 'HALTED_ACTIVE', newDisclosureEvent: null };
  }
  if (
    priorYearAvgCny < navCfg.subscription_halt_threshold_cny_exclusive ||
    preHaltConsecutiveDaysBelow5M >= navCfg.pre_halt_consecutive_trading_days_below_5m
  ) {
    return { status: 'HALT_TRIGGERED_NOW', newDisclosureEvent: '5_WORKING_DAY_HALT_DISCLOSURE' };
  }
  if (priorYearAvgCny < navCfg.prior_year_daily_avg_disclosure_threshold_cny) {
    return { status: 'NORMAL_OPEN', newDisclosureEvent: '5_WORKING_DAY_ANNUAL_SCALE_DISCLOSURE' };
  }
  return { status: 'NORMAL_OPEN', newDisclosureEvent: null };
};

console.log({
  cnHftBoundaryBelow: isCnEquitiesHft(299, 19999),
  cnHftBoundaryHit: isCnEquitiesHft(300, 1200),
  hkCap571ajThreshold_50B_HShareClass_HKD: hkShortThresholdHkd(50_000_000_000),
  hkCap571ajThreshold_200B_HShareClass_HKD: hkShortThresholdHkd(200_000_000_000),
  hkCap571ajThreshold_CIS_HKD: hkShortThresholdHkd(10_000_000_000, true),
  navMissingInput: evalPrivateFundNavState({}),
  navHaltedDay2StaysHalted: evalPrivateFundNavState({
    priorYearAvgCny: 11_000_000, preHaltConsecutiveDaysBelow5M: 60, postHaltConsecutiveDaysBelow5M: 2, alreadyHalted: true,
  }),
  navHaltedDay60NotLiquidatedYet: evalPrivateFundNavState({
    priorYearAvgCny: 11_000_000, preHaltConsecutiveDaysBelow5M: 60, postHaltConsecutiveDaysBelow5M: 60, alreadyHalted: true,
  }),
  navPreHaltDay60TriggersHalt: evalPrivateFundNavState({
    priorYearAvgCny: 11_000_000, preHaltConsecutiveDaysBelow5M: 60, postHaltConsecutiveDaysBelow5M: 0, alreadyHalted: false,
  }),
});
```

### 2. Query Active & Upcoming Regulatory Dates Across All Three Datasets

```js
// Run from repo root: node --input-type=module -e "<paste>"
import fs from 'node:fs';

const cn = JSON.parse(fs.readFileSync('data/china-domestic-quant-rules.json', 'utf8'));
const usEu = JSON.parse(fs.readFileSync('data/us-eu-uk-quant-rules.json', 'utf8'));
const apac = JSON.parse(fs.readFileSync('data/apac-and-cross-border-quant-rules.json', 'utf8'));

const allRules = [
  ...cn.equities_cb_northbound.framework_anchors,
  ...cn.domestic_futures_six_venues.rules,
  ...cn.quant_private_funds_and_governance.rules,
  ...cn.alt_data_ip_hiring_and_criminal_redlines.rules,
  ...usEu.us_equities_and_options,
  ...usEu.global_futures_cme_eurex_cftc_lme,
  ...usEu.eu_uk_dual_track_and_transaction_taxes,
  ...usEu.us_tax_and_licensing_boundaries,
  ...apac.apac_core_venues,
  ...apac.cross_border_alt_data_fx_crypto_and_china_origin_rd,
];

const rows = [];
for (const r of allRules) {
  if (r.upcoming_deadline) {
    rows.push({ date: r.upcoming_deadline, date_kind: 'deadline_or_effective', rule_id: r.rule_id, status: r.legal_status, verified: r.source_verified_date });
  }
  if (r.effective_dates?.transition_period_end) {
    rows.push({ date: r.effective_dates.transition_period_end, date_kind: 'transition_end', rule_id: r.rule_id, status: r.legal_status, verified: r.source_verified_date });
  }
  if (r.proposal_dates?.public_comment_deadline) {
    rows.push({ date: r.proposal_dates.public_comment_deadline, date_kind: 'comment_deadline_not_effective', rule_id: r.rule_id, status: r.legal_status, verified: r.source_verified_date });
  }
}

console.table(rows.filter((x) => x.date >= '2026-12-18').sort((a, b) => a.date.localeCompare(b.date)));
```

---

## Active & Upcoming Regulatory Watchlist (Checked `2026-12-18`)

* **`2027-01-01` (Effective Date)**: **`Eurex Circular 078/26`** updated product-specific Excessive System Usage (`ESU`) factors take effect (remember ESU's 3-accidental-day waiver vs. 4th-day full-month retroactive billing, decoupled from `OTR / TR100`).
* **`2027-01-15` (Deadline) / `2027-01-29` (Transition End)**: **`UK SSR 2025` (`SI 2025/29` / `FCA PS26/5`)** deadline for existing market makers to complete re-notification (`2027-01-15`) ahead of the `2027-01-29` transition period end.
* **`2027-02-16` (Filing Deadline)**: **U.S. `Form 13F`** `2026` Q4 filing deadline (rolled forward from Sunday `2027-02-14` and Presidents' Day `2027-02-15`) for managers hitting `>= USD 100M` on the last trading day of any `2026` calendar month.
* **`2027-02-16` (Comment Deadline Only — NOT Effective Date)**: Public comment period closes for **`SEC Proposal S7-2026-43` (`Release No. 34-107135`, released `2026-12-11`, published `2026-12-17`)**, proposing to amend `Rule 13f-2` and rescind `Form SHO` in favor of twice-monthly RNSA/broker-dealer aggregated reporting.
* **`2027-11-23` (Relief Expiry)**: Expiry of **`SEC Temporary Order 34-106971`** waiving broker-dealer `Rule 203(b)(1)` short-sale locates outside `09:30–16:00 ET` (`Rule 204` close-out and PB contracts remain in force throughout).
* **`2027-12-31` (Exemption Expiry)**: Expiry of PRC individual income tax temporary exemption on capital gains from Hong Kong SAR shares traded via **Shanghai–Hong Kong / Shenzhen–Hong Kong Stock Connect**.
* **`2028-02-14` (Current Enacted Deferred Baseline)**: Initial **`Form SHO` (`SEC Rule 13f-2`)** filing due following the deferred `2028-01` compliance start (re-verify final outcome of `SEC Proposal S7-2026-43` above).
* **`2028-12-31` (Transition Expiry)**: Expiry of **`IRS Notice 2026-61`** `IRC § 871(m)` non-Delta-One and QDD transitional relief (anchored strictly to transaction issuance date; screen post-2028 contract modifications under general `IRC § 1001`).
* **Consultation Drafts (`draft_consultation` — Monitor Only, Not Enacted)**: (1) October 2026 Chinese Mainland futures exchanges《违规处理办法》drafts; (2) November 2026 India SEBI FPI ADF repeal consultation paper; (3) `2026-12-04` CSRC consultation draft proposing to add factor parameters, algorithmic logic, and risk thresholds to unpublicized information; (4) `2026-12-11` SEC `S7-2026-43` proposed `Rule 13f-2` amendment / `Form SHO` rescission.

---

## Attribution, License & Issue Reporting

This repository is licensed under **[CC BY 4.0](./LICENSE)**. Under CC BY 4.0 Section 3, reuse or redistribution must include reasonable attribution, retain applicable notices, link to the license, indicate if changes were made, and link to the material where reasonably practicable.

**Recommended copy-ready attribution:**

> [Global & China Quantitative Trading Compliance Rules](https://github.com/lumark-advisory/global-quant-compliance-rules) · [Lumark Advisory | 灼铭咨询](https://lumarkadvisory.com) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · Modifications: [describe any changes or "none"]

Found a new exchange circular, statutory amendment, or threshold edge case? Open a GitHub Issue or email `contact@lumarkadvisory.com`.  
**Privacy & Security Warning**: Never paste live trading logs, account numbers, BCAN/Tag 50 IDs, prime-brokerage agreements, customer PII, or proprietary strategy parameters into public GitHub Issues or Pull Requests.
