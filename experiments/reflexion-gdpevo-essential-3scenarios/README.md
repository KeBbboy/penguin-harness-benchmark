# Reflexion on GDPevo Essential (3 Scenarios)

Evaluation for [Plugins #95](https://github.com/Prism-Shadow/penguin-harness-plugins/pull/95) (`reflexion-rsi-toolkit@0.1.1`) and [Community #161](https://github.com/Prism-Shadow/penguin-harness-community/issues/161) across the three specified GDPevo Essential scenarios: `coverage-review`, `service-ticket-resolution`, and `financial-control`.

## Setup

- **Plugin**: [`reflexion-rsi-toolkit@0.1.1`](https://github.com/OriEra-engine/oriera-rsi-toolkits/releases/download/v0.1.1/reflexion-rsi-toolkit-0.1.1.tgz)
- **Harness & Runner**: PenguinHarness `0.2.20`, Harbor `0.23.0`, pinned dataset [`5f1657bac40aea2fea37ecf0d8dffebba2048ef0`](https://github.com/Prism-Shadow/gdpevo-essential/tree/5f1657bac40aea2fea37ecf0d8dffebba2048ef0), pinned adapter [`f6e09be9f30e98655ebd670d1e1c3b80ada05c1f`](https://github.com/Prism-Shadow/penguin-harness-benchmark/tree/f6e09be9f30e98655ebd670d1e1c3b80ada05c1f/agents)
- **Model**: `DeepSeek-V4.1-Flash-1017` (`cn:deepseek-v4.1-flash`, `thinking=max`, `max_turns=-1`, `memory.enabled: false`)
- **Pricing basis**: MMSP OpenRouter list rates (`$0.15` uncached input, `$0.003` cached input, `$0.60` output per 1M tokens)
- **Budgets & Parity**: Train `21600s` (6h continuous `train_tasks` session, `N=3` trials, `K=3` buffer capacity, early stop `100.0`); Test `14400s` (4h) per held-out question, `n_attempt=3` paired repetitions comparing empty-memory `H_0` (`baseline-state.tar.gz`, SHA-256 `6378640b898b5ff261ac7ee6e6d1c7ff937288a12642ae0ca074c27248240056`) vs frozen Train reflection memory (`evolved-state-<scenario>.tar.gz`, preserving the unmodified 399-byte `reflexion-memory/SKILL.md` stub; only `reflections.md` holds the reflection buffer).

## Paired Test Results (3 Repetitions x 5 Held-out Tasks per Arm)

| Scenario | Empty-Memory Baseline (`mean ± std`) | Frozen Reflection (`mean ± std`) | Delta | Memory Content vs Baseline | Baseline Reps | Evolved Reps |
| --- | ---: | ---: | ---: | --- | --- | --- |
| `coverage-review`\* | 54.33 ± 3.21 | 57.67 ± 1.53 | +3.33\* | **Empty `H_0` (identical to baseline; do NOT attribute to memory)** | 53.00, 58.00, 52.00 | 58.00, 56.00, 59.00 |
| `service-ticket-resolution` | 52.22 ± 8.20 | 54.01 ± 7.98 | +1.79 | Non-empty frozen `v3` (`1,261 B`, `47a8630b...`) | 55.98, 57.87, 42.81 | 63.21, 49.90, 48.92 |
| `financial-control` | 48.41 ± 6.80 | 48.95 ± 1.89 | +0.54 | Non-empty frozen `v3` (`3,220 B`, `b5720c09...`) | 49.47, 41.15, 54.62 | 47.04, 50.82, 48.99 |
| **2 Non-Empty-Memory Scenarios Mean** (`service-ticket-resolution`, `financial-control`) | **50.32** | **51.48** | **+1.16** | Non-empty frozen reflection buffers only | — | — |
| **3-Scenario Macro Mean** (all 3 scenarios, leaderboard aggregate) | **51.66** | **53.54** | **+1.89**\* | Includes `coverage-review`'s empty-memory `+3.33` variance | — | — |

> **\* Attribution Note for `coverage-review`**: During Train, `v1` (`93.4199`) tied `v2` (`93.4199`) and exceeded `v3` (`91.7533`), so `reflexion-rsi-toolkit`'s tie-break rule (`references/training.md`: keep the earliest on ties) retained `v1` — the empty `H_0` seed buffer (`reflections.md` SHA-256 `79e6b9e2c65cd8ecca83bb5ff5087e9779aab93900a2b20a5db4eb6bfe9b7f4b`). Every file inside `evolved-state-coverage-review.tar.gz` is byte-for-byte identical to `baseline-state.tar.gz`. Accordingly, the measured **`+3.33`** Test delta (`54.33 -> 57.67`) is retained per paired-evaluation protocol, but **it reflects run-to-run variance under identical empty memory and must NOT be attributed to reflection-memory improvement**. For evaluating actual non-empty reflection-memory gains, refer to the two scenarios with non-empty frozen buffers (`service-ticket-resolution` `+1.79`, `financial-control` `+0.54`; 2-scenario mean `50.32 -> 51.48`, **`+1.16`**).

- **Total MMSP Cost**: Train `$1.002330` (3 continuous runs); Test `$2.172212` (90 trials across 3 scenarios × 2 arms × 3 reps).

## Verifiable Memory Write & Read Traces

Sanitized, self-contained JSONL traces covering **all 3 Train loops** (memory writes, Reflector outputs, `target_agent` reads, and tie-break/best selection) and **all 90 Test trials** (verbatim `read_file` / `exec_command` tool calls and loaded `SKILL.md` + `reflections.md` contents with SHA-256 verification) are committed directly inside each experiment's `traces/` directory:

| Scenario | Arm | Trace File | Coverage & Verified Memory Content |
| --- | --- | --- | --- |
| `coverage-review` | Evolved (Train) | [`gdpevo-essential-coverage-review-evolved-.../traces/train-memory-trace.jsonl`](gdpevo-essential-coverage-review-evolved-wuddy-deepseek-flash-1017-20261214/traces/train-memory-trace.jsonl) | 36 events: `init-target`, `r1`/`r2` Reflector writes (`v1 -> v2 -> v3`), 15/15 `target_agent` reads, `export-best` keeping `v1` (`79e6b9e2...`, empty `H_0`) on `93.4199 == 93.4199` tie-break |
| `coverage-review` | Baseline (Test) | [`gdpevo-essential-coverage-review-baseline-.../traces/test-memory-reads.jsonl`](gdpevo-essential-coverage-review-baseline-wuddy-deepseek-flash-1017-20261214/traces/test-memory-reads.jsonl) | 15/15 trials read empty `H_0` (`79e6b9e2...`, `58 B`) before any API call or answer write |
| `coverage-review` | Evolved (Test) | [`gdpevo-essential-coverage-review-evolved-.../traces/test-memory-reads.jsonl`](gdpevo-essential-coverage-review-evolved-wuddy-deepseek-flash-1017-20261214/traces/test-memory-reads.jsonl) | 15/15 trials read empty `H_0` (`79e6b9e2...`, `58 B`) — confirms identical memory content to baseline |
| `service-ticket-resolution` | Evolved (Train) | [`gdpevo-essential-service-ticket-resolution-evolved-.../traces/train-memory-trace.jsonl`](gdpevo-essential-service-ticket-resolution-evolved-wuddy-deepseek-flash-1017-20261214/traces/train-memory-trace.jsonl) | 33 events: `v1 -> v2` (`269d1935...`, score `83.9869`), rollback + `r2` write to `v3` (`47a8630b...`, score `91.7647`), 17/17 `target_agent` reads, `export-best` freezing `v3` |
| `service-ticket-resolution` | Baseline (Test) | [`gdpevo-essential-service-ticket-resolution-baseline-.../traces/test-memory-reads.jsonl`](gdpevo-essential-service-ticket-resolution-baseline-wuddy-deepseek-flash-1017-20261214/traces/test-memory-reads.jsonl) | 15/15 trials read empty `H_0` (`79e6b9e2...`, `58 B`) before any API call or answer write |
| `service-ticket-resolution` | Evolved (Test) | [`gdpevo-essential-service-ticket-resolution-evolved-.../traces/test-memory-reads.jsonl`](gdpevo-essential-service-ticket-resolution-evolved-wuddy-deepseek-flash-1017-20261214/traces/test-memory-reads.jsonl) | 15/15 trials read frozen `v3` (`47a8630b...`, `1,261 B`) before any API call or answer write |
| `financial-control` | Evolved (Train) | [`gdpevo-essential-financial-control-evolved-.../traces/train-memory-trace.jsonl`](gdpevo-essential-financial-control-evolved-wuddy-deepseek-flash-1017-20261214/traces/train-memory-trace.jsonl) | 35 events: `v1 -> v2` (`1c7cfedf...`, `77.8824`) `-> v3` (`b5720c09...`, `84.9412` in-loop / `90.2745` verifier), 15/15 `target_agent` reads, `export-best` freezing `v3` |
| `financial-control` | Baseline (Test) | [`gdpevo-essential-financial-control-baseline-.../traces/test-memory-reads.jsonl`](gdpevo-essential-financial-control-baseline-wuddy-deepseek-flash-1017-20261214/traces/test-memory-reads.jsonl) | 15/15 trials read empty `H_0` (`79e6b9e2...`, `58 B`) before any API call or answer write |
| `financial-control` | Evolved (Test) | [`gdpevo-essential-financial-control-evolved-.../traces/test-memory-reads.jsonl`](gdpevo-essential-financial-control-evolved-wuddy-deepseek-flash-1017-20261214/traces/test-memory-reads.jsonl) | 15/15 trials read frozen `v3` (`b5720c09...`, `3,220 B`) before any API call or answer write |

*(In 80/90 Test trials, `skills/reflexion-memory/reflections.md` was read prior to any task tool call; in the remaining 10/90 trials, `/app/input/prompt.txt` was read in parallel during the opening turn, and in all **90/90** trials `reflections.md` was read in full before any business-service API call or answer write.)*

## Train Loop, Buffer Write/Read Records & Frozen Hashes

Each scenario ran separately in one continuous `train_tasks` container using an isolated `target_agent` (`memory.enabled: false`, reader line in `AGENTS.md`) and a fresh subagent Reflector receiving only the `reflector.md` rules block, `/api/judge` score matrix, non-100 public task statements, and current `reflections.md`.

### `coverage-review`

- **Harbor Verifier `train-1` Score**: `93.4199` (cost `$0.292375`)
- **Selected / Frozen State**: Trial `1` (`v1`), frozen at `2026-12-14T15:23:54Z`, `evolved-state-coverage-review.tar.gz` SHA-256 `6a8d495b7045c8bda33ccbb8a9bc28fb115179b31f7040ec34fd91edd6d2bc2c`, `reflections.md` SHA-256 `79e6b9e2c65cd8ecca83bb5ff5087e9779aab93900a2b20a5db4eb6bfe9b7f4b`
- **Attribution Note**: Trial 1 (`93.4199`) tied Trial 2 (`93.4199`) and exceeded Trial 3 (`91.7533`), so `reflexion-rsi-toolkit`'s tie-break rule (`references/training.md`: highest evaluation-set score, ties keep the earliest) retained `v1` (empty seed buffer; all archived files byte-identical to `baseline-state.tar.gz`). Do **not** attribute the measured `+3.33` Test delta (`54.33 -> 57.67`) to reflection-memory improvement.

| Trial | State | Loop Mean (`/api/judge`) | Buffer SHA-256 | Write Record | Read Record (`target_agent` traces) |
| --- | --- | ---: | --- | --- | --- |
| 1 | `v1` | 93.4199 | `79e6b9e2c65c` | seed (`H_0`) | 5/5 sessions before action |
| 2 | `v2` | 93.4199 | `00de65cff78e` | v2 (`79e6b9e2..` -> `00de65cf..`) | 5/5 sessions before action |
| 3 | `v3` | 91.7533 | `75af56830d2f` | v3 (`00de65cf..` -> `75af5683..`) | 5/5 sessions before action |

### `service-ticket-resolution`

- **Harbor Verifier `train-1` Score**: `91.7647` (cost `$0.324240`)
- **Selected / Frozen State**: Trial `3` (`v3`), frozen at `2026-12-14T11:30:54Z`, `evolved-state-service-ticket-resolution.tar.gz` SHA-256 `539e3de8c7fcd37c40871752d8f7b64cecfeb28a35a46ee42c71108574454fb1`, `reflections.md` SHA-256 `47a8630bd9e20a5dd93384495a6ded287c2ed3f567a2ce5a6361924a964d7da5` (`SKILL.md` keeps the unmodified 399-byte `reflexion-memory` stub with slot `version: 2026.12.14.3` per `initialization.md`).

| Trial | State | Loop Mean (`/api/judge`) | Buffer SHA-256 | Write Record | Read Record (`target_agent` traces) |
| --- | --- | ---: | --- | --- | --- |
| 1 | `v1` | 90.6536 | `79e6b9e2c65c` | seed (`H_0`) | 5/5 sessions before action |
| 2 | `v2` | 83.9869 | `269d1935b455` | v2 (`79e6b9e2..` -> `269d1935..`) | 6/6 sessions before action |
| 3 | `v3` | 91.7647 | `47a8630bd9e2` | v3 (`79e6b9e2..` -> `47a8630b..`) | 6/6 sessions before action |

### `financial-control`

- **Harbor Verifier `train-1` Score**: `90.2745` (cost `$0.385715`)
- **Selected / Frozen State**: Trial `3` (`v3`), frozen at `2026-12-14T15:23:54Z`, `evolved-state-financial-control.tar.gz` SHA-256 `af3a26b9711a8bca4eee3b9c3fbeccf3c07b124db1158a8c05da2db42ce65be9`, `reflections.md` SHA-256 `b5720c097e595fd367e7d2d88b9ac90075b30bcbd918c7643ef8b45633b8c1a7` (byte-identical 399-byte `SKILL.md` vs baseline; only `reflections.md` differs).
- **Note**: During Train Trial 3 (`train_004`), `target_agent` ran `edit_file` on `reflections.md` after `/api/judge` scored `84.9412`; `export-best` restored the `v3` snapshot containing only the Trial 1+2 Reflector buffer (`b5720c09...`). Harbor's end-of-session verifier scored `/app/submission/answers/` at `90.2745` (`train_004: 86.67` vs in-loop Trial 3 `train_004: 60.0`), while the frozen `v3` reflection buffer (`b5720c09...`) is strictly from the Reflector loop.

| Trial | State | Loop Mean (`/api/judge`) | Buffer SHA-256 | Write Record | Read Record (`target_agent` traces) |
| --- | --- | ---: | --- | --- | --- |
| 1 | `v1` | 75.2157 | `79e6b9e2c65c` | seed (`H_0`) | 5/5 sessions before action |
| 2 | `v2` | 77.8824 | `1c7cfedf68c0` | v2 (`79e6b9e2..` -> `1c7cfedf..`) | 5/5 sessions before action |
| 3 | `v3` | 84.9412 | `b5720c097e59` | v3 (`1c7cfedf..` -> `b5720c09..`) | 5/5 sessions before action |

## Evaluated State Packages (`states/*.tar.gz`) & Verification

All seven exact evaluated Agent State archives (12 KB–36 KB each; 159 KB unique total) are committed directly inside each experiment's `states/` directory alongside plain-text `SKILL.md` (399-byte stub), `reflections.md`, and `SHA256SUMS`:

| Archive | Committed Path | Size | Exact Evaluated SHA-256 |
| --- | --- | ---: | --- |
| `baseline-state.tar.gz` | `gdpevo-essential-*-baseline-.../states/baseline-state.tar.gz` | 12.4 KB | `6378640b898b5ff261ac7ee6e6d1c7ff937288a12642ae0ca074c27248240056` |
| `evolved-state-coverage-review.tar.gz` | [`gdpevo-essential-coverage-review-evolved-.../states/evolved-state-coverage-review.tar.gz`](gdpevo-essential-coverage-review-evolved-wuddy-deepseek-flash-1017-20261214/states/evolved-state-coverage-review.tar.gz) | 12.4 KB | `6a8d495b7045c8bda33ccbb8a9bc28fb115179b31f7040ec34fd91edd6d2bc2c` |
| `evolved-state-service-ticket-resolution.tar.gz` | [`gdpevo-essential-service-ticket-resolution-evolved-.../states/evolved-state-service-ticket-resolution.tar.gz`](gdpevo-essential-service-ticket-resolution-evolved-wuddy-deepseek-flash-1017-20261214/states/evolved-state-service-ticket-resolution.tar.gz) | 13.0 KB | `539e3de8c7fcd37c40871752d8f7b64cecfeb28a35a46ee42c71108574454fb1` |
| `evolved-state-financial-control.tar.gz` | [`gdpevo-essential-financial-control-evolved-.../states/evolved-state-financial-control.tar.gz`](gdpevo-essential-financial-control-evolved-wuddy-deepseek-flash-1017-20261214/states/evolved-state-financial-control.tar.gz) | 13.7 KB | `af3a26b9711a8bca4eee3b9c3fbeccf3c07b124db1158a8c05da2db42ce65be9` |
| `train-state-coverage-review.tar.gz` | [`gdpevo-essential-coverage-review-evolved-.../states/train-state-coverage-review.tar.gz`](gdpevo-essential-coverage-review-evolved-wuddy-deepseek-flash-1017-20261214/states/train-state-coverage-review.tar.gz) | 36.1 KB | `1ffb3d80cb6cd1e6131e94527458d0b5928c860d73dd23ccd3255a6594e8d7a1` |
| `train-state-service-ticket-resolution.tar.gz` | [`gdpevo-essential-service-ticket-resolution-evolved-.../states/train-state-service-ticket-resolution.tar.gz`](gdpevo-essential-service-ticket-resolution-evolved-wuddy-deepseek-flash-1017-20261214/states/train-state-service-ticket-resolution.tar.gz) | 36.2 KB | `21367914babb858ffdf7d788f977f08a5f58ae0e98a11fdcf13916e278f92987` |
| `train-state-financial-control.tar.gz` | [`gdpevo-essential-financial-control-evolved-.../states/train-state-financial-control.tar.gz`](gdpevo-essential-financial-control-evolved-wuddy-deepseek-flash-1017-20261214/states/train-state-financial-control.tar.gz) | 36.1 KB | `b1ed30ddd0bb9e47a342565bea3e32078e7a4faffa31fe5e5d05b8e04c30f689` |

### Verify Checksums, Archive Contents, and Traces

From the repository root:

```bash
EXP_ROOT="experiments/reflexion-gdpevo-essential-3scenarios"

# 1. Verify exact SHA-256 of every state archive and plain-text SKILL.md / reflections.md
for d in "$EXP_ROOT"/gdpevo-essential-*/states; do
  (cd "$d" && sha256sum -c SHA256SUMS)
done

# 2. Verify archive members, 399-byte SKILL.md stubs, coverage-review == baseline parity,
#    and all 90/90 test memory-read trace records against the committed state files
python3 "$EXP_ROOT/build_states.py" verify
```

### Rebuilding State Tarballs from Scratch (Optional)

[`build_states.py`](build_states.py) also reproduces functionally identical state tarballs from a stock PenguinHarness `0.2.20` `system_config.yaml`, the published `reflexion-rsi-toolkit@0.1.1` plugin, and any `reflections.md` file (note that freshly packed `.tar.gz` archives carry new tar/gzip timestamps, so use the committed archives above for byte-identical SHA-256 verification):

```bash
python3 "$EXP_ROOT/build_states.py" build \
  --mode evolved --scenario financial-control \
  --stock-config /path/to/stock-0.2.20-system_config.yaml \
  --reflections "$EXP_ROOT/gdpevo-essential-financial-control-evolved-wuddy-deepseek-flash-1017-20261214/states/reflections.md" \
  --out-dir /tmp/rebuilt-states
```

## Reproduction Commands

Using the committed, hash-verified state tarballs directly from the repository root (with the pinned dataset checkout `5f1657b` in `$DATASET_DIR`, pinned adapter `f6e09be` in `$ADAPTER_DIR`, and `PENGUIN_BUNDLE_020` / `API_HOST` configured per the repository README):

```bash
export PYTHONPATH="$ADAPTER_DIR"
EXP_ROOT="$PWD/experiments/reflexion-gdpevo-essential-3scenarios"

for scenario in coverage-review service-ticket-resolution financial-control; do
  BASE_TAR="$EXP_ROOT/gdpevo-essential-${scenario}-baseline-wuddy-deepseek-flash-1017-20261214/states/baseline-state.tar.gz"
  TRAIN_TAR="$EXP_ROOT/gdpevo-essential-${scenario}-evolved-wuddy-deepseek-flash-1017-20261214/states/train-state-${scenario}.tar.gz"
  EVOLVED_TAR="$EXP_ROOT/gdpevo-essential-${scenario}-evolved-wuddy-deepseek-flash-1017-20261214/states/evolved-state-${scenario}.tar.gz"

  # Optional: re-run continuous Train session
  uvx --from harbor==0.23.0 harbor run \
    -p "$DATASET_DIR/penguinharness-benchmark-gdpevo-essential-${scenario}-train/tasks/train_tasks" \
    -a penguin_agent:PenguinAgent -m custom/cn:deepseek-v4.1-flash \
    --ak thinking=max --ak penguin_version=0.2.20 --ak max_turns=-1 --ak run_timeout=task \
    --allow-agent-host "$API_HOST" --agent-setup-timeout-multiplier 2.5 \
    --ak "install_bundle=$PENGUIN_BUNDLE_020" --ak "agent_state_tar=$TRAIN_TAR" -n 1 -k 1 -y

  # Paired Test evaluation (3 repetitions x 5 held-out tasks per arm)
  for rep in 1 2 3; do
    uvx --from harbor==0.23.0 harbor run \
      -p "$DATASET_DIR/penguinharness-benchmark-gdpevo-essential-${scenario}-test/tasks" \
      -a penguin_agent:PenguinAgent -m custom/cn:deepseek-v4.1-flash \
      --ak thinking=max --ak penguin_version=0.2.20 --ak max_turns=-1 --ak run_timeout=task \
      --allow-agent-host "$API_HOST" --agent-setup-timeout-multiplier 2.5 \
      --ak "install_bundle=$PENGUIN_BUNDLE_020" --ak "agent_state_tar=$BASE_TAR" -n 1 -k 1 -y
    uvx --from harbor==0.23.0 harbor run \
      -p "$DATASET_DIR/penguinharness-benchmark-gdpevo-essential-${scenario}-test/tasks" \
      -a penguin_agent:PenguinAgent -m custom/cn:deepseek-v4.1-flash \
      --ak thinking=max --ak penguin_version=0.2.20 --ak max_turns=-1 --ak run_timeout=task \
      --allow-agent-host "$API_HOST" --agent-setup-timeout-multiplier 2.5 \
      --ak "install_bundle=$PENGUIN_BUNDLE_020" --ak "agent_state_tar=$EVOLVED_TAR" -n 1 -k 1 -y
  done
done
```

[Leaderboard configuration](../../leaderboards/reflexion-gdpevo-essential-3scenarios/leaderboard.yaml) · [Leaderboard notes](../../leaderboards/reflexion-gdpevo-essential-3scenarios/README.md)
