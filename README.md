# STM32F405 Flight Controller Development Board

![Project Status](https://img.shields.io/badge/Project%20Status-In%20Development-0969da)
![Version 1](https://img.shields.io/badge/Version%201-Known%20Issues-d1242f)
![Version 2](https://img.shields.io/badge/Version%202-Bench%20Tested-1a7f37)
![Documentation](https://img.shields.io/badge/Documentation-PCB%20Layer%20PDFs-1a7f37)

## Overview

This repository documents the development of a custom STM32F405-based flight controller board. It contains prototype photographs, a 3D board preview, an assembled Version 2 board video, and PDF exports of the four PCB copper layers.

The project is still under active development. The editable KiCad project, manufacturing package, BOM, and placement files are not included in this repository.

## Development Status

| Revision | Status | Notes |
| --- | --- | --- |
| Version 1 | Fabricated and evaluated | Prototype has known DFU, analog OSD, and external memory issues. |
| Version 2 | Fabricated and bench-tested | Entered DFU mode successfully, flashed ArduPilot and Betaflight firmware, and verified ICM and DPS sensor operation; awaiting airframe integration. |

## Version 1 Prototype

![Version 1 bare PCB](mach_khong.jpg)

Version 1 was fabricated successfully, but bring-up identified several hardware issues:

- DFU mode does not operate correctly.
- The analog OSD section does not operate as intended.
- The RAM/external memory interface does not operate correctly.

Version 1 should be treated as an unvalidated engineering prototype.

## Version 2

![Version 2 3D preview](3dview.png)

<video src="1794640275120_2376031310329455138_g777091794958596371.mp4" controls width="360" title="Assembled Version 2 board"></video>

Version 2 includes hardware corrections based on the Version 1 bring-up results. Initial bench bring-up has confirmed the following:

- DFU mode enters and operates reliably.
- Both ArduPilot and Betaflight firmware flash successfully.
- On the sensor side, both the ICM IMU and DPS barometer are detected and operating stably.
- Full system and flight validation are pending mounting the board onto an airframe.

## PCB Layer Documentation

The following PDF exports are available for public review and reference:

- [Front copper layer](STM32_DevBoard-F_Cu.pdf)
- [Ground plane layer](STM32_DevBoard-GND_Cu.pdf)
- [Power plane layer](STM32_DevBoard-PWR_Cu.pdf)
- [Bottom copper layer](STM32_DevBoard-B_Cu.pdf)

These PDFs are static exports. They are not a substitute for the editable PCB design database or a complete manufacturing package.

## Repository Contents

| File | Description |
| --- | --- |
| `mach_khong.jpg` | Photograph of the fabricated Version 1 bare PCBs |
| `3dview.png` | 3D preview of the revised board |
| `1794640275120_2376031310329455138_g777091794958596371.mp4` | Handheld video of the assembled Version 2 board |
| `STM32_DevBoard-F_Cu.pdf` | Front copper layer export |
| `STM32_DevBoard-GND_Cu.pdf` | Ground plane layer export |
| `STM32_DevBoard-PWR_Cu.pdf` | Power plane layer export |
| `STM32_DevBoard-B_Cu.pdf` | Bottom copper layer export |

## Important Notice

This is development hardware and has not yet completed functional or flight validation. Review and verify the design independently before using it in any safety-critical application.
