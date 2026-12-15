# HonorsThesis
Senior honors thesis for Santa Clara University. A multi-criteria suitability assessment of Enhanced Rock Weathering (ERW) on California farmland. 

# Where Is California Farmland Most Suitable for Enhanced Basalt Weathering?

A Python GIS analysis that scores California agricultural land for **enhanced rock weathering (ERW)** with crushed basalt, based on four factors: transport distance from basalt quarries, soil pH, soil drainage class, and crop type.

> ENVS117 Final Project · Victoria Romic

---

## Background

Enhanced rock weathering (ERW) is a carbon dioxide removal approach in which crushed silicate rock is spread on soil, where it reacts with carbonic acid in rainwater and stores carbon. Whether a given field is a good candidate depends on logistical and environmental constraints:

- **Transport distance:** hauling rock from quarry to field emits CO₂ and other pollutants, so closer is better.
- **Soil pH:** low pH speeds up rock dissolution, but carbon capture specifically requires reaction with carbonic acid, so a near-neutral pH of around 6 to 7 is the target.
- **Soil drainage:** soil should drain well, but still hold enough water for the rock to react with rainwater.
- **Crop type:** crops differ in how well they suit ERW, so each crop type is scored on its benefit to crop suitability and its carbon dioxide removal (CDR) suitability.

**Research question:** *Where in California is agricultural land most suitable for enhanced basalt weathering, based on transport distance, soil pH, soil drainage class, and crop type?*

## Approach

Each factor is turned into a raster on a common **250 m grid** (California Albers, EPSG:3310), clipped to farmland, and reclassified into suitability scores (distance, pH and drainage on a **1–5 scale, where 5 = most suitable and 1 = unsuitable**; crop type uses a weighted score, described below). The scores are then combined into an overall suitability raster.

| Step | Output |
|------|--------|
| 1. Identify crushed basalt quarries | `BasaltQuarries_Projected.gpkg` |
| 2. Distance from farmland to nearest quarry along highways | `farmland_distance_to_quarry_km_250m.tif` → `distance_score_5class.tif` |
| 3. Soil pH (0–30 cm) | `ph_250m.tif` → `ph_score_5class.tif` |
| 4. Soil drainage class | `drainage_250m.tif` → `drainage_score_5class.tif` |
| 5. Crop type suitability | `crop_type_250m.tif`, `crop_score_250m.tif`, `crop_class_250m.tif` |
| 6. Overall suitability | `overall_suitability.tif`, `overall_suitability_5class.tif` |

## Methods

### 1. Basalt quarries
1. Load USGS Mineral Resources Data System (MRDS) quarry records and convert them to points from longitude and latitude.
2. Keep **crushed stone** quarries: non-metal commodities (`com_type == "N"`) whose commodity starts with "Stone", that are producers or past producers, excluding dimension stone.
3. Intersect with **basic (mafic) rock units** from the USGS geologic map to keep quarries sitting on basalt-type rock.

### 2. Farmland
California Important Farmland (2020) is filtered to remove non-farmland categories: Grazing Land (G), Urban and Built-Up Land (D), Rural Residential Land (R), Semi-Agricultural and Rural Commercial Land (sAC), Vacant or Disturbed Land (V), Confined Animal Agriculture (Cl), Nonagricultural or Natural Vegetation (nv), Water (W), Other Land (X), and Not Surveyed (Z).

### 3. Distance to quarry (network distance)
- Highway lines are converted to a graph (`networkx`), with edge weights equal to segment length.
- Quarries are snapped to the nearest highway node and a single multi-source Dijkstra search computes the network distance to every node.
- Each farmland cell's cost = straight-line distance to its nearest highway node + network distance from that node to the nearest quarry.
- Scored with **five equal-interval classes** between the minimum and maximum distance (closest = 5).

### 4. Soil pH
From gSSURGO: thickness-weighted mean pH (1:1 H₂O) in the top **30 cm** per soil component, then component-percentage-weighted per map unit, rasterized and clipped to farmland.

| pH | Score | Classification |
|----|:-----:|----------------|
| 6.4 – 7.4 | 5 | Highly suitable |
| 5.9 – 6.4 or 7.4 – 7.9 | 4 | Suitable |
| 5.4 – 5.9 or 7.9 – 8.4 | 3 | Moderately suitable |
| 4.5 – 5.4 or 8.4 – 9.0 | 2 | Marginally suitable |
| < 4.5 or > 9.0 | 1 | Unsuitable |

### 5. Soil drainage class
From the gSSURGO `component` table (`drainagecl`). Each map unit takes its **dominant** drainage class (the class with the largest summed component percentage), rasterized and clipped to farmland.

| Drainage class | Score | Classification |
|----------------|:-----:|----------------|
| Well drained | 5 | Highly suitable |
| Moderately well drained | 4 | Suitable |
| Somewhat excessively drained | 3 | Moderately suitable |
| Somewhat poorly drained | 3 | Moderately suitable |
| Excessively drained | 2 | Marginally suitable |
| Poorly drained | 2 | Marginally suitable |
| Very poorly drained | 1 | Unsuitable |

### 6. Crop type
Uses the DWR Statewide Crop Mapping (2024 provisional; main-season crop class in `CLASS2`, following the DWR Modified Standard Land Use Legend). Urban, idle, and unclassified land are excluded. Each crop type gets a weighted score: **0.25 × Benefit to Crop Suitability + 0.75 × CDR Suitability**.

| Crop type | Benefit | CDR | Total | Classification |
|-----------|:------:|:---:|:-----:|----------------|
| Field Crops | 4 | 5 | 4.75 | Highly suitable |
| Rice | 5 | 4 | 4.25 | Highly suitable |
| Grain & Hay | 4 | 4 | 4.00 | Suitable |
| Truck, Nursery, & Berry | 3 | 3 | 3.00 | Moderately suitable |
| Young Perennial | 3 | 3 | 3.00 | Moderately suitable |
| Citrus & Subtropical | 3 | 2 | 2.25 | Marginally suitable |
| Deciduous Fruits & Nuts | 3 | 2 | 2.25 | Marginally suitable |
| Vineyard | 3 | 2 | 2.25 | Marginally suitable |
| Pasture (incl. alfalfa) | TBD | TBD | TBD | TBD |

### 7. Overall suitability
The overall raster is a weighted sum of the factor scores, grouped into five classes. All four factor rasters share the same grid and farmland mask. In the current notebook the combination uses **50% distance, 50% pH** (class breaks at 1.8, 2.6, 3.4, 4.2); the final weighting will include drainage and crop type: *[add final weights, e.g. distance __%, pH __%, drainage __%, crop type __%]*. Crop scores (2.25–4.75) will be rescaled to the 1–5 range before they are combined.

## Results

<!-- Add your final figures here, for example: -->
<!-- ![Basalt quarries](Outputs/figure1_quarries.png) -->
<!-- ![Distance suitability](Outputs/distance_and_reclass_map.png) -->
<!-- ![Soil pH](Outputs/ph_and_reclass_map.png) -->
<!-- ![Soil drainage](Outputs/drainage_and_reclass_map.png) -->
<!-- ![Crop type](Outputs/crop_type_and_reclass_map.png) -->
<!-- ![Overall suitability](Outputs/overall_suitability.png) -->

An interactive map of the suitability layers, quarries, and highways is exported to `Outputs/final_interactive_map.html`.

Key findings: *add a short summary of your results here (for example, the share of farmland that is suitable or highly suitable overall, and where it is concentrated).*

## Data

| Layer | Source |
|-------|--------|
| California quarries (MRDS) | U.S. Geological Survey, <https://doi.org/10.5066/P9HTERGK> |
| U.S. geology | U.S. Geological Survey, <https://doi.org/10.5066/P146VGVM> |
| California state boundary | California Open Data Portal, <https://data.ca.gov/dataset/ca-geographic-boundaries> |
| State Highway Network | California Department of Transportation, <https://gis.data.ca.gov/datasets/1f71fa512e824ff09d4b9c3f48b6d602_0> |
| Important Farmland (2020) | California Department of Conservation, <https://data.ca.gov/@california-department-of-conservation/california-important-farmland-2020> |
| Soil pH and drainage (gSSURGO) | USDA, <https://gdg.sc.egov.usda.gov/> |
| Statewide Crop Mapping (2024 provisional) | California Department of Water Resources, <https://data.cnra.ca.gov/dataset/statewide-crop-mapping> |

The datasets are large and are not included in this repository. Download them from the links above and update the file paths at the top of the notebook.

## Repository structure

```
.
├── FinalProject.ipynb      # full analysis (Parts 1–7, plus drainage and crop type sections)
├── Data/                   # input data (not tracked, see Data section)
├── Outputs/                # rasters, figures, and interactive map
├── requirements.txt
└── README.md
```

## Getting started

**Requirements:** Python 3.10+ and the packages below.

```bash
pip install geopandas pandas numpy rasterio shapely pyogrio scipy networkx \
            matplotlib matplotlib-scalebar contextily mapclassify leafmap folium
```

**Run it:**
1. Download the datasets listed above into `Data/`.
2. Open the notebook and edit the file paths in Part 1 (and any output paths) to match your machine.
3. Run the cells in order. Parts 5 to 7 depend on the distance raster created in Part 5, which sets the common grid and farmland mask for every other raster.

> Rasterizing the statewide crop and soil layers is memory-intensive. Raising `CELL` (the raster resolution, 250 m by default) will make it faster.

## Assumptions and limitations

- **Distance** uses straight-line travel to the nearest highway plus network distance along major highways, so it ignores local roads, traffic, and haul-truck routing.
- **Equal-interval distance classes** depend on the observed minimum and maximum, so scores are relative to California's current quarry and highway layout.
- **Drainage** uses the dominant component per map unit, which hides within-map-unit variability. pH is a component-weighted average over the top 30 cm only.
- **Crop type is from 2024, farmland is from 2020**, so some farmland cells have no crop score. Pasture and alfalfa handling is a methodological choice that affects coverage.
- The factor weights in the overall suitability score are a simplifying assumption, not an empirically derived result.
- gSSURGO and Important Farmland are mapped at coarser scales than individual fields, so results are best read as a regional screening tool, not field-level guidance.

## Acknowledgments

Data providers listed above. Some of the network-distance and raster-processing steps were developed with AI assistance.
