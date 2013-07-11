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

### Subsetting and aggregation of gridded datasets
The [AO-DAAC application](http://projects.arcs.org.au/trac/aodaac/) will be integrated into the portal. The AO-DAAC is an application developed by the CSIRO that subsets and aggregates gridded data, split across multiple files, into a single file for download.  It is a standalone application, but a tab will be added to the portal's right hand panel that will provide a graphical front end to the AO-DAAC API. This will be integrated with the enhancements to the download cart and animation features (see below).  

### Data filtering
Once users have added WMS representations of data collections to the map, they may want to download the data.  Users, however, will often not want to download all the data that is represented by a layer on the portal.  They will want to subset it first.  There are two types of data (gridded, and non-gridded) and these will be treated differently.

#### Gridded Data
In the case of IMOS at least, gridded data is served through ncWMS.  Behind the scenes it is stored in NetCDF files.  ncWMS allows the data to be visualised and animated in the portal.  Subsetting is made possible by the AODAAC.  The AODAAC also allows subsetted data that spans more than one file to be aggregated into a single file and returned to the user.  In other words, the user can specify a space/time region to be visualised through animation, and then downloaded as a single netCDF or HDF file containing data only from the space/time region of interest.  Both the animation and aggregation features already exist, but these will be merged into a single feature with a single user interface.

Two workflows should be possible to access gridded data. The user will search and find datasets of interest. 

In one option the user will go to the map to have a first look at the data and use the map to display the data. Then if the data is of interest, the user will want to download it.

In the second option, the user has found the appropriate product, he does not need to visualise it, he just need to request the data to download.  


#### Non-gridded Data
In the case of IMOS, non-gridded data is again stored as NetCDF files.  This data will be harvested into a relational database and served through GeoServer as WMS layers.  GeoServer also supports WFS.  Using CQL queries sent to GeoServer, the portal will allow the user to visually filter non-gridded data on the map and then download the underlying data from the database.  The data will be downloadable in a variety of data formats (see next section).  

In the case of Argo data, there will be two different views. The first one will represent the last location of the floats on the map. The other view will contain all the data for all the parameters and all the profiles. A mapping between the two views will be necessary as when you are filtering the map you will want to download the corresponding data. This type of configuration will be needed for most IMOS datasets (profile data like Argo or XBT and also timeseries like moorings or ships data)


### Data filtering
If the user clicks the download button, the filters applied to the layers will be applied to the data itself (ie. the database that sits behind the WMS layer). This will allow the user to download data from the database as either CSV or KML.  If the data was harvested from NetCDF files, there will be an option to download a list of OPeNDAP URLs (which will be useful for large datasets). 

### Multiple download formats
The data filtering feature (above) will allow multiple download formats.

### Deployment scripts
We will create chef scripts for portal installation.  We may also create a VM image that can be launched in the [NeCTAR Research Cloud](http://www.nectar.org.au/research-cloud).

### Externalise portal config
We will externalise portal configuration so that people/groups can run up their own portal instance and configure it without needing to modify the code base.

### Add date range and bounding box to faceted search
We will add "from date", "to date", and a bounding box to the faceted search feature.

## Other features under consideration

### OpenID to work with external providers
Portal authentication currently relies on OpenID, but it only works with the AODN provider.  We will improve it so that any OpenID provider can be used.  Users will then be able to login with their Google, Yahoo, or any other OpenID provider account.  

### Improve layout of admin area
The admin area in the portal is auto generated by Grails. It is fine for us, but we will tidy it up now that others are also deploying their own instances.

### Support metadata records with multiple layers
Metadata records may be associated with multiple layers.  When such a record is selected from the faceted search, the portal will add all layers to the the map control - but will leave all but the first unchecked.  If the user would like to see the other layers, he/she will use the map control to select them.

### Harmonise AODAAC and animation features
The AODAAC and animation features both allow the user to select a space and time region for a gridded dataset.  One feature is for downloading, and the other for visialisation.  We will harmonise these so that it becomes a single feature.  The user can then visualise a gridded dataset across time, and then download the time/space region of interest.

### Consolidate WMS and WFS scanner controls
The WMS and WFS scanner controls will be consolidated into a single scanner control area within the admin section.

### Charting
A charting application was developed by [AIMS](http://www.aims.gov.au/) (with [IMOS](http://www.imos.org.au/) funding). This will allow users to create plots of time series datasets discovered in the portal.  The charting application will run as a stand-alone instance, but we will link to it from within the portal.  The charting application should be released as a separate open-source project. 

### Button to remove inactive layers
A button will be added to the map controls, that when clicked, will remove all unchecked layers.

### Test for unavailable layers
The portal will detect outages behind the scenes and 'grey out' layers and/or entire folders in the layer tree to indicate cached or unavailable. The data owners will receive email warnings if their layers become unavailable. (This could be handled by the WMS scanner - meaning that data owners will receive emails each time the scanner runs until they fix the issue). The data owners will also have the ability to log in and rescan their own WMS servers once they have rectified problems at their end

### ANDS DOI
We will add support for ANDS [Digital Object Identifiers](http://ands.org.au/guides/doi.html)

### Track data downloads
We will add a log of data downloaded by portal users - for statistical purposes.

### User cancel of transect
There is a button to start a transect, but a double click is required to terminate it.  This is confusing to some users, so we will add a button that will end the transect.  

### Improve time slice selector in animate feature
It is possible to select an individual time slice using the animation feature.  This is not, however, very intuitive.  We will improve this time slice selection feature so that it is more obvious.

### Interactive help
A context sensitive help feature.

### Mockup of New Interface

Landing page
![Home](https://sites.google.com/site/emiiscrumwhiteboard/_/rsrc/1360285101324/product-vision/A%20-%20Welcome.png)


Search for collections using facets such as parameter, location, platform, organisation etc. Search results appear in the middle.
![Search](https://sites.google.com/site/emiiscrumwhiteboard/_/rsrc/1360285134457/product-vision/B%20-%20Step%201.png)


Visualise and subset selected collections.  For example, select data from a particular ship in a particular year - results are reflected in what you see on the map.  Data can also be animated, charted etc. 
![Filter](https://sites.google.com/site/emiiscrumwhiteboard/_/rsrc/1360285148967/product-vision/C%20-%20Step%202.png)


Download the subsetted data (shown on the map) in any format.
![Download](https://sites.google.com/site/emiiscrumwhiteboard/_/rsrc/1360285171785/product-vision/D%20-%20Step%203.png)