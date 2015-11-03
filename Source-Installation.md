create a project directory

Fetching the source code
git clone git@github.com:karutaproject/karuta-backend.git
git clone git@github.com:karutaproject/karuta-fileserver.git
git clone git@github.com:karutaproject/karuta-frontend.git

Import as existing maven project in Eclipse
Point to directory project
Check in the properties of those projects, item "Deployment Assembly" should look like this for karuta-backend and karuta-fileserver

![](https://github.com/karutaproject/karutaproject/blob/master/images/java_assembly.png)

And this for karuta-frontend

![](https://github.com/karutaproject/karutaproject/blob/master/images/html_assembly.png)

Some complaining about Oracle
Either remove the dependency from the pom.xml or download the file at http://www.oracle.com/technetwork/database/enterprise-edition/jdbc-112010-090769.html
Oracle Database 11g Release 2 (11.2.0.4) JDBC Drivers
file  	ojdbc6.jar
Store in karuta-backend/Webcontent/WEB-INF/lib

if projects are set to automatically build,
just export each project to WAR file
Otherwise right click and build them all

For local development
- Create apache tomcat 7 server
- Select the folder where tomcat 7 has been unpacked
- In the next window, add all projects (karuta-backend, karuta-fileserver, karuta-frontend)
- Finish

- right click -> open the server configuration page
- click "Use tomcat installation"
- Copy the folders located in the karuta-backend project inside the folder named 'tomcat' to tomcat's root folder (folders are already named correctly after the projects name, if you modified it, change the folder's name accordingly)

- Import the sql file in MySQL

- You should be able to start tomcat in eclipse