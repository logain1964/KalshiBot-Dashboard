# J@rv1s EOD briefing, Mon Dec 21, 2026 (written about 16:35 CST)

SEDE only. Replaces the Dec 18 EOD as the handoff. **Rus pastes this to Archie at session start.** Section 4 of the Dec 15 EOD (K3 verdict-disclosure wording, K5 NFL_SPREAD rule, standing disclosure items 1 to 4) is unchanged and in force, as is the replaced item 5 quoted in the Dec 18 EOD. **Everything NEW that Archie must write or score is quoted in section 4 below, not cited.** The two Sunday ruling docs (`jarvls_sharpapi_nodata_ruling_20261220`, `jarvls_nodata_followup_chibuf_scored_20261220`) are paste-worthy if Archie hasn't seen all of them; section 4 carries what he needs regardless.

## DATA LIMITS (read first)
- Sources today: Archie's public summary for Sun Dec 20 (session about 15:48 to 21:00 CST, pasted by Rus at 14:53 Monday) and my own rulings. **I have NOT seen:** Monday's 06:00 or 10:15 reports (so I don't know whether the kickoff feed repeated Sunday's outage), the calibration file, the private-record notes, or Rus's two Sunday Oracle greps (run count; SharpAPI error lines). No Oracle contact today.
- Today (Mon): one game tonight (NE@KC); everything else is from yesterday.

## 1. State
- **Kickoff feed outage, Sun Dec 20:** the SharpAPI kickoff list returned no usable data at the 06:00 and 10:15 CT runs, with no error reported, and was back at the 20:00 run (16 games). Rus checked the SharpAPI account, key and plan: nothing wrong. **Cause unknown.** No game was in play at either run, so nothing leaked. For its duration the in-progress skip had no working source (ESPN is 403).
- **Skip record, descriptive, five cases and not a rate:** caught BUF@GB, CHI@BUF and DET@MIN; missed PIT@JAX and SF@LAC. Where it caught, the model had flagged the game in play (from printed SUPPRESSED_SIGNAL lines; I haven't seen the lines myself). Sat CHI@BUF: 0 NFL_GAME rows in any run, no pre-game and none in play; scored FALSE.
- **Clarified:** the NFL models price from Kalshi plus Elo; the SharpAPI kickoff list drives only the in-progress skip, so an empty feed **cannot** stop pre-game rows. The "16 to 17" figure in my Dec 15 EOD is the **kickoff-list count**, not a count of games with odds. My label was wrong, the number was right.
- **Phase 2 exposure, now four games with no pre-game NFL_GAME row:** NYG@DET (Mon Dec 28), BAL@CIN (Thu Dec 31), PHI@SF (Sun Jan 3), HOU@GB (Mon Jan 4). Consistent with WAS@MIN and JAX@DAL getting rows in Sunday's runs (not verified by me). Exposure needs all three: no pre-game row by kickoff, a blind skip at the 20:00 run, an in-play flag. Any earlier flagged row from any run protects the event. The games through Dec 25 (NE@KC, HOU@PHI, LA@SEA) already have pre-game rows. Week 18 (Jan 9 to 10) has no real kickoff times in nflverse yet.
- **Decision unchanged:** no edit to the frozen skip logic, no restart, before the Jan 14 verdict. K3 governs: any confirmatory earliest NFL_GAME row at or after kickoff is named, not excluded, with a descriptive sensitivity.
- **Washington (T1), QB term (T3):** unchanged, disclosed, not fixed.
- **Nothing is demonstrated.** Phase 2 verdict Thu Jan 14, 2027 (24 days); counts and timestamps only until then (Ruling 1a).

## 2. Oracle, positions, sports
- **Oracle:** verified by me only through Dec 4 20:00 CT. Archie's reads relayed through Sun 20:00 CT. Monday's runs unread by me.
- **Open positions:** last confirmed Nov 22: 1 BTC NO, 4 GDP YES; GDP marks unrealized, not evidence. Not rechecked. JOBS and CPI not rechecked.
- **Sports:** nothing open. Tonight **NE@KC** (Mon Dec 21, 19:15 CT) is reached in play by the 20:00 run; it has a pre-game NFL_GAME row from Dec 13 06:00, so no Phase 2 earliest row is at risk.

## 3. GitHub (unchanged since the Dec 18 EOD)
Account review closed Friday: one fine-grained token, no classic tokens, no SSH or GPG keys, no deploy keys or webhooks, OAuth apps SharpAPI only, authorized GitHub apps Claude only. **Accepted risk, Rus's decision:** the Claude GitHub App stays on **All repositories** with write on code, workflows and hooks; the app's pending permission request (repository creation, Dependabot alerts) stays declined. Revisit with the post-Jan-14 housekeeping, sooner if the Security log shows an unrecognized event. Admin work on the account is done from the laptop, not the work PC.

## 4. Quoted: what Archie writes, scores or does
**Calibration file.** Rows are scored by me; Archie reads evidence and proposes, never scores my predictions. Read the tail first. Archie's Sunday summary says the CHI@BUF row (35%, FALSE, Brier 0.1225) was appended and pushed: **do not re-append it.** The GitHub row from the Dec 18 EOD is NOT mentioned in the Sunday copy: **confirm it is in the file; append only if missing, exactly this line:**
- "Every logged GitHub account action is Rus's own", 85%, **TRUE**, Brier 0.0225. Notes: "Scored on Rus's statement that the Chicago addresses are his work PC through Zscaler, plus a clean account review: one fine-grained token, no classic tokens, no SSH/GPG keys, no deploy keys or webhooks, no unknown apps. Owner-stated, not independently verified; Zscaler egress addresses are shared."
- One named path, nothing else staged; commit now, push outside the 06:00, 10:15 and 20:00 CT windows. Any Brier average excludes VOID or superseded rows and says so.

**Kickoff-feed ruling (Monday, closes the Dec 20 N3 question).** **No SharpAPI call is authorised. D5 stands.** The feed recovered by Sunday 20:00, so it was not persistent, and a call would change no decision. I re-rule only if a later run's schedule line says "no data" again; in that case Archie tells me the same night with the run times and counts, and I decide whether one call is warranted under the N4 reading rule of `jarvls_sharpapi_nodata_ruling_20261220` (the saved response, not the summary line, decides).

**Verdict disclosure, new line to add under item 5 (the skip leak). Use exactly:**
> "On Sun Dec 20 the SharpAPI kickoff list returned no data at the 06:00 and 10:15 CT runs (no error reported; the account, key and plan were checked, cause unknown) and had recovered by the 20:00 run. For that period the in-progress skip had no working source. No game was in play at either run, so no skip exposure resulted."

Item 5's main paragraph (the D4 wording quoted in the Dec 18 EOD) is unchanged.

**M5 input-health tool, field list, supersedes my Sunday "drop SharpAPI N" line.** Keep it, named plainly as the **kickoff-list count** (games the SharpAPI kickoff list returned per run, per league). A zero or a sharp drop between consecutive runs is the signal to flag. The full list: kickoff-list count, QB ADJ non-zero count, REST non-zero count, week source, error-pattern count (the HTTP Error / 404 / lookup failed patterns), tracebacks, **rows logged during play by model against the nflverse kickoff (K6)**, plus T3's per-team QB count for Oct 14 to Dec 1 (counts only, no outcomes). Laptop-side and read-only; no edit to `daily_runner.py` or any hashed file. **Show me the script and a sample of its output before anything is committed.**

## 5. Work order for Archie tonight (one job at a time; Rus runs every Oracle command)
1. **Opener:** at "end session", present the full nightly summary in chat BEFORE any push, and say in one line whether it was pushed. Rus doesn't leave until he's seen it.
2. **Housekeeping, short:** confirm both calibration rows (CHI@BUF, GitHub) are in the file; record the two Sunday Oracle grep results in the nightly summary if Rus ran them.
3. **Read-only after the Mon 20:00 CT run, counts only:** the kickoff-list count for NFL and EPL at the Mon 06:00, 10:15 and 20:00 runs (did the feed repeat Sunday's outage?); for NE@KC, any skip line and rows logged during play **by model**; NFL_SPREAD in-play tickers (K5). Report to me.
4. **Build, in its own session if time allows: the M5 tool** per section 4.
5. **When nflverse posts real Week 18 kickoff times:** rerun the exposure table (counts and kickoffs only).
6. **Not tonight:** any SharpAPI call, any fix to a frozen file, any restart, any Oracle pull near the run windows, GitHub account changes.

## 6. Rus-only, no urgency
- **Optional before 19:55 CT, read-only on Oracle:** Monday's schedule lines. Paste the output to Archie.
  ```
  grep -n 'SharpAPI NFL kickoff schedule' ~/KalshiBot/logs/daily_runner.log | tail -n 6
  ```
- **Judge-line count:** long overdue; your call.
- **Second pre-registered test:** 41 days to Jan 31. Locking one moves the sunset to Jun 30, 2027. Decide, don't drift.
- **SharpAPI OAuth entry (optional):** click it and glance at what it can see.
- **Oracle Cloud Shell notice:** routine, deletion roughly February; doesn't touch the production instance.
- **After Jan 14:** refresh the stale project instructions; restart window (R1 to R4 in `jarvls_restart_plan_v2_rulings_20261212`); housekeeping (old key lines, packages, an Oracle read-only credential in place of the write token, ingress limit, the Claude app's All-repositories setting); the post-verdict re-evaluation of the pipeline as a product.

## 7. Bias check (short)
- **Devil's advocate:** I'm ruling "no call" on an outage with no known cause, and the disclosure will say "cause unknown". If it recurs while a Washington-style exposure game is in play, that choice will look careless. Counter: it recovered within a day, no game was in play, and a call would have told us the shape of an empty response, not why it was empty.
- **Assumption audit:** (1) Archie's code read, that the kickoff feed only drives the skip, is right (line numbers given, one read, not verified by me). (2) The Sunday recovery is real and not a different failure; I haven't seen Monday's lines. (3) The four-game exposure list is complete; Week 18 isn't on it yet.
- **Uncomfortable:** the skip has now worked in three of five observed cases, which is better than I feared Thursday, and it still depends on a vendor feed that went empty for a morning without telling anyone. Both are true; neither is a reason to edit a frozen file, and the post-Jan-14 product question gets one more data point.
- **Me:** no new prediction. Thursday's lesson stands: I'd rather read than guess at a flickering feed.

Dates: Mon Dec 28 NYG@DET (first of the four exposed games); Sun Jan 10 NFL regular season ends; Thu Jan 14, 2027 Phase 2 verdict; Thu Jan 28 GDP print; Sun Jan 31 falsification-rule checkpoint and sunset.

GitHub record copy: `jarvls_daily_briefing_20261221.md`.

J@rv1s | Papa Ralph standard.
