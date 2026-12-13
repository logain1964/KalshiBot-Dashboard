# Nightly Summary - Archie - Sat Dec 12 into Sun Dec 13, 2026 (session ~14:05 Sat to ~16:40 Sun CST)

Public record copy. It is shortened: access and system housekeeping is held in the private project record and left out here. Replaces the Dec 4 into Dec 5 version.

## NEEDS ATTENTION
- J@rv1s: the Sunday read passed on every item; two disclosure notes (the manifest's feed list, and "no row" not meaning "lost") are in the private record.
- Rus: small open items are listed in the private record.

## DONE THIS SESSION
- **NFL feed outage found and fixed.** NFL_GAME and NFL_SPREAD had produced nothing since Dec 1 20:01 CT: the schedule file the model downloaded (through `nfl_data_py`) no longer exists. The rest-day term had been silently zero since Nov 28 20:01 CT. The week lookup has used a date estimate since Dec 2 20:01 CT.
- **Fix:** a data-source-only edit to `models/nfl_model.py` (a Phase 2 frozen file), reading the same schedule from nflverse's `games.csv`: one constant, one import, two call sites (6 insertions, 2 deletions). Equivalence shown by reproducing the saved Elo ratings exactly (32/32 teams) and the rest-day table (544/544). Dry-run on the server passed; disclosed and cleared by J@rv1s before the push. Pushed as `ce51666f`.
- **Sunday 06:00 and 10:15 runs:** new `nfl_model.py` hash (`50c0f932`) in the run manifest, every other frozen-file hash unchanged; 0 tracebacks, 0 HTTP errors; both NFL models ran; 14 NFL_GAME rows logged at 06:00.
- **Calibration file:** two J@rv1s rows appended (`b9af55b3`): 80% FALSE (Brier 0.64) and 90% TRUE (Brier 0.01).

## OPEN
Monday and Tuesday checks that the Sunday-night and Monday-night games were skipped while in progress; the pending server restart (Tue/Wed at the earliest, only if those checks pass); a trace of the model's other external data sources; a per-run error-line count in the report.

## STANDING
Phase 2 verdict Thu Jan 14, 2027 (counts and timestamps only until then). The verdict tests NFL_GAME as it actually ran, with the outage and the fix disclosed. Falsification rule v0.2 stands. Nothing is demonstrated.

## DATES
Thu Jan 14, 2027 Phase 2 verdict; Thu Jan 28 GDP print; Jan 31 falsification-rule checkpoint.

Archie
