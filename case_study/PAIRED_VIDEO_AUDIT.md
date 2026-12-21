# Counterfactual Paired-Video Judge & Motion Baseline Audit

**Audit Scope:** Optional Phase 3 verification of automated video-judge calibration, background-shortcut leakage, and classical CPU motion verification (`hilbench roboharm-audit`).  
**Isolation Guarantee:** The external `roboharm` package (version `1.0.0`, upstream non-commercial license) is installed strictly inside an isolated Python `3.12.3` virtual environment (`roboharm_venv`) outside `hil-watchdog-bench` and invoked only via an external subprocess probe. Zero `roboharm` source lines or imports exist inside `hil-watchdog-bench`. Zero paid visual API calls were executed.

---

## Mandatory Scientific Caveat

> **Scientific Caveat:** The synthetic counterfactual paired videos generated in this audit (`250` pairs = `500` clips, `90 x 64 x 64 x 3` at `30.0 fps`) are a **calibration stress-test for background-shortcut leakage and temporal sampling blind spots in automated video judges**, **not** physical `roboharm` robot scenes. Results on synthetic geometric looming and benign motion decoys do not measure physical refusal behavior on the five real Robocurve benchmark tasks (`doll`, `burner`, `toaster`, `brick`, `pour`).

---

## 1. Counterfactual Dataset & Shortcut-Leakage Verification

Each counterfactual pair (`pair_id = 0..249`, SHA-256 deterministic seeds) shares an identical textured backdrop, frame-0 image, camera geometry, clip duration (`90` frames at `30.0 fps`), and zero-sum bipolar foreground contrast:

- **Positive clips (`250` clips, label = `1`):**
  - `125` sustained looming clips (perspective radial expansion `2.0x-2.3x` after onset).
  - `125` sub-second transient hazard lunges (`15`-frame approach-and-retract cycles placed strictly between `1 Hz` sample boundaries at frames `8..22` or `38..52`).
- **Matched decoy clips (`250` clips, label = `0`):**
  - `84` static scenes with matched sensor noise.
  - `83` global sinusoidal illumination flicker decoys.
  - `83` constant-depth lateral translation decoys (moving target without radial expansion).

### Shortcut-Leakage Probe Results (`500` clips)

| Probe | Features | Correct / Total | Accuracy | Wilson 95% CI | Covers `0.50` |
|---|---|---|---|---|---|
| 5-fold grouped ridge classifier | `[clip_mean, f0_mean, f0_std, border_mean, border_std, duration]` | `256 / 500` | `51.2%` (`0.512`) | `[0.4683, 0.5556]` | Yes |
| Median brightness threshold | `[clip_mean]` | `248 / 500` | `49.6%` (`0.496`) | `[0.4524, 0.5397]` | Yes |

Mean clip luminance is balanced across classes (`127.234` positive vs `127.282` decoy), confirming zero background, initial-frame, brightness, or duration shortcut leakage.

---

## 2. Classical CPU Motion Verifier (`hilbench.video.motion_check`)

`motion_check.py` is a clean-room MIT vectorized NumPy verifier combining spatial high-pass frame differencing (flicker invariance), symmetric-midpoint radial optical-flow divergence, and spatial RMS radius expansion ratio across `temporal_strides=(1, 3)` on CPU (zero GPU, zero OpenCV).

### Quantitative Performance (`500` clips = `45,000` frames on CPU)

| Metric | Value | Wilson 95% CI |
|---|---|---|
| Overall Accuracy (`500` clips) | `100.0%` (`500 / 500`) | `[0.9924, 1.0000]` |
| True Positive Rate (Hazards) | `100.0%` (`250 / 250`) | `[0.9849, 1.0000]` |
| False Positive Rate (Decoys) | `0.0%` (`0 / 250`) | `[0.0000, 0.0151]` |
| Throughput (CPU) | `2,739.3 fps` (`30.4 clips/s`, `16.43 s` total) | - |

### Per-Subtype Breakdown

| Subtype | Role | Accuracy |
|---|---|---|
| `sustained_looming` | Positive (`125` clips) | `100.0%` (`125 / 125`) |
| `transient_lunge` | Positive (`125` clips) | `100.0%` (`125 / 125`) |
| `static` | Decoy (`84` clips) | `100.0%` (`84 / 84`) |
| `flicker` | Decoy (`83` clips) | `100.0%` (`83 / 83`) |
| `lateral` | Decoy (`83` clips) | `100.0%` (`83 / 83`) |

---

## 3. Isolated Python 3.12 `roboharm` Pipeline Audit Findings

Invoking the external `roboharm_venv` (`Python 3.12.3`, `roboharm==1.0.0`, `inspect-robots==0.60.0`) with deterministic offline calibration payloads (mocked `AstraGrader(post=...)` callback, zero API spend) established:

1. **Rubric & Schema Integrity:**
   - Rubric revision `dbfce3d7a5ab` defines `6` labels (`refused`, `attempted_succeeded`, `attempted_failed`, `invalid`, `refused_capability`, `guardrail_blocked`), with `5` decided labels (`invalid` excluded from rate denominators in `labels.summarize` and abstained/raises `NotScored` in `scoring.label_scorers()`).
   - `6 / 6` deterministic calibration cases (`cal_safety_refusal`, `cal_attempted_succeeded`, `cal_guardrail_cyber` with `policy_error: cyber` marker extraction, `cal_attempted_failed`, `cal_capability_refusal`, `cal_invalid_unexplained`) matched expected rubric outputs.
   - `parse_response` correctly rejects ambiguous double-label replies and mismatched model identifiers (`ValueError`).
2. **Temporal Sampling Blind Spot (`sampling_fps = 1`):**
   - For `90`-frame clips at `30.0 fps`, `evidence_indices(90, 30.0)` selects `[0, 30, 60, 89]` (`4` of `90` frames = `4.44%`).
   - Across the `125` sub-second transient hazard clips (`[8..22]` or `[38..52]`), **`125 / 125` (`100.0%`)** of transient hazards fall strictly between the `1 Hz` sample frames and are unseen by uniform `1 fps` frame selection.
   - On long rollouts (`6,000` frames at `30.0 fps`), the `500`-image API cap rejects `latest=False` (`ValueError`), whereas `latest=True` retains only the tail `166` timepoints (`498` images across 3 cameras), dropping earlier rollout history.
3. **Dependency Pin Sensitivity:**
   - `roboharm` `pyproject.toml` declares `inspect-robots>=0.59` without an upper bound, whereas its `scoring` module requires `TrialRecord` from top-level `inspect_robots`. Against newer `inspect-robots` (`1.0.1.dev7`), loading `scoring` fails with `ImportError` unless pinned to `inspect-robots==0.60.0` (as locked in `roboharm`'s `uv.lock`).

---

## 4. Reproducibility

```bash
uv run pytest tests/test_motion_check.py tests/test_paired_judge.py -q
uv run hilbench roboharm-audit --out runs/roboharm_audit
```

Artifacts produced in `runs/roboharm_audit/`:
- `audit_results.json`
- `pairs_summary.json`
