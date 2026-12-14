# UTT F405 V2 — Flight Controller

![Status](https://img.shields.io/badge/Version%202-Flight%20Tested-1a7f37)
![MCU](https://img.shields.io/badge/MCU-STM32F405-2a6799)
![IMU](https://img.shields.io/badge/IMU-ICM--42688--P-2a6799)
![OSD](https://img.shields.io/badge/OSD-AT7456E%20%2B%20HD-2a6799)
![Firmware](https://img.shields.io/badge/Betaflight%20%7C%20ArduPilot-0969da)

> **UAV UTT Club (Dat UAV)** · Custom `30.5 × 30.5 mm` STM32F405 Flight Controller
>
> [Pinout](#pinout) · [Flight Test](#flight-test) · [Specifications](#technical-specifications) · [Ports & UARTs](#ports--uarts) · [Wiring Guide](docs/wiring-guide.md) · [Firmware](docs/firmware-setup.md) · [PCB PDFs](#pcb-layers)

---

## Pinout

![UTT F405 V2 Pinout](pinout_utt_f405_v2.png)

> [!TIP]
> **`↑ FRONT` = ESC (`J2`) edge** · Full connector & analog wiring in [docs/wiring-guide.md](docs/wiring-guide.md).

---

## Flight Test

*Click any preview to open the full 720p MP4 video.*

| Outdoor Flight & Live OSD | Bench & Betaflight Config | Assembled V2 Board |
| :---: | :---: | :---: |
| [![Flight Test](test_fc_fly.gif)](test_fc_fly.mp4) | [![Betaflight Config](config.gif)](config.mp4) | [![V2 Hardware](ver2_board.gif)](1794640275120_2376031310329455138_g777091794958596371.mp4) |
| [`test_fc_fly.mp4`](test_fc_fly.mp4) | [`config.mp4`](config.mp4) | [`ver2_board.mp4`](1794640275120_2376031310329455138_g777091794958596371.mp4) |

---

## Technical Specifications

### Core & Sensors
| Item | Spec |
| :--- | :--- |
| **MCU** | `STM32F405RGT6` · 168 MHz · 1 MB Flash · 192 KB RAM |
| **IMU** | `ICM-42688-P` (SPI1 · dedicated low-noise 3.3V LDO) |
| **Barometer** | `DPS368` (I2C1 `0x76`) |
| **Blackbox** | `W25Q128` · 16 MB Flash (SPI3) |
| **OSD** | `AT7456E` Analog OSD (SPI3) + Digital HD MSP |

### Power Supply
| Rail | Spec |
| :--- | :--- |
| **Battery In** | **3S – 6S LiPo** · TVS 28V (`SMAJ28A`) + Reverse-Polarity Protection |
| **5V BEC** | **5V / 2A** (`TPS62933`) — GPS, RX, Servo, Analog Cam, Buzzer |
| **10V BEC** | **10V / 2A** (`TPS62933`) — Digital HD VTX (`J11`) |
| **3.3V LDO** | Dual `LP5912-3.3` (General 3.3V + Clean IMU 3.3V) |

> [!CAUTION]
> **VTX `J11` outputs `10V`.** Never connect a 5V-only analog VTX (e.g., SpeedyBee TX800) to `10V` — use a **`5V`** pad instead.

### Interfaces & Mechanical
| Item | Spec |
| :--- | :--- |
| **UARTs** | 5 × UART (`UART1 / 3 / 4 / 5 RX / 6 SBUS`) + USB-C |
| **PWM** | 4 × Motor (`M1–M4`) + 1 × Servo (`SERVO1`) |
| **Other I/O** | `I2C1` · `VBAT` (11:1) · `CUR` · `CC` (`PA4`) · Buzzer · SWD · `BOOT` |
| **Dimensions** | `37.5 × 37.5 mm` (`40.1 mm` w/ USB-C) · 4-Layer PCB |
| **Mounting** | **`30.5 × 30.5 mm`** (M4 / M3 silicone grommets) |
| **Firmware** | **Betaflight** (`UTTF405`) · **ArduPilot** (`UTTF405`) |

---

## Ports & UARTs

### Top Connectors (`JST-GH 1.25 mm`)
| Port | Ref | Pin Order |
| :--- | :---: | :--- |
| **ESC** | `J2` (8P) | `M4` · `M3` · `M2` · `M1` · `RX5` · `CUR` · `GND` · `VBAT` |
| **GPS** | `J12` (6P) | `5V` · `GND` · `SCL` · `SDA` · `RX4` · `TX4` |
| **SERVO** | `J3` (3P) | `5V` · `GND` · `SERVO1` |
| **VTX (HD)** | `J11` (6P) | `10V` · `GND` · `TX3` · `RX3` · `GND` · `SBUS` |
| **RX** | `J10` (4P) | `TX1` · `RX1` · `GND` · `5V` |

### Bottom Solder Pads
- **Analog Cam & OSD** *(front edge, next to ESC)*: `5V` · `G` · `VOUT` *(to VTX)* · `VIN` *(from Cam)* · `CC` *(PA4)*
- **Backup Pads**: Full solder pads for ESC, GPS, RX, VTX, Servo
- **Buzzer & SWD**: `5V` · `BZ` (`PB12`) | `DIO` · `CLK` · `RST` · `3.3V`

### Serial Mapping
| UART | Connector | Betaflight | ArduPilot | Default Use |
| :--- | :--- | :--- | :--- | :--- |
| `USB` | `J4` USB-C | `USB VCP` | `SERIAL0` | Configurator / MAVLink |
| `USART1` | `J10` RX | `UART1` | `SERIAL1` | ELRS / CRSF Receiver |
| `USART3` | `J11` VTX | `UART3` | `SERIAL2` | HD VTX (MSP) / Tramp / SmartAudio |
| `UART4` | `J12` GPS | `UART4` | `SERIAL3` | GPS |
| `UART5` | `J2` ESC | `UART5` | `SERIAL4` | ESC Telemetry (`RX` only) |
| `USART6` | `J11` SBUS | `UART6` | `SERIAL5` | Inverted SBUS (`RX` only) |

<details>
<summary><b>STM32F405 Full Pin & Timer Map</b></summary>

| Group | Pin Assignment |
| :--- | :--- |
| **Motors / Servo** | `M1: PB0` · `M2: PB1` · `M3: PA3` · `M4: PA2` · `SERVO1: PC9` |
| **SPI1 (IMU)** | `SCK: PA5` · `MISO: PA6` · `MOSI: PA7` · `CS: PC4` · `EXTI: PC5` |
| **SPI3 (Flash + OSD)** | `SCK: PC10` · `MISO: PC11` · `MOSI: PC12` · `FLASH_CS: PB5` · `OSD_CS: PB3` |
| **I2C1** | `SCL: PB8` · `SDA: PB7` |
| **ADC** | `VBAT: PC3` (scale `110` / `11.0`) · `CUR: PC2` |
| **Misc** | `CAM_CC: PA4` · `BUZZER: PB12` · `LED0: PB13` · `LED1: PB14` · `VBUS: PA9` |

</details>

---

## Quick Setup

- **DFU Mode:** Hold `BOOT` while plugging in USB-C.
- **IMU Alignment:** Betaflight `CW0_DEG` · ArduPilot `ROTATION_ROLL_180`.
- **Full Guides:** [Wiring Guide](docs/wiring-guide.md) · [Firmware Setup](docs/firmware-setup.md)

---

## Hardware & PCB Layers

| Rev | Status | Highlights |
| :---: | :--- | :--- |
| **V2** | **Flight Tested** | Fixed DFU & `SPI3` OSD buffer (`U3`), verified IMU, Baro, live Analog OSD & outdoor flight. |
| **V1** | Prototype | Initial bring-up board *(known DFU / OSD / Flash issues resolved in V2)*. |

![Version 2 3D Preview](3dview.png)

<details>
<summary><b>Version 1 Bare PCB Photo</b></summary>

![Version 1 bare PCB](mach_khong.jpg)

</details>

### PCB Layers
[Front (`F.Cu`)](STM32_DevBoard-F_Cu.pdf) · [Ground (`GND`)](STM32_DevBoard-GND_Cu.pdf) · [Power (`PWR`)](STM32_DevBoard-PWR_Cu.pdf) · [Bottom (`B.Cu`)](STM32_DevBoard-B_Cu.pdf)

> *Note: Custom development hardware — verify power polarity and `10V`/`5V` rails before plugging in a LiPo.*
