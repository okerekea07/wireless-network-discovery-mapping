# Data Anonymization and Public Map

## Why identifiers are withheld

The original WiGLE CSV and Google Earth KML contain network names (SSIDs), access point identifiers (BSSIDs), timestamps and geographic coordinates. These are not needed to demonstrate the technical results of the survey, and publishing them could identify nearby residents or network owners.

I retained the original files privately. The public dataset uses randomly assigned Network- and AP- identifiers instead of actual SSIDs and BSSIDs. Identical original SSID strings share a Network ID; that does not establish common ownership.

## Preparation

1. Read the original WiGLE export (1,065 Wi-Fi observation rows).
2. Excluded entries with empty SSIDs, consistent with the original lab's filtered map. There were 723 remaining observation rows.
3. Kept one row per BSSID, using the last qualifying occurrence in the CSV. This produced 242 unique named BSSIDs associated with 102 distinct SSID strings.
4. Matched the BSSIDs to the original filtered KML and retained its security categories. The counts agree with the lab report.
5. Assigned arbitrary pseudonyms and shuffled the order. Removed original SSIDs, MAC addresses, exact GPS positions, timestamps, altitude, accuracy and device metadata.
6. Preserved the selected observation's channel, frequency and RSSI.

The public data are a filtered, pseudonymized analytical extract, not a full copy of every original observation. No identifier lookup table is published.

## Public map

The original map used Google Earth Pro and colored individual access point markers. For public release, I provide a separate aggregate grid derived from the 242 placemark coordinates in the filtered KML. The coordinates were normalized into nine coarse cells and the axes reoriented. Only category counts per cell are displayed. The map has no satellite imagery, street labels, precise coordinates, scale, compass or individual locations. It is a relative visualization, not a navigable map.

The original lab legend remains unchanged: yellow WPA2, green WPA3, blue WPA2/WPA3, orange WEP and red open. Gray is an additional color used only in the public visualization for OWE. No WEP observations were included in the filtered dataset.

## Distinction from original filtering

Unnamed networks were excluded during the original lab to improve readability. Named networks were retained in the public analytical dataset but assigned anonymous labels. The absence of real SSIDs in the public version is a privacy decision, not evidence that those networks had hidden SSIDs.

The aggregate map and dataset preserve the security counts, but the public dataset cannot be used to recover the exact survey locations. Pseudonymization reduces exposure rather than guaranteeing anonymity.

## Files

- [Anonymized observations](../data/wireless-observations-anonymized.csv)
- [Relative survey grid](../maps/security-map-anonymized.svg)
- [Original lab map key](map-key.md)
