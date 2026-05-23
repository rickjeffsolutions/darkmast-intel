# CHANGELOG

All notable changes to DarkMast Intelligence are noted here. I try to keep this updated but no promises.

---

## [2.4.1] - 2026-05-09

- Hotfix for the EEZ boundary lookup regression that snuck in with 2.4.0 — Indonesian and Filipino zones were returning false positives on vessels that were clearly just loitering near the line (#1337). Sorry about that one.
- Bumped the P&I claims cross-reference cache TTL after underwriters on the east coast kept seeing stale Lloyd's data during morning pulls
- Minor fixes

---

## [2.4.0] - 2026-04-14

- Rewrote the AIS blackout correlation engine to handle vessels that spoof position before going dark — the old approach was missing the gap between last known heading and re-emergence point in a way that was embarrassingly obvious in hindsight (#1289)
- Added storm overlay support using NOAA GFS grid data so the risk scorer can finally distinguish "vessel went dark because bad weather" from "vessel went dark because vessel wanted to go dark." This was the single most-requested feature from the P&I club users and I should have done it sooner
- IUU corridor dataset updated to the 2025-Q4 FAO release; the South Pacific coverage was badly out of date
- Performance improvements on the behavioral profile builder — large historical pulls (90+ day windows) were timing out for a handful of accounts (#1301)

---

## [2.3.2] - 2026-02-03

- Fixed a gnarly edge case where vessels re-entering AIS coverage after a blackout were occasionally being matched to the wrong MMSI if another vessel had transited the same corridor in the interim (#1198). The fix is a bit of a hack but it works and I'll clean it up properly in 2.5
- Underwriter report export now includes the raw blackout event table instead of just the summary score — several users pointed out they needed the underlying timestamps to satisfy their own compliance requirements (#1204)

---

## [2.2.0] - 2025-09-18

- First pass at the vessel behavioral risk profile UI — you can now pull a full history of dark events, corridor crossings, and open claims for any IMO number in a single view instead of stitching it together from three separate exports. Still rough around the edges
- Added support for ingesting historical AIS backfill data from ExactEarth and Spire simultaneously without duplicating blackout events; the deduplication logic was more annoying to write than I expected (#892)
- Threshold tuning for the IUU risk scorer based on ~8 months of real underwriter feedback. The old defaults were flagging too many legitimate fishing operations in the Barents Sea (#441)
- Minor fixes