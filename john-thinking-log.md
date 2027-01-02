# John's Thinking Log - situational-awareness & discretionary reasoning
<!-- distilled-through: 2027-01-01 -->

Our system has a mechanical gate (pos/RSI) + a deterministic context layer (`cpt_context.py`: regime,
sector, earnings, seasonality). This log captures John's QUALITATIVE reasoning from his real emails -
the discretionary "why THIS name, why NOW" judgment our gate does not model - so we keep learning his
situational-awareness thought process and can decide (advise-only) what to fold into cpt_context / the
doctrine. Adam appends here each week from John's new emails. Relates to `cpt_context.py` + the doctrine.

---

## 2026-08-14 - first pass (2 reasoning-rich emails)

### GGLL / Google entry (2026-08-12, "GOOGLE LOOKS CHEAP") - his ENTRY thought process
John's actual words, distilled:
- **He classifies the pullback: profit-taking vs broken story.** "Google rocketed $318->$380 on
  explosive earnings, then a key AI exec left and Wall Street used it as a 'take profits' moment... the
  pullback looks more like profit-taking after a major run than a fundamental change in the Google
  story." -> THE core discretionary edge our gate lacks: a low-in-channel name is only a buy if the dip
  is a *healthy pullback*, not a *broken fundamental*. Our gate sees "pos low = buy"; John also asks WHY.
- **He uses the KC MID as the value/trend line.** "Google is now trading essentially below its trend
  line (KC MID), I believe there is value at these levels." -> CONFIRMS our engine (entry at/around the
  EMA-10 mid) straight from his mouth.
- **Analogy-based judgment across names he knows.** "It reminds me of how we approach Apple when it
  trades near the bottom of its established trading range." -> he pattern-matches to a known name's range.
- **Vehicle vs thesis:** thesis on GOOGL, trade via GGLL (2x ETF). Enters "the lower end of its range"
  where "risk/reward becomes attractive."

### IREN close-out (2026-08-13, "OUT... $5,320 CC PROFITS") - his MANAGEMENT / macro thought process
- **He maps each name to its macro + sector catalysts.** IREN "got a double whammy: BTC dropped to
  ~$59,000, and the AI purge hammered the other side of IREN's business." -> per-name driver awareness
  (crypto price for IREN, AI-sector rotation). This is the kind of signal cpt_context's sector layer
  gestures at; John does it per-name with the actual catalyst.
- **He reads the BROAD-MARKET regime as backdrop.** "with the market bouncing back from an ~11% Nasdaq
  selloff, IREN finally started to move again." -> VALIDATES cpt_context's regime layer (RISK-ON/OFF) as
  real John thinking, not our invention.
- **Catalyst-aware recovery:** he waited for "Neocloud earnings exploded and the Microsoft deal" to
  rally IREN back to his cost basis before exiting. -> underwater positions are worked back TO a catalyst.
- **Leg-in / cost-basis reduction:** "I doubled down to reduce my cost from $54 to $50." (the scale-in.)
- **Exit discipline:** "my 99-delta longs needed $30.60 to break even; I put a LIMIT at $30.60, it HIT,
  I'm OUT." -> the sell-at-the-exact-number limit-order discipline (matches doctrine's "sell the mid").
- **His thesis restated:** the ITM CC gave downside + a lower cost basis, so he exits breakeven+premium
  while the buy-and-hold investor is still stuck needing $61. -> the CPT worldview in one paragraph.

## 2026-08-15 - weekly pass (1 new reasoning email; no new trade entries this week)

### 99-Delta roll mechanics (2026-08-08, "MEMBERS QUESTION - HOW ARE YOU HANDLING YOUR 99 DELTA TRADES ON EXPIRATION?") - his MANAGEMENT discipline, mechanical this time
Answering a member question, John lays out his roll procedure explicitly:
- **Why he must act:** if the 99-delta long call is left to expire ITM without closing, the market
  maker assigns him the shares - so near-expiration he is forced to choose between assignment and
  rolling. He treats this as routine, not an emergency.
- **The roll steps:** (1) buy back the near-term covered call, (2) close/sell the current 99-delta long
  call (often at a realized loss - he says that's fine, it "carries forward" into the campaign P&L,
  bookkeeping-wise), (3) buy the next 99-delta long call ~2-3 weeks out, (4) resume selling the weekly
  covered call against the new long call.
- **A structure tweak worth noting for our sizing/timing logic:** "lately I've been buying the 99 Delta
  about two weeks beyond the Covered Call expiration" - e.g. buy the Aug-21 99-delta long call, sell the
  Aug-14 covered call against it. This is a deliberate buffer (long-call expiry > short-call expiry by
  ~1-2 weeks) so he has room to manage/roll before the long leg itself is at risk. Our engine/backtest
  should confirm whether `cpt_legs.py` already assumes this offset or picks same-week expiries - if the
  latter, this is a candidate parameter to align with his live practice (advise-only, needs Yarden's ok).

## 2026-08-27 - weekly pass (BIG catch-up; 2 reasoning-rich emails read in full + 50 alert subjects)

### NAIL "CLOSED - NO ROLL" (2026-08-25) - what John's "close" REALLY means (relevant to our paper engine)
John posted "CLOSED - NO ROLL ... Down on the Position, B/E $46.50" yet "MADE $1,920 (2.09%)". Reading the
body, this is NOT a campaign loss - it is the SHORT-leg cheap-to-close rule:
- He bought back the weekly covered call for $0.08 = **-80% of its premium** (the stock fell, the CC
  decayed), banking the premium. "Down on the Position" = the shares/99-delta are underwater; the CAMPAIGN
  is net-green from accumulated CC premiums.
- He then **PAUSED** (kept the 99-delta long, expires Sep-4) rather than immediately re-writing - "take risk
  off the table, cash back in the account; maybe do another this week if it moves, else a Sep-4 cost-basis
  trade and keep milking these premiums week over week."
- **Lesson (directly supports our roll-don't-close-red fix):** John NEVER realizes a campaign loss. His
  "close" = manage the SHORT leg (buy it back cheap, bank premium, pause or roll) while the long call rides.
  Our old CASE B closed whole campaigns at a loss; the fix (roll unless the close is green) matches him.
  Net-new to model: a PAUSE state (premium banked, long alive, no active short) distinct from ROLLED.

### "The Simple Way to Understand Your 99-Delta Roll" (2026-08-27) - cost-basis carry-forward (net-new doctrine)
Extends the Aug-08 roll email with the actual bookkeeping:
- Rolling the long = sell old 99-delta (realize a loss on it), buy a new later-dated 99-delta. **Carry the
  SHARE cost basis forward:** new effective basis = old basis + the new long's TIME VALUE. Example DPST:
  $144.00 + $0.50 = $144.50; that $144.50 becomes the target exit price for selling CCs to exit the long
  side at ~breakeven.
- **"The mistake is buying the new 99-delta and forgetting the cost basis carried forward. We don't reset
  the trade because we rolled the expiration."**
- **ALWAYS roll the 99-delta before expiry** - it's deep ITM, so letting it expire assigns you the shares
  (capital you may not want tied up).
- **Gap in our engine:** `cpt_paper` models NO long-call roll or long-call expiry at all (flagged when
  shipping the CASE-B fix). This email is the spec for it: a long-call-roll event that carries cost basis +
  adds the new time value. Advise-only candidate for the next engine iteration.

### Observation (from subjects/videos, not fully read): John TRADED NVDA earnings via NVDL
John opened NVDL on 08-24 and posted a members video "NVIDIA EARNINGS TRADE - HOW I PLAYED IT USING NVDL
(2x NVDA)", then closed NVDL 08-27 for +$2,900 / 4.83% in 3 days. He does NOT blanket-avoid earnings - he
plays them via the 2x ETF. This TENSIONS our `cpt_context` "earnings-soon = avoid" flag (which we raised on
NVDL). Flag for review: John's rule may be "size/structure around earnings," not "avoid." Verify by reading
the video/body next pass before changing anything.
## 2026-08-28 - weekly pass (3 reasoning-rich emails)

### GGLL / Google pre-trade note (2026-08-23, "GOOGLE (GGLL) IS STILL A GOOD TRADE FOR ME") - his SCOUTING process
Posted over the weekend, before Monday's actual open (the formal open landed 08-24 at CSP Prem ~$4.02):
- **He prices the trade off static weekend option quotes before the market opens**, estimating time-value
  cost (~$0.30) and annualized return (4.53% over 26 days) ahead of placing it Monday. Scouting happens
  before entry day, not same-day.
- **He explicitly flags thin downside protection as a risk, not just a green light.** "the $95 ITM strike
  would place GGLL at the KC Bottom... which $5 doesn't seem like much downside protection" - he still likes
  the trade, but names the risk out loud. Confirms our KC-band framing (bottom vs mid) is exactly his own
  mental model, and that "near the band edge" is a flagged trade-off he weighs, not an automatic pass.

### MAG-7 lineup expansion to ELIL/Eli Lilly (2026-08-27, "ADDING TO MY MAG-7... TRILLION DOLLAR CLUB") - his UNIVERSE-SELECTION process
- **His trading universe is a short, explicit, named list** (NVDA, AAPL, GOOGL, MSFT, AMZN, META - Tesla
  deliberately excluded) plus their 2x/3x leveraged-ETF vehicles (GGLL, AMZU, AAPU...). He is now adding a
  7th name, LLY/ELIL, after "watching the chart for some time."
- **Selection criteria stated explicitly:** mega/trillion-dollar market cap, "beautiful trading ranges"
  (i.e., a name that respects a channel our KC-band gate can read), and a fundamentals check via the latest
  earnings print (LLY Q2 revenue +48% to $23B, guidance raised to $85-87B). He is NOT chasing new names
  freely - onboarding one new ticker is a slow, considered event ("I'm not looking to jump in with both
  feet... slowly incorporate it into the rotation").
- **Relevant to our engine:** our ticker universe is currently fixed; John's is a small, deliberately curated
  list that grows rarely and only after a channel-quality + fundamentals check. If we ever expand our own
  symbol list, this is the bar to clear (advise-only, no action - our current universe already includes
  the vehicles he trades).

### Cash-flow / liquidity lesson (2026-08-26, "KEEP SOME CASH AVAILABLE FOR CLOSING & OPENING") - his RISK-MANAGEMENT process
- **He got capital-constrained mid-roll**, not by a bad trade: 25 TQQQ Aug-28 99-delta longs need rolling to
  Sep-11, but some are still tethered to open weekly covered calls, and he lacks cash to buy all 25 new
  longs while waiting. He is explicit this is a liquidity problem, not a P&L problem.
- **He frames available buying power as an active risk-management input**, not a passing detail: "available
  cash is part of your risk management... not just profits and losses." He is comfortable being temporarily
  exposed into a binary catalyst (Nvidia earnings) while capital-constrained, because he sees the asymmetry
  (upside frees him faster; downside just means staying in limbo, not a forced loss).
- **Relevant to our engine:** `cpt_paper.py` currently assumes unlimited capital to open every gated signal.
  This is a live account gap - real position sizing must reserve cash for in-flight rolls, not just for new
  entries. Candidate for a future paper-engine capital-constraint model (advise-only, needs Yarden's ok
  before wiring anything).

## 2026-08-28 - SHORT-PUT (CSP) management: John rolls, he does not sit for assignment (engine gap FIXED)

Yarden: "JohnG never gets assigned on the short put leg - go over his emails." Pulled and read the actual
bodies (not subjects). The real ladder, in his own words:
- **ROLLED CSP on TNA (2026-05-18):** on the tested put he BUYS IT BACK and re-sells - "just rolling down
  to reduce my cost basis should I get assigned ... this CSP is $250 in the positive, I can roll this down
  to the $57 strike making another credit." -> near expiry he rolls the put **DOWN-AND-OUT** for a fresh
  credit; capital keeps working, basis drops. This is his DEFAULT.
- **"KNOW THE TRADE" (2026-06-05):** only sell a CSP where assignment is acceptable; a bad CSP is one where
  "as it FALLS he will have to pay MORE to close" - i.e. manage/buy-back before it runs against you.
- **"CLOSED (5) ... I will be assigned NAIL and METU" (2026-05-01):** assignment is NOT never - but those
  blogs are titled `closed-csp-assigned` and report **"Collected Cash Flow +$1,100 / +$1,665"** = the CSP
  closes a **WIN** (premium banked), shares come in at the strike = cost basis, then he writes the covered
  call (the wheel). **Assignment is by design on a name he wants, and never booked as a loss.**
- **Position Management (2026-08-20):** sizes in 1,000-2,000-sh lots, "stay in my lane," never overreach -
  so an assignment is always inside a pre-sized, wanted position.

**Verdict:** Yarden is right in PRACTICE (roll first, rarely assigned), not literally (assignment happens,
by design, as a win). **Engine FIXED (cpt_paper.py, this session, Yarden-triggered):** the CSP near-expiry
branch no longer dead-ends at "assigned, pending." New ladder = OTM at expiry -> re-sell; ITM near expiry
-> roll DOWN-AND-OUT (new `_next_put`, lower strike, fresh credit); only if no strike left to roll ->
accept assignment as a WIN (premium banked, note to write the CC). Added a re-bank guard so a leg a prior
mark already banked is never double-counted. Validated on a copy of the live cloud ledger: the 4 stuck
CSPs (TQQQ/TNA/NVDL/AMZU) all resolved, 0 pending, realized +$1,500 (TQQQ+500, LABU+1000; NVDL/AMZU held
by the guard), no double-count. Still NOT modeled (next iteration): the full assignment->hold-shares->write-CC
state machine; today's fix rolls instead, which is John's actual default anyway.

## 2026-09-16 - weekly pass (RE-VISIT email; 1 correction, no new trade)

### 99-Delta roll on expiration - RE-VISIT (2026-09-16, "RE-VISIT HOW TO ROLL A 99 DELTA TRADE ON EXPIRATION?")
John re-answers the same member question captured 2026-08-08 (see 2026-08-15 pass). The 5 steps are
IDENTICAL - buy back the near CC, sell the losing 99-delta long, buy the next 99-delta 2-3wk out, resume
the weekly CC, roll BEFORE expiry or the market maker assigns the shares. **~90% duplicate.**

**Net-new = one CORRECTION to our cost-basis formula.** His NAIL worked example spells out that BOTH
terms get added to the share cost basis, not just the new time value:
- Start basis $46 (the $20 strike + $26 he paid for the original 99-delta).
- He SELLS the old losing 99-delta at -$0.02  -> ADD $0.02 to basis.
- He BUYS the new 99-delta paying +$0.09 time value -> ADD $0.09 to basis.
- **New share cost basis = $46 + 0.02 + 0.09 = $46.11.** "REGARDLESS of what I paid I need to get out at
  $46.11" - that number becomes the covered-call exit target.

Our earlier capture (running signal #4) had new basis = old basis + new long's time value only - it
DROPPED the realized loss on the old leg. That undercounts the exit target on every underwater roll.
Corrected below. Still advise-only; the engine models no long-call roll yet, so this is doc-only.

---

## 2026-12-01 - BACKLOG CATCH-UP (Sep 17 -> Nov 30; 92 captured emails read in full)

Why this is late: the cloud captured every John email nightly, but nobody distilled the inbox into this
log after 2026-09-17 (the at-desk step silently lapsed for 11 weeks). Fixed today: a weekly Saturday
routine now does this pass automatically. Below = the net-new only; ~30 entries were video-link stubs or
admin (travel, Chrome warning, Telegram rollout) and are skipped. Period context: Oct 1-14 he called a
risk-off; Nov 5 "AI washout" (Nasdaq ~-20% top-to-bottom, S&P ~-12%, Dow ~-10%); he reported a ~-$300k
drawdown on Oct 16 (LABU/DPST/TNA underwater).

### A. He read the sell-off BEFORE it happened - the "failed-resistance" signal (Oct 1, Oct 14)
- "The Nasdaq tried to break through top resistance 5 times... if by Friday it doesn't make that move,
  they will take some profits." Same pattern he cites for Feb 2025 (8 failed tries -> correction).
- Tell #2: a strong intraday rally that FADES (Nasdaq +250 -> closed +63) = "that's a sell-off".
- His prescription: NEW money needs "extra diligence, extra downside"; it's fine to close an uncomfortable
  position and re-enter later at the same basis - "no pride lost stepping back".
- **Our view:** this is a mechanical, codeable regime tell our `cpt_context` regime layer does NOT have
  (it reads trend/VIX, not repeated failed breaks of a prior high). Strongest new candidate - signal #7.

### B. The biggest lesson of the period, in his own words: SIZING (Nov 17, Nov 27)
- "I've identified what I need to change in my trading... sizing. I went too big on about 4 trades that I
  should be about 1/2 on." And: "not go big in this time of FOMO... make sure our setups are rock solid."
- **Our view (self-critique, not mirroring):** our own sim book shows the SAME failure - the large realized
  long-roll losses are concentrated in a few leveraged names (DPST -33,580, IREN -20,465, NAIL -12,950).
  Our engine sizes a flat 10%/trade regardless of regime. A regime-aware size cut (e.g. half size when
  regime = RISK-OFF) is the most valuable change this period suggests - signal #8. Advise-only.

### C. A NEW STRUCTURE: the "Hedged ITM Covered Call" = a collar (Nov 21-27, GGLL video Nov 22)
- "The idea of downside protection in our ITM covered calls only protects us so far... that protection
  wasn't enough." -> ~3-month trades that BUY A PUT as insurance; "our losses will be capped"; "we give up
  some income". With a 99-delta long call, the put "offers true protection". Trades on UDOW/UPRO "with a
  real protective put... a 'danger zone' of loss but it would be a capped loss."
- **Our view:** a real change in his method, not a one-off. But he has not published the numbers yet (put
  cost vs the 1.2-1.5%/week target), so we do NOT model it yet. Watch for 2-3 live hedged trades, then
  replay one on a copy. Signal #9.

### D. Universe drift AWAY from pure AI/Nasdaq (Nov 4, 20, 27, 28)
- Dow and S&P held at ~-10% while the Nasdaq fell ~-20%, "every single time" -> he will use UDOW/UPRO more,
  plus LABU (biotech: "do not have to guess if AI cap-ex is going to wreck a Mag-7"), DPST/FAS (financials
  as a "safe haven" in the tech sell-off), ELIL (held up in the chaos).
- AI exposure via DRAM (1x memory ETF, Micron ~12%) "rather than individual names"; weekly CSPs/CCs.
- NVDL -> NVDX (Nov 19): same 2x NVIDIA exposure, ~half the price -> less capital tied up, more time.
- **Our view:** our 12-name universe is tech-heavy and has no Dow/S&P vehicle. Candidate: add UPRO + UDOW
  (both optionable, liquid). Universe change = Yarden's call. Signal #10.

### E. How he actually picks the ITM strike (Oct 5, Sep 29 - members Q&A, explicit)
- NOT by delta and NOT by IV ("I do not use IV in my trading decisions"). Process: (1) buy the 99-delta
  ~2 weeks out; (2) find the ITM strike paying >= 1.2-1.5%/week on cash invested; (3) check WHERE that
  strike sits: KC bottom / support / the lower edge of the Expected Stock Move calc for the timeframe.
  Example: TNA $60, expected 1-week low ~$56 -> start looking at the $56 strike.
- If the trade goes against him and price falls below the strike, he switches to OTM CCs until out.
- "Planting my flag lower": take LESS premium for MORE downside protection and a better second trade.
- **Our view:** confirms the 99-delta-first engine. Net-new = the expected-move lower bound as a strike
  anchor. Check how `strategy_pick` chooses the ITM strike vs this (desk task). Signal #11.

### F. "I DO NOT ROLL ITM trades" (Sep 25)
- When the short call is deep ITM at expiry he closes BOTH legs (one-and-done) and re-enters next week,
  because buying back an ITM call adds intrinsic to the cost basis.
- **Our view:** this VALIDATES the forced Alpaca model (close the whole diagonal, reopen fresh) for the
  winning-ITM case. It does not cover the underwater case (there he rolls the long and keeps selling).
  Consistent with Fix #1 (book called-away only on a win).

### G. The 250-day moving average is his support line now (Sep 24, Sep 30, Oct 20, Nov 10, Nov 18)
- TNA "at its 250 MA... slow grind down could be ending"; DPST CSP strike under the 250 MA; META "below
  its 250-day MA... the 250 will be our watermark"; S&P "the 250-day MA has repeatedly served as support".
- Entry tell he restated: "trading OUTSIDE the KC bottom + RSI 23 = my indication to enter" (= our gate).
- **Our view:** the 250-MA is a cheap context flag we don't compute. Candidate (advise-only), signal #12.

### H. Earnings: he goes hands-off when a name is stretched INTO earnings (Oct 19, Oct 20)
- ELIL "blew the KC top before earnings -> chances are it will fall back to at least the KC MID -> HANDS
  OFF until earnings". METU "too early to establish a position, especially with earnings approaching."
- **Our view:** this softens signal #5. He trades earnings when the name is LOW in range (NVDL Aug), and
  avoids it when HIGH in range. Our blanket "earnings-soon = avoid" is closer to right than #5 assumed.

### I. Cash-secured puts are back on the menu - as the defensive entry (Nov 10, 24, 30)
- CSP trade ideas at deep support: TQQQ $38 (= Nasdaq -20% from top, "absolute bottom"), AMZU $32, DPST
  $112 (under the 250-MA). Rules: strike at support; quote cash-on-cash % AND downside-protection %; if
  assigned, start a CC campaign at the same strike. Multi-week "set it and forget it" (2-3 weeks).
- He still says "I would use the 99-delta long call then do the same ITM strike" -> 99-delta stays his
  primary; the CSP is the same trade for cash accounts. Does NOT reverse the 2026-09 shift.

### J. The "Blended Trade" (Nov 10) - averaging down with 99-delta calls instead of shares
- When underwater on shares, he buys 99-delta long calls with the money he'd have used for more shares ->
  more exposure per dollar, lower exit price.
- **Our view - we DISAGREE for our system:** this is averaging down into leveraged ETFs, the same week he
  admits he was oversized. Our engine should NOT auto-average-down. Logged, not adopted.

### K. Mindset (the recurring thread of the whole period)
- "Stay the course"; "traders trade - if my account has money I can make money"; "trying not to trade
  based on FOMO"; the GREEN TRADE motto: "capital movement became more important than squeezing every
  dollar"; and honest reflection: "Did I overextend myself? Was I missing something obvious?"
- He expects a dead-cat bounce and "another sell-off in late January" (possible Jan rate move).
- Ignore for us: his income claims in the members email (marketing, unverified); Anthropic IPO opinion
  (single-stock, not our universe); Dec 6 overnight trading (no options trade overnight - no impact).

---

## 2026-12-05 - weekly pass (3 emails read, 4 skipped)

Read in full: Dec-01 METU $21 strike, Dec-02 S&P 500 re-captures 200 MA, Dec-04 "Tech just can not get out
of its own way". Skipped: Dec-01 app/video-tab notice (admin), Dec-02 METU members-video stub, Dec-02 AAPU
YouTube stub, Dec-03 travel notice (its only content: "staying the course", rolling into the Dec-11 expiry).

### A. Regime read: calmer, but not trusting it (Dec 2, Dec 4)
- VIX "trading @ 18 ... 16 to 18 is 'normal'"; S&P "rallies to its 200 moving average ... so we could see
  a pull back as they may want to re-test the bottom ... or now trade this sideways to higher".
- Restates the failed-resistance idea: "corrections happen when the index's can not break through new
  resistance (like the last 2 corrections) ... Mag-7 earnings could be that moment again".
- Dec 4: "Tech is so wishy washy ... one day its screaming higher, next its falling again"; the Dow and
  S&P "held up during the sell off (-10% and -12% respectfully)"; "the Russell 2000 found is bottom".
- **Our view:** agree, and it is mostly a duplicate of 2026-12-01 sections A, D and G. Two small adds:
  (1) he now names the 200-day MA on the S&P, not only the 250, so the point is "a long MA as the line",
  not one exact length; (2) he gives a number for a calm VIX (16-18). Our regime layer already reads VIX,
  so this is a confirmation, not a new rule. His "Nvidia news should slowly go away" is a forecast, and we
  do not trade forecasts. Engine impact: nothing new.

### B. Sizing: smaller, spread over several strikes (Dec 2, Dec 4)
- "I'm placing trades, trading smaller and picking my spots"; "will go small, 5 contracts with different
  strikes".
- **Our view:** agree. This is the Nov-27 sizing lesson put into practice, and it backs signal #8
  (regime-aware size cut). Net-new is the idea of splitting one small position across several strikes
  (a strike ladder). One data point, no follow-up numbers yet. Logged as signal #14, watch only.

### C. Where he is pointing money (Dec 2, Dec 4)
- "keep a UPRO trade on as well as adding TNA ... TQQQ is temping but that is where all the near term risk
  is". Focus: "Mag-7 (not NVDA) and Dow S&P and Russell". "Apple, Amazon, Eli Lilly and Google are holding
  up where Microsoft has run into those same old 'AI ghost' ideas".
- He questions the Microsoft fear ("wouldnt you think Amazon and Google's cloud would be suffering as
  well?") but still steers away from it for now.
- **Our view:** agree. More evidence for signal #10 (Dow/S&P vehicle). The Microsoft note is a clean
  example of signal #1 (judging WHY a name is down) - and worth noting that even when he thinks the fear
  is overdone, his action is to wait, not to buy the dip. That is a more cautious use of #1 than we had
  assumed. Engine impact: none; supports keeping #1 advise-only.

### D. METU: pick the strike where assignment is fine (Dec 1)
- "if I entered a trade at this $21 strike and were assigned the shares (or having to keep a 99 Delta
  position open) I could both 1) good premium for this trade 2) and a good starting point for my second
  trade if needed." 10-day trade; premium figures were only in an attached chart, not in the text.
- He also cites an analyst keeping a Meta price target of $885.
- **Our view:** the strike logic duplicates 2026-12-01 E ("planting my flag lower") and the Jun "KNOW THE
  TRADE" rule: +1 for signal #11. We DISAGREE with leaning on analyst price targets; our engine does not
  use them and should not start. Engine impact: nothing.

## 2026-12-12 - weekly pass (6 emails read, 0 skipped)

Read in full: Dec-07 "Fed will raise rates this month", Dec-08 "Sell off could be near its end", Dec-09
23-hour trading members Q, Dec-09 ELIL monthly ITM CC look-back, Dec-09 GGLL reverse head and shoulders,
Dec-11 "ETF distributions are not dividends". No stubs or admin this week.

### A. Waiting for the big events to pass before entering (Dec 7, Dec 8)
- Dec 7: "The AI sell off has helped bake in this month's rate hike"; TNA "for 4 days fell below that $50
  strike and rallied above it and has held" -> looking at "a Dec-18 $49 or $50", but "Havent done anything
  yet".
- Dec 8: Fed decision and the postponed Nvidia report both due the next day; "Im going to wait until
  Thrusday to do anything"; "almost did a TNA $47 for Dec-24th ... then the markets drifted further ... so
  just on pause right now". Focus stays "TNA , Mag-7 monthly trades like META, Amazon and Apple", plus Google.
- **Our view:** agree with the behaviour, not the forecasts. "Sell off could be near its end" and "the Fed
  will raise rates" are his calls; we do not trade calls. The useful part is the habit: when a known big
  event (Fed day, a key report) is one day away, he holds off new entries and lets it pass. Our context
  layer checks earnings dates but has no macro-event calendar (no Fed/CPI days). New candidate, signal #15.
  The TNA "$50 held for 4 days" is the same support-strike idea as signal #11 (+1). Russell/TNA focus is
  more evidence for signal #10.

### B. ELIL: a look-back at a ~5% ITM monthly covered call (Dec 9)
- He replays July 20 to Nov 20 on ELIL: four monthly trades, "three of the four monthly trades would have
  finished above their respective assumed strikes, with the one that fell short recovering during the
  following monthly expiration cycle" (Sep 18 close $27.50 vs the $28 strike, then $32.21 in Oct).
- Rule of thumb now stated as a fixed number: "I would select a strike about -5% ITM or a cash secured put
  OTM". He holds a Dec-18 $40 and plans a Jan-15; "a nice 'set it and forget it' feel trade". He adds
  himself: "past preformance doesnt mean this will continue".
- **Our view:** not enough evidence. Four trades, on a name that went from about $28 to $36 in the window,
  picked after the fact. Any ITM covered call looks good in a rising stock; this does not test a falling
  one. It is a teaching example, not proof. The "about 5% ITM" number is a simpler rule than his Oct
  expected-move method (signal #11) - noted as another data point on how he picks the strike. Monthly
  holds instead of weekly is a tension with his 1.2-1.5%/week target; we keep our current cadence.

### C. GGLL: reverse head and shoulders near the Keltner bottom (Dec 9)
- A reverse head and shoulders "developing near the bottom of the Keltner Channel could be an encouraging
  sign that the stock is establishing a bottom". He caveats it: "not considered confirmed until the stock
  breaks above the neckline, and even confirmed breakouts can fail."
- **Our view:** not enough evidence, and we do not plan to code it. Chart patterns are hard to define
  without hindsight. What it does confirm is the place he looks: the KC bottom, the same zone our gate
  already uses (signal #2). Engine impact: nothing.

### D. Year-end ETF payouts are not extra profit (Dec 11)
- "this distribution does not create additional wealth. The ETF's share price and NAV are adjusted
  downward"; for a qualifying special distribution "the OCC also adjusts the option strike prices"; for
  the 99-delta trade "spread width and net intrinsic value remain unchanged"; "should not automatically be
  counted as additional trading profit."
- **Our view:** agree - this is plain mechanics, not opinion. It matters for OUR paper book: if a held ETF
  pays a large year-end distribution, the price drops overnight while an adjusted option strike may not
  show up correctly in our price feed. That could book a fake loss (or fake gain) that is really just the
  payout. The code has no handling for distributions today. Candidate desk check, signal #16: in late Dec,
  compare any overnight drop in a held name against announced distributions before trusting the mark.

### E. 23-hour trading (Dec 9)
- Duplicate of 2026-12-01 K (overnight trading, no impact). He adds "most equity options will continue to
  trade during regular market hours" and to "focus primarily on regular-session price action". Agree; our
  engine uses regular-session closes. Nothing to change.

## 2026-12-19 - weekly pass (6 emails read, 6 skipped)

Read in full: Dec-14 S&P re-traced to support, Dec-15 TNA $40 strike, Dec-16 Amazon (AMZU) strength,
Dec-16 "Nothing seems good now", Dec-17 Apple/AAPU Jan-15, Dec-17 Mag-7 earnings calendar / IV crush.
Skipped: 4 members-video stubs (Dec-15 Mag-7 update, Dec-16 market talk, Dec-18 GGLL long roll, Dec-18
"Trading with a net - buying a protective put"), 2 admin (Dec-12 apps coming, Dec-15 new phone app).
The protective-put video title fits signal #9, but there is no text, so nothing is drawn from it.

### A. Earnings: back to "avoid", with one exception (Dec 17)
- "One of the Golden Rules of selling premium is to avoid a companies earnings report". He lists expected
  dates (Meta + Microsoft Jan-27, Apple Jan-28, Google + Eli Lilly Feb-03, Amazon Feb-04, NVIDIA Feb-24)
  and admits "Google snapped me *OFF* this past time and I will try like heck to NOT do that again."
- The only earnings trade he would do: a deep OTM cash-secured put at the bottom of the Expected Stock
  Move range, held one day, to collect the pre-earnings premium and buy it back after the "IV crush".
  Example MU: "$785 strike OTM CSP and collected $5.67 a share"; "not suggesting anyone do this".
- **Our view:** agree on the rule. This is the strongest evidence yet AGAINST softening our "earnings-soon
  = avoid" flag (signal #5): his own Google loss is the lesson. We DISAGREE with adding the IV-crush trade:
  it is a one-day bet on a single stock outside our universe, and one example with no result is not
  evidence. Small desk task: compare his Mag-7 dates with the dates `cpt_context` already holds.

### B. Picking names that hold up in a falling market (Dec 16, Dec 17)
- AMZU: "'resilience' in a markets that is correcting"; "my AMZU $31 and $30 strikes have held and will
  close profitable"; next a Jan-15, 30-day trade.
- Apple: "remained relatively resilient"; "When Apple trades at support, I need to get involved"; plans
  an AAPU Jan-15 "'Set it and Forget it' monthly income trade". (Jan-15 expiry is before Apple's Jan-28
  earnings - consistent with A.)
- **Our view:** partly agree. Preferring names that fell less than the market in a correction is a clear,
  checkable idea, and Dec-05 C already showed him leaning this way. But his examples are the winners he
  chose to mention; FAS (below) was also a "held up" pick and is now under water. New candidate signal #17,
  watch only. AMZU note "did not send out its late year distribution yet, so strike prices might be
  adjusted" is +1 for signal #16.

### C. Rotating a losing position and carrying the loss (Dec 16)
- Financials and regional banks "have had there worse month ever"; "My FAS position ($140 strike) will
  need rolled as it too is under water". Idea: move from a losing name to another (e.g. DPST to FAS) and
  "carry my cost basis to the new investment (ie: carrying the loss over)"; "no pride lost"; "sometimes
  hope is what we need most in this market." Also: ask an AI tool to compare the two ETFs' holdings.
- **Our view:** carrying the cost basis is honest bookkeeping (same idea as signal #4), and fine. We
  DISAGREE with rotating because it "gives me hope": a switch should need the same entry test as a fresh
  trade, otherwise it becomes averaging down by another name (signal #13). Not for our engine. Also note
  FAS was his financials "safe haven" pick from Nov - this week it is not one (evidence against the
  financials part of signal #10; the Dow/S&P part is untouched).

### D. TNA $40 CSP for 31 days - lower pay, longer hold (Dec 15)
- "TNA is trading near its recent bottom"; $40 strike CSP, "Premium would be about $1.75 a share";
  "Take 4.38% and divide by 5 weeks , that would render 0.88% a week"; "I know it isnt much".
- **Our view:** the strike logic (near the bottom, OK if assigned, good second trade) duplicates signal #11
  (+1). Worth noting: 0.88%/week is below his own 1.2-1.5%/week target, and three of this week's ideas
  (TNA, AMZU, AAPU) are ~30-day trades. In a bad market he takes less pay and holds longer. Not enough
  evidence that this works better; we keep our cadence. Nothing to change.

### E. Market read and mood (Dec 14, Dec 16)
- "It's called a 'dead cat bounce'"; S&P held "near term support"; "worse of the worse its bottom is
  -12%"; "if I take any action its small"; "were in a bear market and with a Fed that is raising rates";
  "trade small , try *not* to have FOMO".
- **Our view:** the bounce and bottom calls are forecasts, which we do not trade. The habit - small size,
  few actions in a bear market - is +1 for signal #8. Duplicates 2026-12-01 K and 2026-12-05 B otherwise.

## 2026-12-26 - weekly pass (7 emails read, 4 skipped)

Read in full: Dec-19 protective put calculator, Dec-21 Eli Lilly "set it and forget it", Dec-23 TNA $49
strike, Dec-24 tax-loss harvesting, Dec-24 AI chip trade "nibble", Dec-24 "tease the mid", Dec-24 tax
bucket / preserving equity. Skipped: 4 members-video stubs (Dec-21 2x ETF distribution adjust, Dec-21 TNA
OTM or ITM, Dec-22 Mag-7 update UPRO/UDOW, Dec-23 Mag-7 setup ELIL). No text, nothing drawn from them.

### A. AI chips: go small, enter in steps, wait for Mag-7 CapEx news (Dec 24)
- "the real risk is not necessarily current semiconductor earnings - it is future data center spending
  and financing issues." "Micron is a perfect example" - beat expectations, still punished. "just nibble
  rather than establish large positions"; cautious "until we get through the Magnificent Seven's
  first-quarter 2027 earnings". Example: instead of 500 SOXL shares "do 300 or maybe 200 and then watch
  the trade for a week, then maybe enter the other for the next week."
- **Our view:** agree on the size part - +1 for signal #8. Entering in two steps a week apart is new: a
  time ladder next to the strike ladder of signal #14 (+1, same idea "split it up"). The Mag-7 CapEx call
  itself is a forecast and we do not trade forecasts. Micron (good report, falling price) is +1 for
  signal #1: "why is it down" cannot be read from earnings alone. Nothing to change in the engine now.

### B. Work the limit price up from below the mid (Dec 24)
- On a SOXL ITM covered call entry he entered "a price LOWER than the MID and slowly working my price UP";
  says he got the option for "Zero time value cost"; "ALWAYS work your MID to not pay that much in TV cost."
- **Our view:** agree as a habit; confirms the limit-order discipline in signal #2. But a zero-time-value
  fill is an outlier he chose to show, not a normal fill. Our paper book must not assume fills better
  than the mid. Desk check only: confirm how paper fills are priced. No engine change.

### C. TNA $49: taking a trade that loses a little if assigned, because time is short (Dec 23)
- "my cost is $49.13 , yes, going to use the $49 strike ... will have to give up -0.13 cents at close
  Dec-31". "Why am Im being impatient? I only have 'basially' 4 days".
- **Our view:** disagree. He says himself it is impatience. A set-up where the assigned outcome is a small
  loss by design is the kind of trade our gate should skip; it goes against his own strike rule (signal
  #11: a strike where assignment is fine). Noted AGAINST on #11. Nothing to change; our engine has no
  "use the last days of the year" pressure, and should not.

### D. Eli Lilly at near-term support, Jan-15 monthly (Dec 21)
- "when it falls to near term support it usually bounces"; "enter trades low"; will add ELIL for Jan-15.
- **Our view:** duplicates 2026-12-12 B and 2026-12-19 B (Apple). "Usually bounces" is his own look-back,
  not tested. Jan-15 expiry is before Lilly's Feb-03 earnings - +1 for keeping AVOID (signal #5).

### E. Money handling: tax bucket, banking profits, tax-loss harvesting (Dec 24, two emails)
- Tax bucket: "For every realized trading profit, I allocate 25% off the top and move it into a dedicated
  tax account", held in XDTE / SPYI. New idea: for each new trade, put "an amount equal to the Projected
  Premium Profit" into SGOV or SPYI. Reason: after the AI sell-off, "Where is it?" - profits kept getting
  redeployed. He states he "made a substantial amount of money trading" last year (unverified). He also
  notes "projected profits are not guaranteed, and funds like SPYI can also experience drawdowns."
- Tax-loss harvesting email: general explainer, wash sale rule ("within 30 days before or after").
- **Our view:** the core idea - separate banked profit from trading money, so a drawdown cannot eat it -
  is sound and fits the sizing lesson (#8). We would set aside REALIZED profit, not projected profit:
  projected premium can still be lost, so moving it out early is moving money you may not have made.
  Taxes are Yarden's personal matter and out of scope for the paper book. Wash sale is a side note on
  2026-12-19 C (rotating DPST to FAS): a close substitute may count as "substantially identical" - a
  question for a tax adviser, not for our engine. New candidate signal #18 (reporting only).

### F. Protective put calculator posted (Dec 19)
- New "Trading with a Net" calculator; "I plan to ADD to this with another Protective Put idea calculator
  with educational videos." "These tools are very important and know that I use them for every trade I
  set up."
- **Our view:** still no published trade numbers or results for the hedged structure. Signal #9 stays
  "wait". Nothing to change.

## 2027-01-02 - weekly pass (4 emails read, 5 skipped)

Read in full: Dec-28 PMCC "LEAPS" delta 99 vs 70, Dec-28 Apple's chart, Dec-29 Dec-31 early close /
close-roll / tax harvest reminder, Dec-29 TNA 99-delta trade assigned early. Skipped: 5 members-video
stubs (Dec-28 PMCC 99 vs 70, Dec-29 "99D trade - assigned early, being short, who pays dividend", Dec-30
CNBC NVDA trade, Dec-31 Mag-7 update, Jan-01 "why I'm buying SPYI"). No text, nothing drawn from them.

### A. Early assignment before a payout: now short the shares, the 99-delta long is the hedge (Dec 29)
- TNA "trading near $49", his $45.50 ITM covered call was exercised early because of "an 0.11 cent
  dividend": "they took my shares ... share I do not have so I am now short the stock at my strike of
  $45.50". "This is nothing to worry about": the (5) 99-delta long calls move nearly 1 for 1 against the
  short shares. Plan: "let the market settle down", close the short, sell the 99-delta, "basically max
  profit as there is not time value cost exiting the Dec-31st short call."
- **Our view:** agree with his logic. A deep ITM short call with almost no time value left is exactly
  the one a call buyer exercises the day before a payout, so this will happen to us too. It is NOT a
  loss event if the long call is still there. But one open point: while short the shares he owes the
  payout, and the long call does not receive it. A quick search found no early-assignment handling in our code
  (it assumes short calls live to expiry). New candidate signal #19; links to #16 (year-end payouts).
  Nothing to change now.

### B. PMCC / long leg: buy the 99 delta, not the 70 delta (Dec 28)
- Two goals: "The 99 effect" (the long moves "0.99 cents of a $1 move") and "pay LESS time value cost".
  His ELIL figures: Mar-2027 99 delta strike $16.35, paid $16.40, time value $0.32/share; 70 delta
  strike $29.69, paid $6.50, time value $2.53/share; Jun-2027 70 delta, time value $4.53/share.
- **Our view:** agree - this confirms the 99-delta long leg our engine already uses (signal #2). Note:
  his numbers do not all fit one share price (e.g. a $16.69 strike with a 70 delta in Jun looks like a
  typo), so we take the direction of the argument, not the exact figures. The real trade-off he does
  not mention: the 99 delta ties up about 2.5x more cash than the 70 delta, so it lowers size per dollar
  - which fits our sizing lesson (#8). Nothing to change.

### C. Apple: range trading between support levels (Dec 28)
- "support at the $325 level"; Apple "fell to its long term support and rallied"; near-term range "top =
  $345 bottom = $335 IF you're asking me". Holds "(2) AAPU positions ... 1 being for Jan-15th"; a new
  downside trade "that $37 strike has be a starting point".
- **Our view:** duplicates 2026-12-19 B (Apple at support). "All time highs again" is a forecast we do
  not trade. The $37 strike as a low, assignment-OK starting point is +1 for signal #11.

### D. Half-day sessions: roll ~1 hour before the early close (Dec 29)
- "we close early on Thursday, so ROLL/CLOSE your Long Call trades ABOUT 1 hour prior to market close";
  tax-loss harvesting "has to be done by Dec-31st".
- **Our view:** sound habit, and +1 for signal #4 (roll the long BEFORE expiry). Desk note: the paper book
  was last priced 2027-01-01, a market holiday, so that mark is likely Dec-31 prices carried over. Check
  the marking job is not treating holidays and half-days as normal sessions. Tax is out of scope.

### RUNNING LEARNING SIGNAL (advise-only - do NOT wire without Yarden's ok; updated each week)
1. **The catalyst-classification gap.** John's biggest edge over our mechanical gate = judging a dip as
   *profit-taking (buyable)* vs *fundamental break (avoid)*. Our gate can't see this. Candidate: extend
   cpt_context toward a "why is it down" read (recent earnings? sector news? macro?) - we already have
   earnings proximity; the news/catalyst angle was deferred (the LLM `/why`). This is the strongest
   argument yet for that deferred layer. Still advise-only; watch for more instances first.
   +1 2026-12-04 MSFT "AI ghost": he doubts the fear but still waits rather than buying - his read
   gates caution more than entries.
   +1 2026-12-07/08 waits out Fed day + Nvidia report before any TNA entry - again caution, not buying.
   +1 2026-12-24 Micron beat expectations and still fell (market looks at 2027 data-center spending) - a
   good report alone does not tell you why a name is down.
2. **Confirmations (already in our engine, now validated by John's own words):** entry at/around the KC
   MID; broad-market regime as backdrop; the limit-order-at-the-number exit discipline.
   +1 2026-12-09 GGLL: still looks for bottoms "near the bottom of the Keltner Channel".
   +1 2026-12-24 "ALWAYS work your MID": limit below mid, step up. His "Zero time value cost" SOXL fill is
   an outlier; paper fills should never assume better than mid (desk check).
   +1 2026-12-28 PMCC: buy the 99-delta long, not the 70 delta ("The 99 effect", less time value).
3. **(2026-08-15) Long-call/short-call expiry offset.** John says he now buys the 99-delta long call
   ~2-3 weeks past the covered-call expiration as standard practice, not just when rolling underwater -
   a deliberate management buffer. Check whether `cpt_legs.py` matches this offset; if not, candidate
   parameter change (advise-only, one data point so far).
4. **(2026-08-27; corrected 2026-09-16) 99-delta long-call roll = cost-basis carry-forward.** New effective
   share cost basis = old basis + REALIZED LOSS on the old 99-delta + time value paid on the new 99-delta
   (all three, per John's NAIL example $46 + 0.02 + 0.09 = $46.11). That number becomes the CC-selling exit
   target - you must exit above it regardless of what you paid. Always roll the long BEFORE expiry or the
   market maker assigns you the shares. Our engine models no long-call roll at all - this is the spec for
   when we build it. Advise-only.
   +1 2026-12-29 half-day: roll/close long calls "ABOUT 1 hour prior to market close".
5. **(2026-08-27; TEMPERED 2026-12-01) John trades earnings via 2x ETFs, but only when LOW in range.** Oct-19 ELIL / Oct-20 METU he went hands-off when stretched into earnings - so our "earnings-soon=avoid" is mostly right; soften only for low-in-range names. He played NVDA earnings
   through NVDL (+$2,900 / 3 days). Tensions our `cpt_context` "earnings-soon = avoid" flag. Candidate: soften
   from AVOID to a size/structure caution. Verify against his earnings-trade video first; advise-only.
   AGAINST 2026-12-17: "Golden Rules of selling premium is to avoid a companies earnings report"; Google
   earnings "snapped me OFF". Only exception he names = deep OTM 1-day CSP (IV crush). Keep AVOID.
   +1 (for AVOID) 2026-12-21 ELIL Jan-15 expiry chosen before the Feb-03 earnings.
6. **(2026-08-27) "Close" = manage the SHORT leg, never realize a campaign loss.** John's cheap-to-close +
   PAUSE on NAIL confirms it. Supports the roll-don't-close-red fix already shipped; net-new is modeling a
   PAUSE state (banked, long alive, no active short) distinct from ROLLED. Advise-only.
7. **(2026-12-01) Failed-resistance regime tell.** Repeated failed breaks of a prior high (5x Oct-2026,
   8x Feb-2025) + rallies that fade intraday = RISK-OFF coming. Codeable; cpt_context lacks it. Advise-only.
   +1 2026-12-02 restated ("can not break through new resistance"; Mag-7 earnings as the next test).
8. **(2026-12-01) Regime-aware SIZING - the top candidate.** John: "sizing... went too big on 4 trades".
   Our flat 10%/trade produced the same concentrated losses (DPST/IREN/NAIL). Candidate: half size when
   regime = RISK-OFF. Needs Yarden's ok; validate on a replay copy first.
   +1 2026-12-02 "trading smaller and picking my spots"; +1 2026-12-04 "go small, 5 contracts".
   +1 2026-12-14 "if I take any action its small"; +1 2026-12-16 "trade small , try not to have FOMO".
   +1 2026-12-24 AI chips: "just nibble rather than establish large positions" (200-300 instead of 500).
9. **(2026-12-01) Hedged ITM CC (collar: + protective put, ~3-month).** New John structure after the
   washout. Wait for his published numbers + 2-3 live trades before modeling.
   2026-12-19 calculator posted, still no trade numbers or results. Still wait.
10. **(2026-12-01) Universe: add a Dow/S&P vehicle (UDOW/UPRO).** They fell ~half as much as the Nasdaq
   in all 3 recent corrections; John is shifting there + LABU/DPST/FAS/ELIL + DRAM. Yarden's call.
   +1 2026-12-02/04 keeping UPRO, adding TNA, avoiding TQQQ; Dow/S&P "held up" again.
   +1 2026-12-07/08 TNA (Russell) is his main focus; "the Russell has held up well".
   AGAINST (financials part only) 2026-12-14/16: FAS $140 under water, regional banks "worse month ever".
11. **(2026-12-01) ITM strike = expected-move lower bound + support + >=1.2-1.5%/wk.** Not delta, not IV.
   Check strategy_pick against this (desk task).
   +1 2026-12-01 METU $21: strike chosen where assignment is acceptable and a good second-trade start.
   +1 2026-12-07 TNA $50: strike where price "fell below ... and rallied above it and has held" 4 days.
   Mixed 2026-12-09 ELIL: now quotes a flat "about -5% ITM" rule instead of the expected-move method;
   his 4-trade look-back is hindsight in a rising name - not evidence for either method.
   +1 2026-12-15 TNA $40 CSP "near its recent bottom", good second trade if assigned; pays only 0.88%/wk.
   AGAINST 2026-12-23 TNA $49 strike vs $49.13 cost: a small loss if assigned, taken out of "impatience"
   with 4 days left. His own rule broken, not a new rule.
   +1 2026-12-28 AAPU: "$37 strike has be a starting point" for a new downside (low) trade.
12. **(2026-12-01) 250-day MA as a support/context flag.** John cites it on S&P, TNA, DPST, META. Cheap to
   compute; advise-only.
   +1 2026-12-02 S&P re-took its 200-day MA - he uses 200 and 250; the idea is "a long MA", not one length.
13. **(2026-12-01) Do NOT adopt the "Blended Trade" (averaging down).** Conflicts with his own sizing lesson.
14. **(2026-12-05) Small size split across several strikes (strike ladder).** John Dec-04: "go small, 5
   contracts with different strikes". One data point; watch for repeats before considering it.
   +1 2026-12-24 a TIME ladder: SOXL "do 300 or maybe 200 ... watch the trade for a week, then maybe enter
   the other". Same idea (split the entry); two data points now.
15. **(2026-12-12) Hold new entries the day before a big macro event.** John Dec-07/08 paused TNA until the
   Fed decision and the Nvidia report had passed. cpt_context has earnings dates but no Fed/CPI calendar.
   Two emails, same week; watch for repeats. Advise-only.
16. **(2026-12-12) Year-end ETF distributions can distort our paper marks.** Price drops by the payout and
   the OCC may adjust strikes. No distribution handling in code. Desk check in late Dec before trusting a
   sudden overnight P&L move on a held ETF. Advise-only.
   +1 2026-12-16 AMZU "did not send out its late year distribution yet , so strike prices might be adjusted".
   +1 2026-12-29 TNA $0.11 payout triggered early exercise of his deep ITM call (see #19).
17. **(2026-12-19) Prefer names that held up in the correction (relative strength).** John Dec-16/17 picks
   AMZU and AAPU for their "resilience" while the market fell. Checkable (fall vs SPY/QQQ over N weeks).
   Watch only: his examples are self-selected, and FAS was also a "held up" pick that went under water.
18. **(2026-12-26) Show banked profit separately from trading money.** John Dec-24: 25% of realized profit to
   a tax account; set aside profit in SGOV/SPYI so it is not all redeployed ("Where is it?"). Candidate for
   the paper book: a reporting-only line "realized profit banked" vs "capital at risk" - no change to
   sizing or trades. We would use REALIZED profit, not his "Projected Premium Profit". Advise-only.
19. **(2027-01-02) Early assignment before a payout.** John Dec-29: TNA $45.50 deep ITM call exercised early
   ahead of a $0.11 payout; he ends up short shares, hedged by the 99-delta long, then closes both. Our
   code appears to assume short calls live to expiry. Candidate: flag "deep ITM + little time value + payout
   before expiry" as assignment risk, and model the short-shares state (who owes the payout). One data
   point; advise-only.
