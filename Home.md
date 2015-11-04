Welcome to the OrbisGIS Wiki!

GeoServer maintains a Wiki to collect documentation for developers.


## Downloads and links ##
 * Releases and pre-releases versions:
  * [https://github.com/orbisgis/orbisgis/releases](https://github.com/orbisgis/orbisgis/releases)
 * Daily build version (for test purpose):
  * [http://jenkins.orbisgis.org/job/orbisgis/lastSuccessfulBuild/artifact/orbisgis-dist/target/orbisgis-bin.zip](http://jenkins.orbisgis.org/job/orbisgis/lastSuccessfulBuild/artifact/orbisgis-dist/target/orbisgis-bin.zip)
 * Continuous Integration
  * [Jenkins server](http://jenkins.orbisgis.org)
  * [Travis](https://travis-ci.org/orbisgis/orbisgis)

## Dependencies

TODO publish `mvn site` url. [Aggregate_Reports](https://maven.apache.org/plugins/maven-site-plugin/examples/multimodule.html#Aggregate_Reports)

## Building the sources ##
To build OrbisGIS from source you need at least:
 * Maven 3
 * JDK7 (Oracle or OpenJDK/IcedTea)
 * Internet connection

To build and run the test suites do:
```
mvn clean install
```
## Repository layout ##

OrbisGIS is a multi-module project. The activation chain of modules and services are automatically computed by OSGi wiring and declarative services.

| Name                     | Description                                                                                                                             |
|--------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| framework                | Entry point, Host the OSGi system bundle 0                                                                                              |
| framework-api            | Application workspace information shared across bundles                                                                                 |
| log-file-writer          | Write log file to .OrbisGIS application folder                                                                                          |
| wkgui-api                | Project workspace paths                                                                                                                 |
| orbisgis-commons         | Shared interface and utility class, not gui related.                                                                                    |
| orbisgis-sif             | GUI/SWING but not GIS related helper class.  This maven project has been built for giving the same GUI  across all gui related bundles. |
| workspace-gui            | Show the workspace selection dialog and publish the CoreWorkspace and ViewWorkspace services                                            |
| postgis-jts-osgi         | PostGIS DataSource driver                                                                                                               |
| core-jdbc                | JDBC related class utilities                                                                                                            |
| h2trigger                | H2 fragment bundle for local database table triggers.                                                                                   |
| h2trigger-osgi           | Link between the DataManager service and the H2 trigger fragment bundle                                                                 |
| editor-jdbc              | JDBC with editors (gui) class utilities                                                                                                 |
| WMS-Client               | Web Map Services tools used by MapContext of core-map                                                                                   |
| core-map                 | MapContext storage, symbology and rendering                                                                                             |
| core-export              | Export MapContext rendering into PDF and external raster images.                                                                        |
| sql-parser-api           | API for SQL parser and auto-completion                                                                                                  |
| sqlconsole-parser        | Implementation of SQL parser and auto-completion                                                                                        |
| mainframe                | Main window of OrbisGIS                                                                                                                 |
| docking-impl             | Implentation of floating sub-windows. Use DockingFrames library.                                                                        |
| map-editor-api           | API of Map Editor for tools plugins.                                                                                                    |
| progress-gui             | Progress bar shown at the bottom right of OrbisGIS                                                                                      |
| dbjobs                   | Swing jobs about database management, host h2gis drivers                                                                                |
| geocatalog               | Geocatalog panel                                                                                                                        |
| geocatalog-tree          | DBTree panel, tree of schema,tables,columns                                                                                             |
| log-panel                | Log panel GUI. Debug/Info/Warning/Error/ tabs                                                                                           |
| table-editor             | Table editor GUI.                                                                                                                       |
| map-editor               | Map Editor. View/Edit layers of MapContext                                                                                              |
| sqlconsole               | SQL Console Editor                                                                                                                      |
| legend                   | Used by the toc for analyzing the symbology of style and building the GUI for editing it.                                               |
| toc-api                  | Table of content plugins API                                                                                                            |
| toc                      | Table of Content. Layers and styles of a MapContext                                                                                     |
| orbisgis-omanager        | Content of the Plugin Manager window                                                                                                    |
| orbisgis-omanager-plugin | Host all plugin manager,                                                                                                                |
| miglayout-osgi           | Wrap muglayout for OSGi compatibility                                                                                                   |
| orbisgis-dist            | Create final zip file of OrbisGIS with mvn assembly:single command                                                                      |
| rsyntax-osgi             | Wrap rsyntax for OSGi compatibility                                                                                                     |
| orbistoolbox             | OrbisGIS toolbox and WPS                                                                                                                |

## Running OrbisGIS from the Sources ##
To run OrbisGIS from the sources, use the maven ```exec``` plugin in ```orbisgis-dist```:
```
cd orbisgis-dist/
mvn exec:exec
```
You can even launch the project in debug mode with a call close to this :
```
mvn clean install exec:exec -Dexec.args="-classpath %classpath -Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=6666 org.orbisgis.framework.Main --nofailmode"
```

## Building the single jar with dependencies in it ##

To build a single jar that contains both the dependencies and the application, you proceed as follow :

 - Go besides the parent pom of the project
 - Run ```mvn clean install ```. That will generate all the jars for the current version of your sources
 - Enter in the ```orbisgis-dist```
 - Run ```mvn package assembly:single```
 - You can find the generated zip file in the target folder

This procedure (particularly the last call to maven) is a consequence of the way the assembly plugin works. You can find more informations in the assembly documentation, more accurately [here](http://maven.apache.org/plugins/maven-assembly-plugin/assembly.html#class_dependencySet)
