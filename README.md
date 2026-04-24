# Assignment: Spatial Python with GeoPandas — Introduction
## Worth: 40 Points

## Overview

`geopandas` extends the pandas DataFrame with a `geometry` column, turning each row of your table into a spatial feature you can plot, measure, project, and spatially join. Because geopandas inherits everything from pandas, every filtering, grouping, and merging operation you learned in the previous assignment works exactly the same — you just get a bonus column that contains geometries (points, lines, or polygons). This assignment walks you through the official GeoPandas introduction tutorial to build your foundational spatial Python skills.

## Prerequisites

- Anaconda installed with the `geo37` environment from Assignment 3-0
- The following libraries installed in `geo37`:
  - `geopandas` (install via Anaconda Navigator package manager — search and install)
  - `matplotlib` (already installed from 3-0)
  - `shapely` (installed automatically as a geopandas dependency)

> **Installing geopandas in Anaconda Navigator:** In the Environments tab, select `geo37`, change the dropdown from `Installed` to `All`, search for `geopandas`, check the box, and click `Apply`. Anaconda will resolve all dependencies automatically.

After installing, return to **Home**, select the `geo37` environment, and **Launch** Spyder.

## Deliverables

Submit a Pull Request from a branch named `geopandas` → `master`. Your branch must contain:

| File | Points | Step |
|------|--------|------|
| `screencap-workspace-gdf.png` | 10 pts | After reading NYC boroughs into a GeoDataFrame |
| `screencap-gdf-dist.png` | 10 pts | After computing distances from the first feature |
| `screencap-gdf-centroids.png` | 10 pts | Plot showing centroid locations |
| `screencap-gdf-buffered-centroid.png` | 10 pts | Plot showing buffered centroids |

> **File naming:** Note that `screencap-gdf-dist.png` must include the `.png` extension — a common mistake is to omit it.

---

## Background Reading

Before starting, browse the following documentation. These will serve as references throughout this and later assignments:

- **GeoPandas Introduction Tutorial:** [geopandas.org/en/stable/getting_started/introduction.html](https://geopandas.org/en/stable/getting_started/introduction.html)
- **GeoPandas User Guide:** [geopandas.org/en/stable/docs/user_guide.html](https://geopandas.org/en/stable/docs/user_guide.html)
- **Shapely Manual** (geometry objects): [shapely.readthedocs.io](https://shapely.readthedocs.io/en/stable/manual.html)

GeoPandas uses the `shapely` library internally for geometry objects. You will rarely interact with `shapely` directly, but understanding its geometry types (Point, LineString, Polygon, MultiPolygon) helps when working with the geometry column.

---

## Assignment

### Setting Up the Spyder Workspace

Open Spyder (from the `geo37` environment in Anaconda Navigator). Create a new Python file in this repository's folder. You will build your script line by line, using the variable explorer to inspect your GeoDataFrames at each step.

The editor toolbar gives you options to run a single line (`F9`), run a selection (`F9` with text highlighted), or run the entire file (`F5`). A good practice is to write a few lines, run them, inspect the results in the variable explorer, and then continue.

### Follow the GeoPandas Introduction Tutorial

Navigate to: [geopandas.org/en/stable/getting_started/introduction.html](https://geopandas.org/en/stable/getting_started/introduction.html)

Work through each section of the tutorial in order, taking screenshots at the four points specified below.

#### Screenshot 1 — `screencap-workspace-gdf.png`
Take this screenshot immediately after you have read the `nybb` (New York City boroughs) shapefile into a GeoDataFrame named `gdf` using `geopandas.read_file()`. Your Spyder workspace should show `gdf` in the variable explorer with its rows and geometry column.

#### Screenshot 2 — `screencap-gdf-dist.png`
Take this screenshot after computing the distance from each borough geometry to the first borough in the dataset (`gdf.geometry.iloc[0]`). Your workspace should display a GeoDataFrame or Series showing the distance values.

#### Screenshot 3 — `screencap-gdf-centroids.png`
Take this screenshot after extracting centroids from the borough polygons using `gdf.centroid` and plotting only the centroid locations. The plot should show points (not polygons).

#### Screenshot 4 — `screencap-gdf-buffered-centroid.png`
Take this screenshot after creating buffered centroid geometries using `.buffer()` and plotting them. The plot should show the buffered circular areas around each centroid.

---

## Submission

1. Save all four screenshots to the `geopandas` branch of your local repository
2. Commit: `Add four GeoPandas intro screenshots`
3. Push and open a Pull Request from `geopandas` → `master`
4. Do NOT merge — leave the PR open for instructor review

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `ModuleNotFoundError: No module named 'geopandas'` | Confirm `geopandas` is installed in the `geo37` environment and that Spyder was launched from `geo37` in Navigator |
| `geopandas.read_file()` fails to find the sample data | The `nybb` sample data is bundled with geopandas. Access it with `geopandas.datasets.get_path('nybb')` — no download required |
| Plot does not appear in Spyder | Add `import matplotlib.pyplot as plt` at the top of your script and `plt.show()` after each `.plot()` call |
| Tutorial URL returns a 404 | The stable URL is: `https://geopandas.org/en/stable/getting_started/introduction.html` — old `geopandas.org/getting_started/` links redirect here |
