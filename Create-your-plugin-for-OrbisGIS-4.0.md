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

## 2. OrbisGIS View API
The project OrbisGIS View API expose interfaces in order to customize through bundles the user interface features.

To add new buttons, menu items and tool bars to OrbisGIS you must implement one of the ActionFactoryService interface. Then register it on your bundle activator.

### Frame tool-bar actions
* org.orbisgis.view.beanshell.ext.BeanShellAction
* org.orbisgis.view.geocatalog.ext.GeoCatalogMenu
* org.orbisgis.view.output.ext.MainLogMenuService
* org.orbisgis.view.map.ext.MapEditorAction
* org.orbisgis.view.sqlconsole.ui.ext.SQLAction

### Pop-up actions
* org.orbisgis.view.toc.ext.TocActionFactory
* org.orbisgis.view.geocatalog.ext.PopupMenu

### Menu bar
* org.orbisgis.view.main.frames.ext.MainFrameAction
