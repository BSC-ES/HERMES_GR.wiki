# EMEP

Preprocess the EMEP inventory.

## Syntax

```bash
hermes_gr_preproc EMEP -i <input_template> -o <output_root> -y <year> [--pollutant_list P1 P2 ...] [--sector_list S1 S2 ...] [--overwrite] [--txt]
```

## Arguments

- `-i`, `--original_file`: NetCDF template uses `<pollutant>`; TXT template uses
  `<pollutant>`, `<sector>`, and `<year>`. **(required)**
- `-o`, `--output_path`: Root directory for generated files. **(required)**
- `-y`, `--year`: Year to process. **(required)**
- `--pollutant_list`: Pollutants to process. Default: `NOx NMVOC SOx NH3 PM2_5 PM10 CO`.
- `--sector_list`: GNFR sectors to process. Default: all configured sectors A–L.
- `--overwrite`: Replace existing output files. Otherwise, existing files are skipped.
- `--txt`: Use TXT input. NetCDF is the default.

For NetCDF input, `<sector>` in the output path is the lowercase EMEP variable
name (for example, `publicpower`). For TXT input it is the lowercase GNFR
sector name (for example, `a_publicpower`). Outputs follow
`<output_root>/<pollutant>_<sector>/<pollutant>_<year>.nc`.
The supported sectors are `A_PublicPower`, `B_Industry`,
`C_OtherStationaryComb`, `D_Fugitive`, `E_Solvents`, `F_RoadTransport`,
`G_Shipping`, `H_Aviation`, `I_Offroad`, `J_Waste`, `K_AgriLivestock`, and
`L_AgriOther`.

## Examples

NetCDF input, selecting two pollutants and two sectors:

```bash
hermes_gr_preproc EMEP -i '/path/to/input/<pollutant>_2025_GRID_1990_to_2023.nc' -o /output -y 2015 --pollutant_list PM10 NH3 --sector_list A_PublicPower B_Industry
```

TXT input uses all three placeholders:

```bash
hermes_gr_preproc EMEP -i '/path/to/input/<pollutant>_<sector>_2019_GRID_<year>.txt' -o /output -y 2015 --pollutant_list PM10 NH3 --sector_list A_PublicPower B_Industry --txt
```
