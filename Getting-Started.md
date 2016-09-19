This is a walk through guide to get your portal serving data once you have it installed.

## Adding a GeoNetwork
The AODN portal needs a GeoNetwork instance to provide search functionality. 

We recommend using the IMOS version of GeoNetwork.  You can find the latest version on our <a href="http://imos-binary.s3-website-ap-southeast-2.amazonaws.com/?prefix=jobs/geonetwork_prod/">public S3 bucket</a>. Download geonetwork.war and deploy it to a tomcat instance.

nb. Our GeoNetwork build contains all the necessary schema plugins.  

You will also need to install our thesauri.  Please download the following SKOS vocabulary files:

<a href="https://researchdata.ands.org.au/apps/vocab_service/#!/view/114">Parameter vocabulary</a>

<a href="https://researchdata.ands.org.au/apps/vocab_service/#!/view/115">Platform vocabulary</a>

Import these into geonetwork via the geonetwork admin interface.

Your portal will need to know where to find a GeoNetwork. You configure this by adding a line to your Portal.groovy file.  For example:

```geonetwork.url = "https://catalogue-123.aodn.org.au/geonetwork"```

Restart tomcat after you've changed the file and you should see any public metadata records in step one of the portal.

## Adding Metadata
The AODN portal depends on metadata from GeoNetwork that conforms to the ISO19115-MCP standard. The portal uses online resources defined in the metadata (such as web map and data download services) to provide visualization, filtering, and download functionality. 

Documentation describing how to configure your metadata is available <a href="https://github.com/aodn/aodn-portal/wiki/Metadata">here</a>.

## Adding A Server
The AODN portal will not use untrusted WMS and WFS servers.  You must configure a white list in your portal.groovy file.

   