# CAMS_REG_AP

Preprocess the CAMS_REG_AP inventory.

## Syntax

```bash
hermes_gr_preproc CAMS_REG_AP -i <input_template> \
                              -o <output_root> \
                              -y <year> \
                              --world_info_path <filepath.csv> \
                              --world_mask_path <filepath.nc> \
                              --voc_ratio_csv <filepath.csv> \
                              --pm_ratio_csv <filepath.csv> \
                              [--pollutant_list] \
                              [--sector_list] \
                              [--overwrite] \
                              [--check_totals]
```

## Arguments

- `-i`, `--original_file`: Input CSV path template with `<year>`. **(required)**
- `-o`, `--output_path`: Root directory for generated files. **(required)**
- `--world_info_path`: Path to the world ISO mapping CSV file. **(required)**
- `--world_mask_path`: Path to the world mask NetCDF file. **(required)**
- `--voc_ratio_csv`: Path to the VOC ratio CSV file. **(required)**
- `--pm_ratio_csv`: Path to the PM ratio CSV file. **(required)**
- `-y`, `--year`: Year to process. **(required)**
- `--pollutant_list`: Optional output pollutant names. Default: all pollutants in the input CSV.
- `--sector_list`: Optional GNFR sectors. Default: `A B C D E F1 F2 F3 F4 G H I J K L`.
- `--overwrite`: Overwrite existing output files. If not set, existing outputs are skipped.
- `--check_totals`: Check VOC and PM totals consistency after processing.

Outputs follow `<output_root>/<pollutant>_gnfr_<sector>/<pollutant>_<year>.nc`.
For example, `co2_gnfr_A/co2_2024.nc`. Select multiple values by placing
space-separated names after each list option; do not comma-separate them.

## Example

Example selecting two pollutants and two GNFR sectors

```bash
hermes_gr_preproc CAMS_REG_AP -i '/path/to/input/csv/CAMS-REG-v8_1_emissions_<year>.csv' -o /output -y 2024 --world_info_path /data/tz_world_country_iso3166.csv --world_mask_path /data/CAMS-REG-AP_v2_WorldMask.nc --voc_ratio_csv /data/NMVOC_split_for_CAMS-REG-v81_melt.csv --pm_ratio_csv /data/PM_split_for_CAMS-REG-v81_2023_2024.csv --pollutant_list co2 nmvoc --sector_list A B
```

## Input compatibility

CAMS-REG releases can change the CSV layout. Before processing a new version, check the
following fields against the reader in your installed version of HERMES_GR.

- Check the coordinate column names, for example `Lat_rounded` and `Lat`.
- Check the GNFR column name. The current reader groups rows by `GNFR_Category`.
- Check where the pollutant columns begin. The reader selects them by position.
