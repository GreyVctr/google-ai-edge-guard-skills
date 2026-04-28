---
name: grid-converter
description: Convert coordinates between MGRS, Lat/Long, and UTM formats. Works offline — no network needed.
---

# Grid Converter

Convert between military (MGRS) and civilian (Lat/Long) coordinate systems, plus UTM. Essential for interoperability during disaster response and field operations.

## Examples

- "Convert 33UXP0450007500 to lat long"
- "What is 38.8977 -77.0365 in MGRS?"
- "Convert lat 34.05 lon -118.24 to UTM"
- "Convert UTM zone 18 easting 323394 northing 4307396 to MGRS"
- "What grid is the Pentagon at?"

## Instructions

Determine which conversion the user needs based on their input:

1. **MGRS to Lat/Long**: User provides an MGRS string (e.g., "18SUJ2339407395" or "18S UJ 23394 07395")
2. **Lat/Long to MGRS**: User provides latitude and longitude as decimal degrees
3. **Lat/Long to UTM**: User provides latitude and longitude as decimal degrees
4. **UTM to Lat/Long**: User provides UTM zone number, zone letter, easting, and northing
5. **MGRS to UTM**: User provides an MGRS string
6. **UTM to MGRS**: User provides UTM zone number, zone letter, easting, and northing

Call the `run_js` tool with the following exact parameters:

- data: A JSON string with the following fields:
  - conversion: String. One of: "mgrs_to_ll", "ll_to_mgrs", "ll_to_utm", "utm_to_ll", "mgrs_to_utm", "utm_to_mgrs"
  - For "mgrs_to_ll" or "mgrs_to_utm":
    - mgrs: String. The MGRS coordinate string.
  - For "ll_to_mgrs" or "ll_to_utm":
    - lat: Number. Latitude in decimal degrees.
    - lon: Number. Longitude in decimal degrees.
  - For "utm_to_ll" or "utm_to_mgrs":
    - zoneNumber: Number. The UTM zone number (1-60).
    - zoneLetter: String. The UTM zone letter.
    - easting: Number. Easting in meters.
    - northing: Number. Northing in meters.

Present the result clearly to the user. For MGRS output, format with spaces for readability (e.g., "18S UJ 23394 07395"). Always include the original input in your response for confirmation.
