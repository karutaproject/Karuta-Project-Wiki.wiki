## Pré-requis serveur
1. Java version 6 ou supérieur
2. Tomcat version 7 ou supérieur
3. MySQL v 5.5 ou supérieur
4. Oracle v 11g ou supérieur

## Pré-requis matériel de serveur
1. CPU: Intel Xeon X3460 (2.80GHz)
2. RAM: 12GB
3. HDD: 1TB
4. Ubuntu 64bits.

## Browser
* Firefox v 40 ou supérieur
* Chrome v 44 ou supérieur (comportement particulier pour quelques fonctions)
* Safari v 7 ou supérieur
* Internet Explorer 9 ou supérieur

L'installation complète de Karuta se fait en installant 3 applications web :

1.  [Fileserver](http://eportfolium.com/wardir/karuta-fileserver.war)
2.  [Backend](http://eportfolium.com/wardir/karuta-backend.war)
3.  [Frontend](http://eportfolium.com/wardir/karuta.war)

et en déposant et configurant les fichiers :

1. [persistence_config.properties](http://eportfolium.com/wardir/persistence_config.properties)
2. [configKaruta.properties](http://eportfolium.com/wardir/configKaruta.properties)
3. [roleMap.properties](http://eportfolium.com/wardir/roleMap.properties)
4. [karuta-backend.sql](http://eportfolium.com/wardir/karuta-backend.sql)

L'installation de Tomcat version 7 et MySQL version 5.5 est conseillée.

1. Créer une base de données MySQL pour karuta
2. Importer karuta-backend.sql dans MySQL

```mysql -u username -ppassword karuta < /path/to/karuta-backend.sql```

3. Créer un répertoire karuta-fileserver_config dans le répertoire racine de Tomcat et y copier le fichier persistence_config.properties
```
mkdir /path/to/apache-tomcat/karuta-fileserver_config
cp /path/to/persistence_config.properties /path/to/apache-tomcat/karuta-fileserver_config/.
```
4. Créer un répertoire karuta-backend_config dans le répertoire racine de Tomcat et y copier configKaruta.properties et roleMap.properties
```
mkdir /path/to/apache-tomcat/karuta-backend_config
cp /path/to/configKaruta.properties /path/to/apache-tomcat/karuta-backend_config/.
```
5. Déployer les 3 war dans le répertoire webapps.
```
cp *.war /path/to/apache-tomcat/webapps/.
```
6. Configurer configKaruta.properties
Définir les paramètres de base de données : name, username et password
CONFIGURATION DE PARAMETRES A FAIRE
7. Démarrer Tomcat
8. Ouvrir un navigateur web et aller à l'adresse http://yourServer:8080/karuta and se connecter avec le login root et le mot de passe mati.