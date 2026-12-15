# GRETA_NFR_GHG

Preprocess CO2 and CH4 from the GRETA NFR greenhouse-gas inventory.

## Syntax

```bash
hermes_gr_preproc GRETA_NFR_GHG [-i <input_file>] [-o <output_root>] [-y 2022] [--overwrite]
```

## Arguments

- `-i`, `--original_file`: GRETA NFR GHG NetCDF input. Default:
  `2022_Sub2026_GHG_NFR_Greta1.7.1.1.nc` in
  `preproc/greta_preproc_original_files`.
- `-o`, `--output_path`: Set this to a writable inventory directory, e.g. `/path/to/output`.
- `-y`, `--year`: The supported year is `2022`; this is the default.
- `--overwrite`: Replace existing output files. Otherwise, existing files are skipped.

The workflow reads GRETA 1.7.1.1, writes CO2 and CH4, skips N2O, and preserves
these ten NFR categories: `1A4ai`, `1A4bi`, `1A4ci`, `1A3bi`, `1A3bii`, `1A3biii`,
`1A3biv`, `1A3bv`, `1A3bvi`, and `1A3bvii`. Outputs are annual fluxes in
`kg.m-2.s-1` on the native ETRS89 / LAEA Europe grid (EPSG:3035), using
`<output_root>/yearly_mean/<pollutant>_nfr_<category>/<pollutant>_2022.nc`.

## Example

```bash
hermes_gr_preproc GRETA_NFR_GHG -i /data/2022_Sub2026_GHG_NFR_Greta1.7.1.1.nc -o /output -y 2022
```
