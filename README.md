# OpenMount Medium Format (OM)

> **The World's First Fully Open-Source, Maker-Friendly Medium Format Camera Lens Mount Standard.**

[![License: CERN OHL v2](https://img.shields.io/badge/License-CERN_OHL_v2_S-blue.svg)](https://ohwr.org/cernohl)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status: Experimental](https://img.shields.io/badge/Status-Active_Development-orange.svg)]()

---

## 🚀 Overview

**OpenMount-X Medium Format (OM-X MF)** is an open-source, high-performance digital camera lens mount scaled specifically for **Medium Format (approx. 44x33mm and larger)** sensors. Designed from the ground up for makers, DIY camera builders, high-resolution optical experimenters, and custom cinema rig designers. 

Commercial medium format mounts (like Hasselblad XCD, Fujifilm GFX, or Leica S) are strictly proprietary and heavily patented. OM-X MF breaks this barrier by offering a fully documented, robust, and scalable mount specification that anyone can manufacture, hack, and integrate into open-source digital cinema or ultra-high-resolution photography projects.

---

## 📐 Core Mechanical Specifications (Medium Format Edition)

To accommodate larger sensor diagonals (such as 44x33mm up to 54x40mm sensors like Sony IMX461 or similar large-format CMOS chips) without mechanical vignetting or light cut-off, the inner diameter and flange distance have been re-engineered:

| Specification | Value | Design Rationale |
| :--- | :--- | :--- |
| **Inner Diameter** | **74.0 mm** | Substantially enlarged (compared to standard 54mm full-frame mounts) to completely eliminate mechanical and optical vignetting for medium format image circles (>55mm diameter). |
| **Flange Focal Distance (FFD)** | **24.0 mm** | Optimized for medium format lenses while maintaining a short enough register to allow mechanical adapters for vintage medium format systems (e.g., Hasselblad V, Mamiya 645, Pentax 645). |
| **Locking Mechanism** | **4-Tab Heavy-Duty Bayonet** | Engineered with broader, thicker contact tabs to support heavy medium-format prime lenses and large cinema glass securely. |
| **Release Mechanism** | **Body-side Push Button** | Keeps the lens-side mechanical assembly clean, robust, and easy to machine via CNC aluminum. |

---

## ⚡ Electronic Interface

OM-X MF utilizes a standardized, low-cost micro-controller architecture (compatible with RP2040, ESP32, and Arduino) rather than closed proprietary communication buses.

* **Pin Count**: **12-Pin Spring-Loaded Pogo Contact Layout** (Expanded for medium format dual-processor or high-torque multi-motor lenses)
  * `GND` / `VCC_SYS` (Main power supply for logic and low-power control)
  * `VCC_PWR` (High-current power line for heavy medium format focus/aperture actuators)
  * `SDA` / `SCL` (Standard **I2C Protocol** for metadata, lens ID, and high-speed telemetry)
  * `CAN_H` / `CAN_L` (CAN Bus interface for robust, multi-drop high-bandwidth communication with complex motorized zoom/focus groups)
  * `PWM1` / `PWM2` / `DIR` (Direct stepper/VCM motor control lines for open-source autofocus modules)
  * `RESERVED` (Future expansion for active cooling or smart sensor integration)

---

## 📂 Repository Structure

```text
OpenMount-X-MF/
├── mechanical/       # CAD files (.STEP, .STL) for CNC machining and 3D printing
├── electronics/      # KiCad schematics, PCB layouts, and 12-pin pinout definitions
├── firmware/         # C++/Arduino micro-controller firmware templates (I2C/CAN bus)
└── docs/             # Technical drawings, optical clearance charts, and tolerances
```

---

## 🛠️ Getting Started & Manufacturing

1. **Mechanical Prototyping**: Head over to the `mechanical/` folder. Use the `.STEP` files for precision CNC anodized aluminum machining or print initial fit-tests using the `.STL` files.
2. **Electronics**: Use the KiCad project files in `electronics/` to order custom 12-pin pogo-pin interface PCBs from manufacturers like JLCPCB or PCBWay.
3. **Firmware**: Flash the base communication template in `firmware/` onto an RP2040-Zero or ESP32-S3 board embedded in your custom medium format lens prototype.

---

## 🤝 Contributing

We want to build a community-driven medium format and high-resolution camera ecosystem! Whether you are an optical designer, hardware hacker, or cinema engineer, contributions are welcome.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/MediumFormatUpgrade`)
3. Commit your Changes (`git commit -m 'Add custom medium format bayonet tolerance'`)
4. Push to the Branch (`git origin feature/MediumFormatUpgrade`)
5. Open a Pull Request

---

## Licensing

* **Hardware Designs:** Licensed under the [CERN Open Hardware Licence v2 - Strongly Reciprocal](https://ohwr.org/).
* **Firmware & Software:** Licensed under the [MIT License](https://opensource.org/licenses/MIT).
