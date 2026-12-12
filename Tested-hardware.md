# Tested hardware

The integration has run on the setups in this table. Paxton's API is undocumented, so other versions may behave differently.

## Paxton10

| Item | Version or model | Notes |
|---|---|---|
| Paxton10 server software | 4.11.9753.20528 | Direct route. 13 doors, about 80 users, and intercom entry panels. |
| Paxton10 server software | 4.12.9798.29428 | Upgraded from 4.11 on the same site. Sign-in, the live event feed, the event log, and door state all work. While the server started after the upgrade, it briefly refused sign-ins: version 0.7.18 retries that. |
| Paxton10 server software | 4.13.9804.22498 | Upgraded from 4.12 on the same site. Sign-in, the live event feed, the event log, door state, and **Open** all work. While the server started after the upgrade, it answered HTTP 502 for about 3 minutes; the integration recovered on its own. The upgrade also updated the door controllers to firmware 3.00.17203.670. |
| Door controller | GEN1, firmware 3.00.17013.672 | Battery, battery state, and power supply all report. Includes a controller set to gate, whose battery reports no charge reading while it charges. It shows `low`, as the web app does. |
| Door controller | GEN2, firmware 3.00.17013.672 | Reports no battery: **Battery** is `not_connected`, and **Battery state** is `unknown`. |
| Entry panel | Paxton10 Entry Panel, firmware 4.02.16916.801 | Connectivity, firmware, and IP address. |

Both routes work on a live site: Direct, and Remote through `p10remote.com`. Live events and door states arrive on both.

## Home Assistant

| Component | Version |
|---|---|
| Home Assistant | 2026.10 with HACS; 2026.11 beta (2026.11.0b2) and 2026.12.2 with the Marketplace, on Home Assistant OS 18.4 |
| Python | 3.14 |

The integration needs Home Assistant 2026.10.0 or later.

## Add your setup

If the integration works on a version or model that isn't listed, open an [issue](https://github.com/urbozz/paxton10-ha/issues) or edit this page. Include the Paxton10 software version, the controller models and firmware, and which route you use. Leave out site names, addresses, and serial numbers.
