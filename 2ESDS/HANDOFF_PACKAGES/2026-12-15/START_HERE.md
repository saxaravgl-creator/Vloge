# 2ESDS — START HERE

**Current handoff date:** 2026-12-15  
**Canonical product HEAD:** `MyFajr/2esds:delivery/android-installable@2e24d8012e39107861878b40886dfc0c3b6f6951`  
**Latest work:** Block 06 complete; PR #54 merged. CI and Package PASS on both exact PR head and canonical merge SHA. 103/103 test files; 1167/1167 tests. Full Stage 1–7 remains NOT CERTIFIED.

1. Read [CURRENT LIVE STATE](./CURRENT_LIVE_STATE_2026-12-15.md), README and checksum.
2. Read the [MASTER HANDOFF](../../MASTER_HANDOFF/2ESDS_MASTER_HANDOFF_2026-12-10.md) and active W0–W10 master task.
3. Read the [Block 06 report](../../EXECUTION_REPORTS/2ESDS_EXEC_BLOCK_06_TRASH_EMPTY_RESTORE_2026-12-15.md), then Block 05 and earlier reports for history.
4. Re-fetch the live product branch HEAD, PR state, workflow runs and job logs before continuing. Never infer live state from the archive alone.
5. Next: Block 07 — ZIP Import UI E2E (picker cancel, inspect/preview, entry selection, conflict resolution, commit, authoritative reload/readback), then Export cancel/save and Backup Restore confirmation.
6. Work autonomously in bounded batches of approximately 50–100 GitHub operations. Stop after each batch, publish an append-only report, update all handoff files and the ZIP/checksum, read back exact SHAs, then stop.

**Boundaries:** Chromium synthetic-host testing is not Obsidian Desktop host E2E. Real host E2E is NOT VERIFIED. Use only synthetic data and disposable test environments; never access the owner's personal vault/profile/device/data. Stage 8, production release/tags and Community Plugins remain out of scope.
