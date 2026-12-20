# ZhiShao Landslide Monitoring Terminal (`NODE-01`) — Architecture & Postmortem Showcase

[![Platform](https://img.shields.io/badge/NODE--01-ESP32--S3%20N8R8-E7352C?style=flat-square&logo=espressif&logoColor=white)](./docs/NODE01_Hardware_BOM_and_Architecture.md)
[![Test Rig](https://img.shields.io/badge/SANDBOX--01-ESP32--WROOM--32E-0F766E?style=flat-square)](./firmware/sandbox01_rain_controller/SANDBOX01_Rain_Controller.ino)
[![Status](https://img.shields.io/badge/Competition%20Firmware-Private%20Repo-64748B?style=flat-square)](#confidentiality-note)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](./LICENSE)

Public engineering documentation, hardware architecture, real-board troubleshooting postmortems, and standalone rainfall test-rig controller for the **ZhiShao (`智哨防灾`) NODE-01** multi-sensor landslide monitoring node.  
*“智哨防灾”滑坡监测终端 `NODE-01` 的公开架构展示、硬件 BOM、实板故障复盘与独立沙盘降雨控制器代码库。*

> **Confidentiality Note / 竞赛保密说明**  
> Core competition firmware (`ict-2026` ESP-IDF production branch, cloud backend, and ML algorithms) remains in a **private team repository** while active competitions are ongoing. This public showcase shares system design, hardware specifications, quantified engineering postmortems, and the standalone `SANDBOX-01` rainfall simulation rig firmware.

---

## Hardware Topology / 系统硬件拓扑

`NODE-01` (production acquisition node) and `SANDBOX-01` (independent rainfall simulation test rig) are strictly separated at both hardware and firmware levels:

```mermaid
flowchart TB
  subgraph NODE01["NODE-01 Acquisition Node (Production Target)"]
    MCU["ESP32-S3 DevKitC-1 v1.1<br/>(ESP32-S3-WROOM-1 N8R8)"]
    IMU1["ICM-42688-P TOP IMU<br/>(I2C 0x68, WHO_AM_I 0x47)"]
    IMU2["ICM-42688-P TOE IMU<br/>(I2C 0x69, WHO_AM_I 0x47)"]
    ADC["ADS1115 16-bit ADC<br/>(I2C 0x48, AIN0..AIN2)"]
    SOIL["3x DFRobot SEN0193 V1.0<br/>(Capacitive Soil Sensors)"]
    SD["MicroSD Module<br/>(SPI / FATFS + CRC32)"]

    SOIL --> ADC
    IMU1 -- I2C --> MCU
    IMU2 -- I2C --> MCU
    ADC -- I2C --> MCU
    MCU -- SPI --> SD
  end

  subgraph SANDBOX01["SANDBOX-01 Rainfall Test Rig (Independent)"]
    WROOM["ESP32-WROOM-32E"]
    MOSFET["MOSFET Driver<br/>(GPIO25 LEDC PWM 1kHz, 8-bit)"]
    PUMP["12V DC Water Pump"]
    ESTOP["XMS-A8 Red E-Stop Switch"]

    WROOM -- PWM --> MOSFET
    MOSFET --> PUMP
    ESTOP -. Power Cut .-> PUMP
  end
```

---

## Enclosure Preview / 外壳结构预览

<div align="center">
  <img src="./assets/node01_3d_preview.png" alt="NODE-01 Enclosure 3D Preview" width="72%" />
  <br />
  <sub>Full parametric Python/CadQuery source & printable STL/3MF meshes: <a href="https://github.com/lqy-zzz/node01-parametric-enclosure">lqy-zzz/node01-parametric-enclosure</a></sub>
</div>

---

## Quantified Engineering Postmortem Summary / 实板排障摘要

Every issue is recorded strictly with explicit status labels (`Confirmed`, `Fixed`, `Mitigated`, `Blocked / Pending Verification`) — single-module PASS is never conflated with integrated system PASS.

| Area | Observed Metric / Symptom | Mitigation / Engineering Decision | Status |
| :--- | :--- | :--- | :--- |
| **FreeRTOS Pipeline Throughput** | Capture **~201 rec/s** vs MicroSD append **~155–157 rec/s** | Bounded I2C waits, explicit ADC error-state preservation, queue high-water/overflow monitoring, segmented SD readback | Mitigated; monitored per run |
| **MicroSD Tail Latency** | **913.86 ms** max append latency in a 300 s dry test (**61,629 records**, **CRC32 PASS**, **0** I2C/sensor/queue/SD errors) | Enforced clear boundary between device verification (`CAPTURE_CSV_VERIFIED`) and independent host file validation (`HOST_FILES_NOT_VERIFIED`) | Observed & tracked |
| **I2C Shared Bus & Dual IMU** | Single-module PASS, but integration showed `TOE IMU` drops/long-tail latency | I2C mutex protection, sampling cadence & queue tuning | Improved; final version regression required |
| **Concurrency (`B01`) & `AIN2` ADC Fault** | Concurrent under-reporting race (`B01`) & `AIN2` transient ADC jumps | Fixed `B01` race (compile + deterministic test pass); replaced the faulty `ADS1115` module, resolving `AIN2` jumps (confirmed `ADS1115` hardware fault; channel vs IC sub-cause not isolated) | Resolved (HW Replaced) |

---

## Repository Contents / 文档与代码索引

- **[docs/NODE01_Hardware_BOM_and_Architecture.md](./docs/NODE01_Hardware_BOM_and_Architecture.md)** — Full hardware BOM, I2C address map, `NODE-01` vs `SANDBOX-01` separation rules.
- **[docs/Engineering_Troubleshooting_Postmortem.md](./docs/Engineering_Troubleshooting_Postmortem.md)** — Detailed chronological engineering fault & root-cause postmortem log.
- **[docs/Arduino_Bringup_Verification_Log.md](./docs/Arduino_Bringup_Verification_Log.md)** — Early Arduino bring-up and single-module verification archive.
- **[firmware/sandbox01_rain_controller/SANDBOX01_Rain_Controller.ino](./firmware/sandbox01_rain_controller/SANDBOX01_Rain_Controller.ino)** — Standalone 120 s finite-state rainfall controller (`IDLE → BASELINE 30s → SPRAYING 30s → POST_RAIN 60s`) with serial commands (`0/1/2/3`, `S`, `X`, `P`) and LEDC PWM pump control.
- Related public repos:
  - [esp32-embedded-verification-labs](https://github.com/lqy-zzz/esp32-embedded-verification-labs) — 12 standalone bring-up verification labs
  - [esp32-freertos-idf-labs](https://github.com/lqy-zzz/esp32-freertos-idf-labs) — ESP-IDF v5.5.3 / FreeRTOS & C++ HAL progression
  - [node01-parametric-enclosure](https://github.com/lqy-zzz/node01-parametric-enclosure) — CadQuery parametric 3D enclosure generator

---

## License

Documentation and standalone `SANDBOX-01` rig firmware are released under the [MIT License](./LICENSE).