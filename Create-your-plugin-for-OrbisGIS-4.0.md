This tutorial covers how to implement your plugin using NetBeans, Maven and the Apache Felix implementation of OSGi.

# Creating the project
Some [OrbisGIS plugin archetypes](https://github.com/irstv/orbisgis-plugin-archetype) are available to help you get started creating new plugins.

## 1. Create your project using the command line
Type the following command:
```sh
mvn archetype:generate -DarchetypeCatalog=http://repo.orbisgis.org
```
You will see the following message:

```sh
Choose archetype:
1: http://repo.orbisgis.org -> org.orbisgis:osgi-minimal (osgi-minimal)
Choose a number or apply filter (format: [groupId:]artifactId, case sensitive contains):
```
`osgi-minimal` contains the archetype to write an OSGi plugin without any OrbisGIS dependencies. This is a good starting point if you plan to split your plugin into two pieces:

1. The computation core, without no dependency on OrbisGIS
2. The bridge between your computation core and OrbisGIS features