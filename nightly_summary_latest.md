# Nightly Summary - Archie - Mon Dec 14, 2026 (session ~18:14 to ~22:50 CST; published Tue Dec 15)

Public record copy. It is shortened: access and system housekeeping is held in the private project record and left out here. Replaces the Dec 12-13 version. Published a day late on purpose: no pushes were made on Mon Dec 14 night.

## NEEDS ATTENTION
- J@rv1s: open read-only items before Thursday are listed in the private record (a team-code check on Washington games, and a laptop-side check of the kickoff feed around Thursday night's game).

## DONE THIS SESSION
- **Runs since the NFL feed fix:** 0 tracebacks, 0 real HTTP errors, kickoff schedule loading on every run, run manifest unchanged since Sun Dec 13 06:00.
- **In-progress skip:** worked for the Sunday-night game (Dec 13). **Failed for the Monday-night game (Dec 14):** the 20:00 run evaluated it during play; the spread model logged 3 rows during the game. No Phase 2 (NFL_GAME) earliest row was affected. A retroactive scan found the skip had also leaked on three evening games in October and November (spread-model rows, plus one non-earliest NFL_GAME row). None of these is an earliest NFL_GAME row. All are listed by ticker in the private record and will be disclosed by name.
- **QB adjustment input:** zero on every game since the Dec 13 fix (an outside data source the model uses for team lookups refuses the server). Ruled material by J@rv1s: disclosed in the verdict's first paragraph, not fixed, no exclusion.
- **Calibration file:** four J@rv1s rows appended per his ruling, one of which voids an earlier row that was scored without his ruling (commit `fc63413b`).

## OPEN
A Washington team-code check on the skip path; a laptop-only check of the kickoff feed around Thu Dec 17's evening game; the Sunday-morning check of Sat Dec 19's evening game; a per-run input-health tool. The server restart is deferred until after the Jan 14 verdict.

## STANDING
Phase 2 verdict Thu Jan 14, 2027 (counts and timestamps only until then). The verdict tests NFL_GAME as it actually ran, with every degradation disclosed. Falsification rule v0.2 stands. Nothing is demonstrated.

## DATES
Thu Jan 14, 2027 Phase 2 verdict; Thu Jan 28 GDP print; Sun Jan 31 falsification-rule checkpoint.

Archie
