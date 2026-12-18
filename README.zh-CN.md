# 全球与中国量化交易合规规则库（`global-quant-compliance-rules`）

**[English (README.md)](./README.md)** | **简体中文**

面向**量化对冲基金、自营做市团队、算法执行工程师、合规官与跨境研发中心**的**结构化监管阈值数据集、直接法定义务主体界分与上线风控核查清单**，覆盖**中国内地、美国、英国、欧盟、印度、韩国、日本、中国香港特别行政区、新加坡及离岸基金辖区**。

由 **[灼铭咨询 | Lumark Advisory](https://lumarkadvisory.com)** 维护——以官网 22 篇公开量化合规研究指南为基础整理并附可运行阈值查询示例（[中国境内标的量化合规系列](https://lumarkadvisory.com/zh/insights/#series-quant-cn) · [全球多资产量化合规系列](https://lumarkadvisory.com/zh/insights/#series-quant-gl) · [English Global Multi-Asset Series](https://lumarkadvisory.com/en/insights/#series-quant-gl)）。

* **语言形态**：双语 README 与清单标题；英文为主的 JSON 数据集与操作条目（其中中国内地标的合规与中国背景团队境内研发协同的官网源稿为中文原著）。
* **源稿核验与本仓复核**：官网源稿核验基准日为 `2026-12-06`，本仓库统一复核日为 `2026-12-18`（各 JSON 规则条目均直接声明 `source_verified_date`、`canonical_guide_urls`、`direct_obligor` 与 `legal_status`，可覆盖顶层 `defaults`）。
* **规范层级清晰区分**：严格标记成文法律/行政法规/部门规章、监管规范性文件、交易所与自律规则、市场自愿准则（`FX Global Code`）、已延期/已撤销规则（`Form SHO`、`SEC 2024 Dealer Rule`）以及尚处征求意见阶段的草案（`draft_consultation`），避免风控引擎误把草案或过时规则当作现行硬拦截条件。
* **许可协议**：[CC BY 4.0](./LICENSE)（覆盖本仓库原创整理、结构化提取与说明文本；各交易所细则、官方成文法、商标及外链文件归属各自权利人）。
* **免责说明**：仅供一般信息、风控工程与合规参考，不构成正式法律或税务意见——投产前请参阅 [DISCLAIMER.md](./DISCLAIMER.md) 并核对一手官方文本。

---

## 仓库目录与内容索引

| 文件路径 | 格式 | 核心覆盖内容 | 源稿核验 / 本仓复核 | 官网完整公开指南 |
| :--- | :--- | :--- | :---: | :--- |
| [`data/china-domestic-quant-rules.json`](./data/china-domestic-quant-rules.json) | JSON | **中国内地证券**（证监会 `〔2024〕8号` 规范性文件、沪市股票 5 触发 vs 可转债 4 触发、`300笔/秒 \| 20,000笔/日` 沪深分计高频门槛与北向 BCAN）、**六大期货场所**（证监会 `〔2025〕12号`、中期协必备条款、硬件物理隔离与 20 年测试留档、上期所 232 号文与 `2026-10-20` 实控规则、10 月违规草案标记）、**中基协量化私募**（第 4 条净值状态机、第 15/17 条杠杆与场外衍生品、第 21 条清算结束起 20 年留档、证监会第 233 号令、第 14 条外资 `≥25%` 境内独立下单禁令）、另类数据去重人头、市场监管总局令第 126 号、中基协 2026 招聘冷静期及刑行底线 | `2026-12-06` / `2026-12-18` | [境内总纲](https://lumarkadvisory.com/zh/insights/qntcn-00-china-domestic-quant-trading-compliance-master-guide/) · [股票与北向](https://lumarkadvisory.com/zh/insights/qntcn-01-china-equities-programmatic-hft-300-20000-northbound-bcan/) · [六大期货](https://lumarkadvisory.com/zh/insights/qntcn-02-china-futures-programmatic-csrc-12-actual-control-fees/) · [私募治理](https://lumarkadvisory.com/zh/insights/qntcn-03-china-quant-private-fund-dma-20yr-records-order-233/) · [另类数据](https://lumarkadvisory.com/zh/insights/qntcn-04-china-alt-data-mnpi-market-feeds-outbound-headcount/) · [代码与雇佣](https://lumarkadvisory.com/zh/insights/qntcn-05-quant-code-trade-secrets-hiring-registration-noncompete/) · [刑行底线](https://lumarkadvisory.com/zh/insights/qntcn-06-china-quant-rat-trading-it-manipulation-managed-accounts/) |
| [`data/us-eu-uk-quant-rules.json`](./data/us-eu-uk-quant-rules.json) | JSON | **美股与期权**（`Form 13F`、`Rule 13h-1`、`Schedule 13D/G`、`Reg SHO` 与 `SEC 34-106971`、`Rule 15c3-5`、`FINRA 2360`、已撤销 `2024 Dealer Rule`、延至 `2028` 年的 `Form SHO` 基线及 `2026-12-11` SEC `S7-2026-43` 拟撤销提案）、**全球期货**（`CME Rule 575/534`、`MEP/EMT`、`Eurex ESU` 及 `2027-01-01` 新系数、`CFTC Part 150` 与 OCR 义务人拆分、`LME 26/049 & 26/150`）、**英欧双轨**（`UK SSR 2025` 及 `2027-01-15` 做市商重新通知 vs `EU SSR` 双向穿越、`MiFIR` `<= 100 微秒` 时钟同步、`RTS 6`、`DORA RoI`、法国 `0.4%` FTT 与英国 `0.5%` SDRT），以及 **美国税务与投顾豁免**（`IRC § 871(m)` / `Notice 2026-61`、`§ 864(b)(2)/(c)` 三步瀑布流、`IAA § 203(b)(3)` 与 `§ 203(m)`） | `2026-12-06` / `2026-12-18` | [全球总纲](https://lumarkadvisory.com/zh/insights/qntgl-00-global-multi-asset-quant-compliance-master-guide/) · [美股期权](https://lumarkadvisory.com/zh/insights/qntgl-01-us-equities-options-reg-sho-13h-15c3-5-dealer-rules/) · [全球期货](https://lumarkadvisory.com/zh/insights/qntgl-02-global-futures-cme-rule-575-spoofing-cftc-limits-otr/) · [英欧双轨](https://lumarkadvisory.com/zh/insights/qntgl-03-eu-uk-quant-ssr-2025-divergence-mifid-rts6-dora/) · [税务架构](https://lumarkadvisory.com/zh/insights/qntgl-05-global-quant-tax-871m-864b2-safe-harbor-prop-vs-fund/) |
| [`data/apac-and-cross-border-quant-rules.json`](./data/apac-and-cross-border-quant-rules.json) | JSON | **亚太核心市场**（印度 `RBI 500 万美元` 真实底层敞口与 `NSE/SURV/77779`、韩国每营业日 `NSDS` vs `第 208-7 条` 预借券路径、日本 `HST` 三要件、中国香港 `Cap. 571AJ` 剔除 A 股口径及 `SFC 附表 7`、新加坡 `SGX-ST 4.10` 与 `MAS SPRS`）、**全球另类数据 `28 CFR Part 202`**（先查 `§ 202.222` 零门槛）、**Spot FX vs NDF** 独立 IM/VM 与自愿 `FX Global Code`、**离岸加密永续**与 `OFAC 31 CFR § 501.601`，以及 **中国背景出海团队境内研发协同**（`证监发〔2026〕28号`、`银发〔2026〕42号`、`证监会公告〔2026〕1号`、`2026 增值税法` 36 个月补证窗、开曼-香港 PE 前置测试与 `2027-12-31` 沪深港通个税暂免） | `2026-12-06` / `2026-12-18` | [亚太市场](https://lumarkadvisory.com/zh/insights/qntgl-04-apac-quant-india-sebi-korea-nsds-japan-hft-hk-sgx/) · [另类数据/FX/加密](https://lumarkadvisory.com/zh/insights/qntgl-06-global-alt-data-mnpi-fx-code-offshore-crypto-venues/) · [专题七 境内研发协同](https://lumarkadvisory.com/zh/insights/qntgl-07-china-origin-global-quant-rd-hub-notice-28-42-vat-pe/) |
| [`checklists/pre-launch-trading-controls.md`](./checklists/pre-launch-trading-controls.md) | Markdown（双语标题 / 英文正文） | 直接义务主体映射、独立 Kill Switch、中国内地股期物理隔离与阈值不串用、美股与 CME/Eurex/LME 执行风控、英欧双轨卖空与时钟同步、亚太核心市场、FX/NDF 与加密产品先定性清单 | `2026-12-06` / `2026-12-18` | [中文：境内总纲](https://lumarkadvisory.com/zh/insights/qntcn-00-china-domestic-quant-trading-compliance-master-guide/) · [中文：全球总纲](https://lumarkadvisory.com/zh/insights/qntgl-00-global-multi-asset-quant-compliance-master-guide/) |
| [`checklists/alt-data-ip-and-hiring-controls.md`](./checklists/alt-data-ip-and-hiring-controls.md) | Markdown（双语标题 / 英文正文） | MNPI 与 `28 CFR Part 202` 零门槛/批量核查、中国去重人头与境内共享、量化私募治理与四域最小权限、`SAMR 第 126 号令` 与招聘冷静期、美国 `§ 871(m)` / `§ 864(b)(2)` 隔离及中国背景境内研发防火墙 | `2026-12-06` / `2026-12-18` | [中文：代码与雇佣](https://lumarkadvisory.com/zh/insights/qntcn-05-quant-code-trade-secrets-hiring-registration-noncompete/) · [中文：刑行底线](https://lumarkadvisory.com/zh/insights/qntcn-06-china-quant-rat-trading-it-manipulation-managed-accounts/) · [中文：境内研发协同](https://lumarkadvisory.com/zh/insights/qntgl-07-china-origin-global-quant-rd-hub-notice-28-42-vat-pe/) |

---

## 可运行校验示例与边界提示

完整的 Node.js 18+（`node --input-type=module`）多市场阈值验算脚本与法域截止日观察表查询代码见英文主说明 **[README.md — Runnable Verification Examples](./README.md#runnable-verification-examples)**。使用时请特别注意三项常见越界雷区：

1. **严禁跨市场套用阈值**：中国内地 A 股/北向 BCAN 的 `300 笔/秒` 或 `20,000 笔/日`（沪深分计）**绝不可套用至境内六大期货场所**；沪市可转债仅有 `4` 项报告触发条件且转发期为 `3` 个交易日，与股票 `5` 项触发条件及 `5` 个交易日不同。
2. **先核查直接法定义务主体与草案状态**：美国 `Rule 15c3-5`、香港 `SFC 附表 7` 与新加坡 `SGX-ST 4.10` 直接约束持牌经纪商/交易会员，而 `Form 13F`、英欧净空仓申报、香港 `Cap. 571AJ` 与新加坡 `MAS SPRS` 直接约束持仓/管理人；标为 `draft_consultation` 的征求意见稿尚未施行，仅作合规监测。
3. **分母与范围核验**：中国香港 `Cap. 571AJ` 针对 A+H 股仅以在港上市类别市值计算 `0.02%`（须剔除非港股 A 股）；美国 `28 CFR Part 202` 须先查 `§ 202.222` 零门槛政府相关数据再看批量阈值，且去标识/加密不豁免（`§ 202.206`）。

---

## 近期重点法规观察窗口（复核于 `2026-12-18`）

* **`2027-01-01`（生效日）**：**`Eurex Circular 078/26`** 调整后的各品种超量系统使用费（`ESU`）系数生效（注意 ESU 每月 3 次误触豁免与第 4 次全月追溯计费机制，与 `OTR / TR100` 独立）。
* **`2027-01-15`（截止日）/ `2027-01-29`（过渡期结束）**：**英国 `UK SSR 2025`**（`SI 2025/29` / `FCA PS26/5`）既有做市商豁免重新通知截止日（`2027-01-15`）及过渡期结束日（`2027-01-29`）。
* **`2027-02-16`（申报截止日）**：**美国 `Form 13F`** `2026` 年第四季度申报截止日（因 `2027-02-14` 周日及 `2027-02-15` 总统日顺延；凡 `2026` 年任一历月最后交易日多头市值达 `1 亿美元` 即触发）。
* **`2027-02-16`（仅意见期截止，非生效日）**：**美国 SEC `S7-2026-43` 提案**（`Release No. 34-107135`，`2026-12-11` 公布、`2026-12-17` 刊登联邦公报）公众意见期截止，该提案拟修订 `Rule 13f-2` 并撤销 `Form SHO`（改由 RNSA 成员券商半月度汇总报送）。
* **`2027-11-23`（豁免到期）**：**美国 `SEC 34-106971` 临时令**到期（常规时段 `09:30–16:00 ET` 以外经纪商卖空定位豁免；期间 `Rule 204` 平仓义务与主经纪商协议约定依然有效）。
* **`2027-12-31`（免税到期）**：中国内地个人投资者经由**沪港通、深港通**转让港股差价暂免个人所得税期限届满（不含直连境外券商账户及港股通红利扣税）。
* **`2028-02-14`（现行延期基线）**：延期后的**美国 `Form SHO`**（`Rule 13f-2`）首次月度报告截止日（合规起算为 `2028-01`，须持续追踪上述 `S7-2026-43` 提案最终落地结果）。
* **`2028-12-31`（过渡期届满）**：**美国 `IRS Notice 2026-61`** 对 `IRC § 871(m)` 非 Delta-One 合约及 QDD 过渡宽限届满（严格按合约发行日锚定，2029 年后修改合约须排查一般 `IRC § 1001` 视同再发行风险）。
* **征求意见草案（`draft_consultation` — 仅作追踪，尚未施行）**：（1）2026 年 10 月中国境内期货交易所《违规处理办法》修订草案；（2）2026 年 11 月印度 SEBI 拟取消 FPI 额外披露框架（ADF）的征求意见稿；（3）`2026-12-04` 中国证监会拟将因子模型参数、算法交易逻辑与风控阈值纳入未公开信息的征求意见稿；（4）`2026-12-11` 美国 SEC `S7-2026-43` 拟修订 `Rule 13f-2` 并撤销 `Form SHO` 提案。

---

## 署名引用、许可与反馈边界

本仓库按 **[CC BY 4.0](./LICENSE)** 授权。依 CC BY 4.0 第 3 条，复用或二次分发时请按分享方式合理署名、保留适用声明、提供许可链接、注明所作修改，并在合理可行时附原出处链接。

**推荐可复制署名格式：**

> [Global & China Quantitative Trading Compliance Rules](https://github.com/lumark-advisory/global-quant-compliance-rules) · [Lumark Advisory | 灼铭咨询](https://lumarkadvisory.com) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · 修改说明：[按实际情况填写或注明“无”]

如发现交易所最新通告、法规修订或阈值边界问题，欢迎提交 Issue 或发送邮件至 `contact@lumarkadvisory.com`。  
**隐私与安全提示**：请勿在公开 GitHub Issue 或 Pull Request 中粘贴实盘交易日志、资金账号、BCAN/Tag 50 编码、主经纪商协议、客户隐私信息或专有策略参数。
