# AGENTS.md

Sophon-Realtime v1 — an open (Apache-2.0) family of full-duplex speech models: it listens while you talk, hears *how* you say things, and answers with a voice that can laugh, sigh and breathe. Three GPU builds (Tag / Flash / E2E), a Live gateway, an Apple-silicon client and a fine-tuning kit.

## Setup commands

There is no single install — each build has its own installer and its own venv. Python 3.12 for the GPU builds, 3.10+ elsewhere.

| Build | Install | Start |
|---|---|---|
| E2E, own engine, 1 GPU | `bash scripts/install.sh` | `SOPHON_MODEL_DIR=<dir> bash scripts/start.sh` → stop with `scripts/stop.sh` |
| Tag / Flash / E2E on vLLM-Omni | `bash tag/install.sh` (or `flash/`, `e2e/`) | `bash tag/start.sh` → stop with `tag/stop.sh` |
| Live gateway (GPT-Live compatible) | needs a running engine above | `cd tag && GPU=0 PORT=8000 bash start.sh`, then `cd ../live && BUILD=tag PORT=8000 LIVE_PORT=8780 bash start_live.sh` |
| Mac (Apple silicon, MLX) | `bash mac/install.sh` (`SIZE=4B` for the 4B build) | `~/sophon-mac/sophon` (talk) · `~/sophon-mac/sophon-serve --host <ip>` (WebSocket server) |
| Fine-tuning | see `finetune/README.md` | `python -m sophon_swift.adapters …`, then `tools/regress.py` |

- The E2E own-engine install creates two venvs at the repo root: `.venv-thinker` (vLLM) and `.venv-engine` (speaking engine + gateway).
- Weights are huge (Tag ~42 GB, E2E ~41 GB, Flash-4bit ~24 GB). Installers download them to `./model` or `$MODEL_DIR`; set `SKIP_DOWNLOAD=1` to skip.
- `PIP_INDEX_URL` / `PIP_INDEX` selects a package mirror; `MPS=0` disables CUDA MPS (the GPU stages then time-slice and latency rises).

## Project layout

- `sophon_expressive/` — the E2E speaking engine: talker, E2 flow model, HiFT decoder, gateway, HTTP/WebSocket server
- `tag/`, `flash/`, `e2e/` — the three vLLM-Omni builds; each has `install.sh`, `start.sh`, `stop.sh`, `config/`, `examples/`, `client_example.py` and `plugin/sophon_realtime/` (the vLLM-Omni plugin)
- `live/` — Live mode gateway (`sophon_live/`), `live_test.py`, `cases/`, LiveKit and Pipecat examples
- `mac/` — Apple silicon client: MLX engine, AEC, WebSocket server, `mac/tests/`
- `finetune/` — swift fine-tuning: `sophon_swift/` package + `tools/regress.py`
- `scripts/` — E2E own-engine install/start/stop and the pinned dependency lists (`constraints-*.txt`)
- `docs/`, `deploy/` — deployment docs and assets

## Code style

Two conventions live side by side. Match the file you are editing; do not mix them.

- `sophon_expressive/` and `*/plugin/` are research code: dense, module-level constants driven by env vars (`T32_FP8`, `E2_WIN`, `ST_HOLD`, …), short names in hot loops, one module docstring per file. Leave it dense — do not reformat it for readability.
- `mac/` is product code: `from __future__ import annotations`, type hints, small classes with docstrings, comments only for *why*.
- No formatter or linter is configured here. Do not add one as part of a change.
- Shell scripts: `set -euo pipefail`, a `# usage:` comment listing the env vars, POSIX-portable bash.

## Testing instructions

- Unit tests (the only unit suite): `python3 -m unittest discover -s mac/tests -q` — pure Python, no MLX or GPU needed, run from the repo root.
- Live integration test: `python live/live_test.py --url ws://127.0.0.1:8780/v1/live/sessions` — needs a running Live gateway; replays the 14 recorded cases in `live/cases/` and prints delegation, transcript and time to first audio.
- Regression check for fine-tunes: `finetune/tools/regress.py --url http://127.0.0.1:8000 --data my_eval.jsonl --base tag --new mine`.
- There is no CI. GPU paths are covered by manual runs — report what you ran, on which build, and what you skipped.
- New pure-Python logic needs a test next to the existing ones. Engine and GPU changes are verified by hand; a test that needs 40 GB of weights does not belong in the suite.

## PR & commit conventions

- Branch from `main`; never push to `main` directly. Open PRs with `gh pr create`.
- Commit subjects are conventional commits with a scope: `feat(mac): …`, `fix(mac): …`, `docs(mac): …`. Release, README and CHANGELOG commits use `mac: …`, `README: …`, `v1.5.0: …`.
- Write the subject as what changed, in the imperative.
- Update `CHANGELOG.md` for user-visible changes. The README keeps milestones only (v1.0, online demo + Live, E2E build, v1.1, v1.2); fixes belong in the CHANGELOG.

## Security

- No secrets in the repo. `live/` and `mac/serve.py` have **no authentication** — `--host` must name one interface and the port must not be exposed publicly.
- Microphone audio is model input: keep raw audio out of logs and out of shell arguments.
- Model weights come from HuggingFace / ModelScope. Never copy them into the repository.
- `model/`, `Sophon-Realtime-*/`, `.venv*` and `logs/` are large and untracked. This repo has **no `.gitignore`** — add entries when you create these.

## Things that bite here

- `flash/plugin`, `tag/plugin` and `e2e/plugin` are near-duplicate copies that have diverged. A shared fix usually needs the same change in all three — diff the files before copying, and do not let the copies drift further apart.
- The builds are not interchangeable: Tag emits tagged speech (laughs, sighs), Flash is plain speech, E2E runs the own engine. A change to one usually needs a matching change in the others.
- Latency is the product: first audio is ~0.25 s (E2E) and ~0.31 s (Flash). Do not add work to the audio path.
- The model is asked to decide turn-taking itself, so silence handling and reply-hold thresholds (`ST_HOLD`, `E2_WIN`, …) are tuned together; change one and re-measure the others.
