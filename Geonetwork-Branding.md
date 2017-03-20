
This guide assumes that you have set up your AODN stack as per https://github.com/aodn/aodn-portal/wiki/Setting-up-AODN-stack-without-Chef

Geonetwork webapp is running in `/usr/share/tomcat/webapps/geonetwork`. Navigate to this directory.

Go to the directory `./conf/Catalina/localhost` and create the file `geonetwork.xml`. This is an apache context xml file.

Set permissions on the file:

`chmod 755 geonetwork.xml`
`chown tomcat.tomcat geonetwork.xml` (where tomcat is the default tomcat user; the name of the file must be the same as the webapp folder name, adjust as appropriate)

Edit the file to create the environment variable for geonetwork config overrides:

```
<?xml version='1.0' encoding='utf-8'?>
<Context>
    <!-- Default set of monitored resources -->
    <WatchedResource>WEB-INF/web.xml</WatchedResource>

    <Environment name="aodn.configuration" value="/usr/share/tomcat/webapps/geonetwork/conf/geonetwork/config-overrides.xml" type="java.lang.String" override="true"/>
</Context>
```

Now we need to create the file defined in the `aodn.configuration` environment variable. If the geonetwork folder does not exist under conf, create it here. 

Go to `/usr/share/tomcat/webapps/geonetwork/conf/geonetwork` and create the file `config-overrides.xml`. 

Set permissions on the file: 

`chmod 755 config-overrides.xml`
`chown tomcat.tomcat config-overrides.xml`

Edit the file with the following:

```
<overrides>
<!-- branding overrides -->
    <file name=".*WEB-INF/config-gui\.xml">
        <addXml xpath=".">
            <banner>
                <headerLeftImage>path-or-url-to-left-image.png</headerLeftImage>
                <headerRightImage>path-or-url-to-right-image.png</headerRightImage>
            </banner>
        </addXml>
    </file>
</overrides>
```

To configure geoserver baselayers for geonetwork, add the following lines within the `overrides` tag:

```
    <file name=".*WEB-INF/config-gui\.xml">
        <replaceXML xpath="mapSearch/layers">
            <layer server="https://my_geoserver/geoserver/wms" tocName="Borders"  params="{layers: 'gn:ne_50m_boundary_da,gn:ne_50m_boundary_lines_land,gn:ne_50m_coastline', transparent: 'true', format: 'image/png'}"  options="{}" />
            <layer server="https://my_geoserver/geoserver/wms" tocName="Ortophoto" params="{layers: 'gn:world', format: 'image/jpeg'}" options="{isBaseLayer: true}" />
        </replaceXML>
        <replaceXML xpath="mapViewer/layers">
            <layer server="https://my_geoserver/geoserver/wms" tocName="Borders"  params="{layers: 'gn:ne_50m_boundary_da,gn:ne_50m_boundary_lines_land,gn:ne_50m_coastline', transparent: 'true', format: 'image/png'}"  options="{}" />
            <layer server="https://my_geoserver/geoserver/wms" tocName="Ortophoto" params="{layers: 'gn:world', format: 'image/jpeg'}" options="{isBaseLayer: true}" />
        </replaceXML>
    </file>
```

Restart tomcat to pick up the config changes `sudo systemctl restart tomcat`