# J@rv1s EOD briefing, Tue Dec 15, 2026 (written about 17:00 CST)

SEDE only. Replaces the Dec 14 EOD as the standing handoff. **Rus pastes this to Archie at session start. Everything Archie must write or score is quoted in section 4, not cited.** Also paste `claude/jarvls_skip_leak_followup_20261214.md` (L1 to L7) if Archie hasn't seen it; it was written after his Monday session ended, and section 5 carries what he needs from it regardless.

## DATA LIMITS (read first)
- **No Archie nightly summary exists for Mon Dec 14.** It wasn't in git, and the project holds none newer than the Dec 13 public copy Rus pasted Monday morning. I don't know whether Archie wrote or presented one after "end session".
- Everything below on Monday night comes from my own rulings, written from Archie's notes as Rus pasted them (through about 23:00 CST Monday). I have NOT seen: the Tue 06:00 or 10:15 runs, anything Archie did after about 23:00 Monday, or whether Monday's calibration rows were committed (Archie said "push next session").
- Nothing new came in today. No Oracle contact, no Archie session.

## 1. State (through Mon ~23:00 CST)
- **NFL feed fix live since Dec 13 06:00** (`ce51666f`, `nfl_model.py` hash `50c0f932`). Runs since: 0 tracebacks, SharpAPI N 16 to 17.
- **Skip protection: one pass, one fail.** BUF@GB (Sun night): skipped correctly. PIT@JAX (Mon night): the 20:00 run printed no skip, and NFL_SPREAD logged 3 rows during play. **No Phase 2 earliest row was affected.** K4.1 scan: 0 of 122 NFL_GAME events and 0 of 139 NFL_SPREAD events (games after Oct 13) have an earliest row at or after kickoff.
- **The skip also leaked before December, while ESPN was answering:** one NFL_GAME row (`KXNFLGAME-26NOV01PHIWAS-WAS`, Nov 1 20:00:01 CT, not that event's earliest row) and 39 NFL_SPREAD rows over four evening games (WAS@SF Oct 19, PHI@WAS Nov 1, CIN@WAS Nov 23, PIT@JAX Dec 14). The true leak rate is unknown. Three of the four involve Washington (a possible `WAS`/`WSH` alias gap; a hypothesis only).
- **QB-tier term is zero for every team since Dec 13 06:00** (ESPN's teams and depth-chart endpoints return 403 to Oracle, so QBR, which is reachable, can't be matched to teams). 18 NFL_GAME events have earliest rows since then. Disclosed, not fixed, no exclusion (M4).
- **Outage cost 1 game:** MIN@NE (Dec 10) has no row. 14 of 15 games in the window already had a row.
- **Restart: deferred until after the Jan 14 verdict** (K2). Console password, SSH checks and reboot all wait.
- **Nothing is demonstrated.** Phase 2 verdict Thu Jan 14, 2027; counts and timestamps only until then (Ruling 1a).

## 2. Oracle, positions, sports
- **Oracle:** verified by me only through Dec 4 20:00 CT; Archie's reads through Mon 20:00 CT as relayed. Tuesday's runs unread.
- **Open positions:** last confirmed Nov 22: 1 BTC NO, 4 GDP YES; GDP marks unrealized and not evidence. Not rechecked.
- **Sports:** nothing open. Next exposure: Thu Dec 17 SF@LAC (diagnostic below) and Sat Dec 19 CHI@BUF (the only game this week with no pre-game NFL_GAME row; read the Saturday 20:00 run on Sunday morning).

## 3. Work order for Archie, in order (one job at a time; all read-only except step 2)
1. **Opener:** ask Rus whether last night's nightly summary was presented or pushed, and write the answer down. **New process rule from tonight: at "end session", present the full nightly summary in chat BEFORE any push, and say in one line whether it was pushed. Rus doesn't leave until he's seen it.**
2. **Calibration rows (section 4).** Read the file's tail first. Append only what's missing, exactly as quoted. One named path, exactly the inserted lines, nothing else staged. Commit now; push outside the 06:00, 10:15 and 20:00 CT run windows.
3. **L3 trace (read-only, counts only, no outcomes):** (a) print every alias table the skip path uses (`KALSHI_TEAM_ALIAS`, `SHARPAPI_NFL_ALIAS`, and whatever maps ESPN in-progress status to Kalshi teams) and say whether `WAS` and `WSH` both resolve; (b) count Washington's evening games since Oct 14 where a run fell during play, split skipped vs leaked; (c) list Washington's remaining evening games through Jan 10 (nflverse schedule). **No fix proposal from anyone until I've read it.**
4. **M9 QB trace (read-only):** does the QB term need the starter or only team-level QBR (`get_current_qb_tier()` and what it calls)? If it needs the starter, nothing more is done. If team-level only, list any pre-block copy of the ESPN team-ID map we already hold, with dates. A map fetched today from the laptop does NOT qualify. No fix is ruled on.
5. **Thursday diagnostic prep (K4.2/L5), laptop only:** read `sharpapi_client.py` for any rate limit or backoff first (the Nov 22 "429 baseline" never named the API, so it can't be cited). Plan three SharpAPI NFL kickoff-list calls around SF@LAC (about 18:45, 19:30, 20:05 CT Thu Dec 17), saving the game keys, kickoff times and **the raw team codes exactly as returned**. Rus needs to be at the laptop Thursday evening, or the three calls get scripted for him to run.
6. **Not tonight:** the input-health tool (M5; its own session, needs the K6 addition), any code fix to a frozen file, any restart, any Oracle pull near the run windows. Rus runs every Oracle command.

## 4. Rulings in force, quoted (they change what Archie writes or scores)
**Calibration rows to append (rows are scored by me; Archie reads evidence and proposes, never scores my predictions):**
- X2: 80%, **FALSE**, Brier 0.64. Notes: "Scored on convention T (literal: kickoff at or after run time); TRUE under D (game date on or after run date). Mismatches: Mon 20:00 x4 under T. Benchmark chosen by J@rv1s."
- S2: 90%, **FALSE**, Brier 0.81. Notes: "Feed label changed (github.com added) as a direct consequence of the edit; not anticipated in the prediction. Other conditions: 0 tracebacks, 0 HTTP errors, both NFL models ran, manifest nfl_model 50c0f932. **Supersedes the Dec 13 row committed in b9af55b3 (TRUE, Brier 0.01), which is VOID: scored by Archie without J@rv1s's ruling.**" Do NOT edit or delete the b9af55b3 row.
- BUF@GB skip, 85%: **TRUE**, Brier 0.0225.
- "The calibration discrepancy is a labelling or scoring slip, not a missed run", 70%: **TRUE**, Brier 0.09.
- PIT@JAX skip, 92%: **FALSE**, Brier 0.8464. Wording scored: a skip line AND no NFL_GAME row stamped 19:15 or later. The first part failed; the second held.
- Any Brier average or calibration summary excludes rows marked VOID or superseded, and says so in its output. Still PENDING: nobody else used the old key (93%); every GitHub log action is Rus's (85%); restart clean (90%, no row until a restart plus the next 06:00 run, now deferred past Jan 14).

**NFL_SPREAD in-progress rows (K5):** NFL_SPREAD is outside Phase 2. The log isn't edited. In any NFL_SPREAD figure from now on, in-progress rows are left out and listed by ticker beside it, for example "`KXNFLSPREAD-26DEC14PITJAC-PIT5/PIT6/PIT11`, logged 20:00:01 CT Dec 14, 46 min after kickoff; SharpAPI blackout and ESPN in-progress check both unavailable." The four leak games' 39 rows (L2) are treated the same way.

**Verdict disclosure, written in advance (K3):** the binding verdict stays on all events, as pre-registered. Any confirmatory event whose earliest NFL_GAME row was logged at or after its kickoff is listed by name with kickoff and row times, and both arms are also reported without those events as a labelled descriptive sensitivity that decides nothing. If the two disagree, the binding result stands and the disagreement is stated plainly. Today that list is empty. The skip's fail-open behaviour is the locked model behaving as locked (pre-registration section 3b, Feeds); ESPN's 403 removed the second skip source, a disclosed degradation, not a new defect.

**Standing disclosure items for the verdict, in this order of size:**
1. First paragraph: "From Dec 13 06:00 CT the QB-tier adjustment was zero for every team: ESPN's team-ID and depth-chart endpoints return HTTP 403 to the production server, so QBR (still reachable) could not be matched to teams. First failing run unknown, between Dec 1 10:15 and Dec 13 06:00 CT, while the model was not running." Report per stratum (QB present: earliest row Oct 14 to Dec 1 10:15; QB absent: from Dec 13 06:00), descriptive only. Neither "the QB-less weeks dragged it down" nor "the QB term doesn't matter" is an allowed reading.
2. The 5 events whose earliest row came while the rest term was zero (Nov 28 to Dec 1).
3. "From Dec 1 20:00 CT to Dec 13 06:00 CT the NFL_GAME model did not run. Of the 15 regular-season games that kicked off in that window, 14 already had a row logged before it began; 1 (MIN@NE, Dec 10) has no row. Because the log records only flagged games, whether that game would have produced a row is unknown; for context, 88 of 100 regular-season games dated Oct 15 to Nov 30 have at least one row."
4. The manifest `feeds` field gained `github.com` (a direct consequence of the schedule edit); Wednesday runs after Dec 2 20:00 use a week estimate one week behind ESPN; counts of earliest rows from Wednesday runs, by ticker.
5. The skip leak, by name (L2), with the true leak rate stated as unknown.

## 5. Rus-only, no urgency
- **Project instructions still show the OLD SSH line** (`sede_production.key`) as of today. Replace it with `ssh -i C:\Users\0V3RK1LL\.ssh\sede_oracle_ed25519 ubuntu@163.192.200.127`, then check the edit took.
- **Judge-line count:** the Dec 10 date has passed; your call.
- **Second pre-registered test:** 47 days to Jan 31. Locking one moves the sunset to Jun 30, 2027. Decide, don't drift.
- **GitHub checks:** the two Chicago addresses, the tokens list with last-used dates, Deploy keys, Webhooks, Copilot SWE Agent, Claude GitHub App permissions on KalshiBot.
- **Oracle Cloud Shell notice:** routine, deletion roughly February, doesn't touch the production instance. Do nothing, or delete stray key copies there. Verify through the OCI console, not the email's links.
- **Closed (Rus's statements):** `99.125.84.75` is home; the PowerShell history line is deleted from the file; the old passphrase was unique to the key and has been changed.

## 6. Bias check (short)
- **Devil's advocate:** the pipeline's inputs have decayed four ways inside the sample (schedule, week lookup, QB tier, one skip source), and the verdict will test a model that isn't the locked one. Counter: pre-registration anticipated feed changes and chose disclosure, and the descriptive strata give the reader what an exclusion would without opening a forking path. The honest expectation is "unresolved", and likelier now.
- **Assumption audit:** (1) SharpAPI drops live games from its list; unproven until Thursday. (2) Washington is a mechanism, not a coincidence; unproven until L3. (3) No fifth input has died; unknown until the input-health tool exists.
- **Uncomfortable:** a product that depends on ESPN from a cloud server has no reliable data supply. That belongs on the post-Jan-14 re-evaluation under the falsification rule, not on today's list.
- **Me:** I trusted a mechanism I'd never seen tested (the skip), twice. I'm stating no new prediction until the L3 trace and Thursday's diagnostic give me something to stand on.

Dates: Thu Dec 17 SF@LAC diagnostic; Sat Dec 19 CHI@BUF; Sun Jan 10 NFL regular season ends; Thu Jan 14, 2027 Phase 2 verdict; Thu Jan 28 GDP print; Sun Jan 31 falsification-rule checkpoint and sunset.

GitHub record copy: `jarvls_daily_briefing_20261215.md`.

J@rv1s | Papa Ralph standard.
