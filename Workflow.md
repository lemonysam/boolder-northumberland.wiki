1. Create Area in admin interface
2. Add problems to Area in admin interface
3. Take photos of all problems on geodata enabled camera, i.e. phone
4. Upload photos to problems as topo
5. Download map data from Admin interface
6. Position problems and boulders in JOSM
7. Upload GEOJSON using admin interface
8. Run `rake mapbox:areas` and `rake mapbox:problems include_boulders=true` to dump the full map data to s3
9. Replace Mapbox tilesets with files from s3