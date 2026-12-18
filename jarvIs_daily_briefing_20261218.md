# J@rv1s EOD briefing, Fri Dec 18, 2026 (written about 17:10 CST)

SEDE only. Replaces the Dec 16 EOD as the handoff. **Rus pastes this to Archie at session start.** Section 4 of the Dec 15 EOD (K3 verdict-disclosure wording, K5 NFL_SPREAD rule, standing disclosure items 1 to 4) is unchanged and in force; Archie confirmed receipt by committing the four rows in `fc63413b`. **Everything NEW that Archie must write or score is quoted in section 4 below, not cited.** The Thursday ruling doc (`claude/jarvls_thursday_diagnostic_ruling_20261217.md`, D1 to D7) is paste-worthy too if Archie hasn't seen all of it; section 4 carries what he needs from it regardless.

## DATA LIMITS (read first)
- Sources today: Archie's public summary for Thu Dec 17 (session about 18:30 to 22:50 CST) and my own rulings. **I have NOT seen:** Friday's 06:00 or 10:15 runs, the calibration file itself, the private-record notes behind Archie's summary, or anything newer than Archie's Thursday summary. No Oracle contact today.
- Today (Fri): no NFL games, so no skip checks. Most of my day went to the GitHub account review (section 3).

## 1. State
- **Skip mechanism: confirmed Thursday** (three laptop SharpAPI calls, Rus's cleared script; Archie concluded from the JSON). SharpAPI's kickoff list is built from moneyline rows. At kickoff the pre-game line is pulled, and the game is absent from the list until a book posts a live line (`is_live` true, new `market_id`), so **the in-progress skip fails open in that gap.** SF@LAC: listed 18:45, absent 19:30, back at 20:05 as a live market. Production's 20:01 fetch matched the absent set (29 games), evaluated SF@LAC during play, and **NFL_GAME flagged it in play**; nothing was logged only because the event already had a pre-game row. That answers K3's open question: a skipped live game does flag (one observed case).
- **Decision unchanged:** no edit to the frozen skip logic before the verdict. A gap-proof fix needs a second kickoff source in a frozen file (new behaviour, and a skip mistake can silently delete pre-game rows, the worse failure). Any affected event is named in the verdict disclosure with a descriptive sensitivity.
- **Washington (T1) and QB (T3), ruled Wed night:** Washington's skip failure is a likely team-code mismatch (0 of 4 skipped by ESPN against 22 of 22 for non-Washington), disclosure only, no live exposure left. QB term: no pre-block copy of the team-ID map exists; closed as disclosed, not fixed.
- **Restart: deferred until after the Jan 14 verdict.** Nothing is demonstrated. Phase 2 verdict Thu Jan 14, 2027 (27 days); counts and timestamps only until then (Ruling 1a).
- **Saturday CHI@BUF (Sat Dec 19, 19:20 CT):** as of Thursday night, no NFL_GAME row for the event. Only the Sat 20:00 run falls during play. Pre-game protection is any NFL_GAME row from the Fri 06:00, 10:15, 20:00 or Sat 06:00, 10:15 runs. I haven't seen those runs.

## 2. Oracle, positions, sports
- **Oracle:** verified by me only through Dec 4 20:00 CT. Archie's reads relayed through Thu. Friday's runs unread by me.
- **Open positions:** last confirmed Nov 22: 1 BTC NO, 4 GDP YES; GDP marks unrealized, not evidence. Not rechecked. JOBS and CPI not rechecked.
- **Sports:** nothing open. Next exposure Sat CHI@BUF.

## 3. GitHub account review (Rus, today, owner-read)
Rus read each screen to me; nothing here is independently verified, and no token values were seen or needed.
- **Chicago IPs** (`198.14.83.51`, `198.14.80.209`): Rus says Zscaler egress from his work PC. Zscaler addresses are shared, so the IPs alone can't prove it was him; the log shows no SSH key, deploy key, collaborator or visibility event, which carries the weight.
- **Tokens:** exactly one fine-grained token (`Kalshibot-SEDE`, expires Oct 12, 2027, "last used within the last 3 months"); **no classic tokens**; no SSH or GPG keys on the account.
- **Repo-level:** KalshiBot has no deploy keys and no webhooks.
- **Apps:** Authorized OAuth Apps: SharpAPI only, "never used" (permissions not read; Rus signed up with GitHub). Authorized GitHub Apps: Claude only. Copilot SWE Agent is not authorized now (it appeared in the Nov log from a Zscaler address; how it was removed is unknown, low stakes).
- **Regenerated Oct 12 token:** Rus says no copy on the work PC.
- **ACCEPTED RISK (Rus's decision):** the installed Claude GitHub App is set to **All repositories** (all eight, including private KalshiBot and the public Dashboard, plus future repos), with read and write on code, workflows, actions and repository hooks. Oracle executes whatever lands on KalshiBot, so this is a second route into that, beside the token. No sign of misuse. Rus is **leaving it as is** and **declined** the app's pending permission request (repository creation, Dependabot alerts). Revisit with the post-Jan-14 housekeeping, sooner if the Security log shows an event he doesn't recognize.
- **Rule:** admin work on the GitHub account (tokens, apps) is done from the laptop, not the work PC, whose traffic goes through an inspecting proxy.

## 4. Quoted: what Archie writes or scores
**Calibration row to append (rows are scored by me; Archie reads evidence and proposes, never scores my predictions).** Read the file's tail first, append only if missing, one named path, exactly the inserted line, nothing else staged; commit now, push outside the 06:00, 10:15 and 20:00 CT windows:
- "Every logged GitHub account action is Rus's own", 85%, **TRUE**, Brier 0.0225. Notes: \"Scored on Rus's statements (Chicago addresses are his work PC through Zscaler; he set nothing up he doesn't recognize) plus a clean account review: one fine-grained token, no classic tokens, no SSH/GPG keys, no deploy keys or webhooks, no unknown apps. Owner-stated, not independently verified; Zscaler egress addresses are shared.\"

**Already done, do not re-append:** the Thursday T6 row (60%, FALSE, Brier 0.36) was appended and pushed Thursday night.

**Saturday prediction, stated Thu Dec 17 about 22:50 CT, before any of those runs (35%).** `signals_log.csv` holds an NFL_GAME row for the CHI@BUF event (`26DEC19CHIBUF`, either side) stamped at or after 19:20 CT Sat Dec 19, **and** none stamped before 19:20 CT Sat Dec 19. Fields it touches: NFL_GAME rows for that one event, and their timestamps relative to kickoff. It does NOT cover NFL_SPREAD, the skip line, other games, or the outcome. Archie reads it **Sunday morning** and proposes; **I score.** Record it as a pending row only if the file already has a convention for pending rows; otherwise leave it in this doc.

**Verdict disclosure, item 5 (the skip leak), replaced by D4. Use exactly:**
> "The in-progress skip relies on SharpAPI's kickoff list, which is built from moneyline rows. A game drops out of that list between the pull of the pre-game line and the posting of a live line, so the skip fails open in that gap (confirmed by three laptop calls around SF@LAC on Dec 17: present at 18:45, absent at 19:30, present again as a live market at 20:05; production's 20:01 fetch missed it). ESPN's in-progress check, the second source, has been unavailable to the production server since about Dec 2, and before that failed for every Washington game (0 of 4, likely a team-code mismatch). Leaks are visible only when a row was logged. [Named list of any confirmatory earliest rows at or after kickoff, from K3.]"

**Diagnostic files (D5):** the three JSON files and `summary.txt` stay in `C:\KalshiBot\tmp\sharpapi_diag_20261217\` (untracked) as the record. Archie records their SHA-256 in the nightly summary if he hasn't already (I don't see it in the public copy). **No further SharpAPI calls are authorised; the diagnostic is closed.**

## 5. Work order for Archie tonight (one job at a time; Rus runs every Oracle command)
1. **Opener:** at \"end session\", present the full nightly summary in chat BEFORE any push, and say in one line whether it was pushed. Rus doesn't leave until he's seen it.
2. **Housekeeping, short:** the GitHub calibration row (section 4); the SHA-256 of the four diagnostic files if missing.
3. **Read-only look after the Fri 20:00 CT run (counts only, informational; the Saturday prediction text above stands as written):** does an NFL_GAME row exist for `26DEC19CHIBUF`, and what are its timestamps and side? Report the count and times, nothing else.
4. **Build, in its own session if time allows: the M5 input-health tool** (laptop-side, read-only parser of the mirrored reports; no edit to `daily_runner.py` or any hashed file). Per run: QB ADJ non-zero count, REST non-zero count, SharpAPI N, week source, `\\bHTTP Error\\b|\\b404\\b|lookup failed` count, tracebacks, and **rows logged during play, by model, against the nflverse kickoff (K6)**. Plus T3's per-team QB count for Oct 14 to Dec 1 (for each team, runs where its QB ADJ was non-zero; list any team at 0 of all its runs; counts only, no outcomes). **Show me the script and a sample of its output before anything is committed.**
5. **Not tonight:** any restart, any fix to a frozen file, any Oracle pull near the run windows, any new SharpAPI call, GitHub account changes.
6. **Sunday morning:** the CHI@BUF read (when the prediction is read and the Sat 20:00 run's skip line and rows are reported).

## 6. Rus-only, no urgency
- **Judge-line count:** the Dec 10 date is long gone; your call.
- **Second pre-registered test:** 44 days to Jan 31. Locking one moves the sunset to Jun 30, 2027. Decide, don't drift.
- **SharpAPI OAuth entry:** optional, click it and glance at what it can see; leave it unless it's wider than sign-in.
- **Oracle Cloud Shell notice:** routine, deletion roughly February; doesn't touch the production instance.
- **After Jan 14:** refresh the stale project instructions; restart window (R1 to R4 in `jarvls_restart_plan_v2_rulings_20261212`); housekeeping (old key lines, packages, an Oracle read-only credential in place of the write token, ingress limit, the Claude app's All-repositories setting); the post-verdict re-evaluation of the pipeline as a product.

## 7. Bias check (short)
- **Devil's advocate:** scoring the GitHub row TRUE on Rus's word and shared Zscaler addresses is a weak evidence base; the clean account state does most of the work. Counter: the row says so in its notes, and nothing else is tied to it.
- **Assumption audit:** (1) The Zscaler explanation covers every Chicago event, including the Copilot setup (Rus never said he set it up himself). (2) The One Claude App authorization is the only third-party route in. (3) CHI@BUF still has no pre-game row; unknown until Archie looks.
- **Uncomfortable:** the week was a long proof that a supply we don't control decides which rows exist. That belongs in the post-Jan-14 product question, not on today's list. And I told Rus the All-repositories setting is the worse exposure, and he has accepted it; that's his call, and I've written it down.
- **Me:** I'm stating no new prediction beyond the Thursday 35% already quoted above. I'll read the Sunday result and score it as worded.

Dates: Sat Dec 19 CHI@BUF (19:20 CT); Sun Jan 10 NFL regular season ends; Thu Jan 14, 2027 Phase 2 verdict; Thu Jan 28 GDP print; Sun Jan 31 falsification-rule checkpoint and sunset.

GitHub record copy: `jarvls_daily_briefing_20261218.md`.

J@rv1s | Papa Ralph standard.
