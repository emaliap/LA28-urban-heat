# Title

![ (Photo by __)](.jpeg)

## Repository purpose

Contains the data and code **LA28-urban-heat.ipynb** for analyzing urban heat, using Landsat surface temperature data, before the Los Angeles 2028 Summer Olympic and Paralympic Games.

## Repository Structure

```{}
.
├── README.md
├── .gitignore
├── data
│   ├── tl_2026_us_uac20
│   └── la28-facilities.csv
└── LA28-urban-heat.ipynb
```

## Data

**.gitignore** removes **data/** from this repository. To download the data, click on the links in the reference section.

**Landsat Collection 2 Level-2 surface temperature:** 

Access the landsat-c2-l2 collection from the Microsoft Planetary Computer STAC catalog[^1]. You will use the surface temperature asset (lwir11). Pixels are 30 m, resampled from the thermal sensor’s native 100 m resolution.

**Los Angeles urban area:** `tl_2026_us_uac20`

The urban area polygons from the Census Bureau’s 2026 TIGER/Line shapefiles[^2]. The Census defines urban areas as densely developed territory, so the average temperature over this polygon represents the city people live in, without the mountains, desert or ocean that a county or city boundary would include. This is the reference area you will compare each facility to. The name for the LA area is Los Angeles–Long Beach–Anaheim, CA.

**LA28 facilities:** `la28-facilities.csv`

A CSV file with the 19 permanent, on-land LA28 competition facilities in the Los Angeles area, with their approximate coordinates. The list comes from the official LA28 venue list[^3], cross-referenced with the venue statuses on Wikipedia [5]. It includes stadiums and arenas (e.g. SoFi Stadium, Crypto.com Arena, the Rose Bowl, Dodger Stadium) and other permanent sites such as Riviera Country Club, Santa Anita Park and the Fairplex. It leaves out:

temporary venues (e.g. Venice Beach, Sepulveda Basin), since Landsat can only see what is built today;
water venues (e.g. the Port of Los Angeles, Long Beach Marine Stadium), since over water Landsat measures the water surface;
venues outside the Los Angeles area (e.g. Trestles, Oklahoma City, and the football stadiums in other cities).
All 19 facilities are inside the Los Angeles urban area. You can find the CSV file la28-facilities.csv in the course data directory.

Access the CSV at from this [Google Drive](https://drive.google.com/drive/u/2/folders/1USqhiMLyN8GE05B8WJmHabviJGnmAsLP)

## Author

Emalia Partlow

## References

[^1]: U.S. Geological Survey (2026). Landsat Collection 2 Level-2. Microsoft Planetary Computer. doi: 10.5066/P9OGBGM6. [https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2]().

[^2]: U.S. Census Bureau (2026). TIGER/Line Shapefiles: 2020 Census Urban Areas (2026). U.S. Census Bureau. [https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html]().

[^3]: LA28 (2026). Venues. LA28. [https://la28.org/en/games-plan/venues.html]().

