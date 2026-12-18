# Wearable Embedded Systems Prototype

![nRF52840](https://img.shields.io/badge/Hardware-nRF52840-1671A3)
![Zephyr](https://img.shields.io/badge/RTOS-Zephyr-7159C1)
![C](https://img.shields.io/badge/Language-C-00599C?logo=c&logoColor=white)

An early-stage wearable-device prototype for exploring embedded sensing and low-power wireless development with the Nordic nRF52840 development kit.

**Status:** Minimal proof-of-concept / starter implementation, not a finished medical or sensor measurement device.

## Design

- Threaded structure for radio, sensor and timer tasks.
- Periodic simulated physiological sampling (10-second interval in the prototype).
- BLE advertising with device name `Wearable`.
- Sleeping threads instead of busy waiting.

The current prototype does not implement a GATT data service or validate actual physiological measurements.

## Run the prototype

The implementation is distributed as ZIP archives in this repository. Extract one archive, move the `wearable_mvp` folder into your nRF Connect SDK workspace, and install nRF Connect SDK / Zephyr and the matching toolchain. Connect an nRF52840DK via USB.

```bash
west build -b nrf52840dk/nrf52840 wearable_mvp/app -p
west flash
```

Open a serial console to inspect lifecycle logs. Build and deployment instructions are carried forward from the original project notes and have not been independently retested in this documentation update.

## Planned improvements

- Real accelerometer / sensor input and I2C driver integration.
- GATT service or Nordic UART Service for data transmission.
- Power profiling and runtime power management.
- Hardware validation and reproducible measurements.

This prototype is separate from the collaborative NISC Wearable research repository.
