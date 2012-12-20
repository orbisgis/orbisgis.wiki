About your local plugin.

When your try to start your plugin you may get the following error message :
```
osgi> start myplugin.jar
Unsatisfied requirement(s):
---------------------------
   (&(package=org.otherbundle.artifactid)(version>=0.7.4))
      myplugin-artifact
```

OSGi will not let you resolve a bundle if one of your imported package is not found. This check avoid the raising of the well known error "java.lang.ClassNotFoundException".

The clean way to fix this error is to install the bundle that export the missing package.

# Deploy third party bundles

## Dependency that handle OSGi
If you are lucky your dependency have written a manifest that declare exported package.
Ex :
src/main/resources/META-INF/MANIFEST.MF like [cal10n project](https://github.com/ceki/cal10n/blob/master/cal10n-api/src/main/resources/META-INF/MANIFEST.MF)
or defined via the apache maven bundle in the pom.xml file.

If so, you have only to start the dependency jar before running your plugin.

# Using OSGi Bundle Repository
OBR simplify this process by resolving the start order automatically. The repository can be local or on the Internet.
OrbisGIS have its own OBR at http://plugins.orbisgis.org/repository.xml

You can deploy your own repository using the default maven folder by calling the following maven goal :
```
mvn install org.apache.felix:maven-bundle-plugin:2.3.7:install
```
Or define a special folder to store your plugins :
```
mvn install org.apache.felix:maven-bundle-plugin:2.3.7:install org.apache.felix:maven-bundle-plugin:2.3.7:deploy org.apache.felix:maven-bundle-plugin:2.3.7:remote-clean -DpomFile=pom.xml -Durl=file:///home/user/myOBR -DobrRepository=home/user/myOBR/repository.xml -DaltDeploymentRepository=default::default::file://home/user/myOBR -DremoteOBR=file://home/user/myOBR
```
