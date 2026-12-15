# EDGAR

Preprocess the EDGAR inventory.

## Syntax

```bash
hermes_gr_preproc EDGAR -i <input_template> -o <output_root> -y <year> (--yearly | --monthly) [options]
```

## Arguments

- `-i`, `--original_file`: Input template with `<pollutant>`, `<year>`, and `<ipcc>`; for 2010 monthly inputs, use `<month>` instead of `<year>`. **(required)**
- `-o`, `--output_path`: Root directory for generated files. **(required)**
- `-y`, `--year`: Year to process. **(required)**
- `--pollutant_list`: Optional pollutant list. Default depends on input: AP uses `BC CO NH3 NOx OC PM10 PM2.5_bio PM2.5_fossil SO2 NMVOC`; `VOC_spec` inputs use `voc1`–`voc25`.
- `--sector_list`: Optional output sector list. Default: all configured sectors (`ENE`, `REF_TRF`, `IND`, `TNR_Aviation_CDS`, `TNR_Aviation_CRS`, `TNR_Aviation_LTO`, `TRO`, `TNR_Other`, `TNR_Ship`, `RCO`, `PRO`, `NMM`, `CHE`, `IRO`, `NFE`, `FOO_PAP`, `NEU`, `PRU_SOL`, `MNM`, `AGS`, `AWB`, `SWD_LDF`, `WWT`, `SWD_INC`, `FFF`, `PPA`, `REF`, `SWD`, `TRF`).
- `--overwrite`: Replace existing output files. Otherwise, existing files are skipped.
- `--monthly_temporal_profiles`: Profile path template containing `<sector>`; required for monthly processing except in 2010.
- `--yearly`: Write annual output. Select this or `--monthly`.
- `--monthly`: Write monthly output. Select this or `--yearly`.

Exactly one processing mode is required. Yearly outputs follow
`<output_root>/yearly_mean/<pollutant>_<sector>/<pollutant>_<year>.nc`;
monthly outputs follow
`<output_root>/monthly_mean/<pollutant>_<sector>/<pollutant>_<YYYYMM>.nc`.
For 2010, monthly files come directly from monthly inputs. Other years use
annual inputs and monthly temporal profiles.

## Examples

Yearly output:

```bash
hermes_gr_preproc EDGAR -i '/path/to/input/yearly/v432_<pollutant>_<year>_<ipcc>.0.1x0.1.nc' -o /output -y 2020 --yearly
```

Monthly output for 2010:

```bash
hermes_gr_preproc EDGAR -i '/path/to/input/monthly/v432_<pollutant>_2010_<month>_<ipcc>.0.1x0.1.nc' -o /output -y 2010 --monthly
```

Monthly output for another year requires temporal profiles. This example also
selects two pollutants and two sectors:

```bash
hermes_gr_preproc EDGAR -i '/path/to/input/yearly/v432_<pollutant>_<year>_<ipcc>.0.1x0.1.nc' -o /output -y 2020 --monthly_temporal_profiles '/path/to/input/temporal_profiles/v432_FM_<sector>.0.1x0.1.nc' --monthly --pollutant_list CO NOx --sector_list ENE IND
```
