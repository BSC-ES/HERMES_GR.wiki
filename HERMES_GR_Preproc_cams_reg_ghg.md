# CAMS_REG_GHG

Preprocess the CAMS_REG_GHG inventory.

## Syntax

```bash
hermes_gr_preproc CAMS_REG_GHG -i <input_template> -o <output_root> -y <year> [--overwrite]
```

## Arguments

- `-i`, `--original_file`: Input path template with `<year>`. **(required)**
- `-o`, `--output_path`: Root directory for generated files. **(required)**
- `-y`, `--year`: Year to process. **(required)**
- `--overwrite`: Overwrite existing output files. If not set, existing outputs are skipped.

All pollutants and sectors found in the input are processed. Outputs follow
`<output_root>/<pollutant>_gnfr_<sector>/<pollutant>_<year>.nc`.

## Example

Without overwriting

```bash
hermes_gr_preproc CAMS_REG_GHG -i '/path/to/input/CSV/CAMS-REG-GHG_v5_1_emissions_year<year>.csv' -o /output -y 2015
```

With overwriting

```bash
hermes_gr_preproc CAMS_REG_GHG -i '/path/to/input/CSV/CAMS-REG-GHG_v5_1_emissions_year<year>.csv' -o /output -y 2015 --overwrite
```
