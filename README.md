# Kenya Climate & Biodiversity Atlas: static build

A fully static, no-backend version of the IMPACT-ED prototype map. All data
(climate, GBIF plant records, county boundaries, lakes) is pre-exported to
GeoJSON in `data/`, loaded directly in the browser with Leaflet. No QGIS
Server, no Docker, no API keys. Deploys anywhere that serves static files.

`index.html` is the landing page (3D rainfall relief hero, project summary).
`atlas.html` is the full interactive map.

## Run locally

```
python -m http.server 8090
```
then open http://localhost:8090/

## Deploy to Vercel

From this folder:

```
npm i -g vercel   # one-time
vercel login      # one-time, opens a browser to authenticate
vercel --prod
```

Or without the CLI: push this folder to a GitHub repo and import it in the
Vercel dashboard (vercel.com/new). No build command needed, it's a static
site, so leave the framework preset as "Other".

## Updating the data

Re-run the export commands below (from the parent `GIS/` folder) whenever the
underlying QGIS project's climate/GBIF/boundary layers change, then redeploy:

```
ogr2ogr -f GeoJSON -t_srs EPSG:4326 -simplify 0.01 -lco COORDINATE_PRECISION=5 kenya-atlas-web/data/climate.geojson Kenya_Climate_Counties.gpkg
ogr2ogr -f GeoJSON -t_srs EPSG:4326 -lco COORDINATE_PRECISION=5 kenya-atlas-web/data/gbif.geojson GBIF_Plant_Occurrences.gpkg
ogr2ogr -f GeoJSON -t_srs EPSG:4326 -simplify 0.01 -lco COORDINATE_PRECISION=5 kenya-atlas-web/data/counties.geojson gadm41_KEN_shp/gadm41_KEN_1.shp
ogr2ogr -f GeoJSON -t_srs EPSG:4326 -simplify 0.005 -lco COORDINATE_PRECISION=5 kenya-atlas-web/data/lakes.geojson kenlakes/KEN_Lakes/KEN_Lakes.shp
```
