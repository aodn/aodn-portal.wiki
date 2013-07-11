# Roadmap

## Product vision
The AODN portal is a web application for finding and downloading geospatial data.  By the end of the 2013-2014 financial year you will be able to download data in three easy steps:

1. You will find datasets by browsing classifications (such as parameter, location and organisation) in any order and in any combination.
2. You will be able to refine and visualise the datasets that you have selected.  (eg. filter, aggregate, animate, and plot).
3. You will download your data bundle with a single click.  The download button will be clear and inviting.

The user interface will be responsive, robust, and it will hide backend complexity from the user.  

See further down for a mockup of the new interface


### Download cart
This feature will allow users to add datasets (ie layers) to the map for download as a zipped data bundle. The contents of the portal map will BE the contents of the download cart. In other words, the portal map will be a visualisation of the data to be downloaded. A list view will also be available. There will be a prominent download button on the map view. When the user clicks "download", the data represented on the map will be deliverd as a zip file. The data can be in three forms. 1. Non-gridded data (stored in a DB and served through geoserver). 2. Gridded data stored as NetCDF files and served through ncWMS and the AO-DAAC. 3. Additional data attached to the metadata.

Non-gridded data (such as time-series and profile data) will be available as either CSV, NetCDF, or KML.
Gridded data will be available as either NetCDF, HDF, ASCII, or as a list of OPeNDAP URLs.  



### Faceted search
The menu tree will be replaced with a faceted search.  Classifications will include parameter, organisation, instrument, location, and date.  Search results will appear to the left of the map.  If the user clicks on a search result, it will be added to the map.

### Data filtering
Once users have added WMS representations of data collections to the map, they may want to download the data.  Users, however, will often not want to download all the data that is represented by a layer on the portal.  They will want to subset it first.  There are two types of data (gridded, and non-gridded) and these will be treated differently.

**Gridded Data**
The [AO-DAAC application](http://projects.arcs.org.au/trac/aodaac/) is an application developed by the CSIRO that subsets and aggregates gridded data, split across multiple files, into a single file for download.  It is a standalone application, but a tab will be added to the portal's right hand panel that will provide a graphical front end to the AO-DAAC API. This will be integrated with the enhancements to the download cart and animation features. 

In the case of IMOS at least, gridded data is served through ncWMS.  Behind the scenes it is stored in NetCDF files.  ncWMS allows the data to be visualised and animated in the portal.  Subsetting is made possible by the AODAAC.  The AODAAC also allows subsetted data that spans more than one file to be aggregated into a single file and returned to the user.  In other words, the user can specify a space/time region to be visualised through animation, and then downloaded as a single netCDF or HDF file containing data only from the space/time region of interest.  Both the animation and aggregation features already exist, but these will be merged into a single feature with a single user interface.


**Non-gridded Data**
In the case of IMOS, non-gridded data is again stored as NetCDF files.  This data will be harvested into a relational database and served through GeoServer as WMS layers.  GeoServer also supports WFS.  Using CQL queries sent to GeoServer, the portal will allow the user to visually filter non-gridded data on the map and then download the underlying data from the database.  The data will be downloadable in a variety of data formats (see next section).  

In the case of Argo data, there will be two different views. The first one will represent the last location of the floats on the map. The other view will contain all the data for all the parameters and all the profiles. A mapping between the two views will be necessary as when you are filtering the map you will want to download the corresponding data. This type of configuration will be needed for most IMOS datasets (profile data like Argo or XBT and also timeseries like moorings or ships data)

### Mockup of New Interface

Landing page
![Home](https://sites.google.com/site/emiiscrumwhiteboard/_/rsrc/1360285101324/product-vision/A%20-%20Welcome.png)


Search for collections using facets such as parameter, location, platform, organisation etc. Search results appear in the middle.
![Search](https://sites.google.com/site/emiiscrumwhiteboard/_/rsrc/1360285134457/product-vision/B%20-%20Step%201.png)


Visualise and subset selected collections.  For example, select data from a particular ship in a particular year - results are reflected in what you see on the map.  Data can also be animated, charted etc. 
![Filter](https://sites.google.com/site/emiiscrumwhiteboard/_/rsrc/1360285148967/product-vision/C%20-%20Step%202.png)


Download the subsetted data (shown on the map) in any format.
![Download](https://sites.google.com/site/emiiscrumwhiteboard/_/rsrc/1360285171785/product-vision/D%20-%20Step%203.png)