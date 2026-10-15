# Open

|🚦| PR | Description | Notes | In Tag |
| ------------- | ------------- | -- | -- | -- | 
| 🟢 | https://github.com/meshcore-dev/MeshCore/pull/1962 | Preserve time across warm resets on nRF52 | non-RTC | ✔️ |
| 🟡 | https://github.com/meshcore-dev/MeshCore/pull/2670 | Repeated sending for DIRECT-route packets with echo-cancellation (improves delivery, reduces floods) | | ✔️ |
| 🔵 | https://github.com/meshcore-dev/MeshCore/pull/2710 | RTC CLI status | | ✔️ |
| 🔵 | https://github.com/meshcore-dev/MeshCore/pull/2694 | RAK companion blue LED behavior change | | ✔️ |
| 🔵 | https://github.com/meshcore-dev/MeshCore/pull/2797 | Allow repeaters to restrict Flooded REQ, ANON_REQ, and RESPONSE packets | | ✔️ |
| 🤔 | https://github.com/meshcore-dev/MeshCore/pull/3595 | Fix nRF52 clock and uptime jumping +27.96 h every 48.5 days (millis wrap) | |  |

# Merged

|🚦| PR | Description | Notes |
| ------------- | ------------- | -- | --|
| 🟢 | https://github.com/meshcore-dev/MeshCore/pull/1727 | Use hardware channel activity detection for checking interference | ~Use `set int.thresh 1` to activate hw based channel activity detection~ | |
| 🟢 | https://github.com/meshcore-dev/MeshCore/pull/2377 | Disable NRF52 undervoltage bootlock feature | Related to 2627 ? | ✔️ |
| 🟢 | https://github.com/meshcore-dev/MeshCore/pull/3268 | Add support for RAK12500 and RAK12501 GPS on RAK3401 | 2640 not needed then? | ✔️ |

# Power loss (ignore for now)

|🚦| PR | Description | Notes | In Tag |
| ------------- | ------------- | -- | -- | -- | 
| 🔵 | https://github.com/meshcore-dev/MeshCore/pull/2088 | nRF52840 Power Management Stage 1 v2.1 - Boot lockout fix | Wait for next PR update (2026-06-13) | |
| 🟡 | https://github.com/meshcore-dev/MeshCore/pull/2627 | fix: power brownout causing early shutdown | Related to 2716 ? | |


# RAK3401 (ignore for now)

|🚦| PR | Description | Notes | In Tag |
| ------------- | ------------- | -- | -- | -- | 
| 🔵 | https://github.com/meshcore-dev/MeshCore/pull/1287 | SX1262 Improvements - LoRa Radio reset | Wait for next PR update (2026-06-13) | |
| 🔵 | https://github.com/meshcore-dev/MeshCore/pull/2716 | fix some issues with RAK3401 | | ✔️ |


# Abandoned

|🚦| PR | Description | Notes |
| ------------- | ------------- | -- | --|
| 🟡 | https://github.com/meshcore-dev/MeshCore/pull/2640 | fix RAK12500 i2c-ublox polling and RAK12501 | might render HW RTC usable - 3268 got in instead | ✔️ |
