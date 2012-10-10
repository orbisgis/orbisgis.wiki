Welcome to the OrbisGIS Developer Wiki!

## Downloads and links ##
 * Latest version (4.0-SNAPSHOT built nightly)
  * [Executable jar packaged with all dependencies](http://www.orbisgis.org/store/releases/orbisgis-ui-4.0-SNAPSHOT-jar-with-dependencies.jar)
  * [Zip file with dependencies and launch scripts](http://www.orbisgis.org/store/releases/orbisgis-ui-4.0-SNAPSHOT-bin.zip)
  * [JNLP launcher](http://www.orbisgis.org/store/releases/orbisgis-4.0-SNAPSHOT/launch.jnlp)
  * [Source zip](http://www.orbisgis.org/store/releases/orbisgis-ui-4.0-SNAPSHOT-project.zip)
  * [Javadoc](http://javadoc.orbisgis.org/latest/)
  * Available in the [OrbisGIS Maven repository](http://repo.orbisgis.org)
 * Last stable version (3.0.2):
  * [Downloads](http://www.orbisgis.org/download:index)
  * [Javadoc](http://javadoc.orbisgis.org/stable/3.0.2/)
  * Available in the [OrbisGIS Maven repository](http://repo.orbisgis.org)
 * Continuous Integration
  * [Jenkins server](http://jenkins.orbisgis.org)
  * [Sonar server](http://sonar.orbisgis.org)

## Dependencies
OrbisGIS has several dependencies. See [Dependencies & Licenses](Dependencies-&-Licenses) for the full list and their licenses.
## Building the sources ##
To build OrbisGIS from source you need at least:
 * Maven 3
 * JDK6 (Oracle or OpenJDK/IcedTea)

_Note: the sources also build with JDK 7 (both Oracle and OpenJDK)_

To build and run the test suites do:
```
mvn clean install
```
## Repository layout ##
```
 - gdms // data management layer + SQL engine
 - orbisgis-core // layer manager + map renderer
 - orbisgis-ui // user interface
```
## Running OrbisGIS from the Sources ##
To run OrbisGIS from the sources, use the maven ```exec``` plugin in ```orbisgis-ui```:
```
cd orbisgis-ui/
mvn exec:exec
```
You can even launch the project in debug mode with a call close to this :
```
mvn exec:exec -Dexec.executable="java" -Dexec.args="-classpath %classpath -Xdebug -Xrunjdwp:transport=dt_socket,server=y,suspend=n,address=6666 org.orbisgis.view.main.Main"
```

## Building the single jar with dependencies in it ##

To build a single jar that contains both the dependencies and the application, you proceed as follow :

 - Go besides the parent pom of the project
 - Run ```mvn clean install```. That will generate all the jars for the current version of your sources
 - Enter in the ```orbisgis-ui``` (or orbisgis-view, depending on your branch) folder
 - Run ```mvn package assembly:single```
 - You can find the generated jar in the target folder

This procedure (particularly the last call to maven) is a consequence of the way the assembly plugin works. You can find more informations in the assembly documentation, more accurately [here](http://maven.apache.org/plugins/maven-assembly-plugin/assembly.html#class_dependencySet)
