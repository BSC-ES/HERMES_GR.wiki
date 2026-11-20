# HERMES_GR Regional Emission Rescaling

Regional emission rescaling allows HERMES_GR to adjust selected area emission inventories so that their yearly or monthly totals match user-provided totals for one or more regions.

The implementation is located in the HERMES_GR source code at:

```text
hermes_gr/modules/rescaling/rescaling.py
```

## Purpose

This functionality is intended for cases where an emission inventory provides a spatial distribution, but the user wants the total emissions for selected regions, sectors, and pollutants to match an external local estimate.

The rescaling is applied only to emission inventories with `source_type = area`. Each `ei` and `sector` pair present in the local totals CSV determines whether that inventory sector is rescaled.

The factors are calculated after `prepare_input_emissions()`, using emissions that have already been regridded or read from auxiliary files. The calculated factors are then applied through `ReScaling.apply_factors()`.

## Configuration Options

Regional rescaling is activated by setting the rescaling arguments in the `RESCALING` section of the HERMES_GR configuration file.

| Option | Description |
| :----- | :---------- |
| `rescaling_geometries` | Path to the shapefile or GeoJSON file containing the regions used for the rescaling. |
| `rescaling_geometries_attribute` | Attribute in `rescaling_geometries` that contains the region name or identifier. |
| `rescaling_local_total_emissions` | CSV file or path template with local totals by region, emission inventory, sector, units, and pollutant. |
| `rescaling_everything` | Boolean option that controls whether factors are applied regionally or to the full inventory field. |
| `rescaling_regions` | Comma-separated region names to rescale. Empty, omitted or `ALL` selects all regions in the local totals CSV. |
| `rescaling_allow_partial_regions` | Default `False`: stop if selected regions are not fully inside the domain. Set `True` to continue with a warning and scale in-domain emissions to full regional local totals. |

Example:

```ini
[RESCALING]
rescaling_geometries = /gpfs/scratch/bsc32/bsc032538/tmp/gadm41_ESP_shp/gadm41_ESP_4.shp
rescaling_geometries_attribute = NAME_4
rescaling_local_total_emissions = /gpfs/scratch/bsc32/bsc032538/HERMES/HERMES_data/hermesv3_gr/rescaling/local_totals_<date>.csv
rescaling_everything = False
rescaling_regions = ALL
rescaling_allow_partial_regions = False
```

The configuration is considered incomplete if any of the following options is missing:

- `rescaling_geometries`
- `rescaling_geometries_attribute`
- `rescaling_local_total_emissions`

Region selection examples:

```ini
# All regions in the local totals CSV (also the default when empty or omitted)
rescaling_regions = ALL

# Milano only
rescaling_regions = Milano

# Selected regions
rescaling_regions = Milano, Lecco, Monza Brianza
```

Names must match the `Region` column exactly. Spaces around comma-separated names are ignored; spaces within names are preserved. Unknown names raise an explicit error. `ALL` cannot be combined with region names, and `OTHERS` is reserved for the internal mask.

The selection applies to every sector, but each sector is rescaled only in selected regions for which it has local totals. A sector with no selected-region rows is left unchanged. With `rescaling_everything = True`, only one region can be selected; its factor is applied to the complete inventory field.

The shared auxiliary mask contains all regions in the selected CSV, including regions excluded by `rescaling_regions`. Changing the region selection alone therefore does not require regenerating a complete mask.

By default (`rescaling_allow_partial_regions = False`), every selected region must be completely inside the simulation domain. Before calculating factors, HERMES_GR compares the complete region geometries with the global grid-cell footprint in a common coordinate system. This check also runs when an auxiliary mask is reused. Regions excluded by `rescaling_regions` do not need to be inside the domain.

If any selected regions are partially covered or completely outside, execution stops with an error reporting the number of selected regions, the number affected and their names, for example:

```text
Of the 12 selected rescaling regions, 10 are not completely inside the simulation domain: [A, B, C, ...].
```

Expand the simulation domain or exclude these regions using `rescaling_regions`. Deleting the auxiliary mask alone cannot resolve partial domain coverage.

To explicitly allow incomplete coverage, configure:

```ini
rescaling_allow_partial_regions = True
```

The run then continues with a warning listing affected regions. Factors are still calculated from in-domain inventory totals and full regional local totals; no adjustment is made for the fraction of the region outside the domain. This can overestimate emissions within the domain. Regions with zero inventory totals retain the existing zero-factor behavior. Missing or invalid geometries and other rescaling errors still stop execution.

## Local Totals CSV Format

The local totals CSV must contain one row per region, emission inventory, and sector. The minimum required header is:

```text
Region,ei,sector,units,co,nox_no2,so2,nh3,pm10,pm25,...
```

Example:

```csv
Region,ei,sector,units,co,nox_no2,so2
Barcelona,CAMS-REG-AP_v221,gnfr_A,t/year,5,5,5
Girona,CAMS-REG-AP_v221,gnfr_A,kg/year,5000,5000,5000
```

The CSV columns are interpreted as follows:

| Column | Description |
| :----- | :---------- |
| `Region` | Region name or identifier. Internally, this column is renamed to `region_id`. Values must match the configured geometry attribute. |
| `ei` | Emission inventory name to rescale. |
| `sector` | Sector name to rescale. |
| `units` | Units of the local totals. Valid values depend on the inventory frequency. |
| Pollutant columns | Remaining columns are interpreted as pollutant names. |

Supported temporal conventions:

| Inventory `frequency` | Accepted local-total units | Internal comparison period |
| :-------------------- | :------------------------- | :------------------------- |
| `yearly` | `kg/year`, `t/year` | `kg/year` |
| `monthly` | `kg/month`, `t/month` | `kg/month` |

Values in tonnes are converted internally to kilograms by multiplying by 1000. HERMES_GR stops early if a local totals file contains incompatible units for the selected inventory and sector, for example `t/year` for a `monthly` inventory or `t/month` for a `yearly` inventory.

Empty or NA pollutant values produce a `None` factor for that region and pollutant. In that case, the emissions are not modified for that specific region and pollutant.

## Date-aware Local Totals Paths

`rescaling_local_total_emissions` can be configured as either a fixed CSV path or a date-aware template.

### Date-aware template

```ini
rescaling_local_total_emissions = /path/to/rescaling/local_totals_<date>.csv
```

The `<date>` placeholder is resolved from the simulation date, not from the inventory `ref_year`:

| Inventory `frequency` | Simulation date | Resolved file |
| :-------------------- | :-------------- | :------------ |
| `yearly` | 2026-06-01 | `local_totals_2026.csv` |
| `monthly` | 2026-06-01 | `local_totals_202606.csv` |

If the resolved file does not exist, HERMES_GR replaces `<date>` by `default` and tries:

```text
local_totals_default.csv
```

When this fallback is used, HERMES_GR emits a warning. The default file is still validated against the inventory frequency, so yearly inventories must use `/year` units and monthly inventories must use `/month` units in their matching rows.

### Fixed path

```ini
rescaling_local_total_emissions = /path/to/rescaling/local_totals.csv
```

A fixed path remains supported for backwards compatibility and simple runs. The same CSV is used for all periods. HERMES_GR emits a warning because no date-specific file was selected.

Fixed files may contain rows for several inventories and sectors. Unit compatibility is checked for the selected `ei` and `sector` rows.

### Monthly example

```csv
Region,ei,sector,units,co,nox_no,oc,bc,so2,nh3
Barcelona,CAMS-GLOB-ANT_v21,road_transport,t/month,3,3,3,3,3,3
Girona,CAMS-GLOB-ANT_v21,road_transport,t/month,3,3,3,3,3,3
```

## Regional Mask Auxiliary File

HERMES_GR creates or reuses a regional mask auxiliary file in the configured auxiliary files directory:

```text
ReScaling_RegionsMask.nc
```

The file contains the variable:

```text
rescaling_mask(time, lev, y, x)
```

The mask is stored as `byte` / `np.int8`. Each configured region is represented as one vertical level. The `region_ids` attribute stores the level-to-region mapping using semicolon-separated values:

```text
region_ids = "Barcelona;Girona;OTHERS"
```

This mapping allows region names with spaces or special characters, for example `A Coruña`.

`OTHERS` is used only internally to represent land cells not covered by the configured regions. It is not used to calculate final rescaling factors. Sea cells, or cells without geometry, remain set to `0` in all levels.

The regional mask is always created on the destination grid, after input emissions have been regridded to the simulation domain. This means that the inventory totals used for comparison with local totals are calculated on the same grid where the rescaling factors will be applied.

If a destination cell intersects two geometries, HERMES_GR assigns the cell to the geometry with the largest intersected area. For this reason, the geometries file should ideally include both the regions listed in the local totals CSV and neighbouring regions that should not be rescaled. HERMES_GR internally merges those neighbouring non-rescaled regions into a single geometry object so they are excluded from the regional masks used to calculate rescaled-region totals.

In marine areas there are usually no neighbouring non-rescaled geometries. Therefore, any destination cell that intersects a rescaled-region polygon can be assigned to that region, even if most of the cell is sea.

If the desired behaviour is to include every destination cell that intersects the regions to be rescaled, provide a geometries file containing only those regions. HERMES_GR will then treat the surrounding area as sea. This should be used carefully because it can assign emissions from cells mostly outside the region to the rescaled region.

The auxiliary file is reused after checking its grid decomposition, required metadata and coverage of all regions in the selected local totals CSV. If required regions are missing, execution stops with an error listing them and the mask path. Delete only `ReScaling_RegionsMask.nc` and rerun to regenerate it; other auxiliary files can be reused. Geometry changes are not detected automatically.

## Calculation Method

For each region `r` and pollutant `p`, HERMES_GR calculates the inventory total as:

```text
I[r,p] = sum(E[p,y,x] * cell_area[y,x] * seconds_per_period * mask[r,y,x])
```

Where:

- `E` is the emission field in `kg.m-2.s-1`.
- `cell_area` is the grid-cell area in `m2`.
- `seconds_per_period` is a 365-day year for yearly inventories and the number of seconds in the simulation month for monthly inventories.
- `I` is obtained in `kg/year` for yearly inventories and `kg/month` for monthly inventories.

The regional rescaling factor is then calculated as:

```text
factor[r,p] = local_total[r,p] / inventory_total[r,p]
```

## Factor Rules

The following rules are applied when calculating factors:

| Case | Factor |
| :--- | :----- |
| `local_total` is NA | `None` |
| `local_total` is `0` and `inventory_total` is not `0` | `0` |
| `inventory_total` is `0` or NA | `0` |
| `local_total` is positive and `inventory_total` is `0` | `0`, with a warning |

When `local_total` is positive but the original inventory total is `0`, HERMES_GR emits a warning similar to:

```text
Regional rescaling cannot be applied because the original inventory total is 0...
```

The execution does not stop in this case. This can happen, for example, when a positive local total is provided for shipping or aviation emissions in a region where the input inventory has no port or airport emissions.

If the factor is `None`, emissions are not modified for that region and pollutant.

## Factor Application Modes

### Regional application

When `rescaling_everything = False`, HERMES_GR applies the calculated factors only inside each configured region.

For each pollutant, HERMES_GR creates a spatial factor field initialized to `1`. For every configured region, cells included in the regional mask are replaced by the corresponding regional factor. `OTHERS` and sea cells keep factor `1`.

The emission field is then multiplied by the spatial factor field.

### Whole-inventory application

When `rescaling_everything = True`, HERMES_GR applies the factor from the only configured region to the complete pollutant field.

This mode requires exactly one configured region. If more than one region is configured, HERMES_GR raises a configuration error.

## Debug Outputs

Debug outputs are written when `log_level = 5`, which activates `hermes_gr.DEBUG`.

To run regional emission rescaling in debug mode, set the general log level to `5`:

```ini
[GENERAL]
log_level = 5
```

In debug mode, HERMES_GR writes the following additional diagnostic files in the output directory.

```text
ReScaling_InventoryTotals_<date>.csv
```

This file contains the regional totals calculated from the emission inventory after regridding. It includes `region_id`, `ei`, `sector`, and `units` columns, followed by one column per pollutant. The units match the inventory period: `kg/year` for yearly inventories and `kg/month` for monthly inventories.

```text
ReScaling_Factors_<reference_date>_to_<simulation_date>.csv
```

This file contains the dimensionless regional rescaling factors applied to each pollutant, region, emission inventory, and sector. It includes `region_id`, `ei`, and `sector` columns, followed by one column per pollutant. Each pollutant value is calculated as:

```text
local_total / inventory_total
```

Yearly factor files use `<reference_year>_to_<simulation_year>`, for example:

```text
ReScaling_Factors_2015_to_2026.csv
```

Monthly factor files use `<reference_year><simulation_month>_to_<simulation_year><simulation_month>`, for example:

```text
ReScaling_Factors_201505_to_202605.csv
```

The inventory-total and factor CSV files are shared by all rescaled `ei` and `sector` pairs in the same period. They are not written in normal execution mode.

The regional mask spatial join can also be exported as `ReScaling_RegionsMask_spatial_join.geojson` for deep spatial diagnostics, but this output is disabled by default because the mask workflow has already been validated. To generate it again, re-enable the commented GeoJSON block after the `spatial_join` call in `hermes_gr/modules/rescaling/rescaling.py`.

## Warnings and Errors

HERMES_GR raises an error when:

- The rescaling configuration is incomplete.
- `rescaling_everything = True` and more than one region is configured.
- The local totals CSV does not contain the required columns.
- The `units` column contains an unsupported unit.
- The local totals units are incompatible with the inventory frequency.
- The shapefile or GeoJSON does not contain the configured `rescaling_geometries_attribute`.
- An `ei` and `sector` configured for rescaling has `source_type` different from `area`.
- The regional mask and the emission fields do not have the same spatial shape.

HERMES_GR emits a warning when a positive local total cannot be applied because the original inventory total is `0`.

## Current Limitations

- Regional emission rescaling is currently intended only for area emission inventories.
- `ReScaling_RegionsMask.nc` is reused if it already exists and passes the auxiliary consistency checks against the current grid and required rescaling metadata.
- Yearly inventory totals assume a 365-day year.
- Local totals currently support yearly and monthly periods only.

## Example Configuration

```ini
[GENERAL]
log_level = 3
input_dir = /home/user/HERMES/HERMES_IN
data_path = /home/user/HERMES/datasets
output_dir = /home/user/HERMES/HERMES_OUT
output_name = HERMES_GR_<date>.nc
start_date = 2010/01/01 00:00:00
output_timestep_type = hourly
output_timestep_num = 24
output_timestep_freq = 1
compression_level = 4

[RESCALING]
rescaling_geometries = /gpfs/scratch/bsc32/bsc032538/tmp/gadm41_ESP_shp/gadm41_ESP_4.shp
rescaling_geometries_attribute = NAME_4
rescaling_local_total_emissions = /gpfs/scratch/bsc32/bsc032538/HERMES/HERMES_data/hermesv3_gr/rescaling/local_totals_<date>.csv
rescaling_everything = False
```

## Example local_totals.csv

```csv
Region,ei,sector,units,co,nox_no2,so2
Barcelona,CAMS-REG-AP_v221,gnfr_A,t/year,5,5,5
Girona,CAMS-REG-AP_v221,gnfr_A,kg/year,5000,5000,5000
```
