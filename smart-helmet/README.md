# Drowsiness Detection Smart Helmet

*Real-Time Optical Eye-Blink Monitoring, Haptic Intervention, and RF Vehicle Interlock System*
KPRIET CAP Submission — Nigil M A, ECE

## Problem
Two-wheeler accidents caused by rider fatigue and micro-sleep are a critical road-safety challenge. A 2.5-second micro-sleep at highway speed means travelling over 60 metres blind. Camera-based systems designed for cars don't suit two-wheelers (visor, head motion, glare, power), so this project builds monitoring directly into the helmet.

## System Architecture
Two wirelessly coupled nodes:

**Helmet unit (transmitter)**
- TCRT5000 IR eye-blink sensor (950 nm) tracking eyelid closure inside the visor frame
- Helmet-wear limit switch in the chin-strap buckle
- ESP32 microcontroller: signal conditioning, ambient calibration, blink timing, packet encoding
- Dual 3V coin vibration motors + piezo buzzer for immediate wake-up alerts
- 433 MHz RF transmitter broadcasting helmet/drowsiness status
- 3.7V Li-Po powered, ~14 hours runtime

**Vehicle unit (receiver)**
- 433 MHz RF receiver/decoder (100 m line-of-sight)
- 1-channel 5V relay interlock: ignition stays open until a valid "helmet buckled" signal arrives, with fail-safe timeout
- Dashboard buzzer + warning LED on drowsiness alert

## Detection Logic
1. Continuous IR sampling with ambient light calibration at power-up
2. Closures under 400 ms classified as normal blinks and ignored
3. Continuous closure over 2.0 s classified as critical drowsiness/micro-sleep
4. Vibration motors + buzzer fire immediately; emergency alert sent over RF

## Benchmarks (from project report)
| Metric | Result |
|---|---|
| Drowsiness detection accuracy | 92% |
| Haptic alert latency | 250 ms |
| Battery endurance | 14 hours |
| Prototype BOM cost | ~$45 |

## Future Enhancements
- GPS/GSM crash dispatch with MPU6050 accelerometer
- BLE telemetry to a smartphone app for fatigue logging
- Speed-linked adaptive threshold (2.0 s → 1.5 s above 60 km/h)
