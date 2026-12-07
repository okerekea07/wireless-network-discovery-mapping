# Collection and Mapping Methodology

## 1. WiGLE setup and initial scan

I used an Android smartphone to install the WiGLE WiFi Wardriving application. I enabled Wi-Fi scanning and GPS location services so that observations could be associated with approximate geographic positions.

**Figure 1a – WiGLE installation:** The original report shows the WiGLE application in Google Play, confirming the application used for the project.

**Figure 1b – Beginning scan:** The WiGLE scanning interface displays detected wireless networks and location information. I used the application while walking through the selected area to collect observations. This was passive discovery; I did not attempt to connect to or test the security of third-party networks.

## 2. Export the scan results

After the scan, I opened the local database section of WiGLE and exported the collected observations in two formats.

- CSV: Used to review network attributes and compare security types.
- KML: Used to display the recorded geographic positions in Google Earth Pro.

**Figure 2 – WiGLE database and export options:** The report shows the on-device database interface, including the CSV EXPORT RUN and KML EXPORT RUN options.

The original exports are named `WigleWifi_20261004131248.csv` and `WigleWifi_20261004131304.kml`. These files contain original network identifiers and location information and remain private pending review.

## 3. Create the Google Earth visualization

I opened the KML file in Google Earth Pro to display the wireless access points recorded during the survey. The original map included the network names and geographic positions.

To distinguish the different reported security types, I assigned colors according to the [map key](map-key.md). WPA2 was yellow, WPA3 green, WPA2/WPA3 blue, WEP orange and open networks red.

**Figure 3 – Google Earth map:** The original report shows the geographic distribution of access points and the color-coded visualization. The map screenshot is not included in the public repository until its location information has been reviewed.

## 4. Improve map readability

The first map contained access points without identifiable SSIDs, making the display harder to interpret. I excluded those unnamed observations from the final map to reduce clutter and focus the visualization.

This was a presentation and analysis decision. The original exports were preserved, while the filtered map was easier to read. Excluding unnamed SSIDs also limits the results to the observations included in the report.

## 5. Review the CSV data

I opened the CSV data to examine additional attributes collected by WiGLE.

| Field | Purpose |
|---|---|
| BSSID | Identifier associated with a wireless access point or interface |
| SSID | Wireless network name |
| Authentication mode | Reported wireless security configuration |
| Channel and frequency | Wireless operating channel and frequency |
| RSSI | Received signal strength indicator |
| Latitude and longitude | Approximate geographic position |
| Altitude and accuracy | Additional location information |

**Figure 4 – CSV review:** The original lab report includes a spreadsheet view of the exported observations. The public repository contains aggregate counts and a pseudonymized CSV with one row per named BSSID. Raw identifiers and coordinates are withheld.

## 6. Compare security configurations

The report identified 242 unique BSSIDs with identifiable SSIDs.

| Security type | Count |
|---|---:|
| WPA2 | 214 |
| WPA2/WPA3 | 11 |
| WPA3 | 7 |
| Open | 7 |
| OWE | 3 |
| Total | 242 |

WPA2 was the most common reported configuration. The map helped visualize geographic distribution, while the CSV provided a way to compare network attributes and security types.

## 7. Limitations and lessons learned

An observed BSSID is not necessarily a separate physical router or household. The scan represents observations collected along the survey route, and GPS positions are approximate. The reported security type alone does not establish whether a network is vulnerable.

I learned how to collect wireless observations, export and organize data, improve map readability and compare reported wireless security configurations.

## Public data and map preparation

After completing the original lab, I prepared a separate public version of the dataset and map. The public CSV replaces SSIDs and BSSIDs with arbitrary identifiers and removes exact coordinates and timestamps. The KML positions were grouped into nine relative cells to create a non-navigable visualization with no individual locations. The original files remain private. See [data anonymization](data-anonymization.md) and the [public map](../maps/security-map-anonymized.svg).

## Screenshot evidence

The installation, scan and export screenshots were recovered from the original Word report. They will be embedded here once the reviewed image files are uploaded. The original map and spreadsheet screenshots are withheld pending privacy review.

Source: Lab 5 – Wardriving/WLAN Infrastructure (2026).
