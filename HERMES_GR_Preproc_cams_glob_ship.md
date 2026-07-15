# CAMS_GLOB_SHIP

Preprocess the CAMS_GLOB_SHIP inventory.

## Syntax

```bash
hermes_gr_preproc CAMS_GLOB_SHIP -i <input_file> -o <output_path> -y <year> [--overwrite] [--coordinate_correction] [--fmi]
```

## Arguments

- `-i`, `--original_file`: Path to the input file. **(required)**
- `-o`, `--output_path`: Output path template for the generated preprocessed files. **(required)**
- `-y`, `--year`: Year to process. **(required)**
- `--overwrite`: Overwrite existing output files. If not set, existing outputs are skipped.
- `--coordinate_correction`: Correct centroid coordinates stored in the original files. If not set, original coordinates will be used, which have a shift of 0.05 degrees in both latitude and longitude.
- `--fmi`: A flag to indicate whether the input file came from FMI. Default is ECCAD.

## Example

Without overwriting

```bash
hermes_gr_preproc CAMS_GLOB_SHIP -i /path/to/input/file/filename.nc -o /path/to/outputs -y 2022
```

With overwriting and coordinate correction and source is FMI.

```bash
hermes_gr_preproc CAMS_GLOB_SHIP -i /path/to/input/file/filename.nc -o /path/to/outputs -y 2022 --overwrite --coordinate_correction --fmi
```
