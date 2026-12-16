# Input data

The input layers are not tracked by git: several are large, and all of them remain under their
providers' terms. Place the files below in the matching subfolders, using exactly these file
names (each shapefile with its `.shp`, `.shx`, `.dbf` and `.prj` companions). The notebooks
resolve every path relative to the repository root.

Processed block-level outputs from every step are available from the Harvard Dataverse record
[doi:10.7910/DVN/WA1VMD](https://doi.org/10.7910/DVN/WA1VMD). Placing those files in
`Output_data/` lets you start from any step without rebuilding the inputs.

## `Input_Shapefiles/`

| File | Content | Source | Used in |
|---|---|---|---|
| `tl_2025_48_tabblock.shp` | 2020 census blocks for Texas, clipped to the basin (16,041 blocks) | U.S. Census Bureau TIGER/Line | Prep 2 |
| `guadalupe_boundary.shp` | Guadalupe River Basin boundary | TWDB / GBRA | Prep 1, Steps 0 to 5 (maps) |
| `Edwards_Aquifer.shp` | Edwards Aquifer zone outline for map overlays (and the recharge-zone fallback in Step 1) | TCEQ or EAA | Steps 1 to 5 |
| `Transmission_Lines.shp` | Electric transmission lines | HIFLD | Prep 1 |
| `TxDOT_National_Highway_System.shp` | National Highway System routes | TxDOT | Prep 1 |
| `Major_Rivers.shp` | Major rivers | TWDB | Prep 1, Prep 2 |
| `Streams.shp` | Stream network | TWDB | Prep 2 (Prep 1 if `INCLUDE_STREAMS = True`) |
| `Wastewater_Outfalls.shp` | Permitted wastewater outfalls | TCEQ | Prep 1, Prep 2 |
| `TWDB_Groundwater_well.shp` | Groundwater wells inside the basin | TWDB Groundwater Database | Prep 2 |
| `TCEQ.shp` | Water district points | TCEQ | Prep 2 |
| `GVHS_Lakes.shp` | Lakes and reservoirs | TWDB | Prep 2 |
| `TWRights.shp` | TCEQ water-quality general permit authorisations (stormwater, animal feeding operations, water treatment plants). Not water rights: kept only for the context counts in Prep 2 and excluded from the criteria | TCEQ | Prep 2 |
| `GBRA_DISTRICT.shp` | Guadalupe-Blanco River Authority county districts | GBRA | Prep 2 |
| `Cities.shp` | Settlement polygons with `NAME` and `Shape_Area` fields | Any city-boundary layer for Texas | Map labels only (Steps 1, 3, 4, 5) |
| `TaxasDataCenters.shp` | *Optional.* 497 Texas data-centre locations | Data Center Map, <https://www.datacentermap.com/usa/texas/> (not distributed) | Step 2 Block 12 (skipped if absent) |


## `Water_Rights/`

| File | Content | Source | Used in |
|---|---|---|---|
| `wractive.xlsx` | Active surface water rights and water supply contracts (sheet `WR Active`): water right number, type, owner, authorised diversion (acre-ft/yr), use, priority date, basin and county | TCEQ, Water Rights and Water Use Data | Step 1b |
| Data dictionary (PDF) | Field definitions for `wractive.xlsx` | TCEQ, same page | Reference |
| `gsa_run3.*` | *Optional.* Guadalupe-San Antonio water availability model, full authorisation (Run 3) input files; naturalised flows are used for the basin-scale availability figures in Step 6 | TCEQ, Water Availability Models | Step 6 |

## `Raster_data/`

| File | Content | Source |
|---|---|---|
| `DEM_3DEP_10m.tif`, `guadalupe_dem_10m.tif` | 10 m digital elevation model (reference grid for Prep 1) | USGS 3DEP |
| `dem_filled.tif` | Pit-filled DEM | Derived from 3DEP |
| `dem_slope_deg.tif`, `dem_slope_pct.tif`, `dem_aspect.tif`, `dem_northness.tif`, `dem_eastness.tif` | Slope and aspect | Derived from 3DEP |
| `dem_curvature_overall.tif`, `dem_curvature_plan.tif`, `dem_curvature_profile.tif` | Curvature | Derived from 3DEP |
| `dem_roughness.tif`, `dem_tpi.tif`, `dem_surface_area_ratio.tif`, `dem_sink_depth.tif`, `dem_hillshade.tif` | Terrain texture and position | Derived from 3DEP |
| `dem_twi.tif`, `dem_spi.tif`, `dem_flowacc.tif`, `dem_stream_order.tif` | Hydrological terrain indices | Derived from 3DEP |
| `CMIP6_tas_ACCESS_SSP245_Mean.tif` | Projected mean air temperature, SSP2-4.5 (K) | NASA NEX-GDDP-CMIP6 |
| `Daymet_Clim_Mean.tif` | Climate normals (multi-band) | Daymet (ORNL DAAC) |
| `gridMET_Clim_Mean.tif` | Climate normals (multi-band) | gridMET |
| `GRACE_TWS_Mean.tif` | Terrestrial water storage anomaly (diagnostic only) | GRACE / GRACE-FO |
| `ECOSTRESS_LST_Mean.tif` | Land surface temperature (K) | NASA ECOSTRESS |
| `NLCD_LandCover_Impervious.tif` | Impervious surface (%) | NLCD |
| `SoilGrids_Properties_0_5cm.tif` | Soil properties, 0 to 5 cm (multi-band) | SoilGrids |
| `dist_*.tif` (four files) | Distance rasters | Written by Preparation 1 |

## `Hydrogeology/`

| File | Content | Source |
|---|---|---|
| `Edwards_Aquifer.geojson` | Edwards regulated zones under 30 TAC 213, field `CODE` 1 to 4 (recharge, transition, contributing, contributing within transition) | TCEQ |
| `AquiferZones.shp` | Edwards Aquifer Authority zones (recharge, artesian, contributing) | Edwards Aquifer Authority |
| `TWDB_Major_Aquifers.shp`, `Minor_Aquifers.shp` | Major and minor aquifers | TWDB |
| `USGS_Karst_Texas.shp`, `Karst_Zones.shp` | Karst-invertebrate zones (Zones 1 to 4b) | U.S. Fish and Wildlife Service; Veni, Cooper and Dickerson (2024) |
| `EFG_RegulatedAreas_SpillsSubstancesTanks.shp`, `EFG_Regulated.shp` | EAA regulated area, Subchapters E to G (spills, regulated substances, storage tanks) | Edwards Aquifer Authority |
| `H_RegulatedArea_CoalTar.shp`, `H_RegulatedAr.shp` | EAA regulated area, Subchapter H (coal-tar sealant) | Edwards Aquifer Authority |
| `BSEACD_with_annexarea.shp`, `HTGCD.shp`, `PCCD.shp` | Groundwater conservation districts | The districts |
| `IndexSprings.shp`, `IndexWells.shp` | Index springs (Comal, San Marcos) and index wells | Edwards Aquifer Authority |
| `WellMain.shp` | Statewide well inventory (wells within 30 km of the basin are used) | TWDB Groundwater Database |
| `EPA_Ecoregions_L3_TX.shp` | *Optional.* EPA Level III ecoregions for Texas | U.S. EPA (Step 3 Block 8, skipped if absent) |

The well inventory includes owner names. The notebooks never print attribute values from it,
and the outputs contain block-level summaries only.

## Where to find the data

- U.S. Census Bureau TIGER/Line: <https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html>
- USGS 3D Elevation Program: <https://www.usgs.gov/3d-elevation-program>
- TWDB GIS data: <https://www.twdb.texas.gov/mapping/gisdata.asp>
- TWDB Groundwater Database: <https://www.twdb.texas.gov/groundwater/data/gwdbrpt.asp>
- TCEQ Edwards Aquifer GIS metadata: <https://www.tceq.texas.gov/gis/metadata/edwards_met.html>
- Edwards Aquifer Authority: <https://www.edwardsaquifer.org>
- USFWS San Antonio Area Endangered Karst Invertebrates (web map): <https://www.arcgis.com/home/item.html?id=ca2173075295495db0ca4f93bfb140c9>
- TCEQ Water Rights and Water Use Data: <https://www.tceq.texas.gov/permitting/water_rights/wr-permitting/wrwud>
- TCEQ Water Availability Models (Guadalupe-San Antonio): <https://www.tceq.texas.gov/downloads/permitting/water-rights/wams/guadalupe-san-antonio>
- TxDOT Open Data: <https://gis-txdot.opendata.arcgis.com/>
- NLCD: <https://www.mrlc.gov/>
- ECOSTRESS: <https://ecostress.jpl.nasa.gov/>
- Daymet: <https://daymet.ornl.gov/>
- gridMET: <https://www.climatologylab.org/gridmet.html>
- NEX-GDDP-CMIP6: <https://www.nccs.nasa.gov/services/data-collections/land-based-products/nex-gddp-cmip6>
- SoilGrids: <https://soilgrids.org/>
- GRACE: <https://grace.jpl.nasa.gov/>

Veni, G., Cooper, J. and Dickerson, W. (2024). *Statistical Analysis and Revision of Endangered
Karst Invertebrate Species Distribution.* Texas Department of Transportation Voluntary
Conservation Measure for US 281 from Loop 1604 to the Comal County Line, Bexar County, Texas.
74 pp.
