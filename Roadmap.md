# Roadmap

## Product vision
The AODN portal is a web application for finding and downloading geospatial data.  By the end of June 2013 you will be able to download data in three easy steps:

1. You will find datasets by browsing classifications (such as parameter, location and organisation) in any order and in any combination.
2. You will be able to refine and visualise the datasets that you have selected.  (eg. filter, aggregate, animate, and plot).
3. You will download your data bundle with a single click.  The download button will be clear and inviting.

The user interface will be responsive, robust, and it will hide backend complexity from the user.  

See below for a mockup of the new interface


## Features planned for completion by June 2013

### Download cart
This feature will allow users to add datasets (ie layers) to the map for download as a zipped data bundle. The contents of the portal map will BE the contents of the download cart. In other words, the portal map will be a visualisation of the data to be downloaded. A list view will also be available. There will be a prominent download button on the map view. When the user clicks "download", the data represented on the map will be deliverd as a zip file. The data can be in three forms. 1. Data "attached" to the metadata record. 2. The data in the DB that sits behind the WMS layers. 3. AO-DAAC subsets/aggreagations

### Faceted search
The menu tree will be replaced with a faceted search.  Classifications will include parameter, organisation, instrument, location, and date.  Search results will appear to the left of the map.  If the user clicks on a search result, it will be added to the map.

### Subsetting and aggregation of gridded datasets
The [AO-DAAC application](http://projects.arcs.org.au/trac/aodaac/) will be integrated into the portal. The AO-DAAC is an application developed by the CSIRO that subsets and aggregates gridded data, split across multiple files, into a single file for download.  It is a standalone application, but a tab will be added to the portal's right hand panel that will provide a graphical front end to the AO-DAAC API. This will be integrated with the enhancements to the download cart and animation features (see below).  

### Layer filtering
The user will be able to filter layers on the map. For example, the user may select to filter by year and profile number.  Filtering options will appear in the right hand panel under a "filter" tab.  The filtering options displayed will be configured in the admin interface.  In other words, an admin user will need to add the filterable fields for each layer.  The admin user will be able to select these fields from a list scanned from the server.

### Data filtering
If the user clicks the download button, the filters applied to the layers will be applied to the data itself (ie. the database that sits behind the WMS layer). This will allow the user to download data from the database as either CSV or KML.  If the data was harvested from NetCDF files, there will be an option to download a list of OPeNDAP URLs (which will be useful for large datasets). 

### Multiple download formats
The data filtering feature (above) will allow multiple download formats.

### User cancel of transect
There is a button to start a transect, but a double click is required to terminate it.  This is confusing to some users, so we will add a button that will end the transect.  

### Deployment scripts
We will create chef scripts for portal installation.  We may also create a VM image that can be launched in the [NeCTAR Research Cloud](http://www.nectar.org.au/research-cloud).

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

### Externalise portal config
We will externalise portal configuration so that people/groups can run up their own portal instance and configure it without needing to modify the code base.

### Improve time slice selector in animate feature
It is possible to select an individual time slice using the animation feature.  This is not, however, very intuitive.  We will improve this time slice selection feature so that it is more obvious.

### Add date range and bounding box to faceted search
We will add "from date", "to date", and a bounding box to the faceted search feature.

### Interactive help
A context sensitive help feature.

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

### Mockup of New Interface

Landing page
![Home](https://sites.google.com/site/emiiscrumwhiteboard/_/rsrc/1360285101324/product-vision/A%20-%20Welcome.png)


Search for collections using facets such as parameter, location, platform, organisation etc. Search results appear in the middle.
![Search](https://sites.google.com/site/emiiscrumwhiteboard/_/rsrc/1360285134457/product-vision/B%20-%20Step%201.png)


Visualise and subset selected collections.  For example, select data from a particular ship in a particular year - results are reflected in what you see on the map.  Data can also be animated, charted etc. 
![Filter](https://sites.google.com/site/emiiscrumwhiteboard/_/rsrc/1360285148967/product-vision/C%20-%20Step%202.png)


Download the subsetted data (shown on the map) in any format.
![Download](https://sites.google.com/site/emiiscrumwhiteboard/_/rsrc/1360285171785/product-vision/D%20-%20Step%203.png)