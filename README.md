# Custom ATmega328P Controller Board

A custom microcontroller PCB designed in KiCad around an **ATmega328P** (`U1`, TQFP-32) with onboard voltage regulation, a 7-segment LED display, peripheral/expansion headers, and user input controls.

## Board & Circuit Overview
- **Microcontroller & Clock:** **ATmega328P** (`U1`, TQFP-32 package) with clock crystal (`Y1`) and decoupling capacitors (`C1`–`C17`)
- **Power Supply & Regulation:** Barrel power jack (`J1`), input protection diode (`D1`), and voltage regulator (`U2`, DPAK/TO-252 package)
- **Display & Peripherals:**
  - Single-digit green **7-segment display** (`U5`) with current-limiting resistors (`R11`–`R17`)
  - Supporting 16-pin DIP IC (`U3`), 16-pin expansion header/socket (`U4`), 8-pin programming/interface header (`J2`), and auxiliary 2-pin connectors (`J3`, `J4`)
- **User Inputs & Passives:** Trimmer potentiometer (`RV1`), slide switches (`SW1`, `SW2`), diodes (`D2`, `D3`), and resistors (`R1`–`R19`)

## Repository Files
- `*.kicad_pro`, `*.kicad_sch`, `*.kicad_pcb` — KiCad project, schematic, and PCB layout files
- `*.gbr` — Gerber fabrication files (`F_Cu`, `B_Cu`, `F_Mask`, `B_Mask`, `F_Silkscreen`, `B_Silkscreen`, `Edge_Cuts`)
- `*.drl` & `*.gbrjob` — Drill and Gerber job files
- `Arduino_UNO.jpg` — 3D PCB preview image

## Status
- Schematic, PCB layout, 3D preview, and Gerber/drill outputs prepared in KiCad (excluding `*.lck`, `*.kicad_prl`, and `*_Paste.gbr`).
