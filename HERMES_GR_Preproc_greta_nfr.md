# GRETA_NFR

Preprocess the GRETA air-pollutant inventory by NFR activity category.

## Syntax

```bash
hermes_gr_preproc GRETA_NFR [-i <input_dir_or_file>] [-o <output_root>] [-y YEAR [YEAR ...]] [--nmvoc_split_path <csv>] [--pm_split_path <csv>] [--overwrite]
```

## Arguments

- `-i`, `--original_dir`: Directory containing the GRETA NFR files, or one
  supported file. Default: `preproc/greta_preproc_original_files`, containing
  `2022_Sub2024_Condensables_Inland_NFR_Greta1.6.0.1.nc` and
  `2030_Sub2024_WM_20250306_Condensables_Inland_NFR_Greta1.6.0.1.nc`.
- `-o`, `--output_path`: Set this to a writable inventory directory, e.g. `/path/to/output`.
- `-y`, `--year`, `--years`: Process 2022 and/or 2030. Default: `2022`.
- `--nmvoc_split_path`: NMVOC speciation-factor CSV. Default:
  `NMVOC_split_for_CAMS-REG-v81_KO_melt_20251020_v2.csv` in the input directory.
- `--pm_split_path`: PM2.5 component-factor CSV. Default:
  `PM_split_for_CAMS-REG-v81.csv` in the input directory.
- `--overwrite`: Replace existing output files. Otherwise, existing files are skipped.

The preprocessor reads GRETA 1.6.0.1 and supports seven input pollutants:
NOx, NMVOC, CO, SO2, NH3, PM10, and PM2.5. It processes ten NFR categories:
`1A4ai`, `1A4bi`, `1A4ci`, `1A3bi`, `1A3bii`, `1A3biii`,
`1A3biv`, `1A3bv`, `1A3bvi`, and `1A3bvii`. It keeps each NFR category as
reported. The mapped GNFR category is used only to select NMVOC and PM2.5
speciation factors; it does not redistribute emissions between categories.

Outputs are annual fluxes in `kg.m-2.s-1` on the native ETRS89 / LAEA Europe
grid (EPSG:3035), using
`<output_root>/yearly_mean/<pollutant>_nfr_<category>/<pollutant>_<year>.nc`.

## Example

Process both supported years and write to a chosen output root:

```bash
hermes_gr_preproc GRETA_NFR -i /data/greta_preproc_original_files -o /output -y 2022 2030 --nmvoc_split_path /data/NMVOC_split_for_CAMS-REG-v81_KO_melt_20251020_v2.csv --pm_split_path /data/PM_split_for_CAMS-REG-v81.csv
```
