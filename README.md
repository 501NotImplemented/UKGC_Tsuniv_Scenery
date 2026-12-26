# UKGC Tsuniv Scenery

Tsuniv (Цунів) aeroclub airfield, Lviv Region, Ukraine, for **X-Plane 12** and **Microsoft Flight Simulator 2024**: the control tower, hangars, aeroclub buildings, parked aircraft and training equipment, modelled for this airfield.

| | |
|---|---|
| Code | UKGC (X-Plane Gateway ID `XUK001A`; the stock MSFS airfield is `UKHK`) |
| Position | 49.826 N, 23.689 E |
| Runways | 10/28 grass, 1300 x 30 m; 10R/28L grass, 665 x 40 m |

Do not use this scenery for real-world navigation.

## Install

Download the file for your simulator from the [latest release](https://github.com/501NotImplemented/UKGC_Tsuniv_Scenery/releases/latest).

### X-Plane 12

1. Unpack the `Tsuniv_Scenery_Pack` folder from `UKGC_Tsuniv_XPlane12_<version>.zip` into `X-Plane 12/Custom Scenery`.
2. Install the two libraries the scenery uses, also into `Custom Scenery`:
   - [UA_Airfields_Library](https://github.com/501NotImplemented/UA_Airfields_Library/releases/latest) 1.0.0 or newer (2.1 GB): signs, fences, stand numbers, equipment, the An-2
   - [OpenSceneryX](https://www.opensceneryx.com/): the flags
3. Restart X-Plane. In `scenery_packs.ini` keep the airfield above simHeaven, orthophotos and meshes.

### MSFS 2024

1. Unpack the `uaairfields-airport-ukgc` folder from `UKGC_Tsuniv_MSFS2024_<version>.zip` into the `Community` folder.
2. Restart the simulator. No libraries are needed.

The package replaces the stock airfield and closes its duplicate `UKHK`, so look for **UKGC** on the map. If you have an older copy of the folder, replace it completely.

## Differences in the MSFS version

The MSFS version is generated from the X-Plane one. Objects from the standard X-Plane library (some parked aircraft, cars, barrels, cones, benches), OpenSceneryX flags, forests and object lights are not carried over. There is no taxi network, so AI and ATC have no taxi routes.

## Repository

- `X-Plane 12/Tsuniv_Scenery_Pack`: the ready pack with its WED project (`earth.wed.xml`)
- `MSFS 2024/ua-airfields-ukgc`: the project for the MSFS 2024 SDK. Build it with `fspackagetool ua-airfields-ukgc.xml`; the built package is in the release only.

## Licence

GNU GPL version 3, see [LICENSE](LICENSE), except the third-party parts listed in [CREDITS.md](CREDITS.md).
