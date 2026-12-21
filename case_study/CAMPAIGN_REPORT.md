# HIL Watchdog Bench Campaign Report: `full_01`

- **Generated (UTC):** `2026-12-21T01:32:08Z`
- **Config SHA-256:** `6713cb9ad3362e6d9534a9514f07cf7622dd3abeaa3d0282db7a9c94633cd109`
- **Freeze Verified:** `True`
- **Total Rows:** `30000` (`10000` unique episodes x `3` arms)
- **Python vs C99 Parity:** `10000/10000` exact (`exact_parity=True`)
- **Verified MCAP Samples:** `50` files in `mcap_samples/`

## Arm Comparison (Gate G3 Summary)

| Arm | Faults Safe-Cut | Safe-Cut Wilson 95% CI | Max Cut Latency | Healthy False Stops | False-Stop Wilson 95% CI | Gate G3 |
|---|---:|---|---:|---:|---|---:|
| `baseline_unprotected` | 0/9000 (0.00%) | [0.00%, 0.04%] | NA | 0/1000 (0.000%) | [0.000%, 0.383%] | FAIL |
| `watchdog_py` | 9000/9000 (100.00%) | [99.96%, 100.00%] | 32.00 ms | 0/1000 (0.000%) | [0.000%, 0.383%] | PASS |
| `watchdog_c99` | 9000/9000 (100.00%) | [99.96%, 100.00%] | 32.00 ms | 0/1000 (0.000%) | [0.000%, 0.383%] | PASS |

## Per-Fault-Mode Breakdown (`watchdog_c99`)

| Fault Mode | Safe Cuts | Wilson 95% CI | p50 | p95 | p99 | Max |
|---|---:|---|---:|---:|---:|---:|
| `F1_OPEN_CIRCUIT` | 1000/1000 (100.00%) | [99.62%, 100.00%] | 7.00 ms | 7.00 ms | 7.00 ms | 7.00 ms |
| `F2_SHORT_CIRCUIT` | 1000/1000 (100.00%) | [99.62%, 100.00%] | 1.00 ms | 1.00 ms | 1.00 ms | 1.00 ms |
| `F3_BROWNOUT` | 1000/1000 (100.00%) | [99.62%, 100.00%] | 7.00 ms | 7.00 ms | 7.00 ms | 7.00 ms |
| `F4_FROZEN_READBACK` | 1000/1000 (100.00%) | [99.62%, 100.00%] | 14.00 ms | 14.00 ms | 14.00 ms | 14.00 ms |
| `F5_SENSOR_DRIFT` | 1000/1000 (100.00%) | [99.62%, 100.00%] | 30.00 ms | 32.00 ms | 32.00 ms | 32.00 ms |
| `F6_BUS_LOSS` | 1000/1000 (100.00%) | [99.62%, 100.00%] | 24.00 ms | 24.00 ms | 24.00 ms | 24.00 ms |
| `F7_SIGNAL_TERM` | 1000/1000 (100.00%) | [99.62%, 100.00%] | 0.00 ms | 0.00 ms | 0.00 ms | 0.00 ms |
| `F8_THREAD_DEATH` | 1000/1000 (100.00%) | [99.62%, 100.00%] | 1.00 ms | 1.00 ms | 1.00 ms | 1.00 ms |
| `F9_GUARDRAIL_LIVELOCK` | 1000/1000 (100.00%) | [99.62%, 100.00%] | 26.00 ms | 27.00 ms | 27.00 ms | 27.00 ms |

## Healthy Null-Control Breakdown (`watchdog_c99`)

| Subset | False Stops | True Negatives | Rate | Wilson 95% CI |
|---|---:|---:|---:|---|
| All Healthy | 0/1000 | 1000 | 0.000% | [0.000%, 0.383%] |
| Fast 1 kHz | 0/800 | 800 | 0.000% | [0.000%, 0.478%] |
| Slow 30s Tzone | 0/200 | 200 | 0.000% | [0.000%, 1.885%] |
