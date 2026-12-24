# ESP32 micro drone

**Work in progress.** Firmware and hardware for a ~50-100 g brushed micro drone: 1S LiPo, ESP32, four coreless motors, controlled from a phone over WiFi. First it flies on a bought ESP32-S3 drone kit board; later on my own PCB, which will also be the frame.

The day-by-day learning that led here is in [embedded-c-cpp](https://github.com/duy-to/embedded-c-cpp).

## What is here

| Part | What it does | Status |
|---|---|---|
| [libraries/DuyImu](libraries/DuyImu) | MPU6500 IMU over I2C, register by register: calibration, g and °/s, roll and pitch with a complementary filter | Tested on a GY-521 module |
| [libraries/DuyWifi](libraries/DuyWifi) | WiFi connect / online / offline state machine with retry, no blocking | Tested on an ESP32 DevKit |
| [firmware/motor-order-test](firmware/motor-order-test) | 4 motors over Serial: arm / stop / status, per-motor targets with a ramp, 30 % bench limit, and a `test` that spins each motor in turn to check the wiring | Tested with LEDs standing in for motors |
| [firmware/battery-guard](firmware/battery-guard) | 1S LiPo voltage to % with a lookup table, OK / LOW / CRITICAL with hysteresis and a hold time, CRITICAL cuts the motor | Tested with a potentiometer as the battery |
| [firmware/web-motor-guard](firmware/web-motor-guard) | Phone throttle page: ARM / STOP, ramp, WiFi-loss failsafe, battery limits. One function decides what is allowed and drives the pin | 6 of 7 board tests pass, one motor (LED) |
| [hardware/motor-block](hardware/motor-block) | KiCad schematic of the 4-channel motor driver: AO3416 low-side MOSFETs, gate resistor + pull-down, flyback diodes, bulk caps | Schematic only |

## Next

1. Find the kit board's four motor GPIOs and run `test` on the real motors (waiting for a 1S battery).
2. IMU on the kit board, then a PID loop for roll and pitch.
3. Phone control (web-motor-guard for four motors) and the first hover.
4. My own PCB.

## Build

Arduino IDE with the ESP32 board package by Espressif, Serial Monitor at 115200 baud. Copy the folders in `libraries/` into your Arduino `libraries` folder. For WiFi sketches, copy `libraries/secrets-example` to `Arduino/libraries/secrets/` and put your own WiFi details in that copy; it is never uploaded.
