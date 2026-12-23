# Pioneer Session Record: 5-Group Live Comparison (`gemma4:e2b-it-qat` vs `gemma4:e4b-it-qat`)

- **Date / Time (ET):** 2026-12-23, 03:55:26 – ~04:14 EST (~19 min wall time including model pull)
- **SLURM Job ID:** `4461936`
- **Host / GPU:** `gput069` — 1× NVIDIA L40S (`gpul40s`, 46,068 MiB VRAM), 4 cores, 32 GB RAM, 2 hours requested
- **Account / Partition:** `rxf131` / `pioneer-gpu`
- **Status:** Completed cleanly, Ollama `0.40.22` stopped, OnDemand Code Server session cancelled immediately after completion.
- **Software Installed:** None (zero-install stdlib-only Python 3 runner using existing user-space Ollama `0.40.22`).
- **Model Pulled into `$ALLOWED_DIR/ollama-models`:** `gemma4:e4b-it-qat` (`ee6656371218`, 6.1 GB).

## Run Summary (65 items each = 54 Ollama calls + 11 `not_stated`)
- **`gemma4:e2b-it-qat`:** 168.1 s wall time — 39 extracted, 1 partial, 14 failed, 11 `not_stated`
- **`gemma4:e4b-it-qat`:** 120.9 s wall time — 47 extracted, 0 partial, 7 failed, 11 `not_stated`

## Head-to-Head Evaluation Results

### CHESS (8 beamlines)
| Setup | Group | Precision | Recall | Invented | False Blanks |
|---|---|---|---|---|---|
| `regex_only` | `energy` | 13/13 (100.0%) | 13/13 (100.0%) | 0 | 0 |
| `regex_only` | `beam_size` | 13/13 (100.0%) | 13/13 (100.0%) | 0 | 0 |
| `regex_only` | `detectors` | 0/0 (100.0%) | 0/12 (0.0%) | 0 | 3 |
| `regex_only` | `techniques` | 0/0 (100.0%) | 0/34 (0.0%) | 0 | 7 |
| `regex_only` | `sample_environment` | 0/0 (100.0%) | 0/14 (0.0%) | 0 | 7 |
| `gemma4:e2b-it-qat` | `energy` | 2/2 (100.0%) | 2/13 (15.4%) | 0 | 7 |
| `gemma4:e2b-it-qat` | `beam_size` | 8/11 (72.7%) | 8/13 (61.5%) | 0 | 0 |
| `gemma4:e2b-it-qat` | `detectors` | 7/15 (46.7%) | 7/12 (58.3%) | 0 | 0 |
| `gemma4:e2b-it-qat` | `techniques` | 0/52 (0.0%) | 0/34 (0.0%) | 0 | 0 |
| `gemma4:e2b-it-qat` | `sample_environment` | 0/7 (0.0%) | 0/14 (0.0%) | 0 | 0 |
| `gemma4:e4b-it-qat` | `energy` | 5/5 (100.0%) | 5/13 (38.5%) | 0 | 4 |
| `gemma4:e4b-it-qat` | `beam_size` | 7/9 (77.8%) | 7/13 (53.8%) | 0 | 0 |
| `gemma4:e4b-it-qat` | `detectors` | 8/12 (66.7%) | 8/12 (66.7%) | 0 | 0 |
| `gemma4:e4b-it-qat` | `techniques` | 6/53 (11.3%) | 6/34 (17.6%) | 0 | 0 |
| `gemma4:e4b-it-qat` | `sample_environment` | 2/8 (25.0%) | 2/14 (14.3%) | 0 | 0 |

### Synchrotron SOLEIL (5 beamlines)
| Setup | Group | Precision | Recall | Invented | False Blanks |
|---|---|---|---|---|---|
| `regex_only` | `energy` | 8/8 (100.0%) | 8/8 (100.0%) | 0 | 0 |
| `regex_only` | `beam_size` | 7/8 (87.5%) | 7/9 (77.8%) | 0 | 0 |
| `regex_only` | `detectors` | 0/0 (100.0%) | 0/7 (0.0%) | 0 | 5 |
| `regex_only` | `techniques` | 0/0 (100.0%) | 0/0 (100.0%) | 0 | 0 |
| `regex_only` | `sample_environment` | 0/0 (100.0%) | 0/5 (0.0%) | 0 | 3 |
| `gemma4:e2b-it-qat` | `energy` | 0/0 (100.0%) | 0/8 (0.0%) | 0 | 5 |
| `gemma4:e2b-it-qat` | `beam_size` | 1/4 (25.0%) | 1/9 (11.1%) | 0 | 1 |
| `gemma4:e2b-it-qat` | `detectors` | 6/31 (19.4%) | 6/7 (85.7%) | 0 | 0 |
| `gemma4:e2b-it-qat` | `techniques` | 0/0 (100.0%) | 0/0 (100.0%) | 0 | 0 |
| `gemma4:e2b-it-qat` | `sample_environment` | 2/11 (18.2%) | 2/5 (40.0%) | 0 | 0 |
| `gemma4:e4b-it-qat` | `energy` | 4/4 (100.0%) | 4/8 (50.0%) | 0 | 3 |
| `gemma4:e4b-it-qat` | `beam_size` | 7/8 (87.5%) | 7/9 (77.8%) | 0 | 0 |
| `gemma4:e4b-it-qat` | `detectors` | 6/24 (25.0%) | 6/7 (85.7%) | 0 | 0 |
| `gemma4:e4b-it-qat` | `techniques` | 0/0 (100.0%) | 0/0 (100.0%) | 0 | 0 |
| `gemma4:e4b-it-qat` | `sample_environment` | 1/6 (16.7%) | 1/5 (20.0%) | 0 | 0 |
