# Income search 2026-12-19 — running notes (rules: memory feedback-income-search-2026-12-19.md)
Bar: ≥ $10k/mo combined, ≤ $100/wk start, clean trend 1-2 wk, real $ by day 30, no people contact, AI-automated, old exclusions kept.

## Screened today
1. Search arbitrage / RSOC (paid ads → content page with Google AFS related-search feed): CLOSED.
   Google pulled parked domains (Feb 2026), RAF gating since 2025-08-25 cut RPM 30-60% for non-qualified publishers,
   ~4,200 RSOC suspensions in 6 months (+31% YoY), AI landing pages under stricter review; feeds via providers (Tonic, System1 — now delisted to OTCQB);
   operators quote ≥ $20k working capital. $100/wk can't test it and the margin needs $40-70k/mo spend for $10k profit.
2. Code-bounty / agent-task marketplaces: still closed (§895-896, §1101); Nov-2026 audit: whole agent-marketplace sector settled ≈ $250 ever.
3. Newsletter paid-recommendation arbitrage (SparkLoop Partner Network / beehiiv Boosts, buy subscribers with ads):
   ≈ $1.0 net per new subscriber (30% pick × 1.5 × $3 × 0.765), 10-14 day screening + monthly payout; Meta CPL for US subs ≈ $1-3 → break-even at best. CLOSED as a stand-alone.
4. Allora Network (decentralised AI forecasting, ALLO $0.178): best topic ≈ 460 ALLO/day ≈ $82/day split by 5-8 models; mainnet whitelist via Forge
   competitions; only 3 Forge contests ever (50k/75k/100k ALLO, Apr-Sep 2026), none since. ≈ $300-500/mo ceiling. CLOSED.
5. On-chain liquidation bots: protocols now auction liquidations (Aave SVR / OEV), searchers in gas wars; no evidence of fast small-bot income. Low.
6. Clipping (Content Rewards, ex-Whop): 708 campaigns (10-14 snapshot): median ≈ $1 / 1k views, 10% fee, per-clip min (~2k views) and cap (~$200),
   ≈ 10-day settle; $1.39M spent across all listings; typical clipper ≈ $27/campaign. $10k/mo needs ≈ 11M paid views/month. Fast first $ (≈ 2 wk) but small. LOW-MID.
7. iOS subscription app + Apple Search Ads: US CPI ≈ $1.8 median, install→paid ≈ 1.9% → ≈ $67 per paying US sub; $400/mo spend ≈ 6 subs/mo. Fails day-30 scale. LOW.
8. Civitai creator program: whole pool ≈ $26.9k/mo (June 2026), Creator Score ≥ 10-40k gate. CLOSED.
9. Recall agent trading competitions: sporadic, 1,000+ teams, RECALL-token prizes now. CLOSED.
10. **Bulenox Fast Track (parked lead, forward test kept running): 57 sessions 09-30→12-18 OUT OF SAMPLE**
    50K MNQ day: 13 accounts, 4 payouts, net +$3,711 (+$5.5k/84); 100K MNQ day: net +$5,792 (+$8.5k/84, 2.25 accts/payout);
    100K MGC London +$2,830; 100K NKD Tokyo dollar-week +$8,399 (54 sessions); 100K MNQ full / MGC full NEGATIVE (−$4.3k / −$2.0k).
    Terms re-read 12-19 from bulenox help API: unchanged (list $338/$488/$648/$788; 100K: $4k trail locks at +$100, first goal $6k, then $3k;
    caps $2.5k (1-3) / $3k; consistency 20/25/30%; 90/10; payouts same day if requested before 12:01 CT; flat by 15:59 CT; ≤ 5 Master-level accts).
    Discount: site coupon "BULENOX" = "best available"; PROPSECRETS 40% (Nov). Bots need written approval → manual bracket at the open.
11. Prop-firm stacking (the only route found that reaches $10k): instant/no-eval and cheap-eval futures plans at ~10 firms (propfirmedge Dec-19 data).
    A121 engine, 50K, per 84-session run per slot, chosen on one era → read on the other (scratchpad sim/run_new_firms.py):
    - REF Bulenox FT 50K Opt1 90% at $292.80 (40% off): +$3,526 / +$5,088
    - Tradeify Lightning 50K $344.40 (EOD $2k, DLL $1,250, 20/25/30%, caps $2k→$2.5k): +$1,228..+$2,808
    - LucidDirect 50K $360.50 (EOD $2k, DLL $1,200, 20%, 5 payouts): +$763 / +$838
    Official LucidDaily rules (support.lucidtrading.com, Nov-Dec 2026): eval $3k target, $2k MLL, 50% consistency, intraday or EOD; funded intraday
    trail locks at $50,100 once > $52,100; payout = everything above $52,100 buffer (min $500), any day, 90%, no consistency; max daily sim profit $8k (→ live);
    live move pays ≤ $15k of sim profit total; red-folder USD news = hard breach (flat ±1 min); **automated systems + trade copiers permitted**.
    TradeDay Quick Pay (official freshdesk): eval $3k/5 days/30% consistency; funded intraday TMD on GROSS profit (keeps trailing after payouts),
    no buffer, $250 min, split 50% below $4k current profit / 80% above; max 5 funded sim; copy trading allowed.
    - LucidDaily 50K eval ($70 DLL / $94 no-DLL): −$114..+$741 → weak (eval 50% consistency was run at 40%: slightly optimistic). NOT worth it.
    - **TradeDay Quick Pay Intraday 50K ($49 eval)**: +$1,683 / +$2,319 at 50% split (realistic: payouts leave < $4k current profit),
      +$3,121 / +$4,239 at 80% (upper bound). Engine assumes the funded trail locks at +$100 (TradeDay trails on GROSS → treat as upper-ish).
      Own bots on supported platforms allowed; bought bots/VPS/API banned; copy trading allowed; max 5 funded sim.
    - Apex 4.0 Intraday 50K ($95): −$148..+$679 → ≈ 0. NOT worth it.
    - TradeDay QP Intraday 100K ($99, 50% split): +$759..+$1,504 → weaker than the 50K; use 50K. (TradeDay TMD freezes at the starting balance — engine's +$100 lock ≈ right.)
    - MFF Rapid 50K ($105 one-time per propfirmedge; may rebill monthly): −$123..+$1,424 → unstable, ≈ 0.
    - TradeDay 100K at 80% split: +$2,780 / +$3,786 (upper bound).
    SUMMARY per 50K slot per month (84 sessions ≈ 4 months): Bulenox FT ≈ $0.9-1.3k (forward ≈ $1.4k; 100K forward ≈ $2.1k),
    TradeDay QP ≈ $0.4-0.6k (50% split) … $0.8-1.1k (80%), Tradeify Lightning ≈ $0.3-0.7k, LucidDirect ≈ $0.1-0.3k; MFF Rapid / LucidDaily / Apex ≈ 0.
    Full build-out ≈ 5 Bulenox 100K ($3.9-6.6k/mo, A142) + 5 TradeDay 50K ($2-3k) + 5 Tradeify Lightning ($1.5-3.5k) ≈ $7-13k/mo, all ONE correlated bet (MNQ long bracket) unless markets are mixed.
    CAVEATS for stacking: Tradeify — personal bots OK with proof of sole ownership, NOT shared/commercial, and a bot may not run across multiple prop firms;
    Lightning cap reported 5 funded (unverified). Bulenox — bots need written approval, max 5 Master-level accounts. TradeDay — own bots on supported platforms,
    max 5 funded sim, 1 user per household. Lucid — automated systems + copiers permitted. A single manual bracket placed on each firm's platform at 8:30 CT
    (≈ 10-15 min/day) avoids every bot rule.

## 12. More direct-to-funded 50K plans (A121 engine, third-party terms, payout goals assumed $3k→$2k) — 12:30 PM CT
| Plan | era-swapped $/84 sessions/slot |
|---|---|
| DayTraders Straight-to-Funded 50K ($337, EOD $2.5k, no DLL, 20 % cons., 100 % split) | **+$3,291 / +$4,302** (≈ Bulenox) — terms MUST be verified |
| TopOne Ignite 50K ($199, EOD $2k, DLL $1k, 15 %) | +$1,184 / +$1,546 |
| FundedNext Direct 50K ($150, cap $1.2k) | +$824 / +$1,579 |

## 13. DayTraders.com — OFFICIAL terms read 12-19 (help centre articles dated 10-22/10-27)
- **Automation policy (17704087): bots, AI, scripts, VPS and trade copiers ALLOWED, incl. copying to accounts at other firms**; no HFT, no hedging, no exceeding contracts. Best automation policy found.
- S2F 50K: $342 Rithmic / $337 ArcTrader; EOD $2.5k trail stops at start; DLL $1,250 (pause); 10 QDays ≥ $200 between payouts; targets $3.5k/$3k/$2.5k; cap $2k/request; 20 % cons/cycle; 100 % split; max 5 S2F.
  - Engine (official): **+$723 / +$1,374 per 84** (the third-party +$3.3–4.3k was wrong terms) → weak.
- **S2L Core ("Straight to Live")**: eval $179 Rithmic / $174 ArcTrader one-time, no time limit, unlimited evals; $3k target, $2k intraday trail, DLL $1k, 8 QDays ≥ $200, 25 % consistency.
  - Live account (REAL brokerage, 1–5 business days to set up): 1 contract (10 micros), $2k intraday trail locks at start once peak ≥ +$2k, DLL $1k, payouts after lock of anything above +$1k buffer, uncapped, $500 min, daily processing, **80/20, no consistency, no QDays**. Scaling on request.
  - Up to 5 live accounts but **only ONE tradeable at a time** (next unlocked when the current one locks or breaches); when live, all DayTraders sim accounts are closed.
  - Engine (approx.; 8 QDays ≈ 8 min days): **+$6,889 / +$9,496 per 84 sessions** (1 slot). Strict version running.
- Minimum activity: lifetime accounts need ≥ 4 days ≥ min daily profit per rolling 30 days.

## 14. Bulenox Momentum (official help items 653–693, 12-19)
- 50K Opt 1: $143 list (~$93 with code EDG), one-time, $3k target, $2k intraday trail, no DLL, no min days, no eval consistency; free activation.
- Master: 5 qualifying days ≥ $150/cycle, 35 % consistency, first payout needs balance ≥ $53k, reserve $2k must remain, caps $1.5k/$2k/$2.5k/$3k, later cycles need +$2k new profit, min $1k.
- **Shares the 5-Master cap with Fast Track** → competes for the same slots.

## 15. OUT-OF-SAMPLE minute replay of the eval plans (forward window 09-30 → 12-18, 57 RTH sessions, long at 09:30 ET)
Scratch engine `fwd2phase.py` (A122 bar logic generalised to eval → funded; validated: reproduces A122 Fast Track 50K exactly, 13 bought / 4 payouts / +$3,711).
| Plan (trade as chosen by A121 unless noted) | start 09-30 net | mean over 32 start dates |
|---|---|---|
| Bulenox Fast Track 50K (reference, no eval) | **+$3,711** | +$1,995 / 42 sess |
| Bulenox Fast Track 100K (A124, forward report) | **+$5,792** | — |
| Bulenox Momentum 50K ($93), eval 300/650 | −$372 (never passed; 3 eval blowups) | −$291, 0 % passed |
| Momentum, eval 650/1300 or 650/2000 | −$930 / −$1,116 | 100 % passed, 0 % paid |
| DayTraders S2L Core ($174), eval 300/650 | −$696 | −$544, 0 % passed |
| S2L, eval 650/1300 (in-sample pick!) | +$1,041 (2 payouts) | +$1,465 |
| TradeDay QP 50K ($49), A121 pick (eval 650/2000, funded 1500/2000 5 MNQ) | −$686 (4 passes, each funded blown next day) | −$612 |
| TradeDay QP 50K, funded = FT trade 650/2000 3 MNQ | +$606 (4 payouts) | +$680 |
**Read:** in this (choppy) window only the no-eval Fast Track kept its sim value; eval-based plans (Momentum, S2L, TradeDay) are sim-positive on 2010-26 but NOT confirmed forward. 57 sessions is small, but the ranking stands: Fast Track = proven core; others = small add-ons to paper-trade first.

## 16. HyroTrader (crypto perps prop) — NEW lead, 12-19 ~1:10 PM CT
**Terms** (hyrotrader.com home + trading-rules 12-19; Phidias review 11-03; PTV changelog 11-05):
- US residents OK via HyroTrader's own **Hyro** platform (Bybit/BloFin/Tealstreet/Tiger routes NOT for US). Bots, scripts and **AI agents allowed** (agent token on Hyro); strategy must be your own; no HFT/martingale/cross-account hedging.
- One-Step: 10 % target, **static** max loss 8 % (homepage today; 6 % before 11-05), daily loss = start-of-day equity − 4 % of start; no single day > 40 % of target; ≥ 3 days; price is a **deposit refunded with the first payout**; sizes 5K–200K at $69/$129/$299/$499/$749/$1,299 (code HYRODISCOUNT −10 %).
- Funded: same static limits; notional ≤ 2× start, margin ≤ 25 %; **each payout ≤ 5 % of start, then the account resets to start** (cushion restored); 80 % split (→ 90 % discretionary); paid in USDT/USDC within 24 h; min $100 after split.
- Caps: $400k in challenges + $200k funded per trader. All simulated (no live stage). $9.3M paid since 2023 (avg $1,567). Rules changed twice in Oct–Nov 2026 → rule-change risk.
**Zero-edge minute replay** (`simcode/hyro_sim.py`, Binance BTCUSDT perp 1-minute 2022-01 → 2026-11; one OCO trade per UTC day at 2× notional; take ≤ 3.9 %/day in eval, to +5 % funded; stop inside the 4 % daily limit; taker fees 0.055 %/side + 0.02 % slip; worst order inside a bar; 1 idle day after pass/payout):
| Size | 8 % floor, net $/30 d per slot (long / short / alternate; 2022-23 | 2024-26) | 6 % floor |
|---|---|---|
| 10K ($116) | +26/+151/+152 | +154/+323/−28 (mean ≈ +$130) | mean ≈ −$20 |
| 25K ($269) | +117/+422/+418 | +430/+850/−22 (mean ≈ +$370) | mean ≈ 0 |
| 100K ($674) | +1,461/+2,532/+2,398 | +2,594/+4,192/+828 (mean ≈ **+$2.3k**) | mean ≈ +$1.2k |
Pass rate 23–38 %; ≈ 1 payout per funded account. Not yet: random-side placebo, other coins, forward test. Diversifies vs MNQ (BTC, 24/7).
- **Robustness (random side, 8 seeds, 8 % floor):**
  - BTC 100K, K=2: +$1,987 (2022-23) and +$2,584 (2024-26) per 30 d. Every seed positive; min +$475.
  - BTC 100K, K=1.5: +$2,025 and +$1,657.
  - BTC 25K: +$275 to +$449.
  - **ETH 100K, K=2: +$4,014 (2024) and +$3,286 (2025-26).** Every seed positive; K=1.5 gives ≈ +$3.4k.
  - ETH 25K: +$576 to +$783.
- **Day 30 on $100/week:** a 15–35 % chance of any payout, median $0, mean ≈ $270–340.
- **6-month reinvest ramp:** median −$410/month; mean +$1.2–3.7k/month from month 2; P(≥ $10k in a month) ≈ 5–12 %.
- Crypto Fund Trader (US via Match-Trader; bots OK) is a multi-asset CFD-style firm (6 % max, a 50 % split at level 1, a trailing drawdown on some programs). It is close to the forex props the user set aside in §131, so it was not simulated.
- **HyroTrader due diligence:**
  - TheTrustedProp lists no payout-denial reports; its trust score is 38/100 (not verified).
  - Trustpilot ≈ 4.9, with reviews praising fast payouts.
  - PropScorer (an affiliate-heavy source) cites early-2026 complaints: IP bans, a denied withdrawal, and the max loss cut from 10 % to 6 % without notice.
  - Rules have changed three times in 2026. **Main risk = rule changes and discretionary denials.** No live stage at all.

## RANKED SUMMARY (12-19, ~1 PM CT)
1. **Bulenox Fast Track (MNQ 08:30 CT bracket; 100K preferred)**
   - Only plan confirmed out of sample: 50K +$3.7k and 100K +$5.8k over 57 sessions.
   - $293 / $389 per account (code EDG, 40 %); at most 5 Master accounts; manual brackets (bots need written approval).
   - Full build-out ≈ $3.9–6.6k/month.
2. **HyroTrader One-Step 100K (BTC/ETH perps, zero-edge daily OCO)**
   - Sim only, but robust: random side, 2 coins, 2 eras.
   - +$1.7–4.0k per 30 days per slot; refundable $674 deposit (code −10 %); full API/AI-agent automation allowed; US OK via the Hyro platform.
   - Caps: $200k funded / $400k in challenges.
   - Rule-change risk. Diversifies vs MNQ.
3. **DayTraders S2L Core ($174)**
   - Sim +$6.5–9.5k per 84 sessions for 1 live slot; forward window ≈ −$0.7k with the chosen trade.
   - Bots/copiers allowed.
4. **TradeDay Quick Pay 50K ($49 eval)**: sim +$1.7–2.3k per 84; forward ≈ −$0.7k to +$0.6k. Cheapest lottery ticket.
5. **Bulenox Momentum 50K ($93)**: sim +$4.7–6.6k per 84; forward −$0.3 to −$1.1k; shares the 5-Master cap with Fast Track.
6. Tradeify Lightning (+$1.2–2.8k sim; bots can't run across firms), LucidDirect (+$0.5–1.4k).
7. Clipping: $100–1.5k/month side income with manual posting; low.
8. Closed: RSOC, SparkLoop, iOS apps, Allora, liquidation bots, Civitai, Recall, agent marketplaces, Apex/MFF/LucidDaily (≈ 0), DayTraders S2F (+$0.7–1.4k official), FundedNext/TopOne direct (≈ +$1k), forex/CFD props (§131, user declined).
**Budget truth:** at $100/week every route is a lottery in month 1 (P(any payout by day 30) ≈ 20–35 %, median $0). $10k/month needs ≈ 5 Bulenox 100K + 2 Hyro 100K slots, funded from payouts — a multi-month ramp. P(≥ $10k/month by month 6) is ≈ 10 % from $100/week alone.
- **HyroTrader size and plan checks** (random side, 8 seeds; $ per 30 days per slot):
  - One-Step 50K ($449): BTC +$747 / +$1,073; ETH +$1,761 / +$1,369.
  - Value rises with size: 10K ≈ +$130, 25K ≈ +$0.3–0.8k, 50K ≈ +$0.75–1.8k, 100K ≈ +$1.7–4.0k.
  - **Two-Step is worse** (100K: BTC +$1,109 / +$5, ETH +$1,668 / +$826, with negative seeds; 25K ≈ 0) → use One-Step.
