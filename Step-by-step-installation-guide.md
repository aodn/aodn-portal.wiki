# Step-by-step Installation Guide

This guide is under construction

## Prerequisites
Make sure your package repositories are up to date `$ sudo apt-get update`

### Java
Test your version with:

`$ java -version`

Otherwise install via your package manager `$ sudo apt-get install java`

The Portal currently requires Java version 1.7.

### PostgreSQL
Install PostgreSQL. 

e.g. `$ sudo apt-get install postgresql`

The postgresql tool should have installed a few tools to help create databases and users.

Assume the postgres user `$ sudo su - postgres`

Create a portal database user `$ createuser aodn_portal`

Create a database called and have the user created above be the owner `$ createdb aodn_portal -O aodn_portal`

Log in to postgresql and set a password for the user

`$ psql`

`$ ALTER USER aodn_portal WITH PASSWORD 'yourpassword';`

#### PostgreSQL Configuration
You will likely need to change the postgres configuration to allow the portal application user to be able to connect, we have example configuration files [here](https://github.com/aodn/aodn-portal-config/tree/master/postgresql). The [postgresql.conf](https://github.com/aodn/aodn-portal-config/blob/master/postgresql/postgresql.conf) file has not been modified from a standard install so all you're likely to need to do is ensure that in the [pg_hba.conf](https://github.com/aodn/aodn-portal-config/blob/master/postgresql/pg_hba.conf) file `host` and `hostssl` have `md5` as their method;

```
hostssl all             all             0.0.0.0/0               md5
host    all             all             127.0.0.1/32            md5
```

### Tomcat
Please download and install tomcat from [here](http://tomcat.apache.org/download-70.cgi).

It is recommended that you _do not_ install tomcat using `apt-get` or `yum`, there are known issues installing Tomcat from apt on Ubuntu Quantal. If you install tomcat using one of these package managers you may end up missing a jar needed by grails.

Make sure Tomcat is running by pointing your browser at hostname:8080.  You should see a web page telling you that Tomcat is installed correctly.

## Portal Installation

### Deploy the war
Download the latest war from [here](http://binary.aodn.org.au/static/portal/).

Rename the war to something appropriate.  E.g. `aodn.war`

Copy the war to the tomcat webapps directory `$CATALINA_HOME/webapps` where `$CATALINA_HOME` is where you installed Tomcat to.

Tomcat should extract the war and create a directory called aodn.  If not, you will have to reconfigure tomcat to auto-extract, or extract it manually `$ jar -xvf aodn.war`

### Configuration

You will need to configure a few things before the portal will run correctly. Stop tomcat

`$ sudo service tomcat7 stop`

Firstly add a context.xml file to your Tomcat installation, grab the example [here](https://github.com/aodn/aodn-portal-config/blob/master/portal/aodn.xml) and save it to `$CATALINA_HOME/conf/Catalina/localhost/aodn.xml` please note that the xml file must have the same basename as the war file, e.g. if you called it aodn.war then it should be aodn.xml

Be sure to change the details in `Resource` element to match what you configured above for your database, if you have followed the instructions above verbatim you should only have to change the value for password.

Start tomcat `$ sudo service tomcat7 start` and browse to http://hostname:8080/aodn if all has gone well you should have a portal instance load. If not see the Common Problems section.

Now you can customise your portal. Stop Tomcat again

`$ sudo service tomcat7 stop`

Download a copy of a portal config file from [here](https://github.com/aodn/aodn-portal-config/blob/master/portal/AodnPortalConfig.groovy).

You can call it what you like but renaming to match you webapp name plus `PortalConfig` is a good idea, so for our example `AodnPortalConfig.groovy`.

Save `AodnPortalConfig.groovy` on your host, we suggest somewhere in the Tomcat conf directory, for example  `$CATALINA_HOME/conf/aodn`.

We use the Groovy DSL for configuration because we find it neater than the standard properties format. It is important that the code in your `.groovy` configuration file is valid Groovy code otherwise your portal will not start.

Now make sure that the portal knows about this external configuration, edit your `aodn.xml` file, or equivalent and add an `Environment` tag like the following;

`<Environment name="aodn.configuration" value="/var/lib/tomcat7/conf/aodn/AodnPortalConfig.groovy" type="java.lang.String" override="true"/>`

Where `name` must be `aodn.configuration` and `value` must be set to where you saved `AodnPortalConfig.groovy` or equivalent. If you have used the example `aodn.xml` and saved your `AodnPortalConfig.groovy` in the suggested directory you can uncomment the `Environment` entry that is already in `aodn.xml`

Modify Aodn.groovy as appropriate.  You'll definitely need to change a couple of the URLs:

`grails.serverURL = "http://hostname:8080/aodn"` where `aodn` is the name of the `.war` and `.xml` files above. It is important to have this URL correct as this is passed to the OpenID provider for the authentication return.

You may want to change `openIdProvider.url` the example configuration currently uses Google.

Start Tomcat again `$ sudo tomcat7 start`

Point your browser at http://hostname:8080/aodn

Your portal should load, you can now continue to apply your own configuration settings, remember to restart to Tomcat to pick up any configuration changes.

### Configuration

See [here](https://github.com/aodn/aodn-portal/wiki/Getting-Started) for instructions on how to administer and add data to your portal.

## Common Problems

### javax.naming.NameNotFoundException

If you see the following error in `catalina.out` you have a problem in your configuration.

`javax.naming.NameNotFoundException: Name [jdbc/aodnportal] is not bound in this Context. Unable to find [jdbc]`

This error means that the application could not find the expected JNDI entry defining the database resource. In your context file e.g `aodn.xml` if you have specified a different name in the `Resource` element, say, instead of 

```
<Resource name="jdbc/aodnportal" auth="Container"
            type="javax.sql.DataSource" driverClassName="org.postgresql.Driver"
            url="jdbc:postgresql://localhost:5432/aodn_portal"
            validationQuery="select version()"
            username="aodn_portal" password="password"
            maxActive="20" maxIdle="10" maxWait="60"

            testOnBorrow="true" testWhileIdle="true" testOnReturn="true"
        />
```

You have

```
<Resource name="jdbc/myportal" auth="Container"
            type="javax.sql.DataSource" driverClassName="org.postgresql.Driver"
            url="jdbc:postgresql://localhost:5432/aodn_portal"
            validationQuery="select version()"
            username="aodn_portal" password="password"
            maxActive="20" maxIdle="10" maxWait="60"

            testOnBorrow="true" testWhileIdle="true" testOnReturn="true"
        />
```

then you need to ensure that your external config has a matching name, in this example you would replace `jndiName = "java:comp/env/jdbc/aodnportal"` with `jndiName = "java:comp/env/jdbc/myportal"`

### Database Change Log Lock

The portal application uses a tool called [database migration](http://grails.org/plugin/database-migration) which is a Grails plugin wrapper around [Liquibase](http://www.liquibase.org/) a tool to help manage database changes in applications. Occasionally when Tomcat is stopped and started a lot Liquibase struggles to clean up after itself and a lock requires manual release.

To release the lock you want to execute the following update statement, you might need to become the `postgres` user first;

```
$ sudo su - postgres
$ psql
$ UPDATE databasechangeloglock set locked = false, lockgranted = null, lockedby = null;
```