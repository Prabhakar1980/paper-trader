# US lessons log

Read this before every US run, together with ../lessons.md (the ASX lessons apply here too). Newest at the bottom. Process errors carry a fix; bad luck is a single line.

## 2026-11-25 (US day 1, setup on 27 Nov Sydney time)
- US book opened at US$50,000 on the 25 Nov US close, at Prabhakar's request: separate account, same rulebook, SPY benchmark from $716.70.
- Universe: S&P 500 constituents (us/universe.csv, 503 names, with GICS sector and sub-industry for the rule 6 check).
- Market filter (rule 11) shut from the first day: S&P 500 closed 7183 below its 50-day EMA 7521. No candidates reviewed, no orders placed; 8 gate-shut names (CB, KO, AEE, MCK, PG, CAH, HLT, WRB) went to the shadow journal.
- Watch: US companies report quarterly and most pay quarterly dividends, so rule 14 (results and ex-dividend dates) will block far more US candidates than ASX ones. That is the rule working, not an error.

## 2026-11-26 (Thanksgiving, US market closed)
- `update` processed no bar (last processed 25 Nov). No positions, no orders, nothing to review; candidates not run. Next session is Friday 27 Nov (half day, 1pm New York close).

## 2026-11-27 (half day, 1pm New York close)
- No closed trades; nothing to tag. No positions, no pending orders.
- Market filter (rule 11) shut for a second session: S&P 500 closed 7297.5 below its 50-day EMA 7511.9 (7183 → 7298; gap to EMA narrowed from 338 to 214 points). No candidates reviewed, no orders placed; 8 gate-shut names (COST, BDX, MCK, EG, CAH, BRK.B, RSG, MSCI) went to the shadow journal. `candidates` run once only.
- Shadows from 25 Nov: KO and PG no fill (traded through only before 10:30); CB, AEE, MCK, CAH, HLT cancelled on the open filter after a gap-up. No shadow closes yet.

## 2026-11-30
- No closed trades; nothing to tag. No positions, no pending orders.
- Market filter (rule 11) shut for a third session: S&P 500 closed 7344.7 below its 50-day EMA 7505.4 (7183 → 7298 → 7345; gap to EMA narrowed to 161 points). No candidates reviewed, no orders placed; 8 gate-shut names (MCK, COST, MRSH, BRK.B, MMM, RSG, EG, ADP) went to the shadow journal. `candidates` run once only.
- Shadows: KO (10:30), WRB (10:34) and CAH (10:30) filled; PG, COST, BDX, MCK, EG, BRK.B, RSG, MSCI cancelled on the open filter after a gap-up. 11 market-filter shadows live, none closed.
- SPY line US$51,132; account US$1,132 behind by holding cash while the market recovers. Not evidence either way.

## 2026-12-01
- No closed trades; nothing to tag. No positions, no pending orders.
- Market filter (rule 11) shut for a fourth session: S&P 500 closed 7404.2 below its 50-day EMA 7501.4 (7183 → 7298 → 7345 → 7404; gap to EMA narrowed to 97 points). `candidates` run once: 503 scanned, 501 passed the stock gates, 79 shortlisted; none reviewed, no orders placed. 8 gate-shut names (AIZ, NDAQ, STE, UPS, DRI, SPG, ICE, WEC) went to the shadow journal.
- Shadows: COST (12:59), MMM (10:30), RSG (10:35) and ADP (10:30) filled; MCK, MRSH, EG cancelled on the open filter after a gap-up. 16 market-filter shadows live, none closed, so no conclusion.
- SPY line US$51,559; account US$1,559 behind by holding cash while the market recovers. Not evidence either way; the filter is a fixed rule.

## 2026-12-02
- No closed trades; nothing to tag. No positions, no pending orders.
- Market filter (rule 11) shut for a fifth session: S&P 500 closed 7401.3 below its 50-day EMA 7497.5 (7183 → 7298 → 7345 → 7404 → 7401; first pause in the recovery, gap to EMA 96 points). `candidates` run once: 503 scanned, 501 passed the stock gates, 89 shortlisted; none reviewed, no orders placed. 8 gate-shut names (AIZ, APD, COR, GEHC, ROP, PG, GILD, MRSH) went to the shadow journal.
- Shadows: BRK.B no fill (traded through only before 10:30); AIZ, NDAQ, STE, UPS, DRI, SPG, ICE, WEC cancelled on the open filter after a gap-up. 16 market-filter shadows live, none closed, so no conclusion.
- SPY line US$51,546; account US$1,546 behind by holding cash. Not evidence either way; the filter is a fixed rule.

## 2026-12-03
- No closed trades; nothing to tag. No positions, no pending orders.
- Market filter (rule 11) shut for a sixth session: S&P 500 closed 7406.0 below its 50-day EMA 7493.9 (7183 → 7298 → 7345 → 7404 → 7401 → 7406; gap to EMA 88 points). `candidates` run once: 503 scanned, 501 passed the stock gates, 94 shortlisted; none reviewed, no orders placed. 8 gate-shut names (AEE, ROP, PG, STE, NDAQ, GILD, MA, V) went to the shadow journal.
- Shadows: BRK.B, AIZ, GEHC and MRSH filled at 10:30; COR no fill (traded through only before 10:30); APD, ROP, PG, GILD cancelled on the open filter after a gap-up. 20 market-filter shadows live, none closed, so no conclusion.
- SPY line US$51,568; account US$1,568 behind by holding cash. Not evidence either way; the filter is a fixed rule.

## 2026-12-04
- No closed trades; nothing to tag. No positions, no pending orders.
- Market filter (rule 11) shut for a seventh session: S&P 500 fell to 7297.1, below its 50-day EMA 7486.2 (7183 → 7298 → 7345 → 7404 → 7401 → 7406 → 7297; the recovery reversed, gap to EMA widened from 88 to 189 points). `candidates` run once; none reviewed, no orders placed. 8 gate-shut names (AEE, ROP, PG, MCK, NDAQ, GILD, MA, V) went to the shadow journal.
- Shadows: COR, AEE, ROP, PG, STE, NDAQ, GILD, MA, V cancelled on the open filter after a gap-up; COST and AIZ stops moved to breakeven. 19 market-filter shadows live, none closed, so no conclusion.
- SPY line US$50,794 (down 1.5% on the day); account US$794 behind by holding cash, the gap halved as the index fell. Not evidence either way; the filter is a fixed rule.

## 2026-12-07
- No closed trades; nothing to tag. No positions, no pending orders.
- Market filter (rule 11) shut for an eighth session: S&P 500 fell again to 7222.5, below its 50-day EMA 7475.8 (… 7406 → 7297 → 7223; gap to EMA widened from 189 to 253 points). `candidates` run once; none reviewed, no orders placed. 8 gate-shut names (DRI, ICE, AEE, CNP, MTD, EW, NDAQ, MCK) went to the shadow journal.
- Shadows: AEE, ROP, PG, MCK, NDAQ, GILD, MA, V cancelled on the open filter after a gap-up; BRK.B stop moved to breakeven. 19 market-filter shadows live (11 positions, 8 orders), none closed, so no conclusion.
- SPY line US$50,310; account US$310 behind by holding cash, the gap narrowing as the index falls. Not evidence either way; the filter is a fixed rule.

## 2026-12-08
- No closed trades; nothing to tag. No positions, no pending orders.
- Market filter (rule 11) shut for a ninth session: S&P 500 closed 7257.1 below its 50-day EMA 7467.2 (… 7297 → 7223 → 7257; small bounce, gap to EMA narrowed from 253 to 210 points). `candidates` run once; none reviewed, no orders placed. 8 gate-shut names (GILD, MSI, CB, EW, MA, LMT, DHR, YUM) went to the shadow journal.
- Shadows: AEE filled at 10:30; DRI, ICE, CNP, EW, NDAQ cancelled on the open filter after a gap-up. 22 market-filter shadows live (12 positions, 10 orders), none closed, so no conclusion.
- SPY line US$50,534; account US$534 behind by holding cash. Not evidence either way; the filter is a fixed rule.

## 2026-12-09
- No closed trades; nothing to tag. No positions, no pending orders.
- Market filter (rule 11) shut for a tenth session: S&P 500 closed 7258.1 below its 50-day EMA 7459.0 (… 7297 → 7223 → 7257 → 7258; flat, gap to EMA narrowed slightly from 210 to 201 points). `candidates` run once: 503 scanned, 500 passed the stock gates, 87 shortlisted; none reviewed, no orders placed. 8 gate-shut names (ICE, SPG, CNP, MTD, AMGN, PG, YUM, MCK) went to the shadow journal.
- Shadows: first closes. GEHC and AEE stopped, BRK.B stopped at breakeven (market-filter shadows now 3 closed, 0% win, avg -0.66R, 20 live). GILD and EW filled after 10:30; LMT no fill (before 10:30 only); MTD, MCK, MSI, CB, MA, DHR, YUM cancelled on the open filter after a gap-up. Three closes is far too few to read; early sign the filter is protecting rather than costing.
- SPY line US$50,562; account US$562 behind by holding cash. Not evidence either way; the filter is a fixed rule.

## 2026-12-11 (covers the 10 and 11 Dec sessions; no run was made after 10 Dec)
- No closed trades; nothing to tag. No positions, no pending orders.
- Market filter (rule 11) shut for a twelfth session: S&P 500 fell to 7066.2, below its 50-day EMA 7428.1 (… 7257 → 7258 → 7066; gap to EMA widened from 201 to 362 points, the widest so far). `candidates` run once: 503 scanned, 500 passed the stock gates, 48 shortlisted; none reviewed, no orders placed. 8 gate-shut names (COR, AMT, VMRK, GD, NDAQ, MSI, MA, V) went to the shadow journal.
- Shadows: WRB stopped, COST gap-stopped, AIZ breakeven stop, CNP filled and stopped the same day; SPG, MTD, PG, YUM, MCK, LMT filled; ICE cancelled on the open filter. Market-filter shadows now 7 closed, 0 wins, avg -0.56R, 23 live. Still under the 10-close threshold, but the blocked trades are losing, which supports the filter.
- SPY line US$49,204; account US$796 ahead by holding cash as the index fell. Not evidence either way; the filter is a fixed rule.

## 2026-12-14
- No closed trades; nothing to tag. No positions, no pending orders.
- Market filter (rule 11) shut for a thirteenth session: S&P 500 fell to 6984.6, below its 50-day EMA 7410.7 (… 7258 → 7066 → 6985; gap to EMA widened from 362 to 426 points, the widest so far). `candidates` run once: 503 scanned, 500 passed the stock gates, 39 shortlisted; none reviewed, no orders placed. 8 gate-shut names (LYV, AMT, AMGN, AWK, COR, ICE, WELL, VMRK) went to the shadow journal.
- Shadows: GILD gap-stopped; MA filled at 10:46; AMGN expired unfilled; COR, AMT, VMRK, GD, NDAQ, MSI cancelled on the open filter after a gap-up. Market-filter shadows now 8 closed, 0 wins, avg -0.63R, 23 live. Two more closes reach the 10-close threshold; so far the blocked trades keep losing, which supports the filter.
- SPY line US$48,656; account US$1,344 ahead by holding cash as the index fell. Not evidence either way; the filter is a fixed rule.

## 2026-12-15
- No closed trades; nothing to tag. No positions, no pending orders.
- Market filter (rule 11) shut for a fourteenth session: S&P 500 fell to 6893.5, below its 50-day EMA 7390.4 (… 7066 → 6985 → 6894; gap to EMA widened from 426 to 497 points, the widest so far). `candidates` run once: 503 scanned, 500 passed the stock gates, 23 shortlisted; none reviewed, no orders placed. 8 gate-shut names (AWK, AMT, LYV, VMRK, WELL, VZ, DPZ, MCD) went to the shadow journal.
- Shadows: RSG and LMT stopped, SPG stopped before 10:30, MTD gap-stopped; V, ICE (10:30) and COR (10:46) filled; LYV, AMT, AMGN, AWK, WELL, VMRK cancelled on the open filter after a gap-up. Market-filter shadows now 12 closed, 0 wins, avg -0.79R, 21 live. Past the 10-close threshold: every blocked trade so far has lost, so the filter is protecting the account. Not a tuning matter (rule 11 is fixed); note for the 30-trade review.
- SPY line US$48,038; account US$1,962 ahead by holding cash as the index fell. Not evidence of skill.

## 2026-12-16
- No closed trades; nothing to tag. No positions, no pending orders.
- Market filter (rule 11) shut for a fifteenth session: S&P 500 closed 6974.1, below its 50-day EMA 7374.1 (… 7066 → 6985 → 6894 → 6974; bounce, gap to EMA narrowed from 497 to 400 points). `candidates` run once: 503 scanned, 500 passed the stock gates, 22 shortlisted; none reviewed, no orders placed. 8 gate-shut names (PG, MSI, LYV, DIS, AMGN, AMT, UDR, LH) went to the shadow journal.
- Shadows: KO, ADP, PG, MCK, MA gap-stopped and MMM, V stopped at the open; AWK, VMRK, VZ (10:30) and MCD (10:31) filled; AMT, LYV cancelled on the open filter after a gap-up; WELL, DPZ no fill (limit traded only before 10:30). Market-filter shadows now 19 closed, 0 wins, avg -0.90R, 20 live. Every blocked trade so far has lost; the filter keeps protecting the account. Rule 11 is fixed; note for the 30-trade review.
- SPY line US$48,566; account US$1,434 ahead by holding cash. Not evidence of skill.

## 2026-12-17
- No closed trades; nothing to tag. No positions, no pending orders.
- Market filter (rule 11) shut for a sixteenth session: S&P 500 closed 7196.6, below its 50-day EMA 7367.1 (… 6985 → 6894 → 6974 → 7197; second bounce, gap to EMA narrowed from 400 to 171 points, the narrowest since early December). `candidates` run once; none reviewed, no orders placed. 8 gate-shut names (NDAQ, MSI, AMGN, WELL, LH, DIS, DGX, PTC) went to the shadow journal.
- Shadows: PG (10:30) and DPZ (10:31) filled; WELL, MSI, LYV, DIS, AMGN, LH cancelled on the open filter after a gap-up. No shadow closes today: market-filter shadows still 19 closed, 0 wins, avg -0.90R, 22 live. The index is closing in on its EMA; the filter may reopen soon, and the gap-up cancellations show the open filter will matter then.
- SPY line US$50,170; account US$170 behind by holding cash as the index rebounded. Not evidence either way; the filter is a fixed rule.

## 2026-12-18
- No closed trades; nothing to tag. No positions, no pending orders.
- Market filter (rule 11) shut for a seventeenth session: S&P 500 closed 7301.3, below its 50-day EMA 7364.6 (… 6894 → 6974 → 7197 → 7301; third straight rise, gap to EMA narrowed from 171 to 63 points, the narrowest so far). `candidates` run once: 503 scanned, 500 passed the stock gates, 26 shortlisted; none reviewed, no orders placed. 8 gate-shut names (DIS, NDAQ, AMGN, LYV, MMM, WELL, UDR, LH) went to the shadow journal. The report's "Gates: OPEN" covers loss/risk budgets only.
- Shadows: AMT, UDR, NDAQ, MSI, AMGN, WELL, LH, DIS, DGX, PTC cancelled on the open filter after a gap-up; VZ stop moved to breakeven. No shadow closes today: market-filter shadows still 19 closed, 0 wins, avg -0.90R, 20 live.
- SPY line US$50,746; account US$746 behind by holding cash as the index rebounded. Not evidence either way; the filter is a fixed rule.

## 2026-12-21
- No closed trades; nothing to tag. No positions, no pending orders.
- Market filter (rule 11) shut for an eighteenth session: S&P 500 closed 7349.2, just below its 50-day EMA 7363.9 (… 6974 → 7197 → 7301 → 7349; fourth straight rise, gap to EMA narrowed from 63 to 15 points, the narrowest so far). `candidates` run; none reviewed, no orders placed. Gate-shut names (DIS, UPS, CME, PG, AMGN, LYV, WELL, MMM and others) went to the shadow journal. Process note: `candidates` was invoked a second time by mistake while capturing output; the shadow journal shows no duplicate entries and no orders were affected. Run it once only.
- Shadows: MMM filled at 11:35; CAH time-stopped; DIS, NDAQ, LYV, WELL, UDR, LH cancelled on the open filter after a gap-up. Market-filter shadows now 20 closed, 0 wins, avg -0.87R, 23 live. The filter is likely to reopen within a session or two; the open filter (gap-up cancellations) will then be the main brake.
- SPY line US$51,031; account US$1,031 behind by holding cash as the index rebounded. Not evidence either way; the filter is a fixed rule.

## 2026-12-22
- No closed trades; nothing to tag. No positions, no pending orders.
- Market filter (rule 11) shut for a nineteenth session: S&P 500 closed 7318.1, below its 50-day EMA 7362.2 (… 7197 → 7301 → 7349 → 7318; four-day rise ended, gap to EMA widened from 15 to 44 points). `candidates` run once: 503 scanned, 500 passed the stock gates, 36 shortlisted; none reviewed, no orders placed. 8 gate-shut names (DIS, CAH, BR, CME, UPS, VRSN, LYV, WELL) went to the shadow journal.
- Shadows: AMGN, DIS, UPS, CME, LYV, WELL, DHR, LMT, UDR all cancelled on the open filter after a gap-up. No shadow closes: market-filter shadows still 20 closed, 0 wins, avg -0.87R, 22 live. Nine gap-up cancellations in one session show the open filter would have been the main brake had the gate been open.
- SPY line US$50,837; account US$837 behind by holding cash. Not evidence either way; the filter is a fixed rule.

## 2026-12-23
- No closed trades; nothing to tag. No positions, no pending orders.
- Market filter (rule 11) REOPENED after nineteen shut sessions: S&P 500 closed 7378.4 above its 50-day EMA 7364.5 (… 7301 → 7349 → 7318 → 7378; gap +14 points). `candidates` run once: 503 scanned, 500 passed the stock gates, 37 shortlisted, but 0 candidates: 15 failed the 2R room-to-resistance check (REGN, CAH, CME, UPS, VRSN, COR, PG, LYV, AMGN, RTX, VMRK, MMM, ECL, EXPD, DHR) and DIS failed the US$2,200 minimum position. None to review, no orders placed. Names sitting just under resistance after a rebound is a sign of an extended market, not a reason to loosen the check.
- Shadows: VZ hit its target at the open (first market-filter shadow win); PG stop to breakeven; ECL no fill (before 10:30); TDG, DIS, CAH, BR, CME, UPS, VRSN, LYV, WELL cancelled on the open filter after a gap-up. Market-filter shadows now 21 closed, 1 win, avg -0.72R, 12 live. The filter still looks protective.
- SPY line US$51,238; account US$1,238 behind by holding cash. Not evidence either way.

## 2026-12-24
- No closed trades; nothing to tag. Half-day session (Christmas Eve). Run on 25 Dec, US market closed; next session Mon 28 Dec.
- Market filter (rule 11) open for a second session: S&P 500 closed 7430.9 above its 50-day EMA 7365.5 (gap +65 points, up from +14). `candidates` run once: 503 scanned, 500 passed the stock gates, 59 shortlisted, 2 candidates (V, MA); 14 failed the 2R room-to-resistance check or the US$2,200 minimum (IDXX, REGN, DIS, CAH, UPS, BR, CME, LMT, VRSN, COR, AWK, LYV, PSA, MMM).
- V: full review passed. FQ1 results expected late Jan 2027 (unconfirmed; last year 29 Jan), after the holding window; next ex-div expected Feb; only a routine 10b5-1 insider sale. Debate TRADE PLAN OK, net +1.06 (borderline; bear points: 2.36 ATR stop, thin holiday volume, replay stop-first 36% vs target-first 20%). Placed resting limit 5 @ 440.74, stop 422.60, target 477.02, risk $92.75. Re-check the Visa results date once announced: if it lands inside the window, exit is not automatic, so flag it.
- MA skipped (calendar): ex-dividend 8 Jan 2027 sits inside the window; it would also clash with V on rule 6 (Financial Services).
- Process note: `place --debate` takes the bare verdict word BULL (the debate_score "bull case wins" result), not a summary; put the summary in --thesis. The first attempt was refused for format only.
- Shadows: MRSH time-stopped; VMRK and DPZ stops to breakeven; ECL expired; REGN, DIS, CAH, CME, UPS, VRSN, LYV, AMGN cancelled on the open filter after a gap-up. Market-filter shadows now 22 closed, 9% win, avg -0.67R, 10 live.
- SPY line US$51,642; account US$1,642 behind by holding cash. Not evidence either way.

## 2026-12-25 (market closed)
- US market closed for Christmas Day; `update` processed nothing. No review, no candidates, no report. V resting limit 5 @ 440.74 (stop 422.60, target 477.02) carries to Mon 28 Dec.

## 2026-12-28
- No closed trades; nothing to tag. No positions.
- V resting limit 5 @ 440.74 cancelled on the open filter: opened 446.66, more than 0.5 ATR above the limit. Process correct; a gap-up away from a pullback limit is exactly what the filter is for.
- Market filter (rule 11) open for a third session: S&P 500 closed 7419.0 above its 50-day EMA 7367.6 (gap +51, down from +65). `candidates` run once: 503 scanned, 500 passed the stock gates, 70 shortlisted, 0 candidates: 14 failed the 2R room-to-resistance check (VLTO, A, REGN, IDXX, MA, LMT, UPS, BR, MCK, PG, CAH, CME, OMC, AWK) and DIS and V failed the US$2,200 minimum position. No orders placed.
- Shadows: DPZ hit its target at 10:07; IDXX, REGN, DIS, CAH, UPS, BR, CME, LMT, MA cancelled on the open filter after a gap-up. Market-filter shadows now 23 closed, 13% win, avg -0.55R, 9 live.
- SPY line US$51,526; account US$1,526 behind by holding cash. Not evidence either way.

## 2026-12-29
- No closed trades; nothing to tag. No positions, no pending orders.
- Market filter (rule 11) open for a fourth session: S&P 500 closed 7393.4 above its 50-day EMA 7368.6 (gap +25, down from +51). `candidates` run once: 503 scanned, 500 passed the stock gates, 85 shortlisted, 1 candidate (MA); 13 failed the 2R room-to-resistance check (VLTO, SBUX, REGN, IDXX, VRSK, BR, UPS, LMT, CAH, DRI, CME, OMC, MCK) and DIS and V failed the US$2,200 minimum position.
- MA skipped (calendar): Mastercard declared a US$1.00 quarterly dividend on 1 Dec 2026, record date 8 Jan 2027 (ex-date 8 Jan under T+1), inside the 15-day window. Confirmed from the company release. MA stays blocked until after 8 Jan.
- Shadows: A, REGN, IDXX cancelled on the open filter after a gap-up; ICE stop moved to breakeven. Market-filter shadows still 23 closed, 13% win, avg -0.55R, 9 live.
- SPY line US$51,365; account US$1,365 behind by holding cash. Not evidence either way.

## 2026-12-30
- No closed trades; nothing to tag. No positions, no pending orders.
- Market filter (rule 11) SHUT again after four open sessions: S&P 500 closed 7331.4, below its 50-day EMA 7367.1 (… 7419 → 7393 → 7331; the gap shrank +51 → +25 → -36). `candidates` run once: 503 scanned, 500 passed the stock gates, 80 shortlisted; none reviewed, no orders placed. 8 gate-shut names (REGN, IDXX, DIS, LMT, DRI, BR, TSN, UPS) went to the shadow journal.
- Shadows: VLTO, V, MA, SBUX, VRSK filled (all after 10:30); DIS, LMT, REGN, IDXX, BR, UPS, CAH, DRI cancelled on the open filter after a gap-up. Market-filter shadows still 23 closed, 13% win, avg -0.55R, 17 live.
- Note: the report's "Gates: OPEN" line reflects the account budgets from `update`; the market filter checked in `candidates` is shut. Trust the candidates gate.
- SPY line US$50,901; account US$901 behind by holding cash. Not evidence either way.

## 2026-12-31
- No closed trades; nothing to tag. No positions, no pending orders.
- Market filter (rule 11) shut for a second session: S&P 500 closed 7265.6, below its 50-day EMA 7363.1 (… 7393 → 7331 → 7266; gap -36 → -98). `candidates` run once: 503 scanned, 500 passed the stock gates, 67 shortlisted; none reviewed, no orders placed. Gate-shut names (OMC, FOXA, FOX, TMO, OKE, KMI, IDXX, REGN) went to the shadow journal.
- Shadows: BR and UPS filled (after 10:30); EW time-stopped; REGN, IDXX, DIS, LMT, DRI, TSN cancelled on the open filter after a gap-up. Market-filter shadows now 24 closed, 12% win, avg -0.55R, 18 live.
- SPY line US$50,468; account US$468 behind by holding cash. Not evidence either way. Next session Mon 4 Jan 2027 (1 Jan holiday).

## 2027-01-01 (market closed)
- US market closed for New Year's Day; `update` processed nothing. No review, no candidates, no report. No positions, no pending orders. Market filter last shut (S&P 500 7265.6 below 50-day EMA 7363.1 on 31 Dec). Next session Mon 4 Jan 2027.
