# OPTIMUS — Modular Custom Laptop Engineering Project

**A modular laptop platform combining custom mechanical engineering, custom electronics, and pre-built Lenovo hardware.**

## 1. Project Overview

I am developing OPTIMUS, a modular custom laptop engineering project inspired by the Lenovo Legion 5 15ACH6H.

The project focuses on building a complete laptop by combining pre-built Lenovo hardware with my own mechanical CAD designs, custom PCBs, electronic adapters, and input-device designs.

My goal is to create a modular architecture in which different laptop subsystems can be designed, integrated, maintained, and upgraded independently wherever hardware compatibility allows.

Rather than redesigning every component from scratch, I use existing laptop hardware where practical and concentrate my engineering work on the custom chassis, mounting system, electronics, connectivity, and integration.

## 2. Modular Architecture

OPTIMUS is being developed around separate functional modules.

### Mechanical Module
- Custom laptop chassis.
- Bottom cover and ventilation system.
- Internal board mounting structures.
- Display bezels and mechanical supports.
- Component mounting and enclosure integration.

### Computing Module
- Pre-built Lenovo Legion 5 15ACH6H motherboard.
- Motherboard-integrated CPU and GPU.
- RAM and NVMe storage.
- Cooling assembly.

### Display Module
- Display panel.
- eDP display connection.
- Custom mechanical display enclosure and bezels.

### Input Module
- Custom keyboard PCB.
- Glidepad / trackpad PCB.
- Fingerprint reader PCB.

### Connectivity and Expansion Module
- Type-C to NVMe adapter.
- USB-C to SD card adapter.
- M.2 NVMe to OCuLink adapter.
- Internal and external connectivity integration.

### Power and Thermal Module
- Existing compatible laptop power hardware.
- Cooling fans and heatsink assembly.
- Internal power and thermal integration.

**Modularity is an architectural design goal. Actual interchangeability and upgradeability will be verified during integration and testing.**

## 3. Project Goals

- Develop a custom modular laptop chassis.
- Design mechanical components using FreeCAD.
- Develop custom electronic boards using KiCad.
- Create independent expansion and connectivity adapters.
- Integrate pre-built Lenovo laptop hardware.
- Design and integrate custom input-device electronics.
- Maintain organized CAD, PCB, and manufacturing files.
- Validate mechanical fitment and electrical compatibility.
- Document the complete engineering and development process.

## 4. Mechanical CAD Design

The mechanical design is developed using FreeCAD.

The CAD directory contains STEP exports for the main assembly and individual mechanical components.

### Main Assembly

- `cad/assmebly/Assembled.step` — complete assembly STEP export.
- `cad/parts/` — individual mechanical component STEP files.
- `cad/images/` — project CAD images.

### Individual CAD Components

| Component | CAD file |
|---|---|
| Middle Chassis | `mid chaissis.step` |
| Bottom Plate | `bottom plate.step` |
| Bottom Vent | `bottom vent.step` |
| Adapter Casing | `adaper casing.step` |
| Board Mount | `board mount.step` |
| Display Bezels | `brezels.step` |
| Keyboard Dummy | `keyboard dummy.step` |
| Logo | `logo.step` |
| Display Dummy | `dumy display.step` |

### CAD File Formats

The project currently includes:
- STEP (`.step`) — exported 3D geometry.
- FreeCAD (`.FCStd`) — editable native source documents to be prepared.
- STL (`.stl`) — manufacturing exports to be prepared where required.

The STEP files document the current geometry. Original parametric feature history is not necessarily preserved in these exports.

## 5. Custom Electronics and PCB Engineering

Custom electronics are an important part of OPTIMUS.

I use KiCad to develop circuit schematics and PCB layouts. The repository contains KiCad project files, PCB source files, schematics, Gerber manufacturing archives, and available 3D board models.

### 5.1 Type-C to NVMe Adapter

**Purpose:** Develop a custom adapter for connecting NVMe storage through a USB Type-C interface, subject to the required protocol and hardware compatibility.

Files include:
- KiCad schematic (`.kicad_sch`)
- PCB layout (`.kicad_pcb`)
- KiCad project (`.kicad_pro`)
- Gerber manufacturing archive (`.zip`)
- STEP model (`.step`)

Project directory: `electronics/01_Custom_Adapters/TypeC_to_NVMe/`

### 5.2 USB-C to SD Card Adapter

**Purpose:** Develop a custom SD card expansion adapter.

Files include:
- KiCad schematic.
- PCB layout.
- KiCad project.
- Gerber manufacturing archive.
- STEP board models.

Project directory: `electronics/01_Custom_Adapters/USB-C_to_SDCard/`

### 5.3 M.2 NVMe to OCuLink Adapter

**Purpose:** Develop an adapter connecting an M.2 interface to OCuLink-compatible expansion hardware.

Files include:
- KiCad schematic.
- PCB layout.
- KiCad project.
- Gerber manufacturing archive.

Project directory: `electronics/01_Custom_Adapters/M2_to_OCuLink/`

### 5.4 Fingerprint Reader PCB

**Purpose:** Develop a custom PCB for integrating a fingerprint reader into the laptop input system.

Files include:
- KiCad schematic.
- PCB layout.
- KiCad project.
- Gerber manufacturing archive.
- STEP model.

Project directory: `electronics/02_Input_Devices/Fingerprint_Reader/`

### 5.5 Glidepad / Trackpad PCB

**Purpose:** Develop a custom trackpad PCB for the laptop's pointing-device subsystem.

Files include:
- KiCad schematic.
- PCB layout.
- KiCad project.
- Gerber manufacturing archive.

Project directory: `electronics/02_Input_Devices/Glidepad/`

### 5.6 Custom Keyboard PCB

**Purpose:** Develop a custom keyboard PCB for OPTIMUS.

Files include:
- KiCad schematic.
- PCB layout.
- KiCad project.
- Gerber manufacturing archive.

Project directory: `electronics/02_Input_Devices/keyboard/`

## 6. Pre-Built Hardware Integration

OPTIMUS uses existing Lenovo laptop components wherever practical.

The planned hardware integration includes:

- Lenovo Legion 5 15ACH6H motherboard.
- Motherboard-integrated processor and GPU.
- Compatible cooling assembly and fans.
- Display panel and eDP cable.
- RAM and NVMe storage.
- Speakers.
- Webcam and microphone.
- Wi-Fi and Bluetooth module.
- Antenna cables.
- Compatible power hardware and internal connections.

These components are pre-built hardware, not original designs of mine.

My engineering work focuses on mechanical integration, custom mounting, PCB development, connectivity, and system compatibility.

## 7. Repository Structure

The project files are organized into two main engineering areas.

```text
OPTIMUS/
│
├── cad/
│   ├── assmebly/
│   │   └── Assembled.step
│   │
│   ├── images/
│   │
│   └── parts/
│       ├── mid chaissis.step
│       ├── bottom plate.step
│       ├── bottom vent.step
│       ├── adaper casing.step
│       ├── board mount.step
│       ├── brezels.step
│       ├── keyboard dummy.step
│       ├── dumy display.step
│       └── logo.step
│
├── electronics/
│   ├── 01_Custom_Adapters/
│   │   ├── TypeC_to_NVMe/
│   │   ├── USB-C_to_SDCard/
│   │   └── M2_to_OCuLink/
│   │
│   └── 02_Input_Devices/
│       ├── Fingerprint_Reader/
│       ├── Glidepad/
│       └── keyboard/
│
├── BOM.csv
├── JOURNAL.md
└── README.md
```

*The BOM and journal files are planned repository documentation and must be added when completed.*

## 8. Engineering Files and Manufacturing

The repository is intended to preserve both design and manufacturing information.

| File type | Purpose |
|---|---|
| `.step` | 3D CAD geometry exchange |
| `.FCStd` | Native FreeCAD design documents |
| `.kicad_sch` | Electronic schematics |
| `.kicad_pcb` | PCB layouts |
| `.kicad_pro` | KiCad project configuration |
| `.zip` Gerbers | PCB manufacturing data |
| `.stl` | 3D printing geometry exports |
| `.csv` | Bill of Materials |

Manufacturing files will be checked against their corresponding design sources before fabrication.

## 9. Bill of Materials

The project BOM will distinguish between custom-designed components and pre-built hardware.

It will include:
- Component name and description.
- Quantity.
- Supplier and exact product-page link.
- Unit cost.
- Shipping cost.
- Total cost.
- Ownership status.
- Custom-designed or pre-built classification.

**BOM file:** `BOM.csv`

## 10. Development Journal

The development journal will document real engineering sessions, including:

- Mechanical CAD development.
- PCB design and revisions.
- Component selection.
- Modular architecture decisions.
- Integration challenges.
- Testing and design improvements.
- Actual development photographs.

## 11. Project Visual Documentation

The repository will include genuine project screenshots and photographs.

### Mechanical CAD
- Complete laptop assembly.
- Individual chassis components.
- Internal mounting arrangements.
- Component fitment views.

### Electronics
- KiCad schematic screenshots.
- PCB layout screenshots.
- 3D PCB views.
- Gerber manufacturing file evidence.

### Integration
- Mechanical and electronic module arrangements.
- Hardware compatibility and wiring diagrams.
- Physical prototype and testing photographs when available.

## 12. Current Development Status

OPTIMUS is currently in the design and documentation stage.

Existing project files include:
- Initial mechanical CAD STEP exports.
- Main assembly STEP export.
- Individual mechanical component models.
- Six custom electronics project directories.
- KiCad schematic and PCB source files.
- Gerber manufacturing archives.
- Available electronic component STEP models.

Remaining work includes editable native FreeCAD documents, completion of the full BOM, verification of the complete assembly, hardware integration, manufacturing, and functional testing.

## 13. Future Development

1. Complete editable FreeCAD source models.
2. Finalize the modular mechanical assembly.
3. Verify all CAD dimensions and component clearances.
4. Review custom PCB schematics and layouts.
5. Verify manufacturing outputs.
6. Complete the hardware BOM and procurement.
7. Integrate pre-built Lenovo hardware.
8. Manufacture and assemble custom components.
9. Perform electrical, thermal, and mechanical testing.
10. Publish final prototype documentation and demonstration.

## 14. Project Repository

**GitHub:** https://github.com/Kashan-Zahid/Optimus-Laptop

All project CAD, electronics, manufacturing files, and development documentation are maintained in this repository.

---

**OPTIMUS — Modular Custom Laptop Engineering Project**

Designed and developed by Kashan Zahid.
