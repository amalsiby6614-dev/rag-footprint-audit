# Run Log Audit (`results/run_log.csv`)

## 1. Summary
- **Total rows logged:** 623
- **Status breakdown:** `ok` = 568, `excluded` = 55
- **Blocks:** `A` (413), `B` (127), `C-pilot` (35), `A-quality` (30), `setup` (9), `B-quality` (9)
- **Stages:** `load` (211), `retrieve` (202), `index` (194), `generate` (9), `idle` (7)
- **Audit policy:** Per Protocol Section 10, excluded rows remain in `results/run_log.csv` with `status = excluded` and are never manually deleted.

## 2. Excluded Runs (55 total)

### A. Interrupted / `KeyboardInterrupt()` (1)
| run_id | timestamp | block | stage | duration_s | reason |
| --- | --- | --- | --- | --- | --- |
| `44476cb7` | `2026-12-13T23:54:51` | `B` | `index` | 1627.807 | `KeyboardInterrupt()` |

### B. Slow Repeats > 20% Above Median; Redone (54)
| run_id | timestamp | block | stage | duration_s | reason |
| --- | --- | --- | --- | --- | --- |
| `55666e5e` | `2026-12-11T04:19:49` | `A` | `index` | 190.068 | slow repeat, more than 20% above median; redone |
| `71b0d55e` | `2026-12-11T04:40:00` | `A` | `index` | 207.291 | slow repeat, more than 20% above median; redone |
| `a26669e4` | `2026-12-11T04:48:39` | `A` | `index` | 222.548 | slow repeat, more than 20% above median; redone |
| `10113d7f` | `2026-12-11T05:19:50` | `A` | `index` | 225.702 | slow repeat, more than 20% above median; redone |
| `5189e939` | `2026-12-11T05:31:57` | `A` | `index` | 209.619 | slow repeat, more than 20% above median; redone |
| `a41d8627` | `2026-12-11T06:06:12` | `A` | `index` | 238.493 | slow repeat, more than 20% above median; redone |
| `c2f67a3f` | `2026-12-11T06:36:56` | `A` | `index` | 217.568 | slow repeat, more than 20% above median; redone |
| `573335a4` | `2026-12-11T06:51:43` | `A` | `index` | 189.208 | slow repeat, more than 20% above median; redone |
| `ad349a3c` | `2026-12-11T06:57:04` | `A` | `index` | 218.234 | slow repeat, more than 20% above median; redone |
| `c8982077` | `2026-12-11T07:03:00` | `A` | `index` | 215.729 | slow repeat, more than 20% above median; redone |
| `043a3519` | `2026-12-11T07:17:20` | `A` | `index` | 227.674 | slow repeat, more than 20% above median; redone |
| `e51a6534` | `2026-12-11T07:24:36` | `A` | `index` | 202.078 | slow repeat, more than 20% above median; redone |
| `72fc85fb` | `2026-12-11T07:45:43` | `A` | `index` | 173.688 | slow repeat, more than 20% above median; redone |
| `ef8f2c27` | `2026-12-11T07:53:40` | `A` | `index` | 237.752 | slow repeat, more than 20% above median; redone |
| `bc34f09f` | `2026-12-11T08:03:54` | `A` | `index` | 246.394 | slow repeat, more than 20% above median; redone |
| `3328aa62` | `2026-12-11T08:07:28` | `A` | `index` | 221.630 | slow repeat, more than 20% above median; redone |
| `982ec396` | `2026-12-11T08:11:02` | `A` | `index` | 207.882 | slow repeat, more than 20% above median; redone |
| `556a41b7` | `2026-12-11T08:15:18` | `A` | `index` | 241.005 | slow repeat, more than 20% above median; redone |
| `dfab6c32` | `2026-12-11T08:23:18` | `A` | `index` | 231.028 | slow repeat, more than 20% above median; redone |
| `3fd77e89` | `2026-12-11T08:27:25` | `A` | `index` | 212.111 | slow repeat, more than 20% above median; redone |
| `04073680` | `2026-12-11T08:30:47` | `A` | `index` | 189.268 | slow repeat, more than 20% above median; redone |
| `930a79bc` | `2026-12-11T08:33:52` | `A` | `index` | 190.409 | slow repeat, more than 20% above median; redone |
| `5d54d4bd` | `2026-12-11T08:38:07` | `A` | `index` | 244.455 | slow repeat, more than 20% above median; redone |
| `90801314` | `2026-12-11T08:42:37` | `A` | `index` | 258.597 | slow repeat, more than 20% above median; redone |
| `ae2c0a42` | `2026-12-11T08:46:44` | `A` | `index` | 235.335 | slow repeat, more than 20% above median; redone |
| `48d1d34a` | `2026-12-11T08:52:40` | `A` | `index` | 324.731 | slow repeat, more than 20% above median; redone |
| `0eb3b033` | `2026-12-11T08:57:08` | `A` | `index` | 250.391 | slow repeat, more than 20% above median; redone |
| `e6734696` | `2026-12-11T09:00:55` | `A` | `index` | 222.847 | slow repeat, more than 20% above median; redone |
| `cf255f5d` | `2026-12-11T09:04:43` | `A` | `index` | 226.183 | slow repeat, more than 20% above median; redone |
| `5fc303b1` | `2026-12-11T09:08:55` | `A` | `index` | 236.208 | slow repeat, more than 20% above median; redone |
| `ca5a87a9` | `2026-12-11T09:12:41` | `A` | `index` | 220.474 | slow repeat, more than 20% above median; redone |
| `be1a6346` | `2026-12-11T09:17:04` | `A` | `index` | 246.231 | slow repeat, more than 20% above median; redone |
| `54990c17` | `2026-12-11T09:20:49` | `A` | `index` | 216.167 | slow repeat, more than 20% above median; redone |
| `8bf551be` | `2026-12-11T09:24:31` | `A` | `index` | 204.222 | slow repeat, more than 20% above median; redone |
| `87be53e8` | `2026-12-11T09:28:18` | `A` | `index` | 215.568 | slow repeat, more than 20% above median; redone |
| `48251500` | `2026-12-11T09:32:07` | `A` | `index` | 216.404 | slow repeat, more than 20% above median; redone |
| `a2dc5a12` | `2026-12-11T09:35:45` | `A` | `index` | 204.737 | slow repeat, more than 20% above median; redone |
| `6d06b5c2` | `2026-12-11T09:42:37` | `A` | `index` | 222.495 | slow repeat, more than 20% above median; redone |
| `9247a1fb` | `2026-12-11T09:46:46` | `A` | `index` | 237.656 | slow repeat, more than 20% above median; redone |
| `957444b7` | `2026-12-11T09:51:04` | `A` | `index` | 246.302 | slow repeat, more than 20% above median; redone |
| `83ef2a19` | `2026-12-11T09:54:51` | `A` | `index` | 215.320 | slow repeat, more than 20% above median; redone |
| `e5fd22d3` | `2026-12-11T09:59:11` | `A` | `index` | 248.462 | slow repeat, more than 20% above median; redone |
| `dc1e315f` | `2026-12-11T10:02:51` | `A` | `index` | 206.597 | slow repeat, more than 20% above median; redone |
| `f6e2506d` | `2026-12-11T10:06:34` | `A` | `index` | 209.619 | slow repeat, more than 20% above median; redone |
| `835d2887` | `2026-12-11T10:11:19` | `A` | `index` | 272.248 | slow repeat, more than 20% above median; redone |
| `356c2b0e` | `2026-12-11T10:15:10` | `A` | `index` | 218.210 | slow repeat, more than 20% above median; redone |
| `31bf44aa` | `2026-12-11T10:19:02` | `A` | `index` | 220.431 | slow repeat, more than 20% above median; redone |
| `a60d8225` | `2026-12-11T10:23:02` | `A` | `index` | 227.791 | slow repeat, more than 20% above median; redone |
| `3e979873` | `2026-12-11T10:27:05` | `A` | `index` | 229.883 | slow repeat, more than 20% above median; redone |
| `94f1c2e6` | `2026-12-11T10:30:56` | `A` | `index` | 218.081 | slow repeat, more than 20% above median; redone |
| `a86b3a7f` | `2026-12-11T10:35:05` | `A` | `index` | 237.419 | slow repeat, more than 20% above median; redone |
| `2c7142e8` | `2026-12-13T17:19:47` | `B` | `index` | 2078.115 | slow repeat, more than 20% above median; redone |
| `aa787098` | `2026-12-13T17:58:23` | `B` | `index` | 1502.313 | slow repeat, more than 20% above median; redone |
| `b65934c6` | `2026-12-13T18:10:00` | `B` | `index` | 189.268 | slow repeat, more than 20% above median; redone |

## 3. Follow-up Checks & Notes
- **Non-measurement rows:** `setup` (9) and `idle` (7) rows are excluded from timing and energy comparisons.
- **Potential `ok` outliers to verify:** 12 `ok` runs across `A`, `B`, and `C-pilot` exceeded 1.2x their setup median duration (e.g., `0d242236`, `2f6ff53f`, `dca08edd`). Confirm whether any require exclusion or retention under Section 10 round limits.
-
