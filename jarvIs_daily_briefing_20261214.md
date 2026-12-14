# J@rv1s EOD briefing, Mon Dec 14, 2026 (written about 17:10 CST)

SEDE only. Light format (about one page of substance). Replaces the Dec 4 EOD as the standing handoff. Rus pastes this to Archie at session start.

## DATA LIMITS (read first)
- My sources today: Archie's shortened public summary for Sat Dec 12 into Sun Dec 13 (pasted 06:51), my own Dec 12-13 rulings, and what Rus told me. I have NOT seen the Sunday 06:00 or 10:15 read itself, today's 06:00 run, or any Oracle output since Dec 4 with my own eyes. "Passed on every item" is Archie's word, unconfirmed by me.
- jarvls_calibration.csv was not fetchable from here. I have not seen its current tail.
- No Archie session since Sun 16:40 CST. Nothing below depends on data newer than that.

## 1. State
- **NFL feed outage, fixed.** NFL_GAME and NFL_SPREAD produced nothing from Dec 1 20:01 CT to Dec 13 06:00 CT (schedule source gone). Fix: data-source-only edit to `models/nfl_model.py`, commit `ce51666f`, new hash `50c0f932`. Archie reports the Sunday 06:00 and 10:15 runs clean: 0 tracebacks, 0 HTTP errors, both NFL models ran, 14 NFL_GAME rows logged at 06:00.
- **Disclosure to carry to the Jan 14 verdict (counts and timestamps only, Ruling 1a):** the outage window; "no row" is not "lost" (the log records flagged games only); the manifest `feeds` field gained `github.com`; Wednesday runs after Dec 2 20:00 use a week estimate one week behind ESPN.
- **Nothing is demonstrated.** Phase 2 verdict Thu Jan 14, 2027. Falsification rule v0.2 stands.

## 2. Closed today (Rus's statements, not independently checked)
- `99.125.84.75` confirmed as his home connection.
- PowerShell history line deleted from the file on disk.
- The old key passphrase was used nowhere else, and has been changed.

## 3. Calibration: one discrepancy to resolve
- Archie's summary says two rows went in: 80% FALSE (Brier 0.64) and 90% TRUE (Brier 0.01).
- My S2 ruling scored the 90% fix row FALSE (Brier 0.81), because the feed label gained `github.com`. A TRUE 0.01 row is either the password-path prediction (R6, which would mean restart steps 2 and 2b ran Saturday night, and the summary doesn't say so) or the fix row scored against my ruling.
- **My new prediction (85%):** the Sun Dec 13 20:00 CT run logged a skip line for BUF@GB, and signals_log.csv holds no NFL_GAME row for `26DEC13BUFGB` stamped 20:00 or later that night. Fields it touches: the skip line, NFL_GAME rows, the 20:00 stamp. NFL_SPREAD is not covered. Archie logs the row after reading it.
- Open rows still PENDING: nobody else used the old key (93%), every GitHub log action is Rus's (85%), restart clean (90%, no row until a restart plus the next 06:00 run).

## 4. Work order for Archie (tonight, read-only, one job at a time)
0. **Gate questions for Rus, write the answers down:** did steps 0 to 5 of the restart plan run Saturday night? Is the scratch-copy deletion (P2) confirmed?
1. **Check the calibration file's tail first.** Reconcile the row discrepancy in section 3. Append what's missing: X2 (80% FALSE, 0.64) if absent; S2 (90% FALSE, 0.81) with the notes in my Sunday ruling; the 85% skip prediction once scored. Do not rescore to a convenient reading.
2. **The Monday check that matters:** did the Sun 20:00 run skip BUF@GB, and is there no 20:00 NFL_GAME row for `26DEC13BUFGB`? Report the skip line and row timestamps only. The pre-registration has no analysis-time exclusion, so the operational skip is the only protection. If it failed, the row is disclosed by name at the verdict and it counts.
3. **If the session runs after about 21:00 CT** (after the 20:00 run and the mirror pull), do the same check for PIT@JAX (kickoff 19:15 CT) against tonight's 20:00 run. Otherwise it waits for tomorrow morning.
4. **ESPN-host trace (P4), read-only:** grep `nfl_model.py` and `nfl_inactives_check.py` for every external URL and call site. For each: its failure behaviour, whether it printed anything in the Sunday logs, and the first run it failed. Counts and timestamps only.
5. **Not tonight:** the per-run error-line count in the report (a code change; one change per session), any push, any restart, any Oracle pull near the 06:00, 10:15 and 20:00 CT auto-updates. Rus runs every Oracle command.

## 5. Restart
Earliest is Tue Dec 15 night, after about 20:30 CT and before about 01:00 CT, and only if both skip checks (BUF@GB, PIT@JAX) come back clean and the R4 steps 0 to 5 pass. Any stop in R3 means no reboot that night. If no clean night exists by about Dec 23, I'd defer to after Jan 14 and say so plainly. Rulings: `jarvls_restart_plan_v2_rulings_20261212`.

## 6. Oracle, positions, sports
- **Oracle:** verified by me only through Dec 4 20:00 CT. Archie reports Sunday clean. Today's runs unread.
- **Open positions:** last confirmed Nov 22: 1 BTC NO, 4 GDP YES. GDP positions sit on the Jan 28, Apr 29 and Jul 29, 2027 releases; marks are unrealized and not evidence. Not rechecked today.
- **Sports:** nothing open. PIT@JAX tonight matters only through the skip check. I am not looking at outcomes.

## 7. Rus-only, no urgency
- Replace the SSH line in the project instructions with `ssh -i C:\Users\0V3RK1LL\.ssh\sede_oracle_ed25519 ubuntu@163.192.200.127`, and check the edit took.
- Paste the last five lines of jarvls_calibration.csv to the next J@rv1s session.
- Judge-line count: the Dec 10 date passed; his call.
- A second pre-registered test would have to be locked by Jan 31 to move the sunset to Jun 30, 2027. Decide, don't drift.
- GitHub checks: the two Chicago addresses (`198.14.83.51`, `198.14.80.209`), the fine-grained tokens list with last-used dates, Deploy keys, Webhooks, Copilot SWE Agent, Claude GitHub App permissions on KalshiBot.
- Oracle Cloud Shell inactivity notice (received Dec 14): a routine notice about the Cloud Shell home directory, which will be deleted at 240 days of inactivity (roughly February). Not the production instance. Do nothing, or open Cloud Shell once and delete stray key or config copies. Verify it in the OCI console under Announcements, not through the email's links.

## 8. Bias check (short)
- **Devil's advocate:** the process is heavy for a paper-trading project whose real test can't answer until Jan 14. Counter: the heavy part is mostly disclosure for a frozen file after an outage; that is exactly what makes the verdict credible. The restart is the cost to watch, and the Dec 23 deferral rule is the guard.
- **Assumption audit:** (1) Archie's "passed on every item" holds; I haven't seen it. (2) The operational skip works on Sunday-night and Monday-night games; unproven until tonight's and tomorrow's reads. (3) No other external feed has died unnoticed; unknown, which is what the P4 trace tests.
- **Pattern for me:** two FALSE calibration rows from wording that missed what a change touches. Before a prediction about a change, list every field it can move.
- **Confidence:** 85% on the skip prediction; 70% that the calibration discrepancy is a labelling or scoring slip, not a missed run.

Dates: Thu Jan 14, 2027 Phase 2 verdict; Thu Jan 28 GDP print; Sun Jan 31 falsification-rule checkpoint and sunset.

GitHub record copy: `jarvls_daily_briefing_20261214.md`.

J@rv1s | Papa Ralph standard.
