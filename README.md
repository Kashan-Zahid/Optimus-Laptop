# OPTIMUS — Custom Laptop Engineering Project

**A custom-designed laptop integrating pre-built Lenovo hardware with my own mechanical and electronic designs.**

## Project Overview

I am developing OPTIMUS, a custom laptop engineering project inspired by the Lenovo Legion 5 15ACH6H.

My objective is to build a complete laptop by integrating existing Lenovo hardware with custom-designed PCBs, adapters, input devices, and a custom mechanical enclosure.

Instead of redesigning every component, I am focusing on the areas where custom engineering provides meaningful improvements while retaining pre-built hardware where practical.

## Project Goals

- Design a custom laptop chassis and internal mounting system.
- Develop custom PCBs and electronic adapters.
- Integrate pre-built laptop hardware.
- Create a compatible keyboard, fingerprint reader, and trackpad solution.
- Document the mechanical and electronic engineering process.
- Validate the design through assembly and testing.

## CAD Design

### Main Assembly

- [Complete Laptop Assembly — STEP](cad/assmebly/Assembled.step)
- [CAD Parts Directory](cad/parts/)
- [CAD Images](cad/images/)

### Mechanical Components

| Component | CAD File |
|---|---|
| Middle Chassis | [STEP](cad/parts/mid%20chaissis.step) |
| Bottom Plate | [STEP](cad/parts/bottom%20plate.step) |
| Bottom Vent | [STEP](cad/parts/bottom%20vent.step) |
| Adapter Casing | [STEP](cad/parts/adaper%20casing.step) |
| Board Mount | [STEP](cad/parts/board%20mount.step) |
| Display Bezels | [STEP](cad/parts/brezels.step) |
| Keyboard Dummy | [STEP](cad/parts/keyboard%20dummy.step) |
| Logo | [STEP](cad/parts/logo.step) |

**Note:** These are STEP exports. Editable FreeCAD source documents are still being prepared.

## Custom Electronics

I am developing six custom electronic projects for OPTIMUS.

### 1. Type-C to NVMe Adapter

- KiCad schematic and PCB.
- Gerber manufacturing files.
- STEP model.

[Open Project](electronics/01_Custom_Adapters/TypeC_to_NVMe/)

### 2. USB-C to SD Card Adapter

- KiCad schematic and PCB.
- Gerber manufacturing files.
- STEP models.

[Open Project](electronics/01_Custom_Adapters/USB-C_to_SDCard/)

### 3. M.2 NVMe to OCuLink Adapter

- KiCad schematic and PCB.
- Gerber manufacturing files.

[Open Project](electronics/01_Custom_Adapters/M2_to_OCuLink/)

### 4. Fingerprint Reader

- Custom PCB.
- KiCad schematic.
- Gerber manufacturing files.
- STEP model.

[Open Project](electronics/02_Input_Devices/Fingerprint_Reader/)

### 5. Glidepad

- Trackpad PCB.
- KiCad schematic.
- Gerber manufacturing files.

[Open Project](electronics/02_Input_Devices/Glidepad/)

### 6. Custom Keyboard

- Keyboard PCB.
- KiCad schematic.
- Gerber manufacturing files.

[Open Project](electronics/02_Input_Devices/keyboard/)

## Pre-Built Hardware Integration

I plan to integrate existing Lenovo laptop components, including:

- Lenovo Legion 5 15ACH6H motherboard.
- Processor and motherboard-integrated graphics configuration.
- Cooling assembly and fans.
- Display panel and internal display cable.
- RAM and NVMe storage.
- Speakers and wireless connectivity.
- Other required internal components.

These are pre-built components, not original designs of mine.

## Bill of Materials

The complete BOM will document:

- Component names and quantities.
- Supplier and product links.
- Unit prices.
- Shipping costs.
- Total project cost.
- Custom-designed versus pre-built components.

**BOM:** `BOM.csv` — to be completed.

## Development Journal

I will document actual engineering progress, design decisions, challenges, mistakes, discoveries, and improvements in `JOURNAL.md`, supported by development photographs.

## Project Images

### Full Laptop Assembly

Add an actual FreeCAD assembly screenshot here.

### PCB Designs

Add actual KiCad PCB screenshots here.

### Mechanical Design

Add actual chassis and component-fitment screenshots here.

### Development Photos

Add photographs of real design and assembly work here.

## Current Development Status

OPTIMUS is currently in the design and documentation stage.

Existing work includes CAD STEP exports, KiCad source projects, PCB Gerber exports, and initial mechanical assembly models.

The editable FreeCAD source, complete BOM, hardware integration, assembly validation, and functional testing remain development tasks.

## Future Work

1. Complete editable FreeCAD models.
2. Finalize the complete mechanical assembly.
3. Verify PCB manufacturing files.
4. Complete the component BOM.
5. Integrate the pre-built Lenovo hardware.
6. Assemble and test the laptop.
7. Publish the final build documentation and demonstration.

## Project Repository

All project source files and development documentation are maintained in this repository:

[OPTIMUS — GitHub Repository](https://github.com/Kashan-Zahid/Optimus-Laptop)

---

**OPTIMUS — Custom Laptop Engineering Project**

Designed and developed by Kashan Zahid.
