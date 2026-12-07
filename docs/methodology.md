# Collection and Mapping Methodology

## 1. Collect observations

I used an Android smartphone with WiGLE and enabled Wi-Fi scanning and GPS location services. During the walk, the application recorded nearby wireless observations and approximate geographic positions.

## 2. Export the data

I exported both CSV and KML files from WiGLE. The CSV included network names, identifiers, reported authentication modes, channels, frequencies, signal strength and geographic information. The KML was used for visualization in Google Earth Pro.

## 3. Organize the map

I opened the KML file in Google Earth Pro. To make the map easier to interpret, I grouped the observations by reported security type and assigned colors:

| Security type | Map color |
|---|---|
| WPA2 | Yellow |
| WPA3 | Green |
| WPA2/WPA3 | Blue |
| WEP | Orange |
| Open | Red |

WEP was part of the map legend; the final CSV summary did not list any WEP observations. The lab report did not specify a color for OWE.

## 4. Address clutter and compare the data

The original map included access point names. I excluded observations without an identifiable SSID from the final map to reduce clutter. I then compared the CSV classifications using the 242 unique BSSIDs with identifiable SSIDs recorded in my report.

The map helped explain geographic distribution, while the CSV provided a more detailed comparison of the wireless security configurations. Neither source alone proves that a network is vulnerable.

## 5. Results and limitations

WPA2 accounted for 214 of the 242 identified access points. WPA3, mixed WPA2/WPA3, open and OWE configurations accounted for the remaining observations. These counts reflect the survey and filtering criteria, not all networks in the surrounding area. An observed BSSID is not necessarily a distinct router or household.

The original map and raw exports are withheld from the public repository while their location and network information is reviewed. The aggregate counts are available in [security-summary.csv](../data/security-summary.csv).

Source: Lab 5 – Wardriving/WLAN Infrastructure (2026).
