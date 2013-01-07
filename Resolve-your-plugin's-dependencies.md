When your try to start your plugin you may get the following error message:
```
osgi> start myplugin.jar
Unsatisfied requirement(s):
---------------------------
   (&(package=org.otherbundle.artifactid)(version>=0.7.4))
      myplugin-artifact
```

OSGi will not let you resolve a bundle if one of your imported packages is not found. This check avoids the well-known `java.lang.ClassNotFoundException` error.

The clean way to fix this error is to install the bundle that exports the missing package.

A bundle could be already installed but not with the same version as yours, you can fix it by deploying the other version also, or update your dependency by using the same dependency version (inferior than 0.7.4 in sample).

# Deploy third party bundles

## Dependencies that handle OSGi
If you are lucky, your dependency will have a manifest that declares an exported package. It will be located at located at `src/main/resources/META-INF/MANIFEST.MF` or defined via the Apache Maven bundle in the `pom.xml` file. For example, see the cal10n project's [manifest](https://github.com/ceki/cal10n/blob/master/cal10n-api/src/main/resources/META-INF/MANIFEST.MF). If this is the case, all you have to do is start your plugin's depencies' JARs before running your plugin.

# Using an OSGi Bundle Repository
An [OSGi Bundle Repository](http://felix.apache.org/site/apache-felix-osgi-bundle-repository.html) (OBR) simplifies this process by resolving the start order automatically. The repository can be either local or online. OrbisGIS has its own OBR, located [here](http://plugins.orbisgis.org/repository.xml).

You can deploy your own repository using the default Maven folder by calling the following Maven goal:
```
mvn install org.apache.felix:maven-bundle-plugin:2.3.7:install
```
Alternatively, you can define a special folder to store your plugins:
```
mvn install org.apache.felix:maven-bundle-plugin:2.3.7:install org.apache.felix:maven-bundle-plugin:2.3.7:deploy org.apache.felix:maven-bundle-plugin:2.3.7:remote-clean -DpomFile=pom.xml -Durl=file:///home/user/myOBR -DobrRepository=home/user/myOBR/repository.xml -DaltDeploymentRepository=default::default::file://home/user/myOBR -DremoteOBR=file://home/user/myOBR
```