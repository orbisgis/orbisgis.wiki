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
 * Maven 2
 * JDK6 (Oracle or OpenJDK/IcedTea)

_Note: the sources also build with JDK 7 (both Oracle and OpenJDK) and Maven 3 is supported_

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