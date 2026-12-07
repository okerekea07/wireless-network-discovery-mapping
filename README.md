# Wireless Network Discovery and Security Mapping

Academic project | IAE-321 Applied Wireless Network Security | 2026

**[Launch the interactive neighborhood map](https://okerekea07.github.io/wireless-network-discovery-mapping/maps/interactive-neighborhood.html)**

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
- [Anonymized wireless observations (CSV)](data/wireless-observations-anonymized.csv)
- [Aggregate security data](data/security-summary.csv)
- [Public data dictionary](docs/data-dictionary.md)
- [Data anonymization and map preparation](docs/data-anonymization.md)
- [Anonymized map](maps/security-map-anonymized.svg)
- [References](references.md)

## Interactive neighborhood model

[Open the HTML map source](maps/interactive-neighborhood.html) or [download the HTML file](https://raw.githubusercontent.com/okerekea07/wireless-network-discovery-mapping/main/maps/interactive-neighborhood.html) and open it in a web browser. The model includes all 242 anonymized access point records, clickable security-colored pins, category filters, zoom, pan and identifier search. The streets, houses and pin positions are fictional; only the technical attributes come from the lab. GitHub Pages must be enabled separately for a hosted interactive view.

## Public map and privacy

![Anonymized relative survey grid](maps/security-map-anonymized.svg)

The public map is derived from the original filtered Google Earth KML. It shows security counts within coarse relative cells, without individual access point locations, satellite imagery or identifiable coordinates. The original lab used colored placemarks in Google Earth Pro; this is a separate privacy-conscious visualization, not the original map.

The public CSV contains one record for each of the 242 unique named BSSIDs. Actual SSIDs and MAC addresses have been replaced with anonymous identifiers to protect nearby network owners. Channel, frequency, RSSI and security classification are retained. The original data and KML are kept private. Screenshots showing original location or network information remain unpublished.
