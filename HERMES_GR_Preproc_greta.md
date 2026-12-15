# GRETA

Preprocess the GRETA air pollutant inventory.

## Syntax

```bash
hermes_gr_preproc GRETA [-i <input_dir_or_file>] [-o <output_root>] [-y YEAR [YEAR ...]] [--cams_reg_path <csv>] [--nmvoc_split_path <csv>] [--pm_split_path <csv>] [--overwrite]
```

## Arguments

- `-i`, `--original_dir`: Directory containing the configured GRETA NetCDF files, or one supported file. Default: the `preproc/greta_preproc_original_files` directory, containing `2022_Sub2024_Condensables_Inland_GNFR_Greta1.6.0.1.nc` and `2030_Sub2024_WM_20250306_Condensables_Inland_GNFR_Greta1.6.0.1.nc`.
- `-o`, `--output_path`: Set this to a writable inventory directory, e.g. `/path/to/output`.
- `-y`, `--year`, `--years`: One or both supported years, `2022` and `2030`. Default: `2022`.
- `--cams_reg_path`: CAMS-REG reference CSV used to split GNFR F. Default: the configured file in the GRETA input directory.
- `--nmvoc_split_path`: NMVOC speciation factors. Default: the configured split CSV in the GRETA input directory.
- `--pm_split_path`: PM2.5 component factors. Default: the configured split CSV in the GRETA input directory.
- `--overwrite`: Replace existing output files. Otherwise, existing files are skipped.

The workflow processes all supported pollutant fields and GNFR sectors A–L,
including F1–F4, while excluding aggregate sectors M and SUM. It writes annual
outputs under
`<output_root>/yearly_mean/<pollutant>_gnfr_<sector>/<pollutant>_<year>.nc`.
It retains aggregate GNFR F and also distributes it to F1–F4 using the 2022
CAMS-REG reference totals. Available NMVOC and PM2.5 species factors are
applied by sector.

## Example

Process both supported years with explicit paths:

```bash
hermes_gr_preproc GRETA -i /data/greta_preproc_original_files -o /output -y 2022 2030 --cams_reg_path /data/CAMS-REG-v8_1_emissions_year2022.csv --nmvoc_split_path /data/NMVOC_split_for_CAMS-REG-v81_KO_melt_20251020_v2.csv --pm_split_path /data/PM_split_for_CAMS-REG-v81.csv
```
