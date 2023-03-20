The Portal uses the metadata record alone to determine the download options for a particular data collection.

The list of download handlers with their associated protocols is as follow:
| Handler | Protocol | Download Options label| 
| -- | -- | -- |
| BodaacDownloadHandler | IMOS:AGGREGATION--bodaac | 'List of URLs' , Un-subsetted NetCDFs |
| AlaDownloadHandler | ALA:Occurrence-download | CSV - ALA , TSV - ALA , SHP - ALA |
| DataTrawlerDownloadHandler | WWW:DOWNLOAD-1.0-http--csiro-oa-app | CSV - DataTrawler |
| FileListDownloadHandler | AODN:FILE-list | Un-subsetted Non-NetCDFs |
| GogoduckDownloadHandler, PointCSVDownloadHandler | OGC:WPS--gogoduck | NetCDF - gridded , CSV - gridded (point timeseries) |
| PythonDownloadHandler | 'OGC:WFS' ,  'OGC:WFS-1.0.0-http-get-capabilities | Python | 
| ShapeFileDownloadHandler | OGC:WFS-1.0.0-http-get-feature--shapefile | Shapefile |
| WfsDownloadHandler | OGC:WFS, OGC:WFS-1.0.0-http-get-capabilities | CSV - non-gridded |

To set one of this protocol for a dataset collection:
1. add/update the "OnLine resource", under "Distribution" when editing the metadata record (Note: use full view)
1. select one Protocol
1. Update the following (see examples in the table below):
    - Linkage
    - Name of the resource (this will update the download label shown on step 3, the default names are listed in the table above)
    - Description

To find working example of other collections that are using the protocol you're thinking of using, type in the protocol's name in the Geonetwork search bar. The search runs on the xml file of the record, therefore would include the protocol's name.


Service | Feature | Online resource type / Protocol | Name of the resource | Online resource href / Linkage
--------|---------|----------------------|----------------------|---------------------
WFS | CSV download, Python code snippet download | OGC:WFS-1.0.0-http-get-capabilities | Name of the layer e.g. `aatams_sattag_qc_nrt_profile_data` | URL of the Geoserver e.g. `http://geoserver-rc.aodn.org.au/geoserver/ows`
BODAAC | Download size estimation, List of URLs, Unsubsetted NetCDF | IMOS:AGGREGATION--bodaac | Name of the layer containing the URLs, the `#` symbol, then the name of the column containing the source URL (with no spaces) e.g. `acorn_hourly_avg_rot_nonqc_timeseries_url#file_url` | URL of the Geoserver e.g. `http://geoserver-rc.aodn.org.au/geoserver/ows`
GoGoDuck | Subsetted NetCDF download | IMOS:AGGREGATION--gogoduck , OGC:WPS--gogoduck| Name of the layer containing the URLs e.g. `cars_australia_weekly`| URL of the Geoserver e.g. `http://geoserver-rc.aodn.org.au/geoserver`
FILE-list | Download original files listed in WFS | AODN:FILE-list | Name of download option in Portal: e.g. `Un-subsetted Non-NetCDFs`, `Original CSV files`, `Original files (zipped)` | Complete Geoserver WFS request to get file URLs in CSV format e.g. `http://geoserver-rc.aodn.org.au/geoserver/ows?service=WFS&request=GetFeature&typeName=aodn_nsw_oeh_bathy_map&propertyName=url&outputFormat=csv`, `https://geoserver-rc.aodn.org.au/geoserver/ows?service=WFS&request=GetFeature&typeName=imos:animal_tracking_acoustic_qc_detection_map&propertyName=url&outputFormat=csv`