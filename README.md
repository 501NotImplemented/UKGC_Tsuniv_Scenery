# UKGC Tsuniv Scenery

Tsuniv (Цунів) aeroclub airfield, Lviv Region, Ukraine, for **X-Plane 12** and **Microsoft Flight Simulator 2024**: the control tower, hangars, aeroclub buildings, parked aircraft and training equipment, modelled for this airfield.

| | |
|---|---|
| Code | UKGC (X-Plane Gateway ID `XUK001A`; the stock MSFS airfield is `UKHK`) |
| Position | 49.826 N, 23.689 E |
| Runways | 10/28 grass, 1300 x 30 m; 10R/28L grass, 665 x 40 m |

Do not use this scenery for real-world navigation.

## Screenshots

![Apron with parked aircraft and hangars on a summer evening](docs/apron.jpg)

| | |
|---|---|
| ![Control tower with red and white squares](docs/tower.jpg) | ![An-2 aircraft opposite the striped hangar](docs/an2.jpg) |
| ![Apron at eye level, the big hangar on the right](docs/hangars.jpg) | ![Tower and airfield from the north-west](docs/overview.jpg) |
| ![Airfield among forest and fields from the air](docs/aerial.jpg) | ![Tower with the lit cab at dusk](docs/dusk.jpg) |

Taken in X-Plane 12. The satellite ground imagery and the surrounding forests come from other add-ons and are not part of this scenery; the Cessna 172 N172SP is the aircraft flown, not a part of the scenery either.

**Microsoft Flight Simulator 2024**

![Apron with grass cut-outs, parked aircraft and the striped hangar in MSFS 2024](docs/msfs_apron.jpg)

| | |
|---|---|
| ![Apron, hangars and tracks from the air](docs/msfs_overview.jpg) | ![Worn track from the apron across the field to runway 10/28](docs/msfs_track.jpg) |
| ![Hangars with paved access and grass islands](docs/msfs_hangars.jpg) | ![Steel K-1D plates in the grass on the north side of the apron](docs/msfs_pads.jpg) |
| ![Apron from its north-western end](docs/msfs_ramp.jpg) | ![Two An-2 aircraft on the grass by the apron](docs/msfs_an2.jpg) |
| ![Control tower with red and white squares](docs/msfs_tower.jpg) | ![Club buildings, mast and booth among the trees](docs/msfs_club.jpg) |
| ![Cottages and parked cars](docs/msfs_cars.jpg) | ![Striped hangar with its lamps on at night](docs/msfs_night.jpg) |

Some aircraft in the MSFS pictures are parked there by the simulator and are not part of the package.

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

The MSFS version is generated from the X-Plane one, so the layout is the same. Some parts cannot be copied as they are:

| In X-Plane | In MSFS |
|---|---|
| Parked aircraft, cars, benches, barrels, cones and other objects of the standard X-Plane library | Similar objects from UA_Airfields_Library, or simple models made for this package, in the same places |
| OpenSceneryX flags | A flag model made for this package; it does not move in the wind |
| Forests, bushes and single trees | MSFS vegetation of a similar kind; the exact trees differ |
| Lights of the objects | MSFS lights at the same points, on at night |
| Layout drawn over Esri World Imagery | The whole layout is moved 7.7 m west and 3.9 m south to match the MSFS aerial imagery |
| Soil paths; the worn track to the runways is only in the satellite imagery | Dirt strips with soft edges |
| Asphalt up to the hangars is only in the satellite imagery | Asphalt with grass islands, traced from the MSFS aerial imagery |
| No taxi network | Taxi routes for AI and ATC between both runways and the four stands |

Not carried over: the worn lawn patches and the road line.

## Repository

- `X-Plane 12/Tsuniv_Scenery_Pack`: the ready pack with its WED project (`earth.wed.xml`)
- `MSFS 2024/ua-airfields-ukgc`: the project for the MSFS 2024 SDK. Build it with `fspackagetool ua-airfields-ukgc.xml`; the built package is in the release only.

## Licence

GNU GPL version 3, see [LICENSE](LICENSE), except the third-party parts listed in [CREDITS.md](CREDITS.md).
