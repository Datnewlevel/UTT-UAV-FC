# Wiring Guide — UTT F405 V2

This guide covers standard peripheral connections for the **UTT F405 V2** flight controller across both top-side **JST-GH 1.25 mm connectors** and bottom-side **solder pads**.

![UTT F405 V2 Top Pinout](../pinout_utt_f405_v2.png)

> [!CAUTION]
> **Power Rail Safety — Check Voltage Before Connecting:**
> - **`10V` BEC (`J11` VTX connector Pin 1 & bottom `10V` pad):** Regulated **10 V / 2 A** output intended for **Digital HD VTX** (DJI O3, Vista, Walksnail) or high-voltage analog VTXs rated ≥ 10 V. **Do NOT connect 5 V-only VTXs (e.g. SpeedyBee TX800, 3.7–5 V) or 5 V cameras to `10V` — this will permanently damage the device.**
> - **`5V` BEC (2 A total shared rail):** Powers `GPS`, `RX`, `SERVO`, `Analog Cam`, `Buzzer+`, and onboard `3.3V` LDOs. Ensure total 5 V load stays within 2 A.
> - **Input Voltage (`BAT+`):** Supports **3S–6S LiPo** (protected by 28 V TVS diode `SMAJ28A` and P-MOSFET reverse-polarity protection).

---

## 1. 4-in-1 ESC (`J2` — JST-GH 8-Pin)

Located on the **top (FRONT) edge** of the FC. Parallel solder pads are available directly beneath on the bottom side (`BAT`, `G`, `CUR`, `R5`, `M1`, `M2`, `M3`, `M4`).

| Pin (Left → Right) | FC Label | MCU / Net | Connect to 4-in-1 ESC |
| :---: | :---: | :--- | :--- |
| 8 | `M4` | `PA2` (TIM2_CH3) | Motor 4 signal |
| 7 | `M3` | `PA3` (TIM2_CH4) | Motor 3 signal |
| 6 | `M2` | `PB1` (TIM3_CH4) | Motor 2 signal |
| 5 | `M1` | `PB0` (TIM3_CH3) | Motor 1 signal |
| 4 | `RX5` | `PD2` (`UART5_RX`) | ESC Telemetry `TX` / `TLM` |
| 3 | `CUR` | `PC2` (`ADC1_IN12`) | ESC Current sensor output (`Curr`) |
| 2 | `GND` | `GND` | ESC Ground |
| 1 | `VBAT` | `+BATT` | Main LiPo battery positive (3S–6S) |

> [!TIP]
> Always verify the wire sequence of your 4-in-1 ESC harness before plugging into `J2` — different ESC brands frequently swap `VBAT`, `GND`, `CUR`, and `M1–M4` pin positions.

---

## 2. GPS + External Compass (`J12` — JST-GH 6-Pin)

Located on the **left edge** of the FC. Parallel bottom pads: `5V`, `G`, `SC1`, `SD1`, `R4`, `T4`.

| Pin (Top → Bottom) | FC Label | MCU / Net | Connect to GPS Module |
| :---: | :---: | :--- | :--- |
| 1 | `5V` | `+5V` | `5V` / `VCC` |
| 2 | `GND` | `GND` | `GND` |
| 3 | `SCL` | `PB8` (`I2C1_SCL`) | `SCL` (Compass) |
| 4 | `SDA` | `PB7` (`I2C1_SDA`) | `SDA` (Compass) |
| 5 | `RX4` | `PA1` (`UART4_RX`) | **`TX`** (crossover) |
| 6 | `TX4` | `PA0` (`UART4_TX`) | **`RX`** (crossover) |

> [!NOTE]
> `I2C1` has onboard **4.7 kΩ pull-up resistors** (`R31`, `R32`) and is shared with the onboard `DPS368` barometer (`0x76`).

---

## 3. RC Receiver — ELRS / CRSF (`J10` — JST-GH 4-Pin)

Located on the **lower-right edge** below USB-C. Parallel bottom pads: `5V`, `G`, `R1`, `T1`.

| Pin (Top → Bottom) | FC Label | MCU / Net | Connect to Receiver |
| :---: | :---: | :--- | :--- |
| 4 | `TX1` | `PB6` (`USART1_TX`) | **`RX`** (crossover) |
| 3 | `RX1` | `PA10` (`USART1_RX`) | **`TX`** (crossover) |
| 2 | `GND` | `GND` | `GND` |
| 1 | `5V` | `+5V` | `5V` |

### SBUS Receiver Option
The board includes a dedicated hardware inverter (`U2` `SN74LVC1G14DRL`) feeding **`USART6_RX` (`PC7`)**. Connect an inverted SBUS signal to:
- `J11` Pin 6 (`SBUS`), or
- Bottom solder pad `SBUS` (with `5V` and `GND` from any 5 V / GND pad).

---

## 4. Servo Output (`J3` — JST-GH 3-Pin)

Located on the **bottom-left edge**. Parallel bottom pads: `5V`, `G`, `PWM`.

| Pin (Left → Right) | FC Label | MCU / Net | Connect to Servo |
| :---: | :---: | :--- | :--- |
| 1 | `5V` | `+5V` | Servo `5V` (light-load micro servo only) |
| 2 | `GND` | `GND` | Servo `GND` |
| 3 | `SERVO1` | `PC9` (TIM8_CH4) | Servo `PWM` / Signal |

---

## 5. Digital HD VTX (`J11` — JST-GH 6-Pin)

Designed for **DJI O3 / Vista / Walksnail / HDZero** 6-pin digital VTX harnesses. Located on the **bottom-right edge** with parallel bottom pads (`10V`, `G`, `T3`, `R3`, `G`, `SBUS`).

| Pin (Left → Right) | FC Label | MCU / Net | Connect to HD VTX / Air Unit |
| :---: | :---: | :--- | :--- |
| 1 | `10V` | `+10V` (2 A BEC) | `VCC` / Power In (7.4–26.4 V) |
| 2 | `GND` | `GND` | `GND` |
| 3 | `TX3` | `PB10` (`USART3_TX`) | **`RX`** (MSP DisplayPort) |
| 4 | `RX3` | `PB11` (`USART3_RX`) | **`TX`** (MSP DisplayPort) |
| 5 | `GND` | `GND` | `GND` (SBUS Ground) |
| 6 | `SBUS` | `PC7` (via `U2` inverter) | `SBUS` (DJI Controller, optional) |

---

## 6. Analog FPV Camera & Analog VTX (Bottom Solder Pads)

Analog FPV video passes through the onboard **`AT7456E`** OSD chip (`U10`). On the **bottom side of the PCB**, right beside the ESC solder pads (front edge), there is a 5-pad row labeled: **`5V` — `G` — `VOUT` — `VIN` — `CC`**.

### Analog Camera Connections
| Bottom Pad | Signal | Connect to Analog Camera |
| :---: | :--- | :--- |
| `5V` | `+5V` | Camera `5V` / Power In |
| `G` | `GND` | Camera `GND` |
| `VIN` | `OSD_VIDEO_IN` (AT7456E Pin 22) | Camera `VIDEO` Out |
| `CC` | `DAC_CAM_CC` (`PA4` via 1 kΩ / 100 kΩ) | Camera Control (`OSD` / `CC`, optional) |

### Analog VTX Connections
| Analog VTX Pin | Connect to FC Bottom Pad | Notes |
| :--- | :--- | :--- |
| `VIDEO IN` | **`VOUT`** (`OSD_VIDEO_OUT`, AT7456E Pin 26) | Carries camera video + OSD overlay |
| `GND` | **`G`** (next to `VOUT` or VTX row) | Keep video ground close to `VOUT` |
| `POWER IN` | **`10V`** *(if VTX accepts 7–26 V)* **OR** **`5V`** *(if VTX is 3.7–5 V only!)* | **Double-check VTX voltage rating!** |
| `SmartAudio` / `IRC Tramp` | **`T3`** (`USART3_TX`) | Optional VTX table control via OSD |

---

## 7. External Buzzer & SWD Debug (Bottom Pads)

- **Active 5 V Buzzer (Bottom pads near Servo):**
  - `5V` (`TP2`) → Buzzer `+`
  - `BZ` (`TP1`, NMOS low-side driver via `PB12`) → Buzzer `-`
- **SWD Programming / Debug (Bottom test pads):**
  - `DIO` (`PA13`), `CLK` (`PA14`), `RST` (`NRST`), `3.3V`, `GND`
