# CMIP7_SouthernOcean
A collaborative project to create and discuss figures for an assessment of the Southern Ocean state in CMIP7 fast-track.

**Project aims**:
1. Model biases (CMIP6 vs CMIP7: historical 1995-2014 mean)
- Showcase biases
- Classify models
- Understand biases
2. Future change (CMIP7: VL , H future scenarios)

**Overview of planned analyses**:

See the [draft figure plan](https://github.com/wghuneke/CMIP7_SouthernOcean/issues/10) issue for more details - tier 3 is a stretch goal currently not included.

Tier 1: Temperature, Salinity
- SST, SSS
- MLD
- 3D T, S, density

Tier 2: Circulation
- Overturning
- Gyres
- ACC (?)
- ASC

Tier 3: Surface fluxes
- surface wind stress
- surface heat flux
- PME, runoff

**Future change**

Assess future change by comparing the end-of-century `2081-2100` with the historical period `1995-2014`.

**Where do I find a subset of the data on Australia's supercomputer gadi?**

The full model output is on `/g/data/im55` (ACCESS-ESM1-6) and `/g/data/ib12` (replica other models).

The subset of data is 
- monthly for 2D data, annual for 3D data
- spatial extend is 30-90°S
- regridded onto common 1° grid

CMIP6:
- CMIP6 historical:`/g/data/lg87/wgh581/CMIP6_CMIP7_Subset/CMIP6/historical/`

CMIP7: 

Note there are either concentration-driven or emissions-driven runs. Some models, e.g. ACCESS-ESM1.6 provide both, others only one of them. The emissions-driven runs have a `esm-*` prefix.
- CMIP7 historical/esm-historical: 
`/g/data/lg87/wgh581/CMIP6_CMIP7_Subset/CMIP7/historical/`, `/g/data/lg87/wgh581/CMIP6_CMIP7_Subset/CMIP7/esm-hist/`
- CMIP7 scen7-h/esm-scen7-h: `/g/data/lg87/wgh581/CMIP6_CMIP7_Subset/CMIP7/scen7-h/`, `/g/data/lg87/wgh581/CMIP6_CMIP7_Subset/CMIP7/esm-scen7-h/` 
- CMIP7 scen7-vl/esm-scen7-vl: `/g/data/lg87/wgh581/CMIP6_CMIP7_Subset/CMIP7/scen7-vl/`, `/g/data/lg87/wgh581/CMIP6_CMIP7_Subset/CMIP7/esm-scen7-vl/`

**Observational products**:

Temperature/Salinity:
- OCEAN-ICE Southern Ocean Climatology, poleward from 45°S, 1972-2023: `/g/data/av17/access-nri/OM3/zhou_2024/OI_Climatology.nc`
 There used to be a copy at `/g/data/lg87/wgh581/CMIP6_CMIP7_Subset/Observations` which is now removed to avoid duplication.
- WOA23, 1955-2022 0.25 grid: `/g/data/ik11/inputs/access-om3/woa23/monthly`
- WOA23, 1955-2022 regridded: `/g/data/lg87/wgh581/CMIP6_CMIP7_Subset/Observations/woa23_decav_TS_r360x180_SH.nc`

Use both products where possible, otherwise use preferably the OCEAN-ICE product.

Mixed layer depth:
-  DeBoyer Montegut (2023) native grid:`/g/data/av17/access-nri/OM3/MLD-DeBoyerMontegut2023/mld_dr003_ref10m_v2023.nc`
-  DeBoyer Montegut (2023) regridded: `/g/data/lg87/wgh581/CMIP6_CMIP7_Subset/Observations/mld_dr003_ref10m_v2023_r360x180_SH.nc`

**Models to include in analysis**:

Check the respective `Model_list_CMIP*.txt` files [here]([url](https://github.com/wghuneke/CMIP7_SouthernOcean/tree/main/code/Extract_Data)). 

**CMIP7 models and their "predecessors in CMIP6**

Following [THIS](https://hausfath.github.io/cmip7-analysis) example.

|  CMIP7  | CMIP6 predecessor |
| --- | --- |
| UKESM1-3-LL | UKESM1-0-LL |
| UKCM2a-0-HH | HadGEM3-GC31-MM |
| CanESM6-0-MR | CanESM5 |
| CanESM5-1 | CanESM5 |
| ACCESS-ESM1-6 | ACCESS-ESM1-5 |
| UKCM2-0-LL | HadGEM3-GC31-LL |

