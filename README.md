# HIL Safety & Deterministic Watchdog Systems — Benchmarks, PLC Evidence & Upstream Contributions

Reproducible failure-mode benchmarks, **real ARM Linux PLC hardware verification** (Luckfox Lyra + RS-485 Modbus RTU + `/dev/watchdog0`), Foxglove-compatible **MCAP** telemetry samples, and open-source robotics safety contributions.

> **Source availability:** This public repository publishes verified evidence, MCAP telemetry samples, cryptographic checksums (`SHA256SUMS`), and upstream patches. The full private test harness, C99 fixed-point detector, and real-PLC hardware drivers are available upon request during technical review.

---

## 1. Real Physical Hardware Verification — Luckfox Lyra PLC (Linux `6.1.99 armv7l`)

Executed on physical industrial hardware: **Luckfox Lyra PLC** (`armv7l`, `/dev/ttyS2` RS-485 with GPIO TXDEN `/dev/gpiochip0:15`, active-high life relay K1 on `/dev/gpiochip0:17` defaulting `0 OFF` at boot, Synopsys DesignWare `/dev/watchdog0` with `2 s` timeout) wired to a real **Tzone TZ-THT-02** Modbus RTU sensor (slave `1`, `9600 8N1`).

| Real Hardware Fault Mode | Runs (`N`) | Safe Cuts | Cut Rate (Wilson 95% CI) | False Stops | p50 | p95 | Max |
|---|---:|---:|---|---:|---:|---:|---:|
| **`HEALTHY_SOAK_30M`** (30-min real sensor soak, `8,981` polls) | `1` | `0` | `0.0%` `[0.0%, 79.3%]` | **`0`** | — | — | — |
| **`KILL9_DAEMON`** (`kill -9` on detector, separate guardian cuts K1) | `17` | `17` | **`100.0%`** `[81.6%, 100.0%]` | `0` | `181.8 ms` | `185.4 ms` | `186.4 ms` |
| **`SENSOR_POWER_LOSS`** (physical DC power cut to TZ-THT-02) | `5` | `5` | **`100.0%`** `[56.6%, 100.0%]` | `0` | `201.4 ms` | `201.7 ms` | `201.7 ms` |
| **`SIGNAL_SIGTERM`** (process termination signal) | `7` | `7` | **`100.0%`** `[64.6%, 100.0%]` | `0` | `1.82 ms` | `2.56 ms` | `2.72 ms` |
| **`SIGNAL_SIGHUP`** (terminal / SSH hangup) | `6` | `6` | **`100.0%`** `[61.0%, 100.0%]` | `0` | `2.25 ms` | `2.73 ms` | `2.84 ms` |
| **`/dev/watchdog0` Hard Reset** (`kill -STOP` on guardian) | `2` | `2` | **`100.0%`** (verified `boot_id` change + K1 `0 OFF` at boot) | `0` | — | — | `6.42 s` disconnect / `25.44 s` SSH recovery |

### Real-World Embedded / Kernel Findings Caught Only on Physical Hardware
1. **Linux `8250_dw` RS-485 `tcdrain()` jiffies clipping:** Calling `serial.flush()` (`tcdrain()`) on Linux `6.1.99` blocked on kernel jiffies (`~11.2–12.0 ms`), clipping the first 2–3 bytes of the TZ-THT-02's `~1 ms` reply turnaround. Replacing upfront `tcdrain()` with nominal-TX sleep + `TIOCSERGETLSR` (`TIOCSER_TEMT`) spin-polling eliminated framing loss (`300/300` clean polls in Test 1; `8,961/8,981` clean polls + `20` single-poll retries, `0` false stops over the 30-min soak).
2. **Linux `epoll` wakeup jitter vs. hard `< 200 ms` deadline:** With `heartbeat_timeout_ms = 200`, `1/10` `kill -9` cuts hit `201.04 ms` (`+1.04 ms` scheduler jitter). Tuning `heartbeat_timeout_ms = 190` brought `10/10` cuts strictly `< 200 ms` (`179.5–186.4 ms`).
3. **Vendor service GPIO contention:** Discovered an active third vendor daemon (`lyra-datalogger.service`) contending with `fusion-aiplc.service` for `/dev/gpiochip0:15` (`EBUSY`), properly isolated during testing and restored post-reboot.

Full hardware report: [`case_study/PLC_HARDWARE_RESULTS.md`](case_study/PLC_HARDWARE_RESULTS.md) · Raw sanitized JSON: [`results/plc_hardware_summary.json`](results/plc_hardware_summary.json)

---

## 2. Sealed 10,000-Episode Fault-Injection Campaign (`30,000` Total Runs)

Frozen `dev -> eval` configuration (`SHA-256: 6713cb9a...3cd109`) across **9 fault classes** (`F1_OPEN_CIRCUIT`, `F2_SHORT_CIRCUIT`, `F3_BROWNOUT`, `F4_FROZEN_READBACK`, `F5_SENSOR_DRIFT`, `F6_BUS_LOSS`, `F7_SIGNAL_TERM`, `F8_THREAD_DEATH`, `F9_GUARDRAIL_LIVELOCK`) plus **`1,000` healthy null-control episodes** (including `200` slow `30 s` industrial-sensor null controls):

| Arm | Faults Safe-Cut (`n=9,000`) | Wilson 95% CI | Max Cut Latency | Healthy False Stops (`n=1,000`) | False-Stop Wilson 95% CI |
|---|---:|---|---:|---:|---|
| `baseline_unprotected` | `0 / 9,000` (`0.00%`) | `[0.00%, 0.04%]` | `NA` | `0 / 1,000` (`0.000%`) | `[0.000%, 0.383%]` |
| `watchdog_py` (pure integer Python) | `9,000 / 9,000` (`100.00%`) | `[99.96%, 100.00%]` | `32.00 ms` | `0 / 1,000` (`0.000%`) | `[0.000%, 0.383%]` |
| `watchdog_c99` (`-O3`, zero `malloc`) | `9,000 / 9,000` (`100.00%`) | `[99.96%, 100.00%]` | `32.00 ms` | `0 / 1,000` (`0.000%`) | `[0.000%, 0.383%]` |

- **Bit-for-bit Python ↔ C99 parity:** `10,000 / 10,000` episodes exact (`0` mismatches).
- **Foxglove-ready MCAP samples:** Open any `.mcap` file in [`mcap_samples/`](mcap_samples/) directly in [Foxglove Studio](https://foxglove.dev/) (both real Luckfox Lyra PLC recordings and simulated fault traces share the same integer-microsecond schema).
- **60-second demo video:** [`assets/demo_v1_software.mp4`](assets/demo_v1_software.mp4)

![Campaign Scale & Before vs After](assets/seg3_campaign_scale.png)

Full campaign breakdown: [`case_study/CAMPAIGN_REPORT.md`](case_study/CAMPAIGN_REPORT.md) · Isolated paired-video calibration audit: [`case_study/PAIRED_VIDEO_AUDIT.md`](case_study/PAIRED_VIDEO_AUDIT.md)

---

## 3. Upstream Robotics Safety Contributions (`robocurve`)

All patches verified against upstream `HEAD` with `ruff check`, `ruff format --check`, strict `mypy`, and **100.00% line & branch coverage** (`pytest --cov`):

| Issue | Target Repository | Upstream PR | Summary |
|---|---|---|---|
| **#633** Signal teardown (`SIGTERM`/`SIGHUP`) | `robocurve/inspect-robots` | [**PR #648**](https://github.com/robocurve/inspect-robots/pull/648) | Routes `SIGTERM`/`SIGHUP` through run cancellation so `embodiment.close()` always releases motor torque (`2,652 passed`, `100%` cov, verified with `CubePick` signal harness) |
| **#139** Frozen joint readback / sustained torque | `robocurve/inspect-robots-yam` | [**PR #175**](https://github.com/robocurve/inspect-robots-yam/pull/175) | Pure NumPy `stall_check.py` detecting frozen encoder readback & sustained effort ceiling without breaking `report_joint_eff=False` (`986 passed`, `100%` cov) |
| **#155** Silent `i2rt` control-thread death | `robocurve/inspect-robots-yam` | [**PR #176**](https://github.com/robocurve/inspect-robots-yam/pull/176) | Captures `i2rt` thread exceptions via chained `excepthook`, checks `thread.is_alive()`, and cleanly skips `_ramp_to()` in `close()` when faulted (`950 passed`, `100%` cov) |

---

## 4. Verify Integrity

```bash
sha256sum -c results/SHA256SUMS
```

## License

MIT — see [`LICENSE`](LICENSE).
