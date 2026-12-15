# HERMES_GR Downscaling

HERMES_GR supports proxy-weighted conservative downscaling for supported area inventories.
GFAS area inventories are not supported. This page explains how to configure it. Implementation details and dataset legends are collected in the
[Developer reference](#developer-reference) at the end.

## Index

- [HERMES\_GR Downscaling](#hermes_gr-downscaling)
  - [Index](#index)
  - [Overview](#overview)
  - [How to configure](#how-to-configure)
    - [1. Point the configuration to the catalogue](#1-point-the-configuration-to-the-catalogue)
    - [2. Define proxies in the YAML catalogue](#2-define-proxies-in-the-yaml-catalogue)
    - [3. Select proxies in the cross table](#3-select-proxies-in-the-cross-table)
  - [Proxy types](#proxy-types)
    - [raster\_numerical](#raster_numerical)
    - [raster\_categorical](#raster_categorical)
    - [raster\_numerical\_categorized](#raster_numerical_categorized)
    - [vector\_point](#vector_point)
    - [vector\_line](#vector_line)
    - [vector\_polygon](#vector_polygon)
  - [Full example: CAMS-REG-AP GNFR sectors](#full-example-cams-reg-ap-gnfr-sectors)
  - [Input file requirements](#input-file-requirements)
    - [Raster files](#raster-files)
    - [Vector files](#vector-files)
  - [Validation and fallback](#validation-and-fallback)
  - [Proxy diagnostics](#proxy-diagnostics)
    - [How to generate it](#how-to-generate-it)
    - [Output file](#output-file)
  - [Developer reference](#developer-reference)
    - [NES call](#nes-call)
    - [How weights are computed](#how-weights-are-computed)
    - [Caching and limitations](#caching-and-limitations)
    - [Proxy name rule](#proxy-name-rule)
    - [Tested GNFR configuration](#tested-gnfr-configuration)
    - [Reference datasets](#reference-datasets)

## Overview

Downscaling redistributes the emissions of each source inventory cell over the destination grid
using spatial proxies. A proxy describes *where* emissions go (relative spatial weights); it never
changes *how much*: the emission total (or total flux) of each source cell is conserved.

Two inputs are involved:

- the **proxy catalogue** (YAML): named definitions of spatial datasets and how to read them;
- the **cross table** (`proxy` column): for each inventory and sector, an ordered list of catalogue
  names to use.

For each source cell, the first listed proxy with usable positive weight in that cell distributes
the whole cell total. If no listed proxy has usable weight there, plain area-conservative
interpolation is used. Rows without proxies keep the existing area-based behaviour.

## How to configure

### 1. Point the configuration to the catalogue

Add the `proxy_catalogue` option to the INI/CONF file:

```ini
[DOWNSCALING]
proxy_catalogue = <input_dir>/conf/proxies.yml
```

It can also be given on the command line, which overrides the INI/CONF value:

```bash
mpirun -np 15 hermes_gr --my-config hermes.ini --proxy_catalogue proxies.yml
```

Paths in the catalogue support the `<input_dir>` and `<data_path>` placeholders. Relative paths
follow the process working directory, so prefer absolute paths or placeholders. Input files are not
downloaded automatically.

### 2. Define proxies in the YAML catalogue

The root key is `PROXIES`. Each entry maps a user-defined name to a definition with a `type` and the
fields of that type (see [Proxy types](#proxy-types)):

```yaml
PROXIES:
  population:
    type: raster_numerical
    path: <data_path>/GHS_POP_E2020_GLOBE_R2023A_54009_1000_V1_0.tif
```

Proxy names must start with a letter and contain only letters, digits and underscores (e.g.
`population`, `urban_pop2020`). Names are **case-sensitive** and must be unique; lowercase names are
recommended. A catalogue may contain proxies that no inventory uses.

### 3. Select proxies in the cross table

Add a `proxy` column (alias `proxies`; use only one) to the emission inventory cross table. Each row
lists catalogue names in priority order, separated by commas:

```csv
ei;sector;proxy
INVENTORY;industry;industrial_facilities, industrial_land_use, population
INVENTORY;residential;population
```

All the other required cross-table columns are still needed. The list is a **priority order, not a
blend**; per source cell:

1. try the first proxy;
2. if it has usable positive weight in the cell, it distributes the whole cell total;
3. otherwise try the next proxy;
4. if no proxy has usable weight, use plain area-conservative interpolation.

Parts of a source cell not covered by the selected proxy receive nothing from lower-priority
proxies.

## Proxy types

| Type | Weights come from |
| :--- | :---------------- |
| [raster_numerical](#raster_numerical) | Values of a numerical raster. |
| [raster_categorical](#raster_categorical) | Area of selected categories of a categorical raster. |
| [raster_numerical_categorized](#raster_numerical_categorized) | Numerical raster values, only where a categorical raster has selected categories. |
| [vector_point](#vector_point) | Points, with an optional total per point. |
| [vector_line](#vector_line) | Lines, with an optional value per unit length. |
| [vector_polygon](#vector_polygon) | Polygons, with an optional value per unit area. |

Rasters are GeoTIFF files and vectors are GeoJSON files (see
[Input file requirements](#input-file-requirements)).

### raster_numerical

| Field | Requirement | Description |
| :---- | :---------- | :---------- |
| `type` | **REQUIRED** | `raster_numerical` |
| `path` | **REQUIRED** | Numerical GeoTIFF with the spatial weights. |

```yaml
ghsl_population:
  type: raster_numerical
  path: <data_path>/GHS_POP_E2020_GLOBE_R2023A_54009_100_V1_0.tif
```

### raster_categorical

| Field | Requirement | Description |
| :---- | :---------- | :---------- |
| `type` | **REQUIRED** | `raster_categorical` |
| `path` | **REQUIRED** | Categorical GeoTIFF. |
| `categories` | **REQUIRED** | Non-empty list of integer pixel codes to keep. |

```yaml
corine_industrial_land_use:   # CORINE pixel value 3 = thematic class 121
  type: raster_categorical
  path: <data_path>/U2018_CLC2018_V2020_20u1.tif
  categories: [3]
```

Use the codes actually stored in the file. For example, the CORINE GeoTIFF stores pixel values 1–44,
not thematic codes such as 121 (see [Reference datasets](#reference-datasets)).

### raster_numerical_categorized

| Field | Requirement | Description |
| :---- | :---------- | :---------- |
| `type` | **REQUIRED** | `raster_numerical_categorized` |
| `path_numerical` | **REQUIRED** | Numerical GeoTIFF with the spatial weights. |
| `path_categorical` | **REQUIRED** | Categorical GeoTIFF used as a keep-mask. |
| `categories` | **REQUIRED** | Non-empty list of integer codes selecting where numerical values are used. |

```yaml
urban_population:             # GHS-SMOD urban centre, dense and semi-dense clusters
  type: raster_numerical_categorized
  path_numerical: <data_path>/GHS_POP_E2020_GLOBE_R2023A_54009_1000_V1_0.tif
  path_categorical: <data_path>/GHS_SMOD_E2020_GLOBE_R2023A_54009_1000_V1_0.tif
  categories: [30, 23, 22]
```

> **Requirement:** the categorical and numerical rasters must match pixel by pixel (1:1): same CRS,
> geotransform (origin, pixel size and orientation) and number of rows and columns. NES never
> reprojects or resamples them; if the grids differ, the run stops with an error. Prepare the
> numerical raster on the categorical grid beforehand (e.g. with `gdalwarp`), using a resampling
> method suited to its values.

### vector_point

| Field | Requirement | Description |
| :---- | :---------- | :---------- |
| `type` | **REQUIRED** | `vector_point` |
| `path` | **REQUIRED** | GeoJSON with `Point` features. |
| `weight_column` | **OPTIONAL** | Property with the **total** per point (e.g. emissions, capacity). Default `weight`. |

```yaml
corso_power_plants:
  type: vector_point
  path: <data_path>/corso_power_plants.geojson
  weight_column: co2_kty
```

### vector_line

| Field | Requirement | Description |
| :---- | :---------- | :---------- |
| `type` | **REQUIRED** | `vector_line` |
| `path` | **REQUIRED** | GeoJSON with `LineString` or `MultiLineString` features. |
| `weight_column` | **OPTIONAL** | Property with the value **per unit length** (e.g. traffic per metre of road), not a total per feature. Default `weight`. |

```yaml
osm_roads_spain:
  type: vector_line
  path: <data_path>/osm_roads_spain.geojson
  weight_column: weight
```

### vector_polygon

| Field | Requirement | Description |
| :---- | :---------- | :---------- |
| `type` | **REQUIRED** | `vector_polygon` |
| `path` | **REQUIRED** | GeoJSON with `Polygon` or `MultiPolygon` features. |
| `weight_column` | **OPTIONAL** | Property with the value **per unit area**; NES multiplies it by the intersected area. To use a total per polygon, divide it by the polygon area first. Default `weight`. |

```yaml
osm_airports_spain:
  type: vector_polygon
  path: <data_path>/osm_airports_spain.geojson
  weight_column: weight
```

For all vector types, if the `weight_column` property is absent from the file, every feature gets a
weight of 1. Weights are relative: only their ratios inside the same source cell matter.

## Full example: CAMS-REG-AP GNFR sectors

This example downscales the CAMS-REG-AP v8.1 inventory (0.1° × 0.05° grid) to a 0.01° grid around
Barcelona for four GNFR (Gridded Nomenclature For Reporting) sectors. It is a tested setup, not a
recommended default. The complete tested configuration is in the
[Developer reference](#tested-gnfr-configuration).

Catalogue (`proxies.yml`):

```yaml
PROXIES:
  corso_power_plants:
    type: vector_point
    path: <data_path>/downscaling_proxies/corso_ps/corso_power_plants.geojson
    weight_column: co2_kty
  osm_roads_spain:
    type: vector_line
    path: <data_path>/downscaling_proxies/road_transport/osm_roads_spain.geojson
    weight_column: weight
  osm_airports_spain:
    type: vector_polygon
    path: <data_path>/downscaling_proxies/airports/osm_airports_spain.geojson
    weight_column: weight
  ghsl_population:
    type: raster_numerical
    path: <data_path>/downscaling_proxies/ghsl_population/GHS_POP_E2020_GLOBE_R2023A_54009_100_V1_0.tif
  corine_industrial_land_use:       # CLC 121
    type: raster_categorical
    path: <data_path>/downscaling_proxies/corine_land_use/U2018_CLC2018_V2020_20u1.tif
    categories: [3]
  corine_roads_land_use:            # CLC 122
    type: raster_categorical
    path: <data_path>/downscaling_proxies/corine_land_use/U2018_CLC2018_V2020_20u1.tif
    categories: [4]
  corine_airports_land_use:         # CLC 124
    type: raster_categorical
    path: <data_path>/downscaling_proxies/corine_land_use/U2018_CLC2018_V2020_20u1.tif
    categories: [6]
```

Cross table (`proxy` column; other columns omitted):

| GNFR sector | Description | `proxy` |
| :---------- | :---------- | :------ |
| A | Public power | `corso_power_plants, corine_industrial_land_use, ghsl_population` |
| C | Other stationary combustion | `ghsl_population` |
| F1–F3 | Road transport, exhaust | `osm_roads_spain, corine_roads_land_use` |
| H | Aviation | `osm_airports_spain, corine_airports_land_use` |

The most specific proxies (facilities, roads, airports) come first; land-use and population rasters
cover the cells without such features; cells covered by none use plain area weights.

## Input file requirements

### Raster files

| Item | Requirement |
| :--- | :---------- |
| Format | GeoTIFF with CRS and geotransform. Only band 1 is read. |
| Numerical values | Relative weights. NoData, non-finite, zero and negative values give no weight. Units are not configured. |
| Categorical values | Integer codes in the file's actual encoding. Do not list the NoData code in `categories`. |
| Resolution | Any; NES intersects pixels with the source and destination cells. |
| Paired rasters | For `raster_numerical_categorized`, both rasters must have exactly the same grid (see [above](#raster_numerical_categorized)). |

Numerical pixel values are weighted by the area each pixel shares with the source cell. On an
equal-area raster (e.g. GHS-POP), this treats each value as a total spread uniformly over its pixel.

### Vector files

GeoJSON `FeatureCollection` with geometries of the configured type (`Point` only, not `MultiPoint`,
for points). Vectors are reprojected to the grid CRS when the file declares a CRS. Features with a
missing, non-finite, zero or negative weight are ignored. Other properties are allowed.

```json
{
  "type": "FeatureCollection",
  "features": [
    {"type": "Feature", "properties": {"weight": 2}, "geometry": {"type": "Point", "coordinates": [2.1, 41.4]}},
    {"type": "Feature", "properties": {"weight": 1}, "geometry": {"type": "Point", "coordinates": [2.2, 41.5]}}
  ]
}
```

## Validation and fallback

- The catalogue is rejected if `PROXIES` is missing, a name is invalid or duplicated, a type is
  unknown, a required field is missing or empty, or a category list is invalid.
- Unknown proxy names in the cross table are rejected (names are case-sensitive).
- File-reading errors stop the run; they do not trigger fallback.
- A `raster_numerical_categorized` proxy whose two rasters do not match 1:1 stops the run.
- Fallback to the next proxy or to plain area weights is **silent**. A proxy whose categories never
  occur in the raster (e.g. `categories: [121]` on the original CORINE file), or whose vector file
  has no features in the domain, is valid but has no effect. Check the output if a proxy seems
  ignored, or write the [proxy diagnostics](#proxy-diagnostics) file.

## Proxy diagnostics

Because fallback is silent, HERMES_GR can write an auxiliary NetCDF file showing which method was
used to downscale each source inventory cell: one of the configured proxies or the plain-area
fallback. It requires the NES version with proxy diagnostics support.

### How to generate it

Diagnostics are written only in DEBUG mode. Set `log_level = 5` in the `[GENERAL]` section of the
configuration file (or pass `--log_level 5` on the command line):

```ini
[GENERAL]
log_level = 5
```

The file is written only for inventories and sectors with proxies, and only while the weight matrix
is **calculated**. If a proxy weight matrix already exists in the auxiliary directory, it is reused
without diagnostics and NES prints a warning. Delete that weight matrix and run again to write both
files.

### Output file

The file is written in the auxiliary files directory, next to its weight matrix, with the same
name suffix: `Weight_Matrix_<inventory><suffix>.nc` →
`Proxy_Diagnostics_<inventory><suffix>.nc`. It is on the **source (inventory) grid**, cropped to
the smallest rectangle of source cells that cover the destination domain, and contains:

| Variable | Description |
|----------|-------------|
| `proxy_code` | Method selected for each source cell: `1..N` = proxy in the configured priority order, `0` = plain-area fallback (no listed proxy had usable weight), `-1` = cell inside the cropped rectangle but outside the destination domain (not evaluated). |
| `source_fid` | Original source grid cell identifier (`row * n_columns + column` on the full source grid). |

`proxy_code` is dimensionless and self-describing: its `flag_values`/`flag_meanings` attributes
(CF convention) and the `legend` attribute (e.g. `0-area_fallback, 1-corso_power_plants,
2-osm_roads_spain`) map each code to the catalogue proxy names. The file has a single dummy time
step (2000-01-01) and level, and can be opened directly in tools such as ncview or Panoply.

---

## Developer reference

> This section is for developers and advanced users. Users configure proxies through the YAML
> catalogue and the cross table only.

### NES call

HERMES_GR converts the selected catalogue entries into an ordered NES priority list
(`to_nes_proxies` in `hermes_gr/config/proxy_catalogue.py`) and creates a conservative weight matrix
in `EmissionInventory.init_regrid`. Proxy-weighted downscaling is available only for supported area inventories. GFAS area inventories
are unsupported at every frequency; GFAS point inventories remain supported. For example, the selection `urban_population, osm_roads_spain, corso_power_plants` is
equivalent to:

```python
proxies = [
    (
        "raster_categorical_numerical",
        (
            "<data_path>/GHS_SMOD_E2020_GLOBE_R2023A_54009_1000_V1_0.tif",  # categorical
            "<data_path>/GHS_POP_E2020_GLOBE_R2023A_54009_1000_V1_0.tif",  # numerical
        ),
        [30, 23, 22],
    ),
    ("lines", "<data_path>/osm_roads_spain.geojson", None, "weight"),
    ("points", "<data_path>/corso_power_plants.geojson", None, "co2_kty"),
]
weight_matrix = emissions.interpolate_horizontal(
    grid,
    weight_matrix_path=weight_matrix_path,
    kind="Conservative",
    only_create_wm=True,
    flux=True,
    proxy=proxies,
    write_proxy_diagnostics=hermes_gr.DEBUG,  # only when proxies are selected
    proxy_names=["urban_population", "osm_roads_spain", "corso_power_plants"],
)
emissions = emissions.interpolate_horizontal(grid, kind="Conservative", wm=weight_matrix, flux=True)
```

Raster entries are `(type, path, categories)` tuples (`categories=None` for `raster`); vector
entries are `(type, path, None, weight_column)` tuples. HERMES_GR substitutes `<data_path>` when it
loads the catalogue. Catalogue types map to NES types as follows: `raster_numerical` → `raster`,
`raster_categorical` → `raster_categorical`, `raster_numerical_categorized` →
`raster_categorical_numerical`, `vector_point` → `points`, `vector_line` → `lines`, `vector_polygon`
→ `polygons`. `double_proxy` is not supported for interpolation.

### How weights are computed

Within each source cell, weights are normalized so that the cell total is conserved:

- **Numerical raster:** pixel value × area shared with the source cell.
- **Categorical raster:** area of the selected categories in the source cell.
- **Categorized numerical raster:** as numerical, only on pixels with a selected category. The
  numerical raster is read over exactly the same window as the categorical one; a grid mismatch
  raises a `ValueError` (no reprojection or resampling).
- **Points:** weight of each point, assigned to the destination cell containing it.
- **Lines:** weight × geodesic length inside the source cell, split among destination cells by
  length.
- **Polygons:** weight × intersected area, split among destination cells by area. Overlapping
  polygons add up.

A default weight of 1 therefore means an equal total per point, a uniform value per unit length for
lines and a uniform value per unit area for polygons; it does not mean equal emissions per
destination cell. The same conservative mass weights are used for the proxy and plain-area parts,
then converted to flux weights (`w_flux = w_mass * A_src / A_dst`) when required.

### Caching and limitations

- Proxy-weighted weight matrices and regridded emissions use auxiliary filenames separate from the
  no-proxy files. Changing proxy definitions or their order changes the cache key; changing the
  *contents* of a proxy file at the same path does not. Remove the proxy-specific auxiliary files to
  force a rebuild.
- Point proxies assign each point to one source cell and one destination cell. On non-aligned grids,
  an overlap between point-assigned destinations and plain-area fallback destinations can raise an
  error rather than discard emissions. Use aligned or nested grids.
- `--proxy_catalog` currently works only because the argument parser accepts unambiguous prefixes;
  it is not a documented alias. Use `--proxy_catalogue`.
- Inline catalogues are not supported.

### Proxy name rule

Names must match `^[A-Za-z][A-Za-z0-9_]*$`: a letter (`A`–`Z`, `a`–`z`) first, then any number of
letters, digits or underscores. Valid: `population`, `Urban_Population`, `crop2020`. Invalid:
`2020_population` (starts with a digit), `_population` (starts with an underscore),
`urban population` (contains a space). `population`, `Population` and `POPULATION` are different
names.

### Tested GNFR configuration

The HERMES_GR downscaling tests distribute CAMS-REG-AP v8.1 (reference year 2024, regular
0.1° lon × 0.05° lat) to a regular 0.01° grid around Barcelona (1.5–2.5° E, 41.0–41.75° N). Variants
move the destination origin by 0.02°–0.08° and shrink the domain so that its edge cuts source cells;
the 0.01° cells remain nested in the source cells. All rows are area inventories.

| GNFR sector | Description | Proxy priority list |
| :---------- | :---------- | :------------------ |
| A | Public power | `corso_power_plants, corine_industrial_land_use, ghsl_population` |
| B | Industry | `eidp_manufacturing, corine_industrial_land_use` |
| C | Other stationary combustion | `ghsl_population` |
| D | Fugitives | `corine_industrial_urban_land_use` |
| E | Solvents | `ghsl_population, corine_industrial_urban_land_use` |
| F1–F3 | Road transport, exhaust | `osm_roads_spain, corine_roads_land_use` |
| F4 | Road transport, non-exhaust | PM: `osm_roads_spain, corine_roads_land_use`; NMVOC/CH4: `ghsl_population, corine_roads_land_use` |
| G | Shipping | `emodnet_ship_lanes` |
| H | Aviation | `osm_airports_spain, corine_airports_land_use` |
| I | Off-road | `corine_industrial_land_use, corine_urban_land_use` |
| J | Waste | `eidp_waste, corine_landfills_land_use, corine_industrial_urban_land_use` |
| K | Agriculture, livestock | `corine_livestock_land_use` |
| L | Agriculture, other | `corine_fertilisers_land_use` |

Proxies used in addition to those of the [full example](#full-example-cams-reg-ap-gnfr-sectors):

```yaml
PROXIES:
  eidp_manufacturing:
    type: vector_point
    path: <data_path>/downscaling_proxies/eidp/eidp_manufacturing.geojson
    weight_column: weight
  eidp_waste:
    type: vector_point
    path: <data_path>/downscaling_proxies/eidp/eidp_waste.geojson
    weight_column: weight
  emodnet_ship_lanes:
    type: raster_numerical
    path: <data_path>/downscaling_proxies/emodnet_routedensitymap/wid1000012-all_traffic-all_europe-yearly-20240101000000_20241231235959-tdm-grid.tif
  corine_urban_land_use:            # 111, 112
    type: raster_categorical
    path: <data_path>/downscaling_proxies/corine_land_use/U2018_CLC2018_V2020_20u1.tif
    categories: [1, 2]
  corine_industrial_urban_land_use: # 111, 112, 121
    type: raster_categorical
    path: <data_path>/downscaling_proxies/corine_land_use/U2018_CLC2018_V2020_20u1.tif
    categories: [1, 2, 3]
  corine_landfills_land_use:        # 132
    type: raster_categorical
    path: <data_path>/downscaling_proxies/corine_land_use/U2018_CLC2018_V2020_20u1.tif
    categories: [8]
  corine_livestock_land_use:        # 231, 242, 243, 244
    type: raster_categorical
    path: <data_path>/downscaling_proxies/corine_land_use/U2018_CLC2018_V2020_20u1.tif
    categories: [18, 20, 21, 22]
  corine_fertilisers_land_use:      # 211-213, 221-223, 231, 241-243
    type: raster_categorical
    path: <data_path>/downscaling_proxies/corine_land_use/U2018_CLC2018_V2020_20u1.tif
    categories: [12, 13, 14, 15, 16, 17, 18, 19, 20, 21]
```

Test files (properties read from the files; provenance from the processing scripts stored next to
each file):

| Proxy | Source and processing | Weight (`weight_column`) | Format |
| :---- | :-------------------- | :----------------------- | :----- |
| `corso_power_plants` | CORSO point-source inventory v2.6, `sector == "power"` | `co2_kty`: CO2 emission of the plant (kt/year) | 13 892 `Point`, EPSG:4326 |
| `eidp_manufacturing` | EEA Industrial Reporting (E-PRTR/IED) v16, reporting year 2024, E-PRTR sectors 2, 3, 4 and 6 | `weight`: CO2 released to air, scaled by 1/1000 (t/year) | 614 `Point`, EPSG:4326 |
| `eidp_waste` | Same database, sector "Waste and wastewater management" | `weight`: CH4 released to air (kg/year) | 601 `Point`, EPSG:4326 |
| `osm_roads_spain` | OpenStreetMap extract (Geofabrik, Spain, 2026-10-06), motorway to tertiary and local roads | `weight`: relative traffic per unit length by road class, after Mu et al. (2022): motorway and trunk 1, primary 0.5, secondary 0.3, tertiary 0.1, local/residential 0.05 | 2 137 533 `LineString`, EPSG:4326 |
| `osm_airports_spain` | OpenStreetMap `aeroway = aerodrome` polygons of the AENA network | `weight`: AENA 2024 aircraft operations per airport | 33 `MultiPolygon`, EPSG:4326 |

| Proxy | Source | CRS | Resolution | Data type | NoData |
| :---- | :----- | :-- | :--------- | :-------- | :----- |
| `ghsl_population` | GHS-POP R2023A, epoch 2020 | World Mollweide (`ESRI:54009`) | 100 m | float64 | -200 |
| `emodnet_ship_lanes` | EMODnet Human Activities, EMSA route density, all traffic, 2024 yearly | ETRS89 / LAEA Europe (`EPSG:3035`) | 1 km | int16 | -9999 |
| `corine_*` | CORINE Land Cover 2018 (V2020_20u1) | ETRS89 / LAEA Europe (`EPSG:3035`) | 100 m | int8 | -128 |

Refences on methodology:
- [Emodnet ship lanes](https://www.emodnet-humanactivities.eu/documents/Vessel%20density%20maps_method_v1.5.pdf)
- [Global Human Settlement - Copernicus](https://human-settlement.emergency.copernicus.eu/documents/GHSL_Data_Package_2023.pdf?t=1727170839)

Notes:

- Zero-weight features are ignored: 267 CORSO power plants (`co2_kty = 0`), 2 facilities in each
  EIDP file and 1 airport. A source cell containing only such features falls back to the next proxy.
- Weights only need to be comparable within one file, so different units across files (kt/year,
  t/year, kg/year, operations) are harmless.
- `osm_roads_spain.geojson` is 934 MB. NES reads only the features inside the domain bounding box,
  but the file is still scanned. For a domain inside Catalonia, `osm_roads_catalonia.geojson`
  (122 MB) contains the same roads.
- The EMODnet and GHS rasters are on equal-area grids, so their values act as relative weights per
  pixel. NoData pixels are masked automatically.
- The CORINE file stores pixel values 1–44 and 48 as int8: thematic codes such as 121 select no
  pixel, and codes above 127 cannot be stored.
- The airport `weight` is a total per airport, but polygon weights are multiplied by area. With one
  airport per source cell this has no effect; if two airports share a source cell, the larger one is
  over-weighted by its area. Divide the operations by the airport area to treat them as a total.

### Reference datasets

The datasets below are used in the examples. They are not downloaded or selected automatically. The
1 km files were downloaded on **11 April 2025**. Verify CRS, transform, dimensions and legend from
the actual files.

| Use | Filename | CRS | Resolution | Values | NoData | Source |
| :-- | :------- | :-- | :--------- | :----- | :----- | :----- |
| Population | `GHS_POP_E2020_GLOBE_R2023A_54009_1000_V1_0.tif` (also `_100_` at 100 m) | World Mollweide (`ESRI:54009`) | 1 km | Inhabitants per pixel (float) | -200 | [GHS-POP R2023A](https://human-settlement.emergency.copernicus.eu/ghs_pop2023.php) |
| Land use | `U2018_CLC2018_V2020_20u1.tif` | ETRS89 / LAEA Europe (`EPSG:3035`) | 100 m | Pixel indices 1–44 | -128 | [CORINE Land Cover 2018](https://land.copernicus.eu/en/products/corine-land-cover/clc2018) |
| Urbanisation | `GHS_SMOD_E2020_GLOBE_R2023A_54009_1000_V1_0.tif` | World Mollweide (`ESRI:54009`) | 1 km | Level-2 settlement codes | -200 | [GHS-SMOD R2023A](https://human-settlement.emergency.copernicus.eu/ghs_smod2023.php) |
| Crops | `EU_CropMap_22_v1_stratum_EU27-HR.tif` | Check file metadata | 10 m | Crop codes | Check file metadata | [EUCROPMAP 2022](https://data.jrc.ec.europa.eu/dataset/555e5d1d-1aae-4320-a716-2e6d18aa1e7c) |

GHS-POP values are inhabitants per pixel, not densities. The supplied GHS-SMOD file is version V1_0;
newer documentation also lists V2_0, so verify the legend of the file actually used.

**CORINE 2018 pixel values** (use these in `categories`, not the thematic codes, unless the raster
was recoded). Sources: [CLC product user manual, Table
3](https://land.copernicus.eu/en/technical-library/clc-product-user-manual/@@download/file) and
[nomenclature](https://land.copernicus.eu/content/corine-land-cover-nomenclature-guidelines/html/index.html).
Value 48 is thematic code 999 (NoData for Andorra); treat missing-data codes as absent support.

| Pixel | CLC | Class | Pixel | CLC | Class |
| :---- | :-- | :---- | :---- | :-- | :---- |
| 1 | 111 | Continuous urban fabric | 23 | 311 | Broad-leaved forest |
| 2 | 112 | Discontinuous urban fabric | 24 | 312 | Coniferous forest |
| 3 | 121 | Industrial/commercial units and public facilities | 25 | 313 | Mixed forest |
| 4 | 122 | Road/rail networks and associated land | 26 | 321 | Natural grassland |
| 5 | 123 | Ports | 27 | 322 | Moors/heathland |
| 6 | 124 | Airports | 28 | 323 | Sclerophyllous vegetation |
| 7 | 131 | Extraction sites | 29 | 324 | Transitional woodland/shrub |
| 8 | 132 | Dump sites | 30 | 331 | Beaches/dunes/sand |
| 9 | 133 | Construction sites | 31 | 332 | Bare rock |
| 10 | 141 | Urban green areas | 32 | 333 | Sparse vegetation |
| 11 | 142 | Sport/leisure facilities | 33 | 334 | Burnt areas |
| 12 | 211 | Non-irrigated arable land | 34 | 335 | Glaciers/perpetual snow |
| 13 | 212 | Permanently irrigated arable land | 35 | 411 | Inland marshes |
| 14 | 213 | Rice fields | 36 | 412 | Peatbogs |
| 15 | 221 | Vineyards | 37 | 421 | Salt marshes |
| 16 | 222 | Fruit trees and berry plantations | 38 | 422 | Salines |
| 17 | 223 | Olive groves | 39 | 423 | Intertidal flats |
| 18 | 231 | Pastures | 40 | 511 | Water courses |
| 19 | 241 | Annual crops with permanent crops | 41 | 512 | Water bodies |
| 20 | 242 | Complex cultivation patterns | 42 | 521 | Coastal lagoons |
| 21 | 243 | Agricultural land with substantial natural vegetation | 43 | 522 | Estuaries |
| 22 | 244 | Agroforestry | 44 | 523 | Sea/ocean |

Class 121 is not exclusively industrial; see its
[definition](https://land.copernicus.eu/content/corine-land-cover-nomenclature-guidelines/html/index-clc-121.html).

**GHS-SMOD level-2 codes** (not level-1 codes 1, 2, 3). Sources: [product
page](https://human-settlement.emergency.copernicus.eu/ghs_smod2023.php) and [GHSL Data Package
2023](https://human-settlement.emergency.copernicus.eu/documents/GHSL_Data_Package_2023.pdf?t=1683540422).

| Code | Class | Code | Class |
| :--- | :---- | :--- | :---- |
| 30 | Urban centre | 13 | Rural cluster |
| 23 | Dense urban cluster | 12 | Low-density rural |
| 22 | Semi-dense urban cluster | 11 | Very-low-density rural |
| 21 | Suburban/peri-urban | 10 | Water |

The `urban_population` example keeps codes 30, 23 and 22 and excludes 21; other selections are
possible.

**EUCROPMAP 2022 codes.** Source: [official QML
legend](https://jeodpp.jrc.ec.europa.eu/ftp/jrc-opendata/EUCROPMAP/2022/EuroCropMap2022.qml). Values
at or below 0 are rendered transparent; confirm missing-value semantics from the file metadata.

| Code | Class | Code | Class |
| :--- | :---- | :--- | :---- |
| 100 | Artificial surfaces | 230 | Other non-permanent industrial crops |
| 211 | Common wheat | 231 | Sunflower |
| 212 | Durum wheat | 232 | Rape/turnip rape |
| 213 | Barley | 233 | Soya |
| 214 | Rye | 240 | Dry pulses |
| 215 | Oats | 250 | Fodder crops (cereals and legumes) |
| 216 | Maize | 290 | Bare arable land |
| 217 | Rice | 300 | Woodland/shrubland, including permanent crops |
| 218 | Triticale | 500 | Grasslands |
| 219 | Other cereals | 600 | Bare land/lichens/moss |
| 221 | Potatoes | 700 | Water |
| 222 | Sugar beet | 800 | Wetlands |
| 223 | Other root crops | | |

Cereals are codes 211–219. Code 300 combines woodland, shrubland and permanent crops and cannot
isolate fruit trees.
