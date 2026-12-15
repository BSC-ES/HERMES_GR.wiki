# HERMES_GR Executables

Once the installation of HERMES_GR is finished, the following executables are available:

| Executable | Description |
| :--------- | :---------- |
| `hermes_gr` | Main HERMES_GR model. |
| `hermes_gr_preproc` | Command-line interface for preprocessing emission inventories. |
| `hermes_sum` | Utility to create a NetCDF file with the sum of a given list of NetCDF files. |
| `hermes_gr_scalability` | Utility to analyze HERMES_GR execution time logs from scalability experiments. |

## Table of contents

- [hermes_gr](#hermes_gr)
- [hermes_gr_preproc](#hermes_gr_preproc)
- [hermes_sum](#hermes_sum)
- [hermes_gr_scalability](#hermes_gr_scalability)

## hermes_gr

`hermes_gr` is the executable of the HERMES_GR model.

In order to execute it, the path to the configuration file needs to be provided as follows:

```bash
hermes_gr --my-config /home/user/HERMES/HERMES_IN/conf/hermes.conf

# or

hermes_gr -c /home/user/HERMES/HERMES_IN/conf/hermes.conf
```

In order to execute HERMES_GR in parallel, the number of processors should also be defined. In the following example, HERMES_GR is executed using 24 CPUs:

```bash
mpirun -np 24 hermes_gr --my-config /home/user/HERMES/HERMES_IN/conf/hermes.conf

# or

mpirun -np 24 hermes_gr -c /home/user/HERMES/HERMES_IN/conf/hermes.conf
```

Configuration options can be passed to HERMES_GR through the configuration file, command-line arguments, or a combination of both.
The arguments passed through the command line take priority over the values that appear in the configuration file.

To get more information about the available arguments, call the HERMES_GR help:

```bash
hermes_gr --help

# or

hermes_gr -h
```

### Configuration precedence

The `hermes_gr` CLI reads the options defined in the INI file passed with `--my-config` / `-c`.
Any option can also be passed directly through the command line using its long argument name.
When the same option is defined both in the INI file and in the command line, the command-line value takes precedence.

For example, the following command uses the configuration file but overrides the output directory and enables the execution time summary log:

```bash
hermes_gr \
  --my-config /home/user/HERMES/HERMES_IN/conf/hermes.conf \
  --output_dir /home/user/HERMES/HERMES_OUT/test_run \
  --write_time_log True
```

The same applies to parallel runs:

```bash
mpirun -np 24 hermes_gr \
  --my-config /home/user/HERMES/HERMES_IN/conf/hermes.conf \
  --output_dir /home/user/HERMES/HERMES_OUT/test_run \
  --write_time_log True
```

### Common CLI options

The full list of options is available with `hermes_gr --help`. Commonly overridden options include:

| Option | Example | Description |
| :----- | :------ | :---------- |
| `--input_dir` | `--input_dir /home/user/HERMES/HERMES_IN` | Base directory for configuration and text input files. |
| `--data_path` | `--data_path /home/user/HERMES/datasets` | Base directory containing the emission inventory datasets. |
| `--output_dir` | `--output_dir /home/user/HERMES/HERMES_OUT` | Directory where HERMES_GR writes the output files. |
| `--auxiliary_files_path` | `--auxiliary_files_path /home/user/HERMES/HERMES_AUX` | Directory where auxiliary files are created or reused. |
| `--start_date` | `--start_date "2010/01/01 00:00:00"` | Start date of the simulation in UTC. |
| `--end_date` | `--end_date "2010/01/03 00:00:00"` | Optional end date for multi-day simulations. |
| `--write_time_log` | `--write_time_log True` | Write execution time summary CSV files without enabling full debug mode. |
| `--erase_auxiliary_files` | `--erase_auxiliary_files True` | Remove existing auxiliary files before running. |

## hermes_gr_preproc

`hermes_gr_preproc` allows users to run preprocessing operations directly from the command line. Once HERMES_GR is installed, the `hermes_gr_preproc` command becomes available in your terminal.

Preprocessing for the following emission inventories is available from the command-line interface. Click the individual emission inventory names for more information about their preprocessing.

### Available preprocessing subcommands

| Subcommand | Description |
| :--------- | :---------- |
| [`CAMS_GLOB_SHIP`](HERMES_GR_Preproc_cams_glob_ship) | Preprocess the CAMS global shipping inventory. |
| [`CAMS_GLOB_ANT`](HERMES_GR_Preproc_cams_glob_ant) | Preprocess the CAMS global anthropogenic inventory. |
| [`CAMS_GLOB_OCEAN`](HERMES_GR_Preproc_cams_glob_ocean) | Preprocess the CAMS global ocean inventory. |
| [`CAMS_REG_GHG`](HERMES_GR_Preproc_cams_reg_ghg) | Preprocess the CAMS regional greenhouse gas inventory. |
| [`CAMS_REG_AP`](HERMES_GR_Preproc_cams_reg_ap) | Preprocess the CAMS regional air pollutant inventory. |
| [`EMEP`](HERMES_GR_Preproc_emep) | Preprocess the EMEP inventory. |
| [`EDGAR`](HERMES_GR_Preproc_edgar) | Preprocess the EDGAR inventory. |
| [`GRETA`](HERMES_GR_Preproc_greta) | Preprocess GRETA air pollutants. |
| [`GRETA_GHG`](HERMES_GR_Preproc_greta_ghg) | Preprocess GRETA greenhouse gases. |
| [`GRETA_NFR`](HERMES_GR_Preproc_greta_nfr) | Preprocess GRETA air pollutants by NFR category. |
| [`GRETA_NFR_GHG`](HERMES_GR_Preproc_greta_nfr_ghg) | Preprocess GRETA greenhouse gases by NFR category. |

### Help

To list all available subcommands:

```bash
hermes_gr_preproc -h

# or

hermes_gr_preproc --help
```

To see help for a specific subcommand:

```bash
hermes_gr_preproc <subcommand> -h
```

For example:

```bash
hermes_gr_preproc CAMS_GLOB_SHIP -h
```

The optional top-level `--no-log` flag suppresses informational messages and
leaves critical errors visible. Put it before the subcommand, for example:

```bash
hermes_gr_preproc --no-log CAMS_GLOB_OCEAN -i '/path/to/input/CAMS-GLOB-OCE_Glb_0.5x0.5_oce_<pollutant>_v3.1_monthly_<year>.nc' -o /output -y 2020
```

## hermes_sum

`hermes_sum` is a HERMES_GR command-line utility used to sum emission variables from several NetCDF files into a single NetCDF output file.

The command is installed together with HERMES_GR and expects two arguments:

- `nc_out`: output NetCDF file.
- `nc_list`: input NetCDF files to sum, passed as a single quoted string with paths separated by spaces.

### Basic usage

```bash
hermes_sum output.nc "input_1.nc input_2.nc input_3.nc"
```

The input file list must be passed as a single quoted argument. Internally, the CLI expects only two arguments: the output file and one string containing the list of input NetCDF files separated by spaces.

### Workflow

The utility follows this workflow:

1. Copy the first input NetCDF file as the base of the output file.
2. If `output.nc` already exists, remove it before copying the first input file.
3. Open the output file in read/write mode.
4. Iterate over the remaining input NetCDF files.
5. For each variable in each input file:
   - Skip auxiliary or coordinate variables such as `time`, `lat`, `latitudes`, `lon`, `longitudes`, `lat_bnds`, `lon_bnds`, `rlat`, `rlon`, `lev`, `rotated_pole`, `crs`, `cell_area`, `TFLAG` and `Times`.
   - If the variable does not exist in the output file, create it and copy its attributes and data.
   - If the variable already exists in the output file, add the input values to the values already present in the output file.
   - If the input data are masked, masked values from the added files are treated as zero.

In pseudocode:

```text
output.nc = copy(input_1.nc)

for each file in input_2.nc, input_3.nc, ...:
    for each variable:
        if variable is coordinate or metadata:
            skip
        if variable does not exist in output.nc:
            create variable and copy data
        else:
            output[variable] = output[variable] + input[variable]
```

### Considerations and limitations

- All input NetCDF files should use the same grid, dimensions, times, and vertical levels. Coordinates are taken from the first file and are not explicitly validated.
- If a new variable uses dimensions that do not exist in the first file, variable creation can fail.
- Units are not semantically checked. Compatible variables are assumed to be directly summable.
- Auxiliary variables listed as coordinates or metadata are not summed.
- If only one input file is provided, the output will simply be a copy of that file.


## hermes_gr_scalability

`hermes_gr_scalability` is a command-line utility used to analyze the execution time CSV files produced by HERMES_GR scalability tests.
These timing CSV files are written when `write_time_log = True` is configured in the `[GENERAL]` section or when `--write_time_log True` is passed to `hermes_gr`. They are also written when `log_level = 5` enables DEBUG mode.

The utility discovers timing logs using a path pattern and writes summary CSV files and, by default, PNG plots.

### Basic usage

```bash
hermes_gr_scalability \
  --log-pattern "/path/to/scalability/<replication>/HERMES_Times_<processes>.csv" \
  --out-dir /path/to/scalability/analysis
```

The `--log-pattern` argument must include the `<processes>` placeholder, which is replaced by the number of MPI processes used in each run. It can also include `<replication>` when several repeated runs are available for each process count.

For example, with the following timing logs:

```text
/path/to/scalability/0/HERMES_Times_1.csv
/path/to/scalability/0/HERMES_Times_2.csv
/path/to/scalability/0/HERMES_Times_4.csv
/path/to/scalability/1/HERMES_Times_1.csv
/path/to/scalability/1/HERMES_Times_2.csv
/path/to/scalability/1/HERMES_Times_4.csv
```

use:

```bash
hermes_gr_scalability \
  --log-pattern "/path/to/scalability/<replication>/HERMES_Times_<processes>.csv" \
  --out-dir /path/to/scalability/analysis \
  --replications 2
```

### Common options

| Option | Required | Default | Description |
| :----- | :------- | :------ | :---------- |
| `--log-pattern` | Yes | - | Timing log pattern containing `<processes>` and optionally `<replication>`. |
| `--out-dir` | Yes | - | Directory where CSV summaries and plots are written. |
| `--replications` | No | auto | Number of expected integer replications. |
| `--timing-stat` | No | `max` | Timing statistic to analyze from each HERMES_GR time log: `min`, `mean`, `max`, or `median`. |
| `--timing-schema` | No | `auto` | Timing log schema: `auto`, `v3`, or `v2`. Use `v2` for legacy HERMES_GR v2.1.6 timing logs. |
| `--aggregation-method` | No | `mean` | Method used to aggregate replications: `mean` or `median`. |
| `--outlier-method` | No | `none` | Optional outlier filter: `none`, `iqr`, `mad`, or `zscore`. |
| `--outlier-threshold` | No | `1.5` | Threshold used by the selected outlier method. |
| `--min-replications-for-filtering` | No | `4` | Minimum valid replications required before filtering outliers. |
| `--summary-style` | No | `auto` | Timing summary style: `auto`, `simple`, `phase`, `grouped`, `detailed`, `detail`, or `raw`. |
| `--env` | No | - | Optional environment name included in plot titles. |
| `--skip-plots` | No | `False` | Write only CSV outputs and skip PNG plots. |

### Timing summary styles

The `--summary-style` option controls how timing sections are grouped:

- `raw` keeps the recorded timers as individual entries. Regional emission rescaling appears as `Initialization/rescaling`.
- `detailed` groups related timers. Regional emission rescaling is included in `Initialization/Horizontal`.
- `grouped` uses the phase totals: `Initialization`, `Calculation`, and `Writing`.

### Timing schemas

The `--timing-schema` option controls how input timing logs are interpreted:

- `auto` detects the log schema automatically. Current HERMES_GR logs are read as `v3`; legacy v2 logs are mapped when detected.
- `v3` reads the current HERMES_GR timing format with `section` and `subsection` columns.
- `v2` maps legacy HERMES_GR v2.1.6 timing logs to the current scalability summary categories.

For HERMES_GR v2.1.6 logs, use:

```bash
hermes_gr_scalability \
  --log-pattern "/path/to/v2.1.6/scalability/time_logs/<replication>/Times_HERMESv3_GR_2025112900_times_Procs<processes>.csv" \
  --out-dir /path/to/v2.1.6/scalability/analysis \
  --timing-schema v2 \
  --timing-stat max \
  --aggregation-method mean \
  --outlier-method iqr \
  --summary-style grouped
```

### Example with outlier filtering

```bash
hermes_gr_scalability \
  --log-pattern "/path/to/scalability/<replication>/HERMES_Times_<processes>.csv" \
  --out-dir /path/to/scalability/analysis \
  --replications 5 \
  --aggregation-method median \
  --outlier-method iqr \
  --summary-style grouped \
  --env MN5
```

### Outputs

The utility writes the following CSV files:

- `Times_Summary.csv`: aggregated timing summary by process count.
- `Times_Detail.csv`: ordered detailed timing records.
- `Outlier_Summary.csv`: outlier filtering summary.
- `Speedup_Summary.csv`: strong-scaling speedup, when a 1-process run is available.
- `Efficiency_Summary.csv`: parallel efficiency, when a 1-process run is available.

Unless `--skip-plots` is used, it also writes:

- `HERMES_Times.png`
- `HERMES_Speedup.png`, when speedup can be calculated.
- `HERMES_Efficiency.png`, when efficiency can be calculated.
