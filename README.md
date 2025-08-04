# ProxSpace-3.11 (Modified for Bambulab Spool Scanning & JSON Export)

**ProxSpace** is a ready-to-use Windows development environment for the Proxmark III RFID tool. This fork builds on the upstream ProxSpace v3.11 environment and adds support for scanning **Bambulab filament spools** (via their embedded RFID/NFC tag) and exporting the decoded spool metadata into a structured JSON format.

## Key Features

- Full Proxmark III development and client environment based on MSYS2. Supports firmware compilation and client usage.  
- Easy startup via `runme64.bat` to launch the shell with all required toolchains.  
- Compatible with standard Proxmark3 workflows (flash, read/write, scripting).  
- **Added**: Automatic detection/scan of Bambulab filament spool tags.  
- **Added**: Export of spool metadata to JSON in the following schema:

```json
{
  "tag_uid": "FEA36964644148DBA46BBEBE9BBE036A",
  "material_code": "A02-N3",
  "type": "PLA",
  "subtype": "PLA Metal",
  "color_hex": "#AA6443",
  "spool_weight_g": 1000,
  "diameter_mm": 1.75,
  "length_m": 330,
  "nozzle_diameter_mm": 0.2,
  "temp_hotend_min": 190,
  "temp_hotend_max": 230,
  "temp_drying": 55,
  "drying_time_h": 8,
  "produced_at": "2025-03-13-09-39"
}
```

## Requirements

- Windows 10/11 (64-bit) machine  
- USB port for Proxmark III device  
- Proxmark III hardware (any compatible revision)  
- Bambulab filament spool with readable RFID/NFC tag  
- Git (included/managed by ProxSpace)  
- No external dependencies beyond what ProxSpace installs (MSYS2, build toolchain, etc.)

## Installation

1. **Download ProxSpace v3.11**  
   Obtain the original ProxSpace v3.11 package (archive or clone) to bootstrap the environment.

2. **Extract** `ProxSpace` to a path without spaces.  
   Examples: `C:\ProxSpace` or `D:\projects\proxmark\proxspace`. Avoid paths with spaces like `C:\My Documents\...`.

3. **Run the environment**  
   Launch `runme64.bat` to start the MSYS2-based shell in 64-bit mode.

## Usage

Assuming you are in the ProxSpace shell and have the built proxmark3 client:

```sh
cd proxmark3/client
./proxmark3.exe COM5    # Replace COM5 with the actual COM port of your Proxmark device
```

Once in the proxmark3 interactive prompt, you can run standard recovery/analysis scripts for MIFARE Classic (example):

```sh
script run fm11rf08s_recovery
# Brute-forces private keys of blocks

script run fm11rf08s_full -b
# Translates raw data into human-intelligible format
```

### Bambulab Spool Scanning & JSON Export (Modified Behavior)

This fork adds a workflow to:

1. **Read the RFID/NFC tag** on a Bambulab filament spool.  
2. **Interpret the raw tag data** into filament metadata (material, color, diameter, temperatures, production date, etc.).  
3. **Export** the enriched metadata as a JSON object in the schema shown above.

#### Sample Output

```json
{
  "tag_uid": "FEA36964644148DBA46BBEBE9BBE036A",
  "material_code": "A02-N3",
  "type": "PLA",
  "subtype": "PLA Metal",
  "color_hex": "#AA6443",
  "spool_weight_g": 1000,
  "diameter_mm": 1.75,
  "length_m": 330,
  "nozzle_diameter_mm": 0.2,
  "temp_hotend_min": 190,
  "temp_hotend_max": 230,
  "temp_drying": 55,
  "drying_time_h": 8,
  "produced_at": "2025-03-13-09-39"
}
```
****
