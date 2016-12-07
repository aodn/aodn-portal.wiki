The Portal now uses the metadata record alone to determine the download options for a particular data collection.

Service | Feature | Online resource type | Online resource name | Online resource href
--------|---------|----------------------|----------------------|---------------------
WFS | CSV download, Python code snippet download | OGC:WFS-1.0.0-http-get-capabilities | Name of the layer | URL of the Geoserver
BODAAC | Download size estimation, List of URLs, Unsubsetted NetCDF | IMOS:AGGREGATION--bodaac | Name of the layer containing the URLs, the `#` symbol, then the name of the column containing the source URL (with no spaces) | URL of the Geoserver
GoGoDuck | Subsetted NetCDF download | IMOS:AGGREGATION--gogoduck | Name of the layer containing the URLs | URL of the Geoserver
FILE-list | Download original files listed in WFS | AODN:FILE-list | Name of download option in Portal | Complete Geoserver WFS request to get file URLs in CSV format ([example](http://geoserver-rc.aodn.org.au/geoserver/ows?service=WFS&request=GetFeature&typeName=aodn_nsw_oeh_bathy_map&propertyName=url&outputFormat=csv))