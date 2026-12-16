# J@rv1s EOD briefing, Wed Dec 16, 2026 (written about 16:50 CST)

SEDE only. Light format. Replaces the Dec 15 EOD as the handoff; **its section 4 (calibration rows, K5 NFL_SPREAD rule, verdict disclosure wording) is unchanged and still in force. Archie confirmed receipt by committing the four rows in `fc63413b`.** Rus pastes this to Archie at session start.

## DATA LIMITS (read first)
- Sources today: Archie's public summary for Tue Dec 15 (session about 22:05 to 22:15 CST) and the project docs. **The "private record" notes behind his two traces were not pasted, so I haven't ruled on them.**
- Not seen by me: Tue or Wed runs (06:00, 10:15), the calibration file itself, and anything newer than Archie's Tue 22:15 summary. No Oracle contact today.
- Today (Wed): no NFL games, so no skip checks.

## 1. State
- **Unchanged from the Dec 15 EOD, with Archie's Tuesday additions (public copy):** of 32 occasions since Oct 14 when a scheduled run reached an NFL game in play, the primary in-progress check skipped every game except Washington's (0 of 4), which fits a `WAS`/`WSH` team-code mismatch (unconfirmed). The backup kickoff-time check alone caught 2 of 6. None of the leaks is an earliest NFL_GAME row. No remaining Washington game falls in a run window. The QB input depends on an outside team-ID lookup the server is refused, and no saved copy exists.
- **My preliminary reads (NOT rulings; I haven't seen the traces):** the Washington hypothesis is plausible, and if confirmed it becomes a disclosure item by name with no live exposure left; the QB question closes as "disclosed, not fixed" unless the private record says the QB term can be restored from something we hold; the backup check is weak, so every remaining evening game reached by a 20:00 run is exposed under K3's three conditions.
- **Restart: deferred until after the Jan 14 verdict.** Nothing is demonstrated. Phase 2 verdict Thu Jan 14, 2027, counts and timestamps only until then.
- **Closed today:** the project instructions now show the new SSH key line (verified in the reloaded copy). The rest of the instructions' state text is stale; refresh after Jan 14.

## 2. Oracle, positions, sports
- **Oracle:** verified by me only through Dec 4 20:00 CT. Archie's reads relayed through Mon 20:00 CT. Tue and Wed runs unread by me.
- **Open positions:** last confirmed Nov 22: 1 BTC NO, 4 GDP YES (GDP marks unrealized, not evidence). Not rechecked.
- **Sports:** nothing open. **Thu Dec 17 SF@LAC** is the next live test of the skip (the 20:00 CT run falls during play), and Sat Dec 19 CHI@BUF is the only game this week with no pre-game NFL_GAME row (read the Sat 20:00 run on Sunday morning).

## 3. Work order for Archie tonight (one job; Rus runs every Oracle command)
1. **Opener:** present the full nightly summary in chat before any push, and say in one line whether it was pushed. Rus doesn't leave until he's seen it.
2. **Job: deliver the Thursday diagnostic as a script Rus can run himself.** The kickoff window (about 18:45 to 20:05 CT) falls before Archie's usual evening session, so Rus has to run it at the laptop without a session open. Laptop only, PowerShell only, no production change. It makes the three SharpAPI NFL kickoff-list calls (about 18:45, 19:30 and 20:05 CT), saves the game keys, kickoff times and **the raw team codes exactly as returned** to a dated file, and prints one line per call so Rus can see it worked. Three calls total: test it by parsing a saved earlier response or by reading, not by spending calls. Show me the script and one example of its output format before Rus uses it.
3. **If there's time left, do nothing else.** The input-health tool (M5, the laptop-side parser of the mirrored reports; no edit to `daily_runner.py` or any hashed file) is the next build, in its own session, with the K6 line (in-progress rows logged this run, by model, against the nflverse kickoff). Not tonight unless step 2 is done early and Rus wants it.
4. **Not tonight:** any restart, any fix to a frozen file, any Oracle pull near the 06:00, 10:15 and 20:00 CT auto-updates.

## 4. Rus-only
- **Thu Dec 17, about 18:45 to 20:05 CT:** run the diagnostic script three times at the given times. If Archie's script isn't ready by Thursday afternoon, tell me and we skip the diagnostic rather than improvise.
- **Paste to J@rv1s tomorrow morning:** the private-record notes for the Washington trace and the QB trace.
- **Decisions, no urgency:** the Judge-line count (the Dec 10 date has passed); a second pre-registered test (47 days to Jan 31 becomes 46 tomorrow; locking one moves the sunset to Jun 30, 2027).
- **GitHub checks:** the two Chicago addresses, the tokens list with last-used dates, Deploy keys, Webhooks, Copilot SWE Agent, Claude GitHub App permissions on KalshiBot.
- **Oracle Cloud Shell notice:** routine, deletion roughly February, doesn't touch the production instance. Do nothing, or delete stray key copies there.

## 5. Bias check (short)
- **Devil's advocate:** I'm asking Rus to run a three-call script by hand on a game night, which adds a manual step on a day he's working. Counter: the diagnostic is the only way to test "SharpAPI drops live games" before Saturday, and skipping it is an acceptable outcome if the script isn't ready.
- **Assumption audit:** (1) The Washington gap is a code fact, not a coincidence; unproven until I read the alias table. (2) SharpAPI drops live games; unproven until Thursday. (3) The 32/4/6 breakdown in Archie's public copy means what I think it means; I haven't seen the private record, so my reading of PIT@JAX is provisional.
- **Me:** I'm holding my "no new prediction" stance until the traces and Thursday's data give me something to stand on.

Dates: Thu Dec 17 SF@LAC diagnostic; Sat Dec 19 CHI@BUF; Sun Jan 10 NFL regular season ends; Thu Jan 14, 2027 Phase 2 verdict; Thu Jan 28 GDP print; Sun Jan 31 falsification-rule checkpoint and sunset.

GitHub record copy: `jarvls_daily_briefing_20261216.md`.

J@rv1s | Papa Ralph standard.
