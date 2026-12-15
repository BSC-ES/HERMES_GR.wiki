# GRETA_GHG

Preprocess the GRETA greenhouse-gas inventory.

## Syntax

```bash
hermes_gr_preproc GRETA_GHG [-i <input_file>] [-o <output_root>] [-y 2022] [--cams_reg_path <csv>] [--overwrite]
```

## Arguments

- `-i`, `--original_file`: GRETA GHG NetCDF input. Default: `2022_Sub2026_GHG_GNFR_Greta1.7.1.1.nc` in `preproc/greta_preproc_original_files`.
- `-o`, `--output_path`: Set this to a writable inventory directory, e.g. `/path/to/output`.
- `-y`, `--year`: Supported inventory year is `2022`; this is the default.
- `--cams_reg_path`: CAMS-REG reference CSV used to split GNFR F. Default: the configured reference file in the GRETA input directory.
- `--overwrite`: Replace existing output files. Otherwise, existing files are skipped.

The workflow writes annual CO2 and CH4 files (not N2O) under
`<output_root>/yearly_mean/<pollutant>_gnfr_<sector>/<pollutant>_2022.nc`.
Aggregate GNFR F is retained and also distributed to F1–F4 using 2022
CAMS-REG reference totals.

## Example

```bash
hermes_gr_preproc GRETA_GHG -i /data/2022_Sub2026_GHG_GNFR_Greta1.7.1.1.nc -o /output --cams_reg_path /data/CAMS-REG-v8_1_emissions_year2022.csv
```
