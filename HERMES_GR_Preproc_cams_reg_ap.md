# CAMS_REG_AP

Preprocess the CAMS_REG_AP inventory.

## Syntax

```bash
hermes_gr_preproc CAMS_REG_AP -i <input_file> \
                              -o <output_path> \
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

- `-i`, `--original_file`: Path to the input file. **(required)**
- `-o`, `--output_path`: Output path template for the generated preprocessed files. **(required)**
- `--world_info_path`: Path to the world ISO mapping CSV file. **(required)**
- `--world_mask_path`: Path to the world mask NetCDF file. **(required)**
- `--voc_ratio_csv`: Path to the VOC ratio CSV file. **(required)**
- `--pm_ratio_csv`: Path to the PM ratio CSV file. **(required)**
- `-y`, `--year`: Year to process. **(required)**
- `--pollutant_list`: Optional list of pollutants to process.
- `--sector_list`: Optional list of GNFR sectors to process.
- `--overwrite`: Overwrite existing output files. If not set, existing outputs are skipped.
- `--check_totals`: Check VOC and PM totals consistency after processing.

## Example

Example with only one pollutant

```bash
hermes_gr_preproc CAMS_REG_AP -i /path/to/input/file/filename.nc -o /path/to/outputs -y 2024 --world_info_path /path/to/worldinfo.csv --world_mask_path /path/to/worldmask.nc --voc_ratio_csv /path/to/vocratio.csv --pm_ratio_csv /path/to/pmratio.csv --pollutant_list CO
```
