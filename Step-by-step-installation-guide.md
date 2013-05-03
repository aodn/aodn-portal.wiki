# Step-by-step Installation Guide

This guide is under construction

## Prerequisites

### Java
You will need the Sun JDK.  OpenJDK can cause problems. 

Test your version with:

$ java -version

### PostgreSQL
Install PostgreSQL. 

e.g. $ sudo apt-get install postgresql

Create a database called aodn_portal.

e.g. CREATE DATABASE aodn_portal;

### Tomcat
Please download and install tomcat from [here](http://tomcat.apache.org/download-70.cgi).

It is recommended that you _do not_ install tomcat using apt-get or yum. If you install tomcat using one of these package managers you may end up missing a jar needed by grails.

Make sure Tomcat is running by pointing your browser at hostname:8080.  You should see a web page telling you that Tomcat is installed correctly.

## Portal Installation

### Deploy the war
Download the latest war from [here](http://binary.aodn.org.au/).

Rename the war to something appropriate.  E.g. aodn.war

Copy to the tomcat webapps directory ($CATALINA_HOME/webapps)

Tomcat should extract the war and create a directory called aodn.  If not, you will have to reconfigure tomcat to auto-extract, or extract it manually (e.g. jar -xvf aodn.war).

### Configuration

You will need to configure a few things before the portal will run correctly. 

Download a copy of a portal config file from [here](https://github.com/aodn/aodn-portal-config).

Rename it to match you webapp name (which we called aodn). ie. Rename it to Aodn.groovy.

Copy Aodn.groovy to $CATALINA_HOME/conf/Catalina/localhost/

Modify Aodn.groovy as appropriate.  You'll definitely need to change a couple of the URLs:
// URLs
grails.serverURL = "http://your_host_name:8080/aodn"
...
openIdProvider.url = "https://www.google.com/accounts/o8/id"

You will also need to modify your context.xml which should be in $CATALINA_HOME/conf

Add the following elements:
&lt;Environment name="aodn.configuration" value="**PATH_TO**/conf/Catalina/localhost/Aodn.groovy" type="java.lang.String" override="true"/&gt;

&lt;Resource name="jdbc/aodnportal" auth="Container" type="javax.sql.DataSource" driverClassName="org.postgresql.Driver" url="jdbc:postgresql://localhost:5432/aodn_portal" validationQuery="select version()" username="**XXXXX**" password="**XXXXX**" maxActive="20" maxIdle="10" maxWait="60" testOnBorrow="true" testWhileIdle="true" testOnReturn="true"/&gt;


### Test
Point your browser at hostname:8080/aodn.

You should see an empty portal.

### Configuration

See [here](https://github.com/aodn/aodn-portal/wiki/Getting-Started) for instructions on how to administer and add data to your portal.

## Common Problems

### javax.naming.NameNotFoundException

If you see the following error in catalina.out you have a problem in your configuration.  Please review the configuration instructions above.

javax.naming.NameNotFoundException: Name [jdbc/aodnportal] is not bound in this Context. Unable to find [jdbc]

