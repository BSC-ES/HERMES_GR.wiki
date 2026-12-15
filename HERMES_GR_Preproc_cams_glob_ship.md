# CAMS_GLOB_SHIP

Preprocess the CAMS_GLOB_SHIP inventory.

## Syntax

```bash
hermes_gr_preproc CAMS_GLOB_SHIP -i <input_template> -o <output_template> -y <year> [--overwrite] [--fmi]
```

## Arguments

- `-i`, `--original_file`: Input template with `<in_pollutant>` and `<year>`. **(required)**
- `-o`, `--output_path`: Output template with `<pollutant>` and `<YYYYMM>`. **(required)**
- `-y`, `--year`: Year to process. **(required)**
- `--overwrite`: Replace existing output files. Otherwise, existing files are skipped.
- `--fmi`: Set this for FMI input. By default, input is treated as ECCAD.

The CLI accepts `--coordinate_correction`, but the current shipping preprocessor
does not apply that option.

The built-in mapping is used; there is no sector list. It writes the mapped
species `nox_no`, `sox`, `so4`, `ash`, `ec`, `oc`, `ch4`, `co2`, `co`, and the
VOC components `voc02`–`voc09`, `voc12`–`voc15`, `voc17`, and `voc21`–`voc23`.
For FMI input, `nox_no2` is used instead of `nox_no`. One monthly file is
written per species, replacing `<pollutant>` and `<YYYYMM>` in the output path.
The configured ECCAD input template uses version 3.2 through 2022 and version
3.3 for later years. FMI files use the `_allHeights_<year>-01-01T00_<year>-12-31T00.nc` pattern.

## Example

```bash
hermes_gr_preproc CAMS_GLOB_SHIP -i '/path/to/input/CAMS-GLOB-SHIP_Glb_0.1x0.1_anthro_<in_pollutant>_v3.2_daily_<year>.nc' -o '/output/monthly_mean/<pollutant>/<pollutant>_<YYYYMM>.nc' -y 2022
```
