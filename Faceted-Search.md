
Current GeoNetwork Functionality
================================

Overview
--------

Lucene Index Configuration
--------------------------

Refer [GeoNetwork Lucene Index configuration]

Facetted Search Configuration
-----------------------------

Refer [GeoNetwork Faceted Search Configuration]

NB: Need to add required facets to be indexed to hits section so that they are added to the index at indexing time and then you can set up another def entry for facets to be counted using these e.g. for use in portal.

Search request
--------------

http://catalogue-rc.aodn.org.au/geonetwork/srv/eng/xml.search.summary?longParamName=Skin%20temperature%20of%20the%20water%20body

Search response
---------------

```
<?xml version="1.0" encoding="UTF-8"?>
<response from="1" to="4" selected="0">
  <summary count="4" type="local" hitsusedforsummary="4">
    <platformNames>
      <platformName count="4" name="orbiting satellite" indexKey="platform" />
    </platformNames>
    <longParamNames>
      <longParamName count="4" name="Skin temperature of the water body" indexKey="longParamName" />
    </longParamNames>
    <organisationNames>
      <organisationName count="4" name="Australian Bureau of Meteorology (BOM)" indexKey="orgName" />
      <organisationName count="4" name="Integrated Marine Observing System (IMOS)" indexKey="orgName" />
    </organisationNames>
  </summary>
  <metadata>
    <geonet:info xmlns:geonet="http://www.fao.org/geonetwork">
      <id>22853</id>
      <uuid>52c92036-cea9-4b1a-b4f0-cc94b8b5df98</uuid>
      <schema>iso19139.mcp-2.0</schema>
      <createDate>2014-05-27T09:38:06</createDate>
      <changeDate>2014-06-10T14:44:12</changeDate>
      <source>5c6d6b45-1659-435c-91a7-4147caeed8a4</source>
      <selected>false</selected>
    </geonet:info>
  </metadata>
  <metadata>
    <geonet:info xmlns:geonet="http://www.fao.org/geonetwork">
      <id>22842</id>
      <uuid>aaad092c-c3af-42e6-87e0-bdaef945f522</uuid>
      <schema>iso19139.mcp-2.0</schema>
      <createDate>2014-04-03T15:14:17</createDate>
      <changeDate>2014-06-10T14:21:47</changeDate>
      <source>5c6d6b45-1659-435c-91a7-4147caeed8a4</source>
      <selected>false</selected>
    </geonet:info>
  </metadata>
  <metadata>
    <geonet:info xmlns:geonet="http://www.fao.org/geonetwork">
      <id>22841</id>
      <uuid>7fda8e44-d00a-4e0b-b686-b24c33c6c3ab</uuid>
      <schema>iso19139.mcp-2.0</schema>
      <createDate>2014-05-27T09:39:09</createDate>
      <changeDate>2014-06-10T14:44:29</changeDate>
      <source>5c6d6b45-1659-435c-91a7-4147caeed8a4</source>
      <selected>false</selected>
    </geonet:info>
  </metadata>
  <metadata>
    <geonet:info xmlns:geonet="http://www.fao.org/geonetwork">
      <id>22846</id>
      <uuid>093543af-48a0-4a15-9488-e6b60bb07fc7</uuid>
      <schema>iso19139.mcp-2.0</schema>
      <createDate>2014-04-03T15:15:01</createDate>
      <changeDate>2014-06-10T14:28:43</changeDate>
      <source>5c6d6b45-1659-435c-91a7-4147caeed8a4</source>
      <selected>false</selected>
    </geonet:info>
  </metadata>

```

Lucene faceted search
---------------------

Refer [Apache Lucene Faceted Search User's Guide] - this guide is for 4.1.0 - its changed a bit since then

Proposed New Functionailty
==========================

Overview
--------

```
Vocab extract
-------------

vocab database  ->   geonetwork update process  ->  geonetwork thesauri

Facet Indexing
--------------

metadata                <->       Create/Update Metadata        ->   lucene index / lucene taconomy
geonetwork thesauri      ->

Faceted Search/Drilldown
------------------------

lucene index / lucene taxonomy     ->       search         ->     results / facet summary
facet summary config               ->


```

Vocab Extract
-------------

Use geonetwork thesauri upload service (skos/rdf input) to upload terms and classification information sourced from the vocab database

Requires a mapping from the database to skos/rdf and a process to do the extract and upload

Facet Indexing support
----------------------

Add support for indexing category paths (category paths are what are used in lucene 4.1.0). In particular, support the indexing of category paths added to indexing documents created by a schema's index-fields.xsl stylesheet e.g.

```
<CategoryPath>
  <Category>Platform</Category>
  <Category>Ship</Category>
  <Category>L'Astrolabe</Category>
</CategoryPath>
```
The top category, in this case 'Platform' is called a dimension and lucene has changed in 2.8.1 to index facets by adding them as a different type of field specifying its dimension and category path rather than using a CategoryPath as per 4.1.0.  So, for example in 4.8.1 the following would be more in line with the way facets are actually indexed there

```
<FacetField dimension="Platform">
  <Category>Ship</Category>
  <Category>L'Astrolabe</Category>
</FacetField>
```

TODO: GeoNetwork supports different languages - so need to check whats required there if anything

TODO: Think about upgrading GeoNetwork to latest lucene release (issue: code divergence from core 2.10, but doing this in trunk is desireable)

Vocabulary Lookup support
-------------------------

We need to add be able to lookup categories (classifications) to which terms marked up in the metadata belong to at indexing time.  A java api needs to be available that can be used by the MCP 2.0 index-fields.xsl to lookup classification details.  Geonetwork uses openrdf to access concept/classification information loaded from skos/rdf files, so this would involve filling any gaps in what GeoNetwork already provides if there are any.

Faceted Search Configuration
-----------------------------

The current single level faceted search functionality in GeoNetwork is configured by specifying what fields requested to be indexed in schema index-fields.xsl should also be indexed as facets and what their parent category (aka dimension) should be.

When building a search response, the results_summary or other sibling element in this config file is used to specify what dimensions (indexed items) to count.

Using the hits section to specify what facets to be indexed will be retained for backwards compatibility and for ease of configuration of simple single level faceted search across schema types, but to enable facets to be indexed as required on a schema by schema or on an installation by installation basis, the faceted indexing support provided above will be used.

To specify what dimensions should be counted and how the existing response summary functionality will be enhanced to include summarisation/counting of facets indexed using the new faceted indexing functionailty.  For example support for an indexed dimension summary including depth to summarise to:

```
<portal_summary>
  <item ...>
  <item name="platform" plural="platforms" dimension="Platform" depth="2" sortBy="count" sortOrder="desc" max="10"/>
</portal_summary>
```

In theory, it should also be possible to let the client specify what dimensions to summarise and how, but haven't looked at this for the moment

Search Request
--------------

WIP

http get - need to work out how to encode multiple hierachical drilldown request

e.g. 

http post simple

Can post xml request - GeoNetwork can handle this no problem


Search response
---------------

Something like

```
<?xml version="1.0" encoding="UTF-8"?>
<response from="1" to="4" selected="0">
  <summary count="4" type="local" hitsusedforsummary="4">
    <Dimension name="Platform">
      <Category name="Ship" count="4">
         <Category name="L'Astrolabe count=2/>
         <Category name="Aurora Australis"/>
    </dimension>
    ...
  </summary>

```


[GeoNetwork Lucene Index configuration]:http://geonetwork-opensource.org/manuals/trunk/eng/users/admin/advanced-configuration/index.html#lucene-configuration
[GeoNetwork Faceted Search configuration]:http://geonetwork-opensource.org/manuals/trunk/eng/users/admin/advanced-configuration/index.html#faceted-search-configuration
[Apache Lucene Faceted Search User's Guide]:http://lucene.apache.org/core/4_0_0/facet/org/apache/lucene/facet/doc-files/userguide.html
