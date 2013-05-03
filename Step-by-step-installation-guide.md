# Step-by-step Installation Guide

This guide is under construction

## Prerequisites

### Java
You will need the Sun JDK.  OpenJDK can cause problems. 
Test your version with:
$ java -version

### PostgreSQL
Install PostgreSQL. e.g. $ sudo apt-get install postgresql

Create a database called aodn_portal.
# ALTER USER postgres with encrypted password 'postgres';
CREATE DATABASE aodn_portal;

### Tomcat
Please download and install tomcat from here: http://tomcat.apache.org/download-70.cgi
It is recommended that you _do not_ install tomcat using apt-get or yum.
