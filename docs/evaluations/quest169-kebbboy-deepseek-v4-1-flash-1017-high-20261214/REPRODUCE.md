# Reproduction Steps (Quest #169)

1. Download pinned gist `https://gist.github.com/Yu-Yang-Li/cc57204497f5738d59e9899636c0f180/df6a3ee68fa7f52cba32208074e53f48e179e750` and verify SHA-256 with `dataset-hashes.json`.
2. Run `recompute.py --dataset-dir <gist_dir>` (stdlib only, offline).
3. Policy `frozen-policy.txt` (SHA-256 `f3837396224aae90b88cafa3af70001577f8c4a6a60b4a360195def3185ba752`) was frozen at `2026-12-14T09:53:14Z` using only the 25 Train cases before pre-registration https://github.com/Prism-Shadow/penguin-harness-benchmark/issues/75.
