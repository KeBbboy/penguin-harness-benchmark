# Reflexion on GDPevo Essential (3 Scenarios)

Evaluation for [Plugins #95](https://github.com/Prism-Shadow/penguin-harness-plugins/pull/95) (`reflexion-rsi-toolkit@0.1.1`) and [Community #161](https://github.com/Prism-Shadow/penguin-harness-community/issues/161) across the three specified GDPevo Essential scenarios: `coverage-review`, `service-ticket-resolution`, and `financial-control`.

## Setup

- **Plugin**: [`reflexion-rsi-toolkit@0.1.1`](https://github.com/OriEra-engine/oriera-rsi-toolkits/releases/download/v0.1.1/reflexion-rsi-toolkit-0.1.1.tgz)
- **Harness & Runner**: PenguinHarness `0.2.20`, Harbor `0.23.0`, pinned dataset [`5f1657bac40aea2fea37ecf0d8dffebba2048ef0`](https://github.com/Prism-Shadow/gdpevo-essential/tree/5f1657bac40aea2fea37ecf0d8dffebba2048ef0), pinned adapter [`f6e09be9f30e98655ebd670d1e1c3b80ada05c1f`](https://github.com/Prism-Shadow/penguin-harness-benchmark/tree/f6e09be9f30e98655ebd670d1e1c3b80ada05c1f/agents)
- **Model**: `DeepSeek-V4.1-Flash-1017` (`cn:deepseek-v4.1-flash`, `thinking=max`, `max_turns=-1`, `memory.enabled: false`)
- **Pricing basis**: MMSP OpenRouter list rates (`$0.15` uncached input, `$0.003` cached input, `$0.60` output per 1M tokens)
- **Budgets & Parity**: Train `21600s` (6h continuous `train_tasks` session, `N=3` trials, `K=3` buffer capacity, early stop `100.0`); Test `14400s` (4h) per held-out question, `n_attempt=3` paired repetitions comparing empty-memory `H_0` (`baseline-state.tar.gz`, SHA-256 `6378640b898b5ff261ac7ee6e6d1c7ff937288a12642ae0ca074c27248240056`) vs frozen Train reflection memory (`evolved-state-<scenario>.tar.gz`, preserving the unmodified 399-byte `reflexion-memory/SKILL.md` stub; only `reflections.md` holds the reflection buffer).

## Paired Test Results (3 Repetitions x 5 Held-out Tasks per Arm)

| Scenario | Empty-Memory Baseline (`mean ± std`) | Frozen Reflection (`mean ± std`) | Delta | Baseline Reps | Evolved Reps |
| --- | ---: | ---: | ---: | --- | --- |
| `coverage-review` | 54.33 ± 3.21 | 57.67 ± 1.53 | +3.33 | 53.00, 58.00, 52.00 | 58.00, 56.00, 59.00 |
| `service-ticket-resolution` | 52.22 ± 8.20 | 54.01 ± 7.98 | +1.79 | 55.98, 57.87, 42.81 | 63.21, 49.90, 48.92 |
| `financial-control` | 48.41 ± 6.80 | 48.95 ± 1.89 | +0.54 | 49.47, 41.15, 54.62 | 47.04, 50.82, 48.99 |
| **3-Scenario Mean** | **51.66** | **53.54** | **+1.89** | — | — |

- **Total MMSP Cost**: Train `$1.002330` (3 continuous runs); Test `$2.172212` (90 trials across 3 scenarios × 2 arms × 3 reps).

## Train Loop, Buffer Write/Read Records & Frozen Hashes

Each scenario ran separately in one continuous `train_tasks` container using an isolated `target_agent` (`memory.enabled: false`, reader line in `AGENTS.md`) and a fresh subagent Reflector receiving only the `reflector.md` rules block, `/api/judge` score matrix, non-100 public task statements, and current `reflections.md`.

### `coverage-review`

- **Harbor Verifier `train-1` Score**: `93.4199` (cost `$0.292375`)
- **Selected / Frozen State**: Trial `1` (`v1`), frozen at `2026-12-14T15:23:54Z`, `evolved-state-coverage-review.tar.gz` SHA-256 `6a8d495b7045c8bda33ccbb8a9bc28fb115179b31f7040ec34fd91edd6d2bc2c`, `reflections.md` SHA-256 `79e6b9e2c65cd8ecca83bb5ff5087e9779aab93900a2b20a5db4eb6bfe9b7f4b`
- **Note**: Trial 1 (`93.4199`) tied Trial 2 (`93.4199`) and exceeded Trial 3 (`91.7533`), so `reflexion-rsi-toolkit`'s tie-break rule (`references/training.md`: highest evaluation-set score, ties keep the earliest) retained `v1` (empty seed buffer; byte-identical to `baseline-state.tar.gz` except metadata).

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

## Reproduction Commands

```bash
export PYTHONPATH="$ADAPTER_DIR"
for scenario in coverage-review service-ticket-resolution financial-control; do
  uvx --from harbor==0.23.0 harbor run \
    -p "penguinharness-benchmark-gdpevo-essential-${scenario}-train/tasks/train_tasks" \
    -a penguin_agent:PenguinAgent -m custom/cn:deepseek-v4.1-flash \
    --ak thinking=max --ak penguin_version=0.2.20 --ak max_turns=-1 --ak run_timeout=task \
    --allow-agent-host "$API_HOST" --agent-setup-timeout-multiplier 2.5 \
    --ak "install_bundle=$PENGUIN_BUNDLE_020" --ak "agent_state_tar=states/train-state-${scenario}.tar.gz" -n 1 -k 1 -y
  for rep in 1 2 3; do
    uvx --from harbor==0.23.0 harbor run -p "penguinharness-benchmark-gdpevo-essential-${scenario}-test/tasks" \
      -a penguin_agent:PenguinAgent -m custom/cn:deepseek-v4.1-flash \
      --ak thinking=max --ak penguin_version=0.2.20 --ak max_turns=-1 --ak run_timeout=task \
      --allow-agent-host "$API_HOST" --agent-setup-timeout-multiplier 2.5 \
      --ak "install_bundle=$PENGUIN_BUNDLE_020" --ak "agent_state_tar=states/baseline-state.tar.gz" -n 1 -k 1 -y
    uvx --from harbor==0.23.0 harbor run -p "penguinharness-benchmark-gdpevo-essential-${scenario}-test/tasks" \
      -a penguin_agent:PenguinAgent -m custom/cn:deepseek-v4.1-flash \
      --ak thinking=max --ak penguin_version=0.2.20 --ak max_turns=-1 --ak run_timeout=task \
      --allow-agent-host "$API_HOST" --agent-setup-timeout-multiplier 2.5 \
      --ak "install_bundle=$PENGUIN_BUNDLE_020" --ak "agent_state_tar=states/evolved-state-${scenario}.tar.gz" -n 1 -k 1 -y
  done
done
```