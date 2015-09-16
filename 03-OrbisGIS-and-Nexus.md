OrbisGIS maven's pom have a repository named `repo.orbisgis.org` with a publishing url pointing at `nexus.orbisgis.org`

Nexus OSS help to manage easily one or more maven repository. OrbisGIS publish snapshots and release jar into this repository in order to speed-up compilation time for dependent projects. 

Nexus is also used in the OSGi context as a OSGi bundle repository through the [nexus bundle plugin][1].
When maven publish an OSGi bundle on nexus. The plugin feed a xml file (obr.xml) will all the meta-data extracted from the MANIFEST.MF file of the bundle's jar.

This nexus plugin is not bundled with the OSS binary, it has to be compiled from the github project of nexus OSS or copied from nexus pro binary.

 [1]: http://sonatype.github.io/nexus-plugin-bundle/

# Deploy external lib to nexus.orbisgis.org

Configure ~/.m2/settings.xml with nexus.orbisgis.org account:

```xml
<settings>
  <servers>
    <server>
      <id>nexus-orbisgis-snapshots</id>
      <username>USERNAME</username>
      <password>XXXXX</password>
   </server>  
    <server>
      <id>nexus-orbisgis-release</id>
      <username>USERNAME</username>
      <password>XXXXX</password>
   </server>  
 </servers>
</settings>
```

Run

```sh
mvn clean install javadoc:javadoc source:jar deploy -DaltDeploymentRepository=nexus-orbisgis-release::default::http://nexus.orbisgis.org/content/repositories/osgi-maven/
```

