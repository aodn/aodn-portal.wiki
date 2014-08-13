The Portal now uses the metadata record alone to determine the download options for a particular data collection.

Service | Feature | Online resource type | Online resource name | Online resource href
--------|---------|----------------------|----------------------|---------------------
WFS | CSV download, Python code snippet download (*if enabled*) | OGC:WFS-1.0.0-http-get-capabilities | Name of the layer | URL of the Geoserver
AODAAC | Subsetted NetCDF download | IMOS:AGGREGATION--aodaac | product id (number) | Not used
BODAAC | Download size estimation, List of URLs, Unsubsetted NetCDF | IMOS:AGGREGATION--bodaac | Name of the layer containing the URLs, the `#` symbol, then the name of the column containing the source URL (with no spaces) | URL of the Geoserver
GoGoDuck | Subsetted NetCDF download | IMOS:AGGREGATION--gogoduck | Name of the layer containing the URLs | URL of the Geoserver