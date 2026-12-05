# Urban heat analysis before the LA 2028 Olympics

![](https://www.aecbytes.com/illustrations/viewpoint/2024/issue_118-images/fig1.jpg)

## Repository purpose

Contains the data and code (`LA28-urban-heat.ipynb`) for analyzing urban heat, using Landsat surface temperature measurements, before the Los Angeles 2028 Summer Olympic and Paralympic Games. The results of this project are important for shade planning and heat mitigation in preparation for the Games.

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

`.gitignore` removes `data/` from this repository. To download the data, click on the links in the reference section.

**Landsat Collection 2 Level-2 surface temperature:** 

Access the landsat-c2-l2 collection from the Microsoft Planetary Computer STAC catalog [1]. Analysis uses the surface temperature asset (`lwir11`). Pixels are 30 m, resampled from the thermal sensor’s native 100 m resolution.

**Los Angeles urban area:** `tl_2026_us_uac20`

Access the urban area polygons from the Census Bureau’s 2026 TIGER/Line shapefiles [2]. The Census defines urban areas as densely developed territory.

**LA28 facilities:** `la28-facilities.csv`

Access the CSV at from this [Google Drive](https://drive.google.com/drive/u/2/folders/1USqhiMLyN8GE05B8WJmHabviJGnmAsLP). The CSV includes 19 permanent, on-land LA28 competition facilities in the Los Angeles area, with their approximate coordinates. The list comes from the official LA28 venue list [3]. It includes stadiums, arenas, and other permanent sites. It leaves out temporary venues, water venues, and venues outside of Los Angeles.

## Author

Emalia Partlow

## References

[1] U.S. Geological Survey (2026). Landsat Collection 2 Level-2. Microsoft Planetary Computer. doi: 10.5066/P9OGBGM6. [https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2]().

[2] U.S. Census Bureau (2026). TIGER/Line Shapefiles: 2020 Census Urban Areas (2026). U.S. Census Bureau. [https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html]().

[3] LA28 (2026). Venues. LA28. [https://la28.org/en/games-plan/venues.html]().