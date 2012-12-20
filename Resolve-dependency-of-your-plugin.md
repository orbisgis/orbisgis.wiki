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

