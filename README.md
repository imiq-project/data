# IMIQ Data

* **magdeburg.osm.pbf**: Contains streets of Magdeburg (extracted from OpenStreetMap)
* **magdeburg_gtfs.zip**: Static schedule of trams and busses of Magdeburg

The file **magdeburg_ways.osm.pbf** augments **magdeburg.osm.pbf** and was generated as follows:

```sh
osmium add-locations-to-ways magdeburg.osm.pbf -o magdeburg_ways.osm.pbf 
```