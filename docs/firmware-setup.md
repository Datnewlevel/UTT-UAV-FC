# Firmware Setup — UTT F405 V2

The **UTT F405 V2** has been bench-tested with custom targets for both **Betaflight** and **ArduPilot (ArduCopter)**.

---

## 1. Entering DFU Mode (Flashing Firmware)

1. Disconnect the LiPo battery.
2. Press and hold the **`BOOT`** tactile button (`SW1`, upper-right edge above USB-C).
3. While holding `BOOT`, connect the **USB-C** cable to your computer.
4. Release the `BOOT` button — the board enumerates as **`STM32 BOOTLOADER`** (DFU mode).
   - On Windows, if the DFU device does not appear in Betaflight Configurator / STM32CubeProgrammer, run **ImpulseRC Driver Fixer** or install the **WinUSB** driver via Zadig.

---

## 2. Board Orientation & IMU Alignment

The **FRONT** of the board is the **ESC connector (`J2`) edge**. The onboard **`ICM-42688-P`** IMU (`U16`) is mounted on the top side with chip `+X` pointing toward the ESC edge (FRONT), `+Y` pointing toward the GPS edge (LEFT), and `+Z` pointing UP.

| Firmware | Alignment Setting | Notes |
| :--- | :--- | :--- |
| **Betaflight** | `GYRO_1_ALIGN = CW0_DEG` | Matches Betaflight body frame (`X` fwd, `Y` left, `Z` up) directly |
| **ArduPilot** | `ROTATION_ROLL_180` | Converts to NED body frame (`X` fwd, `Y` right, `Z` down); built into `hwdef.dat` |

---

## 3. Betaflight Configuration (`UTTF405`)

### Ports Tab
| UART | MCU Pins | Recommended Peripheral |
| :--- | :--- | :--- |
| `USB VCP` | `PA11` / `PA12` | Configuration / MSP (keep enabled) |
| `UART1` | `PB6` (TX) / `PA10` (RX) | **Serial RX** (ELRS / CRSF on `J10`) |
| `UART3` | `PB10` (TX) / `PB11` (RX) | **VTX (MSP + DisplayPort)** for HD VTX, or **VTX (IRC Tramp / TBS SmartAudio)** for Analog VTX |
| `UART4` | `PA0` (TX) / `PA1` (RX) | **GPS** (on `J12`) |
| `UART5` | `PD2` (RX only) | **ESC Sensor** telemetry (on `J2`) |
| `UART6` | `PC7` (RX only, inverted) | **Serial RX** (if using SBUS via `J11` Pin 6) |

### Key Hardware Defaults (`config.h`)
- **Gyro / Acc:** `ICM-42688-P` on `SPI1` (`CS: PC4`, `EXTI: PC5`)
- **Barometer:** `DPS310` driver (`DPS368` compatible) on `I2C1` (`PB8`/`PB7`)
- **Blackbox Flash:** `W25Q128FV` (16 MB) on `SPI3` (`CS: PB5`)
- **Analog OSD:** `MAX7456` / `AT7456E` on `SPI3` (`CS: PB3`)
- **Battery Voltage Scale:** `110` (10 kΩ / 1 kΩ divider = `11:1` on `PC3`)
- **Current Scale:** `179` default on `PC2` *(calibrate to your specific 4-in-1 ESC)*
- **Camera Control:** `PA4` (`CAMERA_CONTROL_PIN`)
- **Beeper:** `PB12` (`BEEPER_INVERTED` / active-high NMOS driver)

---

## 4. ArduPilot / ArduCopter Configuration (`UTTF405`)

### Serial Port Mapping (`SERIAL_ORDER`)
ArduPilot maps the hardware UARTs in the following order:

| ArduPilot Port | Hardware UART | Connector | Default Protocol |
| :--- | :--- | :--- | :--- |
| `SERIAL0` | `OTG1` (USB) | `J4` USB-C | MAVLink2 (GCS) |
| `SERIAL1` | `USART1` (`PB6`/`PA10`) | `J10` RX | `23` (RCIN — ELRS / CRSF) |
| `SERIAL2` | `USART3` (`PB10`/`PB11`) | `J11` VTX | User configurable (MSP DisplayPort / IRC Tramp / SmartAudio / MAVLink) |
| `SERIAL3` | `UART4` (`PA0`/`PA1`) | `J12` GPS | `5` (GPS) |
| `SERIAL4` | `UART5` (`PD2` RX) | `J2` ESC | `16` (ESC Telemetry) |
| `SERIAL5` | `USART6` (`PC7` RX inv.) | `J11` Pin 6 | SBUS / RCIN |

### Key ArduPilot Parameters (`hwdef.dat`)
- **OSD:** `OSD_ENABLED = 1`, `OSD_TYPE = 1` (`AT7456E` on `SPI3`)
- **Barometer:** `DPS310` driver on `I2C1` (`0x76`)
- **DataFlash Logging:** 16 MB `W25Q128JV` on `SPI3`
- **Battery Monitor (`BATT_MONITOR = 4`):**
  - Voltage pin `13` (`PC3`), `BATT_VOLT_MULT = 11.0`
  - Current pin `12` (`PC2`), `BATT_AMP_PERVLT = 78.43` *(calibrated for 12.75 mV/A ESC; adjust for your ESC)*
- **PWM Outputs:** `SERVO1–4` → Motors `M1–M4` (`PB0`, `PB1`, `PA3`, `PA2`), `SERVO5` → `J3` (`PC9`)

---

## 5. Status LED Indicators

| Designator | Color | Pin / Net | Meaning |
| :---: | :---: | :--- | :--- |
| `D3` | **Orange** | `+3.3V` | Power good indicator (3.3 V rail active) |
| `D2` | **Blue** | `PB13` (`LED0`) | Firmware status / heartbeat LED 0 |
| `D1` | **Green** | `PB14` (`LED1`) | Firmware status / arming LED 1 |
