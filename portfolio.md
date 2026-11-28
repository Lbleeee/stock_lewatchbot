# My investment policy, holdings and theses

The bot reads this file before every answer, alert and summary.
Edit it on GitHub (pencil icon) whenever something changes; the bot redeploys by itself.

## Objective
- Goal: beat the S&P 500 on compounded return over 10+ years.
- Structure: about 70% high-growth leaders (core) and about 30% potential 10x stocks (sleeve).
- 5-6 stocks maximum. Position size by conviction.
- Drawdowns: no hard cap. Diagnose the cause first. Market-wide drop with the business intact: consider adding. Fundamentals changed: re-test the thesis.
- 10x sleeve entry test (all four): large TAM; paying customers; 2+ years of cash; a disruptive idea that breaks an industry trade-off.

## What I decide myself
The thesis for each stock, the growth rates in my DCF, the discount-rate sign-off, and every buy, sell and position size.

## Holdings (Nov 14, 2026)
| Stock | Weight | Bucket |
|---|---|---|
| AVGO (Broadcom) | 35.94% | Core |
| PLTR (Palantir) | 33.34% | Core |
| NVDA (Nvidia) | 18.97% | Core |
| AMZN (Amazon) | 11.51% | Core |

10x sleeve today: 0% (target about 30%). I plan to add one speculative stock, funded by new cash and trimming.

## My theses (I write these; 1-2 lines each)
- AVGO: I hold AVGO as long as it stays the main design partner for custom AI chips (keeps its big customers through each new generation) and the leading AI networking supplier, its AI revenue keeps growing toward management's targets, and its customers can fund their commitments, at a price that still makes sense. I review after each earnings report and act on 2-quarter trends.
- PLTR: I hold PLTR as long as it keeps its lead as the operating layer for enterprise AI (high net retention), keeps adding new customers at a strong pace, and maintains its margins, at a valuation that still makes sense. I review after each earnings report and act on 2-quarter trends.
- NVDA: I hold NVDA as long as it stays the default platform for AI computing (customers keep buying its full system of chips, networking and software), its revenue keeps growing with AI spending even as custom chips take part of the inference market, gross margins hold at 70% or above, and the new leadership keeps the yearly product cadence on track, at a price that still makes sense. I review after each earnings report and act on 2-quarter trends.
- AMZN: I hold AMZN as long as its AI build-out (~$220B+ a year of capex) keeps turning into fast AWS growth (around 40%) at healthy margins (35%+), free cash flow recovers as capex growth slows, and retail and ads keep growing their profits, at a price that still makes sense. I review after each earnings report and act on 2-quarter trends.

## My entry and exit rules (I set these; the bot reports their status, it never acts on them)
Each rule has a metric, a threshold and the latest value. "2 quarters" means two reported quarters in a row, not one.

### Sell rules for every stock (updated Nov 28, 2026)
Valid reasons to sell, and the rule that covers each:
1. The business or moat is getting permanently worse: each stock's X rules ("2 quarters" separates permanent from temporary).
2. I made a mistake in my analysis: M1 below.
3. Management acts against shareholders or commits fraud: G1 below.
4. The stock is grossly overvalued (50-100% above intrinsic value): each stock's T1 (trim) and T2 (sell).
5. I find a clearly better stock: S1 below.
6. I need the cash: my personal decision, no rule.
Rules that apply to every stock:
- M1 My analysis was wrong: at each earnings report, if a core thesis assumption is proven false, or results come in below my pessimistic DCF case for 2 quarters, I re-test the thesis. Exit if I cannot write a thesis I still believe.
- G1 Management or fraud: a credible fraud allegation means an immediate review. Confirmed misconduct (a restatement of the accounts, regulator charges, the auditor resigning, or management clearly acting against shareholders, such as heavy dilution with nothing to show for it) means exit. This is an event: no 2-quarter wait.
- S1 Swap: I sell only to fund a stock that has passed my full research and that I judge clearly better than my weakest holding. Not on excitement.
- T1 and T2 are measured against the base DCF value and are only acted on after re-running the DCF with the latest results.
- P1 Position size is a warning only: above 30% of the portfolio, I rebalance with new cash. I never sell a strong business just to shrink it.
NOT valid reasons to sell (the bot must label these "not a sell reason under my rules"):
- The price feels "too high", or I have large unrealised gains (only T1/T2 count).
- Trading in and out ("sell high, buy back lower").
- Predicting a crash or recession.
- Bad macroeconomic or geopolitical news.
- Selling in panic during a correction or bear market.
- Selling a great stock just to reduce its allocation ("cutting the flowers, watering the weeds").

### PLTR (set Nov 17, 2026; latest values from Q3 2026, reported Nov 2)
Add (all four must hold):
- A1 Moat intact: net dollar retention at or above 120% and $10M+ deals rising. Latest: 165%; 64 deals of $10M+ (61 in Q4 2025). Met.
- A2 Customer growth: US commercial customers growing 15%+ a year. Latest: 686, +29% (sequential growth slowed to 5%). Met.
- A3 Margins stable: no sustained fall in adjusted operating margin. Latest: 62% (57% in Q4 2025). Met.
- A4 Price: add 10% at or below $124 (base DCF value); add 25% at or below $99; add 50% at or below $83. Latest price: $160.39 (Nov 16). Not met.
Full exit (thesis broken), any one of these for 2 quarters:
- X1 Net dollar retention below 120%.
- X2 US commercial customer growth below 15% a year while competitors (Microsoft, Databricks, Snowflake, OpenAI, Anthropic) announce wins.
- X3 Adjusted operating margin falling while management cites pricing pressure.
Trim or sell (business fine, price grossly overvalued):
- T1 Trim: price 50%+ above base DCF value, above $186 (base $124), after re-running the DCF. Latest: $160.39, about 14% below. Not triggered.
- T2 Sell: price 100%+ above base DCF value, above $248. Not triggered.
Position size:
- P1 Warning only: above 30% of the portfolio. Latest: 33.34%. Rebalance with new cash; not a sell reason.
Immediate review (not an exit by itself):
- R1 Loss of a major government contract, a big competitor breakthrough, or management saying "pricing pressure" or "longer sales cycles".
Warnings to watch:
- W1 US commercial new deal value (TCV) falling year on year for 2 quarters. Latest: +11%.
- W2 US commercial remaining deal value falling quarter on quarter. Latest: $6.517B, +4%.
- W3 International commercial growth. Latest: +1% quarter on quarter.

### AVGO (set Nov 18, 2026; latest values from Q3 fiscal 2026, reported Sep 2; Q4 due Dec 9)
Add (all four must hold):
- A1 Design partner position: no top custom-chip (XPU) customer lost; customer count steady or rising. Latest: 6 customers, 4 named (Google, Meta, OpenAI, Anthropic). Met.
- A2 AI growth on track: AI revenue growing 50%+ a year and the fiscal 2027 outlook of about $115B intact. Latest: $16.7B, +221%; Q4 guide about $21.7B. Met.
- A3 Margins: adjusted gross margin 70%+ and free cash flow margin 40%+. Latest: 75% (Q4 guided about 73%) and 46%. Met.
- A4 Price: add 10% at or below $383 (base DCF value); add 25% at or below $306; add 50% at or below $255. Latest price: $341.60 (Nov 17). Met for the 10% level.
Full exit (thesis broken):
- X1 A top-3 XPU customer moves its next chip generation to another partner (Marvell, MediaTek) or in-house. This is an event: no 2-quarter wait.
- X2 AI revenue growth below 20% a year for 2 quarters.
- X3 Adjusted gross margin below 68% for 2 quarters while management cites pricing pressure.
- X4 A customer financing guarantee is called, or Anthropic or OpenAI cannot fund their commitments. This is an event: no 2-quarter wait.
Trim or sell (business fine, price grossly overvalued):
- T1 Trim: price 50%+ above base DCF value, above $575 (base $383), after re-running the DCF. Latest: $341.60, about 41% below. Not triggered.
- T2 Sell: price 100%+ above base DCF value, above $766. Not triggered.
Position size:
- P1 Warning only: above 30% of the portfolio. Latest: 35.94%. Rebalance with new cash; not a sell reason.
Immediate review (not an exit by itself):
- R1 Hock Tan leaving; a customer naming a second chip partner; export-control action against Broadcom; a large Nvidia Spectrum-X networking win at a Broadcom customer.
Warnings to watch:
- W1 AI networking revenue falling year on year. Latest: about $4.5B in Q3 (27% of AI revenue).
- W2 Fiscal 2027 AI outlook (about $115B) cut or fiscal 2028 (about $230B) withdrawn.
- W3 Free cash flow margin below 40%. Latest: 46%.

### AMZN (set Nov 18, 2026; latest values from Q3 2026, reported Oct 29; Q4 due about Feb 4, 2027)
Add (all four must hold):
- A1 AWS growth: AWS revenue growing 40%+ a year. Latest: 39.3% (6th straight quarter of acceleration; guided above 40% in 2027 and 2028). Not met, 0.7 points short.
- A2 AWS margin: AWS operating margin 35%+. Latest: 38.7%. Met.
- A3 Cash flow turning: free cash flow (12 months) improving toward positive as capex growth slows. Latest: -$42.4B (was +$14.8B a year ago). Not met.
- A4 Price: add 10% at or below $300 (base DCF value); add 25% at or below $240; add 50% at or below $200. Latest price: $267.74 (Nov 18). Met for the 10% level.
Full exit (thesis broken):
- X1 AWS growth below 30% for 2 quarters while capex keeps rising.
- X2 AWS operating margin below 30% for 2 quarters as depreciation rises.
- X3 The FTC trial forces a break-up or major remedies. This is an event: no 2-quarter wait.
- X4 Anthropic or OpenAI cuts its AWS commitment materially. This is an event: no 2-quarter wait.
Trim or sell (business fine, price grossly overvalued):
- T1 Trim: price 50%+ above base DCF value, above $450 (base $300), after re-running the DCF. Latest: $267.74, about 41% below. Not triggered.
- T2 Sell: price 100%+ above base DCF value, above $600. Not triggered.
Position size:
- P1 Warning only: above 30% of the portfolio. Latest: 11.51%. OK.
Immediate review (not an exit by itself):
- R1 Andy Jassy or Matt Garman leaving; Anthropic IPO and the value of Amazon's stake; Trainium external chip sales starting (positive); the 2027 capex guide (Feb 2027); the FTC trial starting.
Warnings to watch:
- W1 Free cash flow getting more negative for 2 quarters. Latest: -$42.4B.
- W2 AWS backlog falling quarter on quarter. Latest: $578B.
- W3 AWS losing cloud share. Latest: about 26% (Synergy), down from 28-32% in 2025.

### NVDA (set Nov 19, 2026; latest values from Q3 fiscal 2027, reported Nov 17; Q4 due late Feb 2027)
Add (all four must hold):
- A1 Platform lead: data center revenue growing 40%+ a year and guidance met or beaten. Latest: $107.6B, +110%; Q3 beat; Q4 guide $130B. Met.
- A2 Margins: gross margin 70%+. Latest: 74.8% (Q4 guided 71-72%). Met.
- A3 Leadership on track: yearly product cadence on schedule, no adverse finding from the board investigation, permanent CEO search progressing. Latest: Vera Rubin NVL72 shipped; interim CEO Colette Kress (also CFO); no permanent CEO. Partly met.
- A4 Price: add 10% at or below $198 (base DCF value); add 25% at or below $158; add 50% at or below $132. Latest price: $150.96 (Nov 18). Met for the 25% level.
Full exit (thesis broken):
- X1 Gross margin below 70% for 2 quarters.
- X2 Data center revenue growth below 20% a year for 2 quarters.
- X3 The next chip generation is delayed 2+ quarters, or a wave of senior engineers leaves. This is an event: no 2-quarter wait.
- X4 A major AI lab or hyperscaler moves frontier-model training mostly off Nvidia. This is an event: no 2-quarter wait.
Trim or sell (business fine, price grossly overvalued):
- T1 Trim: price 50%+ above base DCF value, above $297 (base $198), after re-running the DCF. Latest: $150.96, about 49% below. Not triggered.
- T2 Sell: price 100%+ above base DCF value, above $396. Not triggered.
Position size:
- P1 Warning only: above 30% of the portfolio. Latest: 18.97%. OK.
Immediate review (not an exit by itself):
- R1 (also G1) Board investigation findings about Jensen Huang; a permanent CEO named; new export limits; any cut to the 2027 capex plans of Amazon, Microsoft, Alphabet or Meta.
Warnings to watch:
- W1 Gross margin trend. Latest: 74.8%, guided 71-72% for Q4 because of memory costs.
- W2 Hyperscalers' share of data center revenue. Latest: slightly over 50%.
- W3 Custom chips taking inference work (Broadcom, Google TPU, Amazon Trainium).

## Research snapshot (goes out of date; update after each earnings report)
- AVGO, DCF of Nov 13, 2026: optimistic $732, base $383, pessimistic $163 per share, at a 10.95% discount rate. Base case assumes management's AI revenue outlook of about $115B in fiscal 2027 and $230B in fiscal 2028 is met. Monte Carlo median about $364; at the $341.60 price (Nov 17) about 60% chance the value is above the price. Risk score 2.29 of 5 (lower risk); highest risks are industry and external (AI spending cycle, all chips made by TSMC in Taiwan) and customer concentration (about six customers; about $72B of customer financing guarantees). Next results Dec 9, 2026; Q4 guide: revenue about $34.8B, AI revenue about $21.7B.
- NVDA, DCF updated Nov 19, 2026 for Q3 fiscal 2027: optimistic $411, base $198, pessimistic $86 per share, at a 14.31% discount rate. Base case assumes 2030 data-center capex of $2.5T and a 40% Nvidia share. Monte Carlo median about $196; at $150.96 about 82% chance the value is above the price. The model does not include leadership risk (Jensen Huang resigned Nov 12) or the falling margin guide. Risk score 2.21 of 5; highest risks are industry and external (AI capex cycle, China rules, TSMC) and governance (5 of 5). Next results late Feb 2027; Q4 guide: revenue $130B, gross margin 71-72%.
- AMZN, DCF on normalized earnings: optimistic $443, base $300, pessimistic $169 per share, at a 10.46% discount rate (EPS growth 30% / 23% / 13% for years 1-5). Monte Carlo (rebuilt Nov 18) median about $286; at $267.74 about 64% chance the value is above the price. The price implies about 20% EPS growth a year for 5 years. Risk score 2.46 of 5; highest risks are industry and external (FTC trial early 2027, AI capex cycle) and operations (about $220B capex, free cash flow -$42.4B). Next results about Feb 4, 2027; Q4 guide: sales $240-247B, operating income $28.5-33.5B.
- PLTR, DCF of Nov 17, 2026: optimistic $314, base $124, pessimistic $37 per share, at an 11.73% discount rate (beta 1.62, 2,409M shares). Monte Carlo median about $114; about 14% chance the value is above the $160.39 price. The price implies about 37% free cash flow growth a year for 5 years (about $40B of revenue in 2031). Risk score 2.50 of 5 (medium); highest risk is valuation. Next results early February 2027; Q4 guide: revenue $2.649-2.653B.

## What counts as urgent
Business model or strategy change, CEO or senior management change, fraud allegations, accounting restatements, regulator charges or an auditor resigning (rule G1), large insider selling, a key customer won or lost, guidance changes, regulation or legal action against the company, major deals or dilution, and any news that reports a metric used in my entry and exit rules (for example net retention, customer counts, margins, contract wins or losses). A price move on its own is not urgent, and neither is macro or geopolitical news or crash predictions; price levels in my rules (T1, T2 and the add levels) are checked in the weekly summary.
