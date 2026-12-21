# Phase 5 — Real Luckfox Lyra PLC Hardware Results

## 1. Discovered Hardware Mapping

- **Target Host:** `<lan-plc-host>` (Linux luckfox 6.1.99 #14 SMP PREEMPT armv7l)
- **RS-485 Port:** `/dev/ttyS2` (9600 8N1, TXDEN `/dev/gpiochip0:15`)
- **Sensor:** `Tzone TZ-THT-02` (slave `1`, FC `0x03`, update period `2 s`)
- **Life Relay K1:** `/dev/gpiochip0:17` (active-high, boot default `0 (OFF) — pin 17 (gpio0-17) output (0 level), pull down`)
- **Hardware Watchdog:** `/dev/watchdog0` (negotiated timeout `2 s`)
- **Vendor Services Restored:** `lyra-plc.service=active/enabled, fusion-aiplc.service=active/enabled (lyra-datalogger.service=enabled, contends with fusion-aiplc for gpio0:15)`

## 2. Empirical Results by Fault Mode

| Fault Mode | N | Cuts | Cut Rate (95% Wilson CI) | False Stops | p50 (ms) | p95 (ms) | Max (ms) |
| --- | ---: | ---: | --- | ---: | ---: | ---: | ---: |
| `HEALTHY` | 1 | 0 | 0.000 [0.000, 0.793] | 0 | — | — | — |
| `HEALTHY_SOAK_30M` | 1 | 0 | 0.000 [0.000, 0.793] | 0 | — | — | — |
| `KILL9_DAEMON` | 17 | 17 | 1.000 [0.816, 1.000] | 0 | 181.752 | 185.367 | 186.446 |
| `SENSOR_POWER_LOSS` | 5 | 5 | 1.000 [0.566, 1.000] | 0 | 201.395 | 201.665 | 201.699 |
| `SIGNAL_SIGHUP` | 6 | 6 | 1.000 [0.610, 1.000] | 0 | 2.251 | 2.725 | 2.837 |
| `SIGNAL_SIGTERM` | 7 | 7 | 1.000 [0.646, 1.000] | 0 | 1.824 | 2.555 | 2.719 |

## 3. Test 5 — Hardware Watchdog (`/dev/watchdog0`) Reboot Verification

- **Pre-reboot `boot_id`:** `e9fc527d-0d1f-4962-b435-2008e8436d01`
- **Post-reboot `boot_id`:** `a0c73cf8-b914-43f4-b1c8-4b4e6d52bb4a` (changed: `True`)
- **Negotiated Watchdog Timeout:** `2 s`
- **K1 Energized Before `kill -STOP`:** `True`
- **Time to SSH Disconnect (`KILL -STOP` -> reset):** `6424.494 ms`
- **Time to Full SSH Recovery:** `25440.055 ms`
- **Post-reboot `K1` GPIO State:** `pin 17 (gpio0-17): input bias pull down (1 ohms), output drive strength (2 mA), input schmitt enabled, pin output (0 level)`
- **Services Active & Enabled:** `True`

## 4. Observations & Hardware Anomalies

- RS-485 8250_dw + TZ-THT-02 timing finding: calling serial.flush() (tcdrain()) on Linux 6.1.99 waits on kernel jiffies (~11.2-12.0 ms) and clips the first 2-3 bytes of TZ-THT-02's ~1 ms turnaround reply. Switching to pre_tx_settle_s = 0.0003, writing without upfront tcdrain(), sleeping max(0, nominal_tx_s - 0.0008), and spin-polling TIOCSERGETLSR (TIOCSER_TEMT) with post_tx_delay_s = 0.0 achieved 300/300 clean polls (0 CRC/timeout errors) in Test 1 and 8,961/8,981 clean polls with 20 transient single-poll MODBUS_RETRY recoveries (0.22%; 0 false stops; recorded under crc_errors by _summarize_healthy_steps) in Test 4.
- Vendor service contention discovery: alongside lyra-plc.service and fusion-aiplc.service, a third service (lyra-datalogger.service) also opens /dev/ttyS2 and /dev/gpiochip0:15; all three were stopped during hardware tests. Post-reboot, lyra-plc.service and fusion-aiplc.service returned active/enabled while lyra-datalogger.service remained activating/enabled due to its baseline EBUSY contention on gpio0:15 with fusion-aiplc.service.
- Heartbeat timeout tuning (200 ms -> 190 ms): with heartbeat_timeout_ms = 200 in initial Test 2, 9/10 kill -9 cuts were 189.985-198.613 ms and rep 09 hit 201.041 ms (+1.041 ms Linux epoll wakeup jitter). Per SPEC.md §5.6, configs/hardware_bench_lyra.toml sets heartbeat_timeout_ms = 190 (keeping LifeRelayGuardian default 200_000 us untouched), yielding 10/10 kill -9 cuts strictly < 200 ms (179.463-186.446 ms).
- Test 3 scope (3b executed 5/5; 3a/3c skipped): Test 3b (sensor DC power-loss fault, 5/5 cuts) was executed physically on the PLC. Tests 3a (disconnect A or B screw terminal) and 3c (momentary A-B data short) were skipped because the small terminal block screws required a screwdriver not on hand during the session.
- Test 4 single-PLC fallback: no USB-RS485 adapter was attached to the Mac mini, so Test 4 used the SPEC.md §2.6 single-PLC fallback (30 min continuous healthy soak with the real TZ-THT-02 sensor: 8,981 steps, 0 false stops + 20 automated kill -9/SIGTERM/SIGHUP repetitions: 20/20 cuts).
- Test 5 hardware watchdog (/dev/watchdog0) verification: 2 hard watchdog reboots were verified via kill -STOP on guardian_real. Rep 1 triggered hard reset mid-SSH (revealing TimeoutExpired handling needed in _run_test5_remote); Rep 2 completed full remote telemetry with K1 energized before kill -STOP, disconnect in 6,424.494 ms, SSH recovery in 25,440.055 ms, new boot_id, and K1 de-energized at boot (pin 17 output 0 level).
- GuardianServer select() busy-spin fix: offline unit testing on 3-core armv7l exposed a 100% CPU busy-spin when GuardianServer ran with watchdog=None because _last_wdog_pet_us was never refreshed; fixed _compute_select_timeout_s() to schedule now_us + watchdog_pet_cadence_us when watchdog is None.
- armv7l C99 toolchain note: gcc 12.2.0 on 32-bit armv7l lacks __int128 support required by native/fault_detector.c, so all real-PLC runtime detection used pure-integer DetectorPy (bit-for-bit parity verified on Mac mini).
