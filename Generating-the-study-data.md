# Generating the study data

*Pipeline status: November 4, 2026.*

This page explains how **Follow My Voice** produces its data, from a participant's session on the headset to the figures and model estimates in Chapter 4 of the thesis. It also covers the synthetic development session, which drives the real application with a simulated participant so the whole pipeline can be checked before anyone is recruited.

The commands below refer to the current study code on the `experiment/local-jev-20261025` branch. Paths are relative to the repository root.

> **Synthetic and simulated data are never study results.** Synthetic sessions use participant IDs beginning with `P900` and are marked `synthetic_software_evidence=true` in every exported row. The thesis figures' `--simulated` mode draws an illustrative dataset and stamps every figure "Simulated – Awaiting Participant Data".

## Overview

| Stage | Where it runs | Produces |
|---|---|---|
| 1. Session | Headset (HTC VIVE Focus Vision) | Trial, gaze, eye and replay recordings |
| 2. Transfer | Desktop Trial Review app | A hash-verified copy of the recordings on the lab Mac |
| 3. Export | Desktop | One row per trial: performance, timing, guidance delivery |
| 4. Final survey | Qualtrics, then desktop | Questionnaire responses matched to each voice block |
| 5. Join | Desktop | `full_run_measures.csv`, one complete row per trial, including eye measures |
| 6. Eye measures (optional) | Desktop | Standalone eye reports for inspection |
| 7. Checks | Desktop | Pass/fail reports for each session |
| 8. Analysis | Desktop | Chapter 4 figures and model estimates |

## One-time setup

**Python.** Install [uv](https://docs.astral.sh/uv/) and sync the locked environment:

```sh
brew install uv
scripts/sync-python-env.sh            # prints the shared environment's path
```

The environment lives under Git's common directory and is shared by every worktree; see `docs/worktree-environments.md`. The desktop app's workers use the system `/usr/bin/python3` with only the standard library.

**Unity.** The headset application is built with Unity 6000.3.10f1.

**Desktop app.** Trial Review (installed as *Follow My Voice Study Intake*) handles intake, transfer, review and export. To build a development copy:

```sh
PYTHONPATH=.:tools/trial-review python3 -m build.build --output '/absolute/path/Trial Review.app'
PYTHONPATH=.:tools/trial-review python3 -m build.verify_bundle '/absolute/path/Trial Review.app'
```

Never point the build at the study's Unity project.

**Decision model.** The local MiniLM model (`20261031-minilm-direction-v9`) is served on `127.0.0.1:8766`, and the headset reaches it through `adb reverse tcp:8766 tcp:8766`. The desktop app starts it automatically; *Study services ready (MiniLM v9 + tunnel)* confirms it is up. To start it by hand: `python3 tools/local-jev/headset.py`.

**API keys.** The ElevenLabs key is read from `~/.config/follow-my-voice/api_keys.json` on the desktop and `Assets/StreamingAssets/api_keys.json` in the Unity project. Both files are gitignored. Never commit or share them.

## 1. What a session records

Each session writes to the headset's application folder (`/sdcard/Android/data/<package>/files/`):

| Folder | Contents |
|---|---|
| `GazeData/<PID>/run_NNN_<condition>_<timestamp>/` | `trial_summary.json`, `trial_events.csv`, `trial_schedule.csv`, `object_manifest.csv`, `gaze_log.csv`, `voice-library-manifest.json`, and `final-survey-handoff-<id>.json` |
| `EyeMeasurements/<UTC>_<recordingId>/` | `gaze_observations.jsonl` (per-eye gaze and pupil), calibration and validation records |
| `GazeReplays/<UTC>_<recordingId>/` | `recording.jsonl` and saved audio for frame-by-frame replay |
| `PreparationLogs/` | Gaze-preparation and calibration logs |

The final-survey handoff file records which block used which voice, so survey answers can later be matched to the right block.

## 2. Transfer to the desktop

Use the live Wi-Fi receiver in Trial Review (**Wi-Fi settings → Connect Wi-Fi**). Files arrive in `~/Documents/Trial Review Live/data/` with a SHA-256 manifest (`data/wireless-manifest.json`). Wait until pending bytes reach zero and every hash is verified before disconnecting.

If Wi-Fi is unavailable, pull the three folders over USB into a fresh directory, as described in `docs/recording-transfer.md`. Never reset the shared ADB server.

## 3. Export the trials

In Trial Review, open the recording and choose **Regenerate CSVs**. Exports go to `~/Documents/Trial Review Exports/Runs/<name>_<version>/` and include `trials.csv`, one `trial_*_performance_subjective.csv` per trial, `trials_condensed.csv` and a provenance `manifest.json`.

The same export can be run from the command line:

```sh
python -m analysis.data.trial_csv RUN_FOLDER \
    --replays GazeReplays/<UTC>_<recordingId>/recording.jsonl \
    --output NEW_EXPORT_FOLDER
```

The output folder must be new; existing exports are never overwritten. Field definitions are in `docs/trial-performance-csv.md`. Python commands on this page run with the project environment's interpreter (see *One-time setup*).

## 4. Final survey

The final survey (Qualtrics survey `SV_3retnpdBMwBx5bw`) is completed after both blocks. Its source is `resources/surveys/qualtrics/04-final-side-by-side.qsf`, generated by `scripts/qualtrics/build_final_survey_qsf.py`.

1. In Qualtrics, export responses as **CSV with choice codes** (numeric values), keeping all three header rows (export tag, question text and import ID).
2. Import them, matching each response to its run through the handoff file:

```sh
python -m analysis.data.qualtrics RAW_EXPORT.csv \
    --run RUN_FOLDER [--run ANOTHER_RUN_FOLDER ...] \
    --values codes \
    --qsf resources/surveys/qualtrics/04-final-side-by-side.qsf \
    --export-timezone America/New_York \
    --out RUN_FOLDER/final_survey.csv
```

In codes mode the importer needs the survey's `.qsf`: it checks the export's question text, answer codes and recodes against it and stops if the live survey has drifted from the saved version. `--export-timezone` is needed only when the export's dates carry no offset.

The importer refuses responses it cannot match to a handoff, unfinished responses, previews and test responses, a block whose recorded voice disagrees with the handoff, duplicate responses and out-of-range ratings. It matches each response to its run by the run folder's name, so **keep the run folder's original name** when copying it. The 0–100 liking and guidance-use answers are kept with a status of `answered`, `unable` (*Unable to rate* / *Unable to estimate*) or `skipped`. Saving the result as `final_survey.csv` in the run folder lets the trial export join it automatically; otherwise pass it with `--survey`.

Scoring: NASA-TLX is the raw six-dimension mean with Performance reversed; IMI subscales are scored only when every item is answered, with the official reverse keys; agent-perception scales follow Guo et al. (2024). See `analysis/measures/tlx_scoring.py` and `analysis/measures/questionnaire_scoring.py`.

The current instrument version is `v2026-11-04`.

## 5. Join everything into `full_run_measures.csv`

```sh
python -m analysis.data.full_run RUN_FOLDER \
    --replays GazeReplays/<UTC>_<recordingId>/recording.jsonl \
    --eye EyeMeasurements/<UTC>_<recordingId>/gaze_observations.jsonl \
    --survey RUN_FOLDER/final_survey.csv \
    --out NEW_FULL_RUN_FOLDER
```

This runs the trial export and the eye-measure analysis and joins them with the imported survey. The output folder holds `full_run_measures.csv`, one row per trial with performance, guidance delivery, eye measures for each eye (`eye_left__*`, `eye_right__*`) and the block's questionnaire scores, together with `eye_metrics.csv`, the underlying `trial-export/`, a column list and a manifest that fingerprints every input. `full_run_measures.csv` is the input to the thesis analysis.

Key columns, with full definitions in `docs/trial-performance-csv.md`:

| Column | Meaning |
|---|---|
| `time_to_final_selection_seconds`, `missed_target` | Active completion time (pauses excluded); 1 if the search reached the 25-second limit |
| `period`, `position_within_block`, `condition_order`, `pre_cue_theta_absolute_deg` | Model covariates: block 1 or 2, trial 1–48, order A (self-similar first) or B, starting angle |
| `hint_count`, `assistance_<category>_count` | Delivered in-search assistance, including repeats, in total and by category |
| `interrupted_instruction_count`, `cue_stop_<cause>_count` | Clips cut short by a technical failure or truncation, and every other stop by cause |
| `eye_<eye>__source_observation_validity_rate` | Share of distinct gaze observations that were valid, per eye |
| `eye_<eye>__fixation_count`, `__fixation_frequency_hz`, `__saccade_frequency_hz`, `__ipa_candidate_hz` | Candidate eye measures and their eligible time |
| `nasa_tlx_score`, `imi_<subscale>_mean`, `agent_<scale>_mean`, `survey__final_survey__block__<item>` | Questionnaire scores and items, repeated on each trial of their block |
| `synthetic_software_evidence`, `exclude_from_study_analysis` | Flags that keep development and synthetic data out of the analysis |

## 6. Eye measures on their own

The join computes the eye measures. To inspect a recording on its own:

```sh
python -m analysis.measures.eye_outcomes EyeMeasurements/<UTC>_<recordingId>/gaze_observations.jsonl \
    --out NEW_EYE_FOLDER --plot
```

Fixations are I-DT candidates (1.8° dispersion, at least 83 ms) in world coordinates; saccades are adaptive-velocity candidates (Engbert and Kliegl, 2003) on eye-in-head direction, with no head-speed limit. Both are exploratory: in synthetic sessions they do not yet reproduce the generated eye movements, and they need validation against labeled headset recordings before they support conclusions. See Chapter 3 of the thesis.

## 7. Check every session

Run these on each session before it enters the analysis:

```sh
python3 scripts/validation/verify_study_session.py RUN_FOLDER
python3 -m analysis.validation.audit_recording RUN_FOLDER \
    --eye EyeMeasurements/<UTC>_<recordingId> \
    --replay GazeReplays/<UTC>_<recordingId> \
    --out NEW_AUDIT_FOLDER
```

| Exit code | Meaning |
|---|---|
| 0 | Consistent: all selected checks agree |
| 1 | A check failed, found an inconsistency or saw the source files change |
| 2 | Evidence incomplete, for example an intentionally partial session |

`verify_study_session.py` prints `PASS` or `FAIL` lines and checks timing, voice blocks, the schedule, the object manifest and the pre-cue snapshots. A complete session has 97 trials: one practice trial and 48 in each voice block. Back up and checksum the session after it passes.

## 8. Analysis and Chapter 4 figures

The thesis figures and model estimates come from `docs/thesis/figures/generate-results-figures.py`, which lives with the thesis sources (branch `PedroPovedaQ/pasted-text` until it is merged):

```sh
cd docs/thesis/figures

# Participant data: every full_run_measures.csv under the given folders
uv run --no-project --with statsmodels --with pandas --with scipy --with matplotlib --with pypdf \
    python generate-results-figures.py --data /path/to/exports

# Development or synthetic data: keeps flagged rows, stamps the figures, writes to /tmp/results-preview
... python generate-results-figures.py --data /path/to/synthetic/exports --development

# Illustrative simulated data (what the thesis shows until participants are run)
... python generate-results-figures.py --simulated
```

statsmodels is supplied through `uv run --with` because the project environment does not include it. The script writes the seven Chapter 4 figures and `results-stats.tex`, whose macros (`\resTimeB`, `\resTimeRatio`, …) Chapter 4's text uses, so the reported numbers update with the data.

| Measure | Model |
|---|---|
| Completion time (log seconds) | Linear mixed model: voice, period, order, position in block, starting angle; participant random intercept and voice slope |
| Missed targets | Logistic GEE clustered by participant, same fixed effects |
| IPA, fixations, saccade rate | Linear mixed models with the same structure |
| Similarity, NASA-TLX, IMI | Paired t-tests on participant-by-block scores; Holm adjustment across missed targets and NASA-TLX |

The script refuses a participant with more than one run, so a repeated session must be resolved before analysis.

The older summary pipeline, `scripts/run-analysis-pipeline.sh --no-pull --data-dir <GazeData>`, still produces descriptive plots for legacy data.

## Synthetic development sessions

The synthetic bench runs the real study scene in an isolated macOS player, with a simulated participant producing gaze, head, controller and survey input. It exercises every stage above and compares the exports with the simulator's independent record of what happened. Read `tools/synthetic-session/README.md` before running it.

**Never** run it in the study's Unity project, against ADB or the headset, or against the installed desktop app, and never install its build. Use a new run folder for every attempt and keep failed attempts.

Prerequisites: a disposable `/tmp/fmv-full-synthetic-*` copy of the project, the MiniLM service on port 8766, a temporary Trial Review build, development intake WAVs, and an isolated ADB port:

```sh
export ADB_SERVER_PORT=5078 ANDROID_ADB_SERVER_PORT=5078 ADB_SERVER_SOCKET=tcp:127.0.0.1:5078
```

Steps:

1. `python3 tools/synthetic-session/prepare_project.py CLONE` instruments the copy at its hardware boundaries.
2. Build the copy with Unity's `SyntheticBuild.Build`, with `FMV_SYNTHETIC_BUILD` naming a temporary `.app`. The log must contain `SYNTHETIC_MAC_BUILD_PASS`.
3. `python3 tools/synthetic-session/launch_existing.py RUN --build-log LOG --fresh-intake-wavs WAV_FOLDER --order A --participant P900…` runs intake, the headset session and the live receiver.
4. When `completed.json` (97 trials) and `receiver-receipt.json` exist:

```sh
.venv/bin/python tools/synthetic-session/postprocess.py RUN --bundle TEMPORARY_TRIAL_REVIEW_APP
python3 tools/synthetic-session/verify_transfer.py RUN
.venv/bin/python tools/synthetic-session/audit.py RUN --out AUDIT_FOLDER
.venv/bin/python tools/synthetic-session/plots.py RUN --out PLOTS_FOLDER
```

The audit marks every exported measure PASS, WRONG, EMPTY or NOT COLLECTED against simulator truth. An all-PASS audit is not claimed; read the non-PASS rows in `non-pass-measures.csv`.

A four-participant simulated experiment (two per order) was run this way on November 4, 2026, from intake through the thesis figures. Its behavioral, delivery and questionnaire values matched the simulator's own record; the candidate eye counts did not.

## Related documentation

- `docs/trial-performance-csv.md`: export fields, survey joins and missing-data rules
- `docs/measures-register.md`: every measure, its scoring and its status
- `docs/recording-transfer.md`: USB transfer
- `tools/trial-review/README.md`: the desktop app
- `analysis/README.md`: analysis commands
- [How we fine-tuned the local navigation model](https://github.com/PedroPovedaQ/Gaze-Contingency-Project/wiki/Fine-tuning-the-local-navigation-model)
