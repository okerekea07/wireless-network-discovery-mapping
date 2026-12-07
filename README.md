# Wireless Network Discovery and Security Mapping

Academic project | IAE-321 Applied Wireless Network Security | 2026

## Overview

I used WiGLE WiFi Wardriving and Google Earth Pro to examine wireless security configurations observed during a neighborhood walk. The goal was to collect wireless observations, export the data, visualize the access points geographically and compare their reported security types.

## Equipment and tools

- Android smartphone with Wi-Fi and GPS location services
- WiGLE WiFi Wardriving
- Google Earth Pro
- CSV and KML exports
- Spreadsheet software

## Project workflow

1. Installed WiGLE and enabled wireless scanning and GPS location services.
2. Collected wireless observations while walking through the selected area.
3. Exported the observations as CSV and KML files from the WiGLE database.
4. Opened the KML in Google Earth Pro and organized map markers by security type.
5. Removed unnamed access points from the final map to reduce clutter.
6. Reviewed the CSV attributes and compared the security configurations of 242 unique BSSIDs with identifiable SSIDs.

See the [technical walkthrough](docs/methodology.md) for the detailed process, original figure descriptions and limitations.

## Google Earth map key

| Marker | Reported security type |
|---|---|
| 🟡 Yellow | WPA2 |
| 🟢 Green | WPA3 |
| 🔵 Blue | WPA2/WPA3 |
| 🟠 Orange | WEP |
| 🔴 Red | Open |

See the [full map key](docs/map-key.md). The original report did not specify an OWE marker color.

## Results

| Reported security | Count |
|---|---:|
| WPA2 | 214 |
| WPA2/WPA3 | 11 |
| WPA3 | 7 |
| Open | 7 |
| OWE | 3 |
| Total | 242 |

WPA2 represented approximately 88.4% of the observations included in the analysis. The survey also identified networks using WPA3 and mixed WPA2/WPA3 configurations. These are reported configurations, not verified vulnerabilities.

## Documentation and data

- [Collection and mapping methodology](docs/methodology.md)
- [Wireless security map key](docs/map-key.md)
- [Aggregate security data](data/security-summary.csv)
- [References](references.md)

The original Lab 5 report contains screenshots of the WiGLE installation, active scan, export interface, Google Earth map and CSV review. Original screenshots containing location or network information, the raw CSV exports and the original KML map are withheld pending privacy review.
