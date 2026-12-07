# Wireless Network Discovery and Security Mapping

Academic project | IAE-321 Applied Wireless Network Security | 2026

## Overview

I used WiGLE and Google Earth Pro to examine the wireless security configurations observed during a neighborhood walk. The goal was to collect wireless network observations, organize the exported data and compare reported security types using a color-coded geographic map.

## Tools

Android smartphone, WiGLE WiFi Wardriving, GPS location services, Google Earth Pro, CSV and KML exports.

## Process

1. I collected wireless observations using WiGLE while walking through the selected area.
2. I exported the observations as CSV and KML files. The CSV contained network attributes, while the KML supported geographic visualization.
3. I opened the KML in Google Earth Pro and organized access points using colors for reported security types.
4. I removed access points without an identifiable SSID from the final map to reduce clutter.
5. I compared the security classifications in the CSV and summarized the 242 unique BSSIDs with identifiable SSIDs.

## Results

| Reported security | Count |
|---|---:|
| WPA2 | 214 |
| WPA2/WPA3 | 11 |
| WPA3 | 7 |
| Open | 7 |
| OWE | 3 |
| Total | 242 |

WPA2 was the most common reported security configuration. Some access points supported WPA3 or transition mode. Open networks were also observed.

The counts refer to unique BSSIDs with identifiable SSIDs in the report, not unique households or organizations. Reported security type alone does not establish whether a network is vulnerable.

## Documentation

- [Collection and mapping methodology](docs/methodology.md)
- [Aggregate security data](data/security-summary.csv)
- [References](references.md)

The original Google Earth map remains private pending review. Raw coordinates and third-party network identifiers are excluded from this repository.
