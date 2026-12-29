# Seattle Urban & Transit Geovisualization Portfolio

Spatial analysis, open-source GIS mapping, and custom data visualization projects focused on Seattle's regional transit network and neighborhood geography, completed as part of my **B.A. in Geography: Data Science** at the University of Washington.

---

## 1. Regional Light Rail Ridership Flow Analysis (Sound Transit 1 Line)
**Tools:** `Python` • `Pandas` • `Plotly`

![Sound Transit 1 Line Ridership Sankey Diagram](images/sound-transit-sankey.png)

* **Overview:** Analyzed 2022 monthly station boarding records from **Sound Transit** across 19 Link Light Rail 1 Line stations (~2M average monthly boardings) to evaluate seasonal demand patterns and high-volume transit corridors.
* **Methodology:** Wrangled station-level boarding metrics into a unified dataset in `Python` (`Pandas`) and constructed a multi-node Sankey flow diagram linking monthly ridership totals to major stations including University of Washington, Westlake, Capitol Hill, Northgate, and SeaTac.

---

## 2. Neighborhood Spatial Mapping & Attribute Dendrogram (Magnolia, Seattle)
**Tools:** `QGIS` • `D3.js` • `Observable` • `JavaScript`

![Magnolia QGIS Map and D3 Radial Dendrogram](images/magnolia-dendrogram.png)

* **Overview:** Geocoded and mapped 11 commercial points of interest across Seattle's Magnolia neighborhood in **QGIS**, then built an interactive **D3.js / Observable** radial dendrogram connecting geographic placement with customer ratings and qualitative review attributes.
* **Methodology:** Standardized multi-attribute review records into hierarchical JSON arrays and used JavaScript array mapping (`d3.min` / `d3.max`) to dynamically scale visual encoding ranges around a spatial basemap.

