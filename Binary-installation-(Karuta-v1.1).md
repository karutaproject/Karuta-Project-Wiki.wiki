# Server Requirements
1. Java version 6 or above
2. Tomcat version 7 or above required
3. MySQL v 5.5 or greater is required
4. Oracle v 11g or greater

# Server Hardware Requirements
1. CPU: Intel Xeon X3460 (2.80GHz)
2. RAM: 12GB
3. HDD: 1TB
4. Ubuntu 64bits.

# Browser
* Firefox v 40 or later
* Chrome v 44 or better (it have some functionality quirks)
* Safari v 7 or better
* Internet Explorer 9 or better

#Installing 
A complete Karuta installation includes downloading an installation of three web application components:

1.  [Fileserver](http://eportfolium.com/wardir/karuta-fileserver.war)
2.  [Backend](http://eportfolium.com/wardir/karuta-backend.war)
3.  [Frontend](http://eportfolium.com/wardir/karuta.war)

and setup and config files:

1. [persistence_config.properties](http://eportfolium.com/wardir/persistence_config.properties)
2. [configKaruta.properties](http://eportfolium.com/wardir/configKaruta.properties)
3. [roleMap.properties](http://eportfolium.com/wardir/roleMap.properties)
4. [karuta-backend.sql](http://eportfolium.com/wardir/karuta-backend.sql)

Tomcat 7 and MySQL 5.5 are recommended.

1. Create a MySQL database for Karuta
2. Import karuta-backend.sql in MySQL

```mysql -u username -ppassword karuta < /path/to/karuta-backend.sql```

3. Create a directory karuta-fileserver_config in the Tomcat root directory and copy persistence_config.properties inside
```
mkdir /path/to/apache-tomcat/karuta-fileserver_config
cp /path/to/persistence_config.properties /path/to/apache-tomcat/karuta-fileserver_config/.
```

4. Create a directory karuta-backend_config in the Tomcat root directory and copy configKaruta.properties and roleMap.properties inside
```
mkdir /path/to/apache-tomcat/karuta-backend_config
cp /path/to/configKaruta.properties /path/to/apache-tomcat/karuta-backend_config/.
```
5. Deploy the war files in the webapps directory.
```
cp *.war /path/to/apache-tomcat/webapps/.
```
5. Configure configKaruta.properties
Set the karuta database name, username and password
NEED CONFIG VALUES
6. Start Tomcat
7. Use your web browser to visit http://yourServer:8080/karuta and log in as root with password mati.