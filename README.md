# Puget Sound Hazards Web Map

**Live map: [shaerlimtiaco.github.io/puget-sound-web-map](https://shaerlimtiaco.github.io/puget-sound-web-map/)**

An interactive web map of flood exposure and recent earthquakes for 14 cities from Seattle to Tacoma, built with **Leaflet (JavaScript)** and hosted free on **GitHub Pages**.

## What the map shows

- **Share of buildings in FEMA flood zones by city**, colored in six classes. Click a city for its percent, building counts, and 100-year, 500-year and levee-protected breakdown. **Fife has the highest exposure: 41% of its buildings (1,318 of 3,215) are in flood zones, mostly behind Puyallup River levees.** Puyallup (6.1%) and Renton (4.9%) follow.
- **Earthquakes in Washington from the last 30 days**, sized by magnitude. Click one for its place, time, magnitude and depth.
- - **Fish passage barriers on state highways** from my [fish passage project](https://github.com/shaerlimtiaco/fish-passage): 363 uncorrected WSDOT culverts that block salmon, colored by how passable they are. Larger dots are on the 2013 federal injunction list, and blue rings mark chinook salmon streams. Click one for its highway, milepost, injunction status, delivery stage and habitat gain.

## It updates itself

The earthquake layer reads [`washington_earthquakes.geojson`](https://github.com/shaerlimtiaco/postgis-pipeline/blob/main/washington_earthquakes.geojson) straight from my [PostGIS pipeline project](https://github.com/shaerlimtiaco/postgis-pipeline), where a GitHub Actions workflow pulls the latest USGS data every morning. The map always shows current earthquakes with no manual work.

## How it was built

1. **Data prep** (`prepare_data.ipynb`): pulled city boundaries from my PostGIS database, joined my flood analysis results, labeled counties, simplified the boundaries for faster loading, and converted to WGS 84 (EPSG:4326) for the web.
2. **Web map** (`index.html`): Leaflet basemap, graduated-color city layer, magnitude-sized earthquake markers, popups, a layer switcher and a legend.
3. **Hosting**: GitHub Pages serves `index.html` as a public website.

## Part of a connected portfolio

| Project | What it adds |
|---|---|
| [Puget Sound Cities](https://github.com/shaerlimtiaco/puget-sound-cities) | City boundaries and areas |
| [South King County Flood Risk](https://github.com/shaerlimtiaco/south-king-flood-risk) | FEMA flood zone and building analysis |
| [OSM Building Completeness](https://github.com/shaerlimtiaco/osm-completeness) | Data quality check of OpenStreetMap buildings |
| [PostGIS Pipeline](https://github.com/shaerlimtiaco/postgis-pipeline) | Spatial database and daily earthquake pipeline |
| [Fish Passage Barriers](https://github.com/shaerlimtiaco/fish-passage) | Salmon barriers located on WSDOT's highway LRS |
| **Puget Sound Hazards Web Map** | Publishes the results as an interactive map |

## Tools

Leaflet · JavaScript · HTML/CSS · GeoJSON · Python (GeoPandas) · PostGIS · GitHub Pages

**Data:** FEMA National Flood Hazard Layer, Microsoft US Building Footprints, USGS Earthquake Hazards Program. Basemap © OpenStreetMap contributors © CARTO.