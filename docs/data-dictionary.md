# Public Data Dictionary

| Field | Description |
|---|---|
| Network_ID | Randomly assigned label for an original SSID string; equal labels indicate equal names, not necessarily common ownership. |
| AP_ID | Randomly assigned unique label replacing the BSSID. |
| Security | Security category from the matching original filtered KML. |
| Channel | Channel recorded in the selected CSV observation. |
| Frequency_MHz | Recorded wireless frequency in megahertz. |
| RSSI_dBm | Recorded received signal strength in dBm. |

Each row represents one of the 242 unique BSSIDs with a nonblank SSID in the original analysis. The selected CSV row is the last qualifying occurrence for that BSSID. The public extract excludes precise geographic coordinates, original network identifiers and timestamps. See [data anonymization](data-anonymization.md).
