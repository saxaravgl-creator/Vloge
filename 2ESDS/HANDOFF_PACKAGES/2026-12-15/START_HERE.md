# 2ESDS — START HERE

**Current handoff date:** 2026-12-15  
**Canonical product HEAD:** `MyFajr/2esds:delivery/android-installable@96455461f4a1dae0ca6d66050cc9d5994b927e54`  
**Latest work:** Block 07 complete; PR #55 merged. Post-merge CI and Package PASS; 103/103 test files and 1167/1167 tests. Chromium UI E2E PASS. Stage 1–7 remains NOT CERTIFIED.

1. Read [CURRENT LIVE STATE](./CURRENT_LIVE_STATE_2026-12-15.md), README and checksum.
2. Read the [MASTER HANDOFF](../../MASTER_HANDOFF/2ESDS_MASTER_HANDOFF_2026-12-10.md) and active W0–W10 master task.
3. Read the [Block 07 report](../../EXECUTION_REPORTS/2ESDS_EXEC_BLOCK_07_ZIP_IMPORT_EXPORT_BACKUP_RESTORE_2026-12-15.md), then Block 06 and prior reports for history.
4. Re-fetch the live product branch HEAD, PR state, workflow runs and job logs before continuing. Never infer live state from the archive alone.
5. Next: Block 08 — isolated Obsidian platform modal adapter and native picker/modal E2E; inspect/preview, conflict options, category mapping, background/bundle ZIP import, keyboard/focus and feedback states. Do not repeat Block 07 scenarios without a regression.

**Boundaries:** Block 07 Chromium E2E used synthetic data and a deterministic PackageFileIO adapter; it did not test native Obsidian modal interactions. Real Obsidian Desktop host E2E is NOT VERIFIED. Use only disposable test environments; never access the owner's personal vault/profile/device/data. Stage 1–7 remains NOT CERTIFIED. Stage 8/release/tags/Community Plugins remain out of scope.

**Execution:** Work autonomously in bounded batches. Stop after each logical block, publish an append-only report, update all handoff files and refresh ZIP/checksum, verify exact SHAs, then stop.
