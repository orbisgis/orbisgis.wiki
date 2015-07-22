This page lists some "internal" topics regarding OrbisGIS 4.0 ([Monomap version](https://github.com/irstv/orbisgis/tree/feature/monomap)).
This can be use to better understand how the UI of OrbisGIS works and how to extend it.

*Note that this page is a work in progress.*
# Debugging mode

To show the debug log in OrbisGIS the following parameter must be added in the java command line
```bash
java -jar orbisgis.jar -debug
```

# The Editor system
OrbisGIS is composed of several components called *Editors*. These can be, for example, a Map Context (that handles and displays the map) or a Table (that lists the content of a table).

## Opening & closing
When the UI is closed all open editors can save their state to be able to recover on the next restart.
Before the shutdown the user can save or discard changes on unsaved editable.

The management of editors and editable is done in the [EditorManager](https://github.com/irstv/orbisgis/blob/feature/monomap/orbisgis-view/src/main/java/org/orbisgis/view/edition/EditorManager.java) .

## Editors and editable elements
All editors and editor factories manage at least one kind of [EditableElement](https://github.com/irstv/orbisgis/blob/feature/monomap/orbisgis-view/src/main/java/org/orbisgis/view/edition/EditableElement.java).

The following sample code opens a new Map Context:

```java
import org.orbisgis.core.Services;
import org.orbisgis.view.edition.EditorManager;
..
private void openMapContext(MapContext mapContext,File documentPath) {
    //Create a map document for this map context
    //This document will be saved at the provided path
    MapElement mapElement = new MapElement(mapContext, documentPath);
    //Retrieve the EditorManager service
    EditorManager editorManager = Services.getService(EditorManager.class);
    // Ask the manager to find the appropriate(s) editor(s) for this document
    // and open a new window if it is necessary
    editorManager.openEditable(mapElement);
}
```
# Internationalization
OrbisGIS 4.0 use the [​gettext-commons](http://code.google.com/p/gettext-commons/) library to easily internationalize the UI text as well as all error messages. 

See the [official tutorial](http://code.google.com/p/gettext-commons/wiki/Tutorial) for how to use it.
If the converted string contain the following character ' then it must be escaped using another ' before.
## Ex :

```po
#: src/name.c:36
msgid "My name is {0}.\n"
msgstr "Je m''appelle {0}.\n" 
```
## Run OrbisGIS
You can override the locale system settings in order to show OrbisGIS in other language, you have to add the following parameters :
```shell
java -Xmx1024M -Duser.language=en -Duser.country=US -jar orbisgis-dist-4.0-SNAPSHOT.jar $*
```
# Event System
OrbisGIS 4.0 Core provides some classes that allows UI developers to quickly add listeners to their components with a robust management of listener calls.

## Event Source
An event source fires events to the listeners stored in it. These listeners are created and registered by external code.

The way of managing listeners on the event source side '''was''' to:
- create a new ```Listener``` interface,
- create a new ```ListenerData``` class,
- store an array of listener,
- create ```addListener```/```removeListener``` public methods,
- create ```fire...``` private methods that iterate over the listeners and call their methods with a new listener data object.

Writing all theses methods and class takes time and add some useless code in the project.

As a consequence, OrbisGIS provides some utility classes to get rid of this:

The ```ListenerContainer``` class handles these operation:
- store an array of listeners,
- create ```addListener```/```removeListener``` public methods,
- create ```fire...``` private methods.

An instance of this class must be stored in the Source Class for each event.

The ```ListenerRelease``` class handles unregistering some listeners from their respective containers. They can be removed based on the listening instance of the target instance being listened to.

## Example
```java
import org.orbisgis.base.events.*;

public class EventSourceSample {
    // ListenerRelease helps the source clear listeners
    private ListenerRelease listenerRelease=new ListenerRelease();
    // An event called sampleEvent, with an event object.
    // It is also registered with the release instance at the same time.
    private ListenerContainer<EventObjectSample> sampleEvent = new ListenerContainer<EventObjectSample>()
        .addReleaseTool(listenerRelease);
    // An event called sampleSecondEvent, without event data.
    private ListenerContainer sampleSecondEvent = new ListenerContainer().addReleaseTool(listenerRelease);
   /**
    * @return the container for the sample event
    */
   public ListenerContainer<EventObjectSample> getSampleEvent() {
        return sampleEvent;
   }

   private fireSampleEvent( ) {
       sampleEventHandler.callListeners( new EventObjectSample() );
   }
   /**
     * @return the release helper instance
     */
   public ListenerRelease getListenerRelease() {
       return listenerRelease;
   }

   /**
    * @return the container for the sampleSecondEvent event
    */
   public ListenerContainer getSampleSecondEvent() {
        return sampleSecondEvent;
   }
   /**
    * Fire the second sample event event, without event object in arguments.
    */
   private fireSampleSecondEvent() {
       sampleSecondEvent.callListeners( null );
   }
}
```
And the ```EventObjectSample``` class :
```java
import java.util.EventObject;

/**
 * This is the event Data attached to an event.
 * An event object must always extends the java.util.EventObject class.
 */
public class EventObjectSample extends EventObject {
    private String message;

    /**
     * 
     * @param message the secret message from the Event Source
     * @param o the event source
     */
    public EventObjectSample(String message, Object o) {
        super(o);
        this.message = message;
    }
    /**
     * 
     * @return the message
     */
    public String getMessage() {
        return message;
    }
    /**
     * 
     * @param message The message to send to the target
     */
    public void setMessage(String message) {
        this.message = message;
    }    
}
```
## Event target and listener creation

The creation of the listener itself is done using the standard ```EventHandler``` that comes with the JRE. The benefits are described in the [Java™ documentation](http://docs.oracle.com/javase/6/docs/api/java/beans/EventHandler.html), quoted here :
> EventHandler works better with the long-term persistence scheme than inner classes. Also, using EventHandler in large applications in which the same interface is implemented many times can reduce the disk and memory footprint of the application.

The obvious trade-off is that some errors that were caught at compile time will now only appear at execution time.

Here is an example of a target class that creates a listener to call a local method :
```java
import java.beans.EventHandler;

public class EventTargetSample {
    EventSourceSample eventSourceSample;
    public EventTargetSample(  EventSourceSample eventSourceSample ) {
        this.eventSourceSample = eventSourceSample;
        createListeners();
    }

    /**
     * This method is called by the listener.
     */
    public void onSourceEvent( String message ) {
          // do things
    }

    /**
     * Adds a listener to the event source.
     */
    private void createListeners() {
         eventSourceSample.getSampleEvent().addListener(this, // The target to listen to
                                               EventHandler.create(    
                                                   Listener.class, // the listener class   
                                                   this,           // the target class to be notified
                                                   "onSourceEvent",// the target method
                                                   "message" ));   // the target method parameter
    }

    public void dispose() {
        // release all listeners whose target is this instance
        eventSourceSample.getListenerRelease().releaseListeners(this);
    }
}
```

The listener created above is equivalent to the anonymous inner class below, except it does not create one anonymous class per listening object:

```java
public class EventTargetSample {
     private void createListeners( ) {
         eventSourceSample.getSampleEvent().addListener(this,
             new Listener() {                                        
                 public void onEvent(EventObjectSample obj) {
                     target.onSourceEvent((String)obj.getMessage()); 
                 }  
             }
         );
      }
```
# Embed OSGI Bundles
OrbisGIS start with a minimal set of bundles. Theses bundles are stored in the assembly jar created by orbisgis-dist. On OrbisGIS start, theses stored bundles are copied into the plug-in cache folder.

## Add Built-in bundle
To add a new minimal bundle the dist maven project have to copy the bundle Jar into the Jar assembly. To do this, add the 'provided' dependency :

/orbisgis-dist/pom.xml
```xml
<project>
        <dependencies>
                <dependency>
                  <groupId>org.apache.felix</groupId>
                  <artifactId>org.apache.felix.shell</artifactId>
                  <version>1.5.0-SNAPSHOT</version>
		  <scope>provided</scope>
                </dependency>
        </dependencies>
</project>
```

The scope provided means that the dependency will be given at runtime.

To load this Jar while start-up a reference to this bundle must be added :

orbisgis-view/src/main/java/org/orbisgis/view/main/bundles/BundleFromResources.java
```java
public class BundleFromResources {
        private static final BundleReference[] PROVIDED_BUNDLES = {
                new BundleReference("org.apache.felix.shell"),
                new BundleReference("orbisgis-oshell"),
        };
}
```
Add your bundle in this list.

# Dynamic Pop-up menu, toolbar
The class ActionCommands can manage a list of swing Actions in order to create dynamically all kin of menu.
When you create a panel that provide menu, you can use an instance of ActionCommands in order to build your menu from a list of Actions.
## Using same actions with the DockingPanel toolbar
You can link an instance of the ActionCommands with the DockingPanelParameters Actions by using a property listener :
```java
actionCommands.addPropertyChangeListener(
                        new ActionDockingListener(dockingPanelParameters));
```
## Menu extension point (OSGi)
You can use later this class in order to plug external actions using the MenuItemServiceTracker. You have to define two interfaces to doing that :
- A TargetComponent, seen by plugged Actions in order to do something when the user click on the Action button.
- An interface that extends the ActionFactoryService in order to identify the tracked factories, you can add built-ins Action Menu Id in this interface to let external plug-in insert their actions at the right place.

```
actionTracker = new MenuItemServiceTracker<MyTargetComponent, MyActionFactoryService>(bundleContext,MyActionFactoryService.class,actionCommands,myTargetComponent);
actionTracker.open(); //begin the track
```
Do not forget to close the tracker when your frame (target component) is no longer used.
                
## Action extra properties

Extra properties of Action are written in the [ActionTools](http://javadoc.orbisgis.org/latest/org/orbisgis/view/components/actions/ActionTools.html) class. This extra properties are used by [ActionCommands](http://javadoc.orbisgis.org/latest/org/orbisgis/view/components/actions/ActionCommands.html) and docking system to show buttons,menu items and toolbars.

[LOGICAL_GROUP](http://javadoc.orbisgis.org/latest/org/orbisgis/view/components/actions/ActionTools.html#LOGICAL_GROUP) Property can be used to separate menu items that does not belongs to the same subject. ActionCommands will separates menu items with different Action Group by a visual separator.