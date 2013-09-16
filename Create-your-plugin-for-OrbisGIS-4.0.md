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

## 1. Create your project using NetBeans

Download and Install NetBeans version >= 7.3

Run NetBeans then click on the Services tab, then add a new maven repository :

![Add a maven repository](images/archetype_add_repo.png)
![Add a maven repository](images/archetype_add_repo2.png)

Right click on the OrbisGIS repository then update index.

Create a new project using the "Maven project from archetype"

![New project](images/archetype.png)
![Project from archetype](images/archetype2.png)

Type OrbisGIS in the search bar to filter archetypes, then select osgi-sql archetype. Click next.

![Select osgi-sql archetype](images/archetype3.png)

Fill the field with you plugin name and organisation package.

![Enter plugin name](images/archetype4.png)

Clean and build the new project.

![Build default plugin](images/archetype5.png)

Open OrbisGIS then open the plugin manager.

![Open plug-in manager](images/archetype7.png)

Click on the bottom left button to add a plugin from the disk. Select the builded jar in your project target sub-directory.

![Browse disk](images/archetype6.png)

Then select it and Start.

A new SQL function has been added named PL_LOG10(), you can see it in the SQL console panel :

![New SQL function](images/archetype8.png)


## OrbisGIS View API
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

# Debugging your plug-in
Close OrbisGIS then edit the run.sh of OrbisGIS in order to use this command line:

```bsh
java -Xdebug -Xrunjdwp:transport=dt_socket,server=y,address=6666 -Xmx1024M -jar orbisgis-dist-4.0-SNAPSHOT.jar $*
```

In NetBeans attach to the debug server you just started:

 ![NetBeans remote debug](images/debug1.png)
 ![NetBeans remote debug](images/debug2.png)

Load your plugin in OrbisGIS (from your target folder). You will be able to set breakpoint in NetBeans and debug line by line.


 ![NetBeans remote debug](images/debug3.png)