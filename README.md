# Water-Constrained Data Centre Siting in the Guadalupe River Basin, Texas

**A hybrid GeoAI and multi-criteria decision analysis (MCDA) pipeline that ranks every eligible
census block in a 15,372 km² karst-influenced river basin for data centre development, with
water treated as four separate questions rather than one.**

[![Data DOI](https://img.shields.io/badge/data-10.7910%2FDVN%2FWA1VMD-blue)](https://doi.org/10.7910/DVN/WA1VMD)
![Python](https://img.shields.io/badge/python-3.11-blue)
![License: MIT](https://img.shields.io/badge/code-MIT-green)

![Final suitability map](docs/figures/final_suitability_map.png)

## Why this project exists

Hyperscale data centres can withdraw as much water as a small town, and in Texas that demand now
meets a constrained aquifer head-on. In June 2026 San Marcos, which sits in this basin, became the
first Texas city to make data centres ineligible within its limits. The Guadalupe River Basin
overlies the Edwards Aquifer, a karst system regulated by two agencies under two different
statutes, and runs from steep karst uplands to flood-prone coastal lowlands.

This repository holds the complete, reproducible workflow behind the study. It asks where a
facility could physically and legally be built, how far that answer depends on the choices an
analyst makes, and whether good infrastructure and a secure water position actually coincide.

## What the pipeline does

![Analytical pipeline](docs/figures/pipeline.png)

| Stage | Notebook | What it does | Main output |
|---|---|---|---|
| Prep 1 | `01_prep_distance_rasters.ipynb` | Euclidean distance to transmission lines, highways, the river network and wastewater outfalls on the 10 m DEM grid | Four distance GeoTIFFs |
| Prep 2 | `02_prep_zonal_statistics.ipynb` | Aggregates 31 rasters and 8 vector layers to 16,041 census blocks | `guadalupe_blocks_zonal_stats` |
| Step 0 | `03_step0_hydrogeology.ipynb` | Aquifers, TCEQ and EAA regulated zones, karst-invertebrate zones, EAA regulated areas, well-derived Groundwater Stress Index | `guadalupe_blocks_hydro` |
| Step 1 | `04_step1_boolean_screening.ipynb` | Area-weighted exclusion (recharge zone, slope, wetness) with a 125-combination threshold sensitivity sweep | `guadalupe_blocks_filtered` |
| Step 1b | `04b_water_rights_by_county.ipynb` | Attributes the TCEQ active water rights and water supply contracts of the Guadalupe basin to counties and adds the legal-access criterion | `wr_*` columns in `guadalupe_blocks_filtered_eligible_only`, `step1b_water_rights_by_county.csv` |
| Step 2 | `05_step2_criteria_and_weights.ipynb` | Criterion directions and six suitability dimensions, Isolation Forest screening, directional composite, weights learned by permutation importance | `guadalupe_blocks_step2_scored`, `step2_feature_importance.csv` |
| Step 3 | `06_step3_physiographic_strata.ipynb` | Spatially constrained Ward clustering with k selected on three indices and validated on withheld variables | `guadalupe_blocks_step3_azp` |
| Step 4 | `07_step4_spatial_durbin_model.ipynb` | Spatial Durbin Model by maximum likelihood: does infrastructure access covary with water position? | `guadalupe_blocks_step4_sdm`, `step4_sdm_effects.csv` |
| Step 5 | `08_step5_topsis_ranking.ipynb` | Basin-wide TOPSIS ranking, four weighting schemes, three normalisations, six priority scenarios, 1,000 random weightings, candidate sites | `guadalupe_blocks_step5_topsis`, `step5_top_candidates.csv` |
| Step 6 | `09_step6_water_rights_consistency.ipynb` | Checks the top decile and candidates against county water rights, groundwater stress and the Edwards zones, and sets authorised diversions against naturalised flow from the TCEQ water availability model | `step6_consistency_table.csv`, `step6_county_shares.csv`, `step6_water_rights_consistency.png` |

### Six suitability dimensions

| Dimension | Question | Criteria |
|---|---|---|
| D1 Water availability | Can water be obtained physically and legally? | Distance to surface water, distance to reclaimed return flow, lake area, municipal and industrial surface-water diversion authorised in the county (TCEQ water rights) |
| D2 Sustainable yield | Can it be obtained without depleting the resource? | Groundwater Stress Index (completion depth and use-weighted abstraction) |
| D3 Cooling demand | How much cooling will the climate require? | Projected air temperature (CMIP6, SSP2-4.5), land surface temperature (ECOSTRESS) |
| D4 Regulatory constraint | Is abstraction, construction or operation restricted? | TCEQ recharge and contributing zones, EAA regulated area for fuel storage and spills |
| D5 Infrastructure | Can power and heavy vehicles reach the site? | Distance to transmission lines and highways, impervious cover |
| D6 Terrain | Can it be built economically? | Slope, stream power index, flow accumulation |

The dimensions are built from disjoint variable sets, which is what lets Step 4 test whether
infrastructure and water position coincide instead of assuming it.

## Key findings

- **Screening.** 12,954 of 16,041 census blocks (80.8 per cent) pass the area-weighted
  constraints, covering 13,917 km² of developable land. The wetness threshold drives almost all
  of the 69.8 to 92.6 per cent sensitivity range.
- **Rarity is not suitability.** Isolation Forest atypicality correlates *negatively* with the
  directional composite (r = −0.361), and only 17.9 per cent of the most atypical blocks are
  favourable. The anomaly score is therefore used for screening only.
- **Learned weights keep the dimension balance.** The additive, direction-monotone surrogate
  reproduces the composite on spatially blocked folds (held-out R² = 0.946), and its ranking
  matches equal-by-dimension weights (Spearman 0.972). Entropy weights give an almost unrelated
  ranking (0.059).
- **Water and infrastructure only partly coincide.** With strong spatial dependence
  (ρ = 0.866), infrastructure access rises with surface-water availability but falls where
  groundwater stress and cooling demand are lower.
- **Normalisation matters.** Under vector normalisation cooling demand, weighted 0.154, would
  hold 0.001 of the gap between the ideal solutions. Min-max normalisation is used so that every
  weight operates as stated.
- **Priorities decide the shortlist.** Across 1,000 random dimension weightings no block stays
  in the top decile in 90 per cent of draws. The leading candidates lie in the upland counties
  of Kendall, Gillespie and Blanco and, in the lowland, chiefly in Caldwell and Guadalupe counties.
- **Consistent with water rights.** Authorised consumptive diversions equal 79 per cent of the
  mean naturalised flow of the Guadalupe at Victoria, so a new facility depends on existing rights,
  reclaimed water or groundwater. Every top-decile block has at least one of these routes: 96.8 per
  cent lie in a county with an active municipal or industrial right and have below-median
  groundwater stress, and the rest rely on low-stress groundwater.

More figures are on the [project homepage](docs/index.html) (see *Publishing the homepage*
below) and in `docs/figures/`. Summary tables from the final run are in `results/`.

## Repository layout

```
.
├── notebooks/            Ten notebooks, run in numerical order (04b after 04)
├── Input_data/           Input layers (not tracked; see Input_data/README.md)
│   ├── Input_Shapefiles/
│   ├── Raster_data/
│   ├── Hydrogeology/
│   └── Water_Rights/
├── Output_data/          Written by the notebooks (not tracked)
├── Output_Figures/       Written by the notebooks (not tracked)
├── results/              Summary tables from the published run
├── docs/                 Project homepage (GitHub Pages) and web figures
├── requirements.txt      pip dependencies
├── environment.yml       conda environment (recommended for the GDAL stack)
├── CITATION.cff
├── PUBLISHING.md       Step-by-step publishing with GitHub Desktop
└── LICENSE
```

All paths in the notebooks are relative to the repository root, so the repository runs from any
location on any operating system.

## Getting started

**1. Create the environment.** Conda (or mamba) is the easiest route on Windows, because
rasterio and geopandas depend on GDAL:

```bash
conda env create -f environment.yml
conda activate guadalupe-siting
```

or, with pip:

```bash
pip install -r requirements.txt
```

**2. Add the input data.** Download the layers listed in
[`Input_data/README.md`](Input_data/README.md) and place them in the matching subfolders. The
processed block-level outputs of every step are also available from the Harvard Dataverse
record ([doi:10.7910/DVN/WA1VMD](https://doi.org/10.7910/DVN/WA1VMD)); placing those files in
`Output_data/` lets you start from any step.

**3. Run the notebooks in order.** Start Jupyter from the repository root, open each notebook in
`notebooks/` and use *Restart and Run All*:

```bash
jupyter lab
```

Each notebook reads the previous step's output from `Output_data/` and writes its own outputs
and figures to `Output_data/` and `Output_Figures/`. Random seeds are fixed (`RANDOM_STATE = 42`).

**Practical notes**

- Preparation 1 works on a 10 m grid of about 650 million cells. Each distance raster is 1 to
  2 GB on disk and the distance transform needs several gigabytes of memory.
- Step 4 estimates the spatial model under five weight matrices and runs 1,000 simulation draws,
  and Step 5 runs 1,000 TOPSIS rankings; both take minutes rather than seconds.
- The data-centre reference layer used in Step 2 Block 12 was compiled from the Data Center Map
  directory (<https://www.datacentermap.com/usa/texas/>) and is not distributed. Without it that
  block is skipped and every other result is unchanged.
- Step 1b needs the TCEQ active water rights file (`wractive.xlsx`) in `Input_data/Water_Rights/`;
  Step 6 also reads the water availability model flow file (`gsa_run3.flo`) if it is there.

## Data sources

| Theme | Source |
|---|---|
| Census blocks (2020) | U.S. Census Bureau TIGER/Line |
| Elevation | USGS 3D Elevation Program, 10 m |
| Aquifers, wells, rivers, lakes | Texas Water Development Board (Groundwater Database, GIS data) |
| Edwards Aquifer zones (30 TAC 213), wastewater outfalls, active water rights, water availability model | Texas Commission on Environmental Quality |
| Edwards Aquifer zones, regulated areas, index springs | Edwards Aquifer Authority |
| Karst-invertebrate zones | U.S. Fish and Wildlife Service; Veni, Cooper and Dickerson (2024) |
| Groundwater conservation districts | BSEACD, HTGCD, PCCD |
| Transmission lines | Homeland Infrastructure Foundation-Level Data (HIFLD) |
| National Highway System | Texas Department of Transportation |
| Impervious surface | National Land Cover Database |
| Land surface temperature | NASA ECOSTRESS |
| Climate | Daymet, gridMET, NASA NEX-GDDP-CMIP6 (SSP2-4.5) |
| Soils | SoilGrids |
| Terrestrial water storage | GRACE and GRACE-FO (diagnostic only) |

Full file lists, expected names and download links are in
[`Input_data/README.md`](Input_data/README.md). Each dataset remains under its provider's terms.

## Known limitations

- **Distance to water** is computed to the TWDB major-river network. Set `INCLUDE_STREAMS = True`
  in Preparation 1 to add the full stream network.
- **Groundwater** is represented by well completion depth and use-weighted abstraction, because
  the available well extract carries no numeric water levels, yields or metered pumpage.
- **Spatial dependence.** Neighbouring blocks are not independent alternatives; candidates are
  spaced at least 2 km apart, but the dependence remains in the ranking itself.
- **Legal access** is measured at county level from authorised volumes, not at the point of
  diversion or by the volume actually available for contract.
- The pipeline assesses physical, hydrogeological, legal-access and regulatory suitability only. Land cost,
  ownership, permitting timelines and interconnection queues are not represented.

## Citation

If you use this code, please cite the repository (see `CITATION.cff`) and the data record:

> Okeke, O. J., Abakah, S., Olofinsao, O., Sharma, S., Ekubuafor, E., Baidoo, D. and Usman, R.
> A Hybrid GeoAI-MCDA Pipeline with Machine-Learned TOPSIS Weights for Water-Constrained Data
> Center Siting in the Guadalupe River Basin, Texas. Manuscript under review.

> Processed data and outputs: Harvard Dataverse, <https://doi.org/10.7910/DVN/WA1VMD>.

## Publishing the homepage

`docs/index.html` is a one-page project site. To publish it, open the repository on GitHub,
go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose branch `main` and
folder `/docs`, and save. The site appears at `https://<your-username>.github.io/<repository-name>/`.

## Author

**Onyedikachi Joshua (O.J.) Okeke**, Department of Geography and Environmental Studies,
Texas State University, San Marcos, Texas. <https://joshuaokeke.github.io/ojokeke/>

## License

Code is released under the MIT License (see `LICENSE`). Input datasets are not redistributed and
remain under the terms of their providers.
