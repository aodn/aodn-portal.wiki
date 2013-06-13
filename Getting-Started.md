This is a walk through guide to get your portal serving data once you have it installed.

For configuring your portal please see the [AODN portal configuration repository](https://github.com/aodn/aodn-portal-config)

## Logging In

The portal uses OpenID to manage authentication of user accounts. The OpenID providers are specified in the portal configuration. By clicking the login link at the top right hand corner of your portal the user can select their OpenID provider.

Once you have signed in, if you are the first person to have signed in you will automatically be an administrator, hopefully you are. Otherwise you will need an administrator to set you up with administrator permissions or have them step through this guide.

Click the **Administration** link in the top right hand corner.

## Hook Up Geonetwork

On the main administration page set the **Catalog URL** value to the URL of your Geonetwork server and click either _Update_ button located at the top and bottom of the form.

## Add A Server

From the menu under **Portal Config**, next to the **Server** link, click **create**. In the URI field enter the WMS (or similar) endpoint, for example, http://geoserver.aodn.org.au/geoserver/wms/ then fill in the rest of the information and click **Create**, a description of fields follows. Note that you can also add NcWMS servers.

### Description Of Fields

**URI** The WMS (or similar) endpoint e.g. http://geoserver.aodn.org.au/geoserver/wms/

**Short Acron** A short acronym to describe your server, e.g. AODN-Geoserver.

**Type** The type of server you are adding, e.g. WMS-1.3.0.

**Name** A name for your server e.g. AODN Geoserver.

**Disable** Disable/enable the server, generally set to false (unchecked).

**Allow Discoveries** Whether or not this server should be visible to the WMS Scanner controls, in most cases you will want this to be true (checked).

**Comments** Any comments you may want to make about the server record or share with other administrators.

**Opacity** The opacity level layers from the server should be rendered with in the portal.

**Image Format** The format of the server layer images, usually image/png

**Info Format** The format of the server's GetFeatureInfo response

**Scan Frequency** How often the WMS Scanner service will check this server for layers.

**Username For Protected Server** The basic authentication username for a server sitting behind basic authentication.

**Password For Protected Server** The basic authentication password for a server sitting behind basic authentication.

## Adding Layers

There are two ways to add layers, either manually or via a WMS Scanner service. The WMS Scanner service is the preferred method of AODN.

### Scanning Layers

From the menu under **Portal Config**, click **WMS Scanner Controls**

First test that scanner can callback to your portal instance by clicking **Test** next to the callback URL at the top of the page under **Configuration**.

If scanner cannot reach your portal it might be behind a firewall. You will not be able to use the scanner until your callback issue is resolved. Resolving any issues is left up to the reader.

If you checked **Allow Discoveries** when you created a server it should appear in a list under **Applicable Servers**.  From that list identify a server you wish to scan and click **Create Scan Job**.

A scan job service will be created and started. Depending on the number of layers on the server the scan can take from a few seconds to a few minutes to run. The controls page will refresh every 30 seconds. If the scan job errors get in touch with us through the [Issues](https://github.com/aodn/aodn-portal/issues) system here on GitHub.

Once the scans are complete you can build a menu.

### Manually Add A Layer

From the menu under **Portal Config**, next to the **Layer** link, click **create**. Fill in the details and click **Create**

## Add A Menu

There is already a menu created for you but is currently empty, to view it click **Menu** from the menu under **Portal Config**. Click **Default Layers Menu**, then click **Edit**.

The root folder named **Default Base Layers** does not display in the menu tree in portal.

The datagrid on the right is used to locate your layers. The solid bar rows represent server names and the entries are layers. You can add an entire server to the menu, individual layers or custom named folders.

### Adding A Server

To add an entire server click and drag and drop the solid bar containing the server name on to the menu tree. If you cannot see the server name in the datagrid enter a term partially matching the _title_ of a layer on the server into the filter field and click Filter. For example I cannot see the AODN Geoserver, I know that the AODN Geoserver has a layer with the title 'Commonwealth Marine Protected Areas' so I could enter 'marine' into the filter. Clear any applied filter by clicking Reset.

Once you have added a server you should see a folder named after the server in the tree. You will not at this point see any of the server's layers listed under the folder but the whole server tree has been added.

### Adding A Layer

You can use the filter to locate the layer you want to add. Then drag and drop the layer onto the menu tree where you would like it displayed.

### Adding A Custom Folder

Right click on the folder under which you would your folder to appear. Select **Add Menu Branch**, enter a name for the folder and click **Ok**. You can now add servers and layers under this folder.

### Saving The Menu

Weirdly the save button appears in top menu bar near the **Home** button, do not forget to click **Submit new menu** or **Save Edited Menu** to save your changes.

### Renaming A Folder

Right click on the folder under which you would your folder to appear. Select **Rename**, enter the new name for the folder and click **Ok**.

### Deleting A Server Or Layer

Right click on the node in the menu tree and click **Remove**.

### Create Your Own Menu From Scratch

From the menu under **Portal Config**, next to the **Menu** link, click **create**.  Enter a name for the menu, note the name will not be displayed in the portal. Click **Ok**, add servers, layers and folders as per the instructions above.

### The Datagrid Is A Bit Meh

We are aware that the datagrid is not particularly helpful, if you feel strongly about this please raise or +1 an issue on the [Issue Tracker](https://github.com/aodn/aodn-portal/issues)

At this point you can click the **Home** button in the top left and you should have a portal serving layers.