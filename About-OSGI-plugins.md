OrbisGIS 4.0 Use the OSGi framework called Apache Felix to manage the Plug-in system.

# Main components of OSGI
OSGI explained to developers..

## BundleActivator
 A bundle is the OSGi term for a component for the OSGi framework. A bundle is simply a JAR file containing a manifest and some combination of Java classes, embedded JAR files, native code, and resources. The BundleActivator is the entry point for the exposure of the provided services. This interface contain a **start** and **stop** methods with an instance of BundleContext as parameter.

## BundleContext
The context is used to grant access to other methods so that this bundle can interact with the Framework.

source: [BundleContext.html](http://www.osgi.org/javadoc/r4v43/core/org/osgi/framework/BundleContext.html)

BundleContext methods allow a bundle to:

*     Subscribe to events published by the Framework.
*     Register service objects with the Framework service registry.
*     Retrieve ServiceReferences from the Framework service registry.
*     Get and release service objects for a referenced service.
*     Install new bundles in the Framework.
*     Get the list of bundles installed in the Framework.
*     Get the Bundle object for a bundle.
*     Create File objects for files in a persistent storage area provided for the bundle by the Framework. 

There is one BundleContext by Bundle, and an instance of BundleContext can only be used between the call of start and stop methods of its Bundle.
# OrbisGIS Core Host
[Embedding the Felix Framework](http://felix.apache.org/site/apache-felix-framework-launching-and-embedding.html#ApacheFelixFrameworkLaunchingandEmbedding-EmbeddingtheFelixFramework)
# Maven and Apache Felix
A maven plugin can automatically create the necessary metadata. Thanks to this plug-in you just have to write your java files + java activator and the maven POM.xml, that all !
[Apache Felix Maven Bundle Plugin](http://felix.apache.org/site/apache-felix-maven-bundle-plugin-bnd.html)