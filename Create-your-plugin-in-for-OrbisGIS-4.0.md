OrbisGIS 4.0 use the standard framework OSGI (acronym for "Open Services Gateway initiative") to run optional software components. Theses components can be loaded, updated and removed while running.

This tutorial cover the implementation of your plug-in using NetBeans, Maven and the Apache Felix implementation of OSGI.

# Creating the project
Some maven project archetype have been created in order to create easily new plug-ins. Theses archetypes are available at [https://github.com/irstv/orbisgis-plugin-archetype](https://github.com/irstv/orbisgis-plugin-archetype).

## 1. Create your project using command line
Type the following command
```sh
mvn archetype:generate -DarchetypeCatalog=http://repo.orbisgis.org
```
You will see the following message :

```sh
Choose archetype:
1: http://repo.orbisgis.org -> org.orbisgis:osgi-minimal (osgi-minimal)
Choose a number or apply filter (format: [groupId:]artifactId, case sensitive contains):
```
osgi-minimal contain the archetype to write a osgi plugin without any dependencies with OrbisGIS. This is a good starting point if you plan to split your plugin into two pieces :

* The computation core, without dependency with OrbisGIS;
* The bridge between your computation core and OrbisGIS features;
