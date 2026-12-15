# CAMS_GLOB_ANT

Preprocess the CAMS_GLOB_ANT inventory.

## Syntax

```bash
hermes_gr_preproc CAMS_GLOB_ANT -i <input_template> -o <output_root> -y <year> [--overwrite]
```

## Arguments

- `-i`, `--original_file`: Input template with `<pollutant>` and `<year>`. **(required)**
- `-o`, `--output_path`: Root directory for generated files. **(required)**
- `-y`, `--year`: Year to process. **(required)**
- `--overwrite`: Overwrite existing output files. If not set, existing outputs are skipped.

The CLI uses 32 configured pollutants by default: `bc`, `co`, `nh3`,
`nmvoc`, `nox`, `oc`, `so2`, `co2`, `ch4`, `voc1`–`voc9`, and `voc12`–`voc25`;
it also uses 11 sectors: `agriculture`, `energy`, `industry`, `road_transport`,
`residential`, `solvents`, `waste`, `shipping`, `livestock`, `fugitive_fuel`,
and `non_road_transport`. The CLI does not expose list-selection options.

Outputs are monthly files at
`<output_root>/monthly_mean/<pollutant>_<sector>/<pollutant>_<YYYYMM>.nc`.

## Example

Without overwriting

```bash
hermes_gr_preproc CAMS_GLOB_ANT -i '/path/to/input/CAMS-GLOB-ANT_Glb_0.1x0.1_anthro_<pollutant>_v6.2_monthly_<year>.nc' -o /output -y 2025
```

With overwriting

```bash
hermes_gr_preproc CAMS_GLOB_ANT -i '/path/to/input/CAMS-GLOB-ANT_Glb_0.1x0.1_anthro_<pollutant>_v6.2_monthly_<year>.nc' -o /output -y 2025 --overwrite
```
