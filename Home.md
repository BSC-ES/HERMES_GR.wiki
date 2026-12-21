# HERMES_GR Wiki

[![Software DOI](https://img.shields.io/badge/Software_DOI-10.5281%2Fzenodo.24530149-blue)](https://doi.org/10.5281/zenodo.24530149)
[![Publication DOI](https://img.shields.io/badge/Publication_DOI-10.5194%2Fgmd--12--1885--2019-blue)](https://doi.org/10.5194/gmd-12-1885-2019)
[![Latest release](https://img.shields.io/badge/Latest_release-v3.0.12-brightgreen)](https://github.com/BSC-ES/HERMES_GR/releases/tag/v3.0.12)
[![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)

**HERMES_GR (High-Elective Resolution Modelling Emission System - Global-Regional)** is an open-source, Python-based emission processing system designed to transform officially reported emission inventories into model-ready datasets for air quality and greenhouse gas (GHG) simulations.

It provides high-resolution **spatial**, **temporal**, **vertical**, and **chemical speciation** processing, enabling integration with state-of-the-art atmospheric models for research and regulatory applications.

## Description

HERMES_GR generates ready-to-use emission inputs for atmospheric chemistry models at multiple spatial and temporal resolutions.

The `global_regional` module provides a highly customizable interface to calculate emissions from different sources, regions, and pollutants on a user-specified grid. It automatically combines, overlays, and updates existing emission inventories, which are then processed with user-defined vertical, temporal, and speciation profiles, as well as scaling and masking factors.

HERMES_GR can be used to:

- Combine and update multiple emission inventories.
- Apply spatial, temporal, vertical, and chemical speciation profiles.
- Generate CTM-ready NetCDF outputs.
- Configure global and regional domains for HPC workflows.

HERMES_GR has been tested for the following chemical transport models (CTM) and domains:

- [NMMB-MONARCH](https://www.geosci-model-dev.net/10/609/2017/): global and rotated domains.
- [CMAQ](https://www.cmascenter.org/cmaq/): Lambert Conformal Conic (LCC) domains.
- [WRF-Chem](https://www2.acom.ucar.edu/wrf-chem): Mercator domains.

![Rotated](img_rotated.png)

![HERMES_GR_scheme](img_HERMESv3_generalscheme.png)

## Availability

HERMES_GR is distributed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

## Disclaimer

Despite extensive development and testing, issues may arise when HERMES_GR is used in new frameworks or configurations. We welcome feedback from users and will do our best to provide support within our available time and resources.

## How to cite

If you use **HERMES_GR** in your research, please cite the software release as the primary reference:

```text
Tena, C., Gehlen, J., Rizza, L., & Guevara, M. (2026).
HERMES_GR: High-Elective Resolution Modelling Emission System - Global-Regional
(version v3.0.11). Zenodo.
https://doi.org/10.5281/zenodo.24530149
```

HERMES_GR uses NES (NetCDF for Earth Science) for dataset I/O and processing.
Please also cite NES, recording the version used in your workflow:

```text
Tena, C., Gehlen, J., Rizza, L., Vilanova Cortezón, A., & Piñero-Megías, C. (2026).
NES - NetCDF for Earth Science (version v1.3.11). Zenodo.
https://doi.org/10.5281/zenodo.24716144
```

This concept DOI identifies NES across releases; the version above is the bundled version.

For the scientific methodology and model description, please also cite:

```text
Guevara, M., Tena, C., Porquet, M., Jorba, O., and Pérez García-Pando, C.:
HERMES, a stand-alone multi-scale atmospheric emission modelling framework - Part 1:
global and regional module, Geosci. Model Dev., 12, 1885-1907,
https://doi.org/10.5194/gmd-12-1885-2019, 2019.
```

## Resources

- NES software DOI: <https://doi.org/10.5281/zenodo.24716144>
- Software DOI (all releases): <https://doi.org/10.5281/zenodo.24530149>
- Publication DOI: <https://doi.org/10.5194/gmd-12-1885-2019>
- Latest release: [v3.0.11](https://github.com/BSC-ES/HERMES_GR/releases/tag/v3.0.11)
- Source code: <https://github.com/BSC-ES/HERMES_GR>
- Documentation: <https://github.com/BSC-ES/HERMES_GR/wiki>
- Benchmark data: <https://dataverse.bsc.es/dataset.xhtml?persistentId=perma:BSC/WQ1714>

## Contact persons

Code developed by [Barcelona Supercomputing Centre](https://www.bsc.es) (BSC-CNS).

### Developers

- [marc.guevara@bsc.es](https://www.bsc.es/guevara-marc)
- [carles.tena@bsc.es](https://www.bsc.es/tena-carles)
- [luca.rizza@bsc.es](https://www.bsc.es/rizza-luca)
- [johanna.gehlen@bsc.es](https://www.bsc.es/gehlen-johanna)

### Mailing list

Due to limited time and resources, the development team cannot guarantee regular support. Nevertheless, we are happy to provide advice for new users whenever possible.
Questions should be sent to the HERMESv3 mailing list:

- <hermesv3@bsc.es>

To join the mailing list, send an email to `hermesv3-join@bsc.es` and cc `marc.guevara@bsc.es`, with the following information:

- Name
- Organization
- Country.

## [How to install](HERMES_GR_Installation)

## [How to configure](HERMES_GR_HowToConfigure)

## [Input files](HERMES_GR_InputFiles)

## [Emission inventories](HERMES_GR_EmissionInventories)

## [Short examples](HERMES_GR_ShortExamples)

## [Executables](HERMES_GR_Executables)

## [Downscaling with spatial proxies](HERMES_GR_Downscaling)

## [Regional emission rescaling](HERMES_GR_RegionalEmissionRescaling)

## [Change log](https://github.com/BSC-ES/HERMES_GR/blob/production/CHANGELOG.md)
