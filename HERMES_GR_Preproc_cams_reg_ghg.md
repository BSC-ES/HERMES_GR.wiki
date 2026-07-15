# CAMS_REG_GHG

Preprocess the CAMS_REG_GHG inventory.

## Syntax

```bash
hermes_gr_preproc CAMS_REG_GHG -i <input_file> -o <output_path> -y <year> [--overwrite]
```

## Arguments

- `-i`, `--original_file`: Path to the input file. **(required)**
- `-o`, `--output_path`: Output path template for the generated preprocessed files. **(required)**
- `-y`, `--year`: Year to process. **(required)**
- `--overwrite`: Overwrite existing output files. If not set, existing outputs are skipped.

## Example

Without overwriting

```bash
hermes_gr_preproc CAMS_REG_GHG -i /path/to/input/file/filename.nc -o /path/to/outputs -y 2015
```

With overwriting

```bash
hermes_gr_preproc CAMS_REG_GHG -i /path/to/input/file/filename.nc -o /path/to/outputs -y 2015 --overwrite
```
