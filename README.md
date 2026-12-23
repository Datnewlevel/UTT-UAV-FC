<div align="center">

<a href="https://youtube.com/shorts/zezA9BisyL8" target="_blank">
  <img src="assets/hero_banner.png" alt="UTT F405 V2 — STM32F405 Flight Controller" width="100%" />
</a>

<br/><br/>

[![Watch Flight Test](https://img.shields.io/badge/▶_WATCH_FLIGHT_TEST-YouTube_Shorts-FF0033?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/shorts/zezA9BisyL8)
[![UAV UTT Club](https://img.shields.io/badge/UAV_UTT_CLUB-Website-FF5E00?style=for-the-badge&logo=cloudflare&logoColor=white)](https://uavutt.utt-uav-club.workers.dev/)
[![Betaflight](https://img.shields.io/badge/Betaflight-UTTF405-1E293B?style=for-the-badge)](docs/firmware-setup.md)
[![ArduPilot](https://img.shields.io/badge/ArduPilot-UTTF405-1E293B?style=for-the-badge)](docs/firmware-setup.md)

<p>
  <a href="#flight-test"><b>Flight Test</b></a> &nbsp;·&nbsp;
  <a href="#pinout"><b>Pinout</b></a> &nbsp;·&nbsp;
  <a href="#technical-specifications"><b>Specifications</b></a> &nbsp;·&nbsp;
  <a href="#ports--uarts"><b>Ports &amp; UARTs</b></a> &nbsp;·&nbsp;
  <a href="docs/wiring-guide.md"><b>Wiring Guide</b></a> &nbsp;·&nbsp;
  <a href="docs/firmware-setup.md"><b>Firmware</b></a> &nbsp;·&nbsp;
  <a href="print-card/"><b>Print Card</b></a>
</p>

</div>

---

## Flight Test

<div align="center">
  <a href="https://youtube.com/shorts/zezA9BisyL8" target="_blank">
    <img src="assets/youtube_flight_card.png" alt="Watch UTT F405 V2 Flight Test on YouTube Shorts" width="100%" />
  </a>
</div>

<br/>

<div align="center">
<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://youtube.com/shorts/zezA9BisyL8" target="_blank">
        <img src="test_fc_fly.gif" alt="UTT F405 V2 Outdoor Flight & Live OSD" height="270" />
      </a><br/>
      <b>Outdoor Flight &amp; OSD</b><br/>
      <a href="https://youtube.com/shorts/zezA9BisyL8"><b>▶ YouTube Shorts</b></a> · <a href="test_fc_fly.mp4">MP4</a>
    </td>
    <td align="center" width="33%">
      <a href="config.mp4">
        <img src="config.gif" alt="Bench & Betaflight Config" height="270" />
      </a><br/>
      <b>Bench &amp; Betaflight</b><br/>
      <a href="config.mp4">▶ 720p MP4</a>
    </td>
    <td align="center" width="33%">
      <a href="1794640275120_2376031310329455138_g777091794958596371.mp4">
        <img src="ver2_board.gif" alt="Assembled V2 Hardware" height="270" />
      </a><br/>
      <b>Assembled V2 Board</b><br/>
      <a href="1794640275120_2376031310329455138_g777091794958596371.mp4">▶ MP4</a>
    </td>
  </tr>
</table>
</div>

---

## Pinout

<div align="center">
  <img src="pinout_utt_f405_v2.png" alt="UTT F405 V2 Pinout Diagram" width="100%" />
</div>

> [!TIP]
> **`↑ FRONT` = ESC (`J2`) edge** · Full wiring & analog camera setup in **[docs/wiring-guide.md](docs/wiring-guide.md)**.

---

## Technical Specifications

<table>
  <tr>
    <td valign="top" width="50%">

### Core & Sensors
| Item | Spec |
| :--- | :--- |
| **MCU** | `STM32F405RGT6` · 168 MHz · 1 MB Flash |
| **IMU** | `ICM-42688-P` (SPI1 · dedicated 3.3V LDO) |
| **Barometer** | `DPS368` (I2C1 `0x76`) |
| **Blackbox** | `W25Q128` · 16 MB Flash (SPI3) |
| **OSD** | `AT7456E` Analog OSD + Digital HD MSP |

</td>
    <td valign="top" width="50%">

### Power Supply
| Rail | Spec |
| :--- | :--- |
| **Battery In** | **3S – 6S LiPo** · TVS 28V + Rev-Polarity |
| **5V BEC** | **5V / 2A** (`TPS62933`) — Peripherals |
| **10V BEC** | **10V / 2A** (`TPS62933`) — HD VTX (`J11`) |
| **3.3V LDO** | Dual `LP5912-3.3` (MCU + Clean IMU) |
| **USB** | USB-C (`USBLC6` ESD · `VBUS` detect) |

</td>
  </tr>
</table>

### Interfaces & Mechanical
| UARTs | PWM | Extra I/O | Size & Mount | Firmware |
| :---: | :---: | :---: | :---: | :---: |
| **5 × UART**<br/>(`1 / 3 / 4 / 5 / 6`) | **4 × Motor**<br/>`+ 1 × Servo` | `I2C1` · `VBAT` (11:1)<br/>`CUR` · `CC` · `BZ` · `SWD` | `37.5 × 37.5 mm`<br/>**`30.5 × 30.5 mm`** | **Betaflight**<br/>**ArduPilot** |

> [!CAUTION]
> **VTX `J11` outputs `10V`.** Never connect a 5V-only analog VTX (e.g., SpeedyBee TX800) to `10V` — use a **`5V`** pad instead.

---

## Ports & UARTs

<table>
  <tr>
    <td valign="top" width="48%">

### Top Connectors (`JST-GH 1.25mm`)
| Port | Ref | Pin Order |
| :--- | :---: | :--- |
| **ESC** | `J2` | `M4 · M3 · M2 · M1 · RX5 · CUR · GND · VBAT` |
| **GPS** | `J12` | `5V · GND · SCL · SDA · RX4 · TX4` |
| **SERVO** | `J3` | `5V · GND · SERVO1` |
| **VTX** | `J11` | `10V · GND · TX3 · RX3 · GND · SBUS` |
| **RX** | `J10` | `TX1 · RX1 · GND · 5V` |

</td>
    <td valign="top" width="52%">

### Serial Mapping
| UART | Port | Betaflight | ArduPilot | Default |
| :--- | :--- | :---: | :---: | :--- |
| `USB` | `J4` | `VCP` | `SERIAL0` | Config / MAVLink |
| `USART1` | `J10` | `UART1` | `SERIAL1` | ELRS / CRSF |
| `USART3` | `J11` | `UART3` | `SERIAL2` | HD VTX / Tramp |
| `UART4` | `J12` | `UART4` | `SERIAL3` | GPS |
| `UART5` | `J2` | `UART5` | `SERIAL4` | ESC Telemetry |
| `USART6` | `J11` | `UART6` | `SERIAL5` | Inverted SBUS |

</td>
  </tr>
</table>

- **Bottom Analog Cam & OSD Pads** *(front edge, beside ESC)*: `5V` · `G` · `VOUT` *(→ VTX)* · `VIN` *(← Cam)* · `CC` (`PA4`)
- **Bottom Extras**: Full backup pads for all 5 ports · Buzzer (`5V` · `BZ`) · SWD (`DIO` · `CLK` · `RST` · `3.3V`)
- **Quick Setup**: Hold **`BOOT`** + USB-C for DFU · IMU align `CW0_DEG` (Betaflight) / `ROTATION_ROLL_180` (ArduPilot) · [Wiring Guide](docs/wiring-guide.md) · [Firmware Setup](docs/firmware-setup.md)

<details>
<summary><b>STM32F405 Full Pin & Timer Map</b></summary>

| Group | Pin Assignment |
| :--- | :--- |
| **Motors / Servo** | `M1: PB0` · `M2: PB1` · `M3: PA3` · `M4: PA2` · `SERVO1: PC9` |
| **SPI1 (IMU)** | `SCK: PA5` · `MISO: PA6` · `MOSI: PA7` · `CS: PC4` · `EXTI: PC5` |
| **SPI3 (Flash + OSD)** | `SCK: PC10` · `MISO: PC11` · `MOSI: PC12` · `FLASH_CS: PB5` · `OSD_CS: PB3` |
| **I2C1 & ADC** | `SCL: PB8` · `SDA: PB7` · `VBAT: PC3` (`11:1`) · `CUR: PC2` |
| **Misc** | `CAM_CC: PA4` · `BUZZER: PB12` · `LED0: PB13` · `LED1: PB14` · `VBUS: PA9` |

</details>

---

## Hardware & Downloads

<div align="center">
<table>
  <tr>
    <td align="center" width="44%">
      <img src="3dview.png" alt="UTT F405 V2 3D Preview" height="230" /><br/>
      <b>V2 3D CAD Preview</b><br/>
      <sub>Flight Tested · Fixed DFU &amp; SPI3 OSD Buffer</sub>
    </td>
    <td align="center" width="56%">
      <a href="print-card/">
        <img src="print-card/Thiep_UTT_F405_V2_CamDen_90x55mm.png" alt="UTT F405 V2 Official Print Card" height="230" />
      </a><br/>
      <b>Official Print Card (90 × 55 mm · 600 DPI)</b><br/>
      <a href="print-card/"><b>Download Card &amp; QR Files →</b></a>
    </td>
  </tr>
</table>
</div>

- **PCB Copper Layers (PDF):** [Front (`F.Cu`)](STM32_DevBoard-F_Cu.pdf) · [Ground (`GND`)](STM32_DevBoard-GND_Cu.pdf) · [Power (`PWR`)](STM32_DevBoard-PWR_Cu.pdf) · [Bottom (`B.Cu`)](STM32_DevBoard-B_Cu.pdf)

<details>
<summary><b>Version 1 Prototype Archive</b></summary>

Early bring-up board *(DFU, analog OSD SPI level-shift, and flash bus issues resolved in V2)*.

![Version 1 bare PCB](mach_khong.jpg)

</details>

---

<div align="center">
  <sub><b>UAV UTT Club</b> · Designed by <b>Dat UAV</b> · <a href="https://uavutt.utt-uav-club.workers.dev/">uavutt.utt-uav-club.workers.dev</a> · Always verify power polarity &amp; 10V/5V rails before plugging in a LiPo.</sub>
</div>
