# Teensy 4.1 sensor bring-up

This PlatformIO firmware polls a BMP390 at 25 Hz on I2C0 (Wire, pins 18 and 19)
 and an ADXL375 at 800 Hz on I2C1 (Wire1, pins 17 and 16) of the Teensy. Each
sensor has it's own bus. It checks both device IDs, retries a failed sensor once per second,
reports sensor/I2C errors without stopping the loop, averages the first 50
good BMP390 samples as the ground-pressure reference,
 and outputs relative altitude, vertical velocity and acceleration.

## Build and run

Open this directory in PlatformIO and build/upload the `teensy41` environment.
Open the serial monitor at 115200 baud.

Serial output is CSV-like:

* `A,sequence,micros,x_g,y_g,z_g` — every 8th ADXL375 sample; sequence counts all
samples, micros is the Teensy micros() timestamp, and sensitivity is 0.049 g/LSB.
* `B,micros,pressure_hPa,temperature_C,altitude_m,velocity_mps` — BMP390 data. Altitude is relative to the ground reference
 and prints nan until one exists. velocity_mps is the filtered vertical velocity, positive up (a descent 
 prints as a negative number). It prints nan until the filter has two valid samples, and again after a sensor
  dropout.
*  `GROUND,pressure_pa=...` - Printed once the ground refernce is captured. It is also saved to EEPROM.
*  `BMP_ERROR,reg=0x..` — printed when a BMP390 read fails. `0xFF` means the
  error register could not be read.
*  `REFERENCE,...` — ground reference events: loaded,pressure_pa=...,frozen=... at boot, cleared, frozen,pressure_pa=..., unfrozen, frozen,r_ignored, freeze_failed,no_reference and unfreeze_failed,no_reference.
*  `BUS,I2C0,released=0|1` and `BUS,I2C1,released=0|1` — printed each time a down sensor's bus is cleared and restarted. released=0 means a line was still low afterwards
* `I2C,<bus>_<sensor>_<transfer>,count=...,avg_us=...,max_us=...` — measuredsensor read duration over the
  preceding reporting interval. These timings include software/API overhead;
  use a scope or logic analyzer for wire-only transaction duration.
* `RATE,...` — per-second `accel_hz`/`baro_hz`, cumulative `missed_accel` and
  `missed_baro`, and `errors=0x..`, the error flags set since the last report:
  bit 0 BMP390 unavailable, bit 1 ADXL375 unavailable, bit 2 BMP390 error
  register, bit 3 accelerometer overrun/possible FIFO loss, bit 4 barometer
  schedule overrun.


| Bit | Meaning |
|---|---|
| 0 | BMP390 was unavailable at some point in the report interval |
| 1 | ADXL375 was unavailable at some point in the report interval |
| 2 | BMP390 error register was non-zero |
| 3 | Accelerometer overrun / possible FIFO loss |
| 4 | Barometer schedule overrun |
| 5 | SDA or SCL was low when a transfer was about to start (stuck bus) |

Commands:
 * f-ADXL375 stream FIFO mode
 * b-direct read mode
 * r-cleared the stored ground reference and retake average but ignored when reference is frozen
 * z-freeze the ground reference **TEMPORARY**
 * u-unfreeze ground reference so r can clear **TEMPORARY**

The firmware does not count FIFO near-full events.

## Ground reference
* Taking it: after boot the firmware averages the first 50 good BMP390 pressure samples, prints GROUND,... and saves the value to EEPROM with a validity marker and a checksum.
* Trusting it after a reset: at boot the stored value is loaded only if it is valid and, with the default kTrustOnlyFrozenReference = true, only if it was saved as frozen. An unfrozen reference is retaken. The reset recovery policy (FLT.5) is still open with Systems; flip this constant if they decide otherwise.
* Freezing: z freezes the reference and saves that state. Nothing in the flight code calls setReferenceFrozen() yet.
* Clearing: r clears the stored value and retakes the average, unless the reference is frozen. A frozen record survives power-off, so after a flight it must be unfrozen (u) and cleared (r) before the next one.
* Flash writes: the Teensy EEPROM is emulated in flash. The reference is written when the average completes, and again on freeze, unfreeze and clear. The write time has not been measured on this firmware.

## Bus budget

**I2C0 (BMP390)**

| Transfer | Rate | Bytes | Est. wire time | Est. bus use | Measured avg / max |
|---|---:|---:|---:|---:|---|
| Pressure/temperature read | 25/s | 9 | 203 us | 0.51% | Run firmware |
| Error-register read | 25/s | 4 | 90 us | 0.23% | Run firmware |
| **Total** | — | — | — | **about 0.74%** | |

**I2C1 (ADXL375)**

| Transfer | Rate | Bytes | Est. wire time | Est. bus use | Measured avg / max |
|---|---:|---:|---:|---:|---|
| Data burst (pointer + six bytes) | 800/s | 9 | 203 us | 16.2% | Run firmware |
| Status read, FIFO mode (2 reads per poll) | 400/s | 4 | 90 us | 3.6% | Run firmware |
| Status read, direct mode (1 read per poll) | ~3333/s | 4 | 90 us | ~30% | Run firmware |
| **FIFO-mode total** | — | — | — | **about 19.8%** | |
| **Direct-mode total** | — | — | — | **about 46%** | |


## Bench validation

The firmware provides telemetry and error detection but cannot establish
hardware pass results by itself. Record the board, supply, and observed values
when performing these tests:

1. **Still test:** run for two minutes with the board stationary. Verify
   `missed_accel=0`, `missed_baro=0`, no error flags, roughly 800 acceleration
   records/s and 25 barometer records/s. Note pressure/altitude drift.
2. **Height test:** keep the board still, then move it to a known higher
   location (elevator or stairwell). Confirm reported relative altitude
   increases and record the known and observed height change. Avoid rapid
   pressure changes from handling or airflow.
3. **Shake test:** shake the board safely by hand and confirm the acceleration
   output responds on all axes without persistent overrun flags.
4. **FIFO comparison:** run a still/shake interval in direct mode, then send
   `f` and repeat. Compare throughput, maximum service time and schedule misses.
   FIFO mode should be judged by measured results;
   its status polling adds bus traffic and the per-sample data reads remain.
5. **Disconnect test:** unplug each sensor separately while powered only if
   safe for the specific breakout. Confirm the corresponding error flag appears,
   firmware continues running, and reconnecting clears the unavailable flag
   after successful retry.
6. **Ten-minute run:** leave both sensors connected and verify the cumulative
   missed counts remain zero. Save serial output as the run record.

| Test | Result / measurements | Pass |
|---|---|---|
| Two-minute stationary run | Not run (requires hardware) | — |
| Known height change | Not run (requires hardware) | — |
| Shake test | Not run (requires hardware) | — |
| Ten-minute rate run | Not run (requires hardware) | — |
| Individual sensor disconnect/reconnect | Not run (requires hardware) | — |
