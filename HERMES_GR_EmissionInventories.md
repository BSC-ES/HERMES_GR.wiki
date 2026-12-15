# HERMES_GR Emission Inventories

HERMES_GR can use the following emission inventories.

## Table of contents

- [HTAPv2](#htapv2)
- [EDGARv432_AP](#edgarv432_ap)
- [EDGARv432_VOC](#edgarv432_voc)
- [CEDS](#ceds)
- [Wiedinmyer](#wiedinmyer)
- [Carn](#carn)
- [GFASv12](#gfasv12)
- [ECLIPSEv5a](#eclipsev5a)
- [TNO_MACC-III](#tno_macc-iii)
- [CAMS-REG_APv2.2.1](#cams-reg_apv221)
- [CAMS-GLOB_ANTv2.1](#cams-glob_antv21)
- [EMEP](#emep)
- [GRETA](#greta)
- [Preprocessing notes](#preprocessing-notes)

## HTAPv2

- Pollutant sectors: `agriculture`, `energy`, `industry`, `residential`, `transport`, `air_cds`, `air_crs`, `air_lto`, `ships`.
- Pollutant species: `nox_no2`, `co`, `so2`, `nh3`, `voc01`-`voc25` ([GEIA 25 VOC groups](http://edgar.jrc.ec.europa.eu/overview.php?v=432_VOC_spec)), `pm10`, `pm25`, `oc`, `bc`.
- Reference years: 2008 and 2010.
- Spatial coverage: global.
- Temporal resolution: yearly for `air_cds`, `air_crs`, `air_lto`, and `ships`; monthly for the rest of the sectors.
- Spatial resolution: 0.1 x 0.1 degree.
- Downloading website: <http://edgar.jrc.ec.europa.eu/htap_v2/>
- Reference: <https://www.atmos-chem-phys.net/15/11411/2015/>

## EDGARv432_AP

- Pollutant sectors: `ags`, `awb`, `che`, `ene`, `foo_pap`, `fff`, `ind`, `iro`, `mnm`, `neu`, `nfe`, `nmm`, `pro`, `pru_sol`, `rco`, `ref_trf`, `swd_inc`, `swd_ldf`, `tnr_aviation_cds`, `tnr_aviation_crs`, `tnr_aviation_lto`, `tnr_other`, `tnr_ship`, `tro`, `wwt`.
- Pollutant species: `nox_no2`, `co`, `so2`, `nh3`, `nmvoc`, `pm10`, `bc`, `oc`, `pm25_bio`, `pm25_fossil`.
- Reference years: 1970-2012.
- Spatial coverage: global.
- Temporal resolution: monthly.
- Spatial resolution: 0.1 x 0.1 degree.
- Downloading website: <http://edgar.jrc.ec.europa.eu/overview.php?v=432_AP>
- Reference: <https://www.earth-syst-sci-data-discuss.net/essd-2018-31/>

## EDGARv432_VOC

- Pollutant sectors: `awb`, `ene`, `fff`, `ind`, `ppa`, `pro`, `rco`, `ref`, `swd`, `tnr_aviation_cds`, `tnr_aviation_crs`, `tnr_aviation_lto`, `tnr_other`, `tnr_ship`, `trf`, `tro`.
- Pollutant species: `voc01`-`voc25` ([GEIA 25 VOC groups](http://edgar.jrc.ec.europa.eu/overview.php?v=432_VOC_spec)).
- Reference years: 1970-2012.
- Spatial coverage: global.
- Temporal resolution: monthly.
- Spatial resolution: 0.1 x 0.1 degree.
- Downloading website: <http://edgar.jrc.ec.europa.eu/overview.php?v=432_VOC_spec>
- Reference: <https://www.atmos-chem-phys.net/17/7683/2017/>

## CEDS

- Pollutant sectors: `agriculture`, `energy`, `industrial`, `transportation`, `residential`, `solvent`, `waste`, `shipping`, `air`.
- Pollutant species: `co`, `nox_no2`, `oc`, `bc`, `so2`, `nh3`, `voc01`-`voc25` ([GEIA 25 VOC groups](http://edgar.jrc.ec.europa.eu/overview.php?v=432_VOC_spec)).
- Reference years: 1750-2014.
- Spatial coverage: global.
- Temporal resolution: monthly.
- Spatial resolution: 0.1 x 0.1 degree.
- Downloading website: <http://www.globalchange.umd.edu/ceds/ceds-cmip6-data/>
- Reference: <https://www.geosci-model-dev.net/11/369/2018/>

## Wiedinmyer

Trash burning inventory.

- Pollutant sectors: not sectorized.
- Pollutant species: `bc`, `c2h2`, `c2h4`, `c3h6`, `c6h6`, `ch2o`, `ch3cooh`, `ch3oh`, `co`, `hcl`, `nh3`, `nmoc`, `nox_no`, `oc`, `pm10`, `pm25`, `so2`.
- Reference years: 2010.
- Spatial coverage: global.
- Temporal resolution: yearly.
- Spatial resolution: 0.1 x 0.1 degree.
- Downloading website: <http://bai.acom.ucar.edu/Data/fire/>
- Reference: <https://pubs.acs.org/doi/abs/10.1021/es502250z>

## Carn

Volcanic degassing inventory.

- Pollutant sectors: not sectorized.
- Pollutant species: `so2`.
- Reference years: 2005-2015.
- Spatial coverage: global.
- Temporal resolution: yearly.
- Spatial resolution: latitude-longitude coordinates.
- Downloading website: <https://www.nature.com/articles/srep44095>
- Reference: <https://www.nature.com/articles/srep44095>

## GFASv12

Biomass burning inventory.

GFAS point inventories (`source_type=point`) are supported for daily and hourly inputs. GFAS area inventories
(`source_type=area`) are currently unsupported: initialization raises `NotImplementedError` before loading or
processing emissions. Use GFAS point inventories instead.

GFAS point allocation multiplies source emissions by the combined geographic scaling/inclusion factor and each vertical fraction. With no masks, the geographic factor is one. Excluded sources contribute zero.

- Pollutant sectors: not sectorized.
- Pollutant species: `co`, `nox_no`, `pm25`, `oc`, `bc`, `so2`, `ch3oh`, `c2h5oh`, `c3h8`, `c2h4`, `c3h6`, `c5h8`, `terpenes`, `hialkenes`, `hialkanes`, `ch2o`, `c2h4o`, `c3h6o`, `nh3`, `c2h6s`, `c2h6`, `c7h8`, `c6h6`, `c8h10`, `c4h8`, `c5h10`, `c6h12`, `c8h16`, `c4h10`, `c5h12`, `c6h14`, `c7h16`.
- Reference years: 2012-yesterday.
- Spatial coverage: global.
- Temporal resolution: daily.
- Spatial resolution: 0.1 x 0.1 degree.
- Downloading website: <http://apps.ecmwf.int/datasets/data/cams-gfas/>
- Reference: <https://www.biogeosciences.net/9/527/2012/>

## ECLIPSEv5a

- Pollutant sectors: `agriculture`, `agriculture_waste`, `energy`, `industry`, `solvent`, `residential`, `transport`, `waste`, `flaring`.
- Pollutant species: `nox_no2`, `co`, `so2`, `nh3`, `nmvoc`, `ch4`, `pm10`, `pm25`, `oc`, `bc`.
- Reference years: 1990, 1995, 2000, 2005, 2010, 2015, 2020, 2025, 2030, 2040, 2050.
- Spatial coverage: global.
- Temporal resolution: yearly for `flaring`; monthly for the rest of the sectors.
- Spatial resolution: 0.5 x 0.5 degree.
- Downloading website: <http://www.iiasa.ac.at/web/home/research/researchPrograms/air/ECLIPSEv5a.html>
- Reference: <http://pure.iiasa.ac.at/id/eprint/11367/>

## TNO_MACC-III

- Pollutant sectors: `snap1`, `snap2`, `snap3`, `snap4`, `snap5`, `snap6`, `snap71`, `snap72`, `snap73`, `snap74`, `snap75`, `snap8`, `snap9`, `snap10`.
- Pollutant species: `nox_no2`, `co`, `so2`, `nh3`, `voc01`-`voc25` ([GEIA 25 VOC groups](http://edgar.jrc.ec.europa.eu/overview.php?v=432_VOC_spec)), `pm10`, `pm25`, `oc`, `bc`.
- Reference years: 2001-2011.
- Spatial coverage: regional (Europe).
- Temporal resolution: yearly.
- Spatial resolution: 0.0625 x 0.125 degree.
- Downloading website: contact `hugo.deniervandergon@tno.nl` or `jeroen.kuenen@tno.nl`.
- Reference: <https://www.atmos-chem-phys.net/14/10963/2014/>

## CAMS-REG_APv2.2.1

- Pollutant sectors: `gnfr_A`, `gnfr_B`, `gnfr_C`, `gnfr_D`, `gnfr_E`, `gnfr_F1`, `gnfr_F2`, `gnfr_F3`, `gnfr_F4`, `gnfr_G`, `gnfr_H`, `gnfr_I`, `gnfr_J`, `gnfr_K`, `gnfr_L`.
- Pollutant species: `nox_no2`, `co`, `so2`, `nh3`, `voc01`-`voc25` ([GEIA 25 VOC groups](http://edgar.jrc.ec.europa.eu/overview.php?v=432_VOC_spec)), `pm10`, `pm25`, `oc`, `ec`, `so4`.
- Reference years: 2000-2015.
- Spatial coverage: regional (Europe).
- Temporal resolution: yearly.
- Spatial resolution: 0.1 x 0.05 degree.
- Downloading website: contact `hugo.deniervandergon@tno.nl` or `jeroen.kuenen@tno.nl`.
- Reference: <https://www.atmos-chem-phys.net/14/10963/2014/>

## CAMS-GLOB_ANTv2.1

- Pollutant sectors: `agriculture`, `energy`, `fugitive_fuel`, `industry`, `livestock`, `non_road_transport`, `residential`, `road_transport`, `shipping`, `solvents`, `waste`.
- Pollutant species: `nox_no`, `co`, `so2`, `nh3`, `voc01`-`voc25` ([GEIA 25 VOC groups](http://edgar.jrc.ec.europa.eu/overview.php?v=432_VOC_spec)), `oc`, `bc`.
- Reference years: 2000-2018.
- Spatial coverage: global.
- Temporal resolution: monthly.
- Spatial resolution: 0.1 x 0.1 degree.
- Downloading website: <https://eccad.aeris-data.fr/>
- Reference: <https://hal.archives-ouvertes.fr/hal-02322431/document>

## EMEP

- Pollutant sectors: `a_publicpower`, `b_industry`, `c_otherstationarycomb`, `d_fugitive`, `e_solvents`, `f_roadtransport`, `g_shipping`, `h_aviation`, `i_offroad`, `j_waste`, `k_agrilivestock`, `l_agriother`.
- Pollutant species: `nox_no2`, `co`, `sox`, `nh3`, `nmvoc`, `pm10`, `pm25`.
- Reference years: 2000-2016.
- Spatial coverage: regional (Europe).
- Temporal resolution: yearly.
- Spatial resolution: 0.1 x 0.1 degree.
- Downloading website: <http://www.ceip.at/new_emep-grid/01_grid_data>
- Reference: <http://www.ceip.at/ms/ceip_home1/ceip_home/review_results/review_reports/>

## GRETA

The German GRETA inventory provides annual gridded emissions. Choose the command by
sector classification and pollutant group. The NFR preprocessors cover selected residential
and road transport categories.

| Classification | Air pollutants (2022 and 2030) | Greenhouse gases (2022) |
| --- | --- | --- |
| GNFR | [GRETA](HERMES_GR_Preproc_greta) | [GRETA_GHG](HERMES_GR_Preproc_greta_ghg) |
| NFR | [GRETA_NFR](HERMES_GR_Preproc_greta_nfr) | [GRETA_NFR_GHG](HERMES_GR_Preproc_greta_nfr_ghg) |

## Preprocessing notes

Besides citing HERMES_GR, users must also acknowledge the use of the corresponding emission inventories in their works.

All the aforementioned inventories need to be preprocessed in order to be used by HERMES_GR. For each inventory, a specific preprocessing function has been developed to rewrite the original datasets into a common format.

In the case of point source emission inventories that are not originally reported on a working grid but for specific latitude-longitude coordinates, such as volcanic degassing emissions from Carn et al., no preprocessing function is provided. These inventories need to be stored in CSV files including the following information:

- `Source`: name of the source, such as the name of the volcano.
- `Lat`, `Lon`: geographic coordinates in degrees.
- `Alt_Injection`: altitude of injection of the emissions, in meters above ground level.
- `Emis`: total amount of annual emissions, in kg s-1.
- `Units`: `kg.s-1`.

See [Emission inventories preprocessing](HERMES_GR_Executables#hermes_gr_preproc).
