# CAMS_GLOB_OCEAN

Preprocess the CAMS_GLOB_OCEAN inventory.

## Syntax

```bash
hermes_gr_preproc CAMS_GLOB_OCEAN -i <input_template> -o <output_root> -y <year> [--overwrite]
```

## Arguments

- `-i`, `--original_file`: Input template with `<pollutant>` and `<year>`. **(required)**
- `-o`, `--output_path`: Root directory for generated files. **(required)**
- `-y`, `--year`: Year to process. **(required)**
- `--overwrite`: Overwrite existing output files. If not set, existing outputs are skipped.

The default pollutant is `DMS`; the CLI does not expose pollutant or sector
list options. Outputs are monthly files at
`<output_root>/monthly_mean/<pollutant>/<pollutant>_<YYYYMM>.nc` (`DMS` is
written as `c2h6s`).

## Example

Without overwriting

```bash
hermes_gr_preproc CAMS_GLOB_OCEAN -i '/path/to/input/CAMS-GLOB-OCE_Glb_0.5x0.5_oce_<pollutant>_v3.1_monthly_<year>.nc' -o /output -y 2020
```

With overwriting

```bash
hermes_gr_preproc CAMS_GLOB_OCEAN -i '/path/to/input/CAMS-GLOB-OCE_Glb_0.5x0.5_oce_<pollutant>_v3.1_monthly_<year>.nc' -o /output -y 2020 --overwrite
```
