An editable can be for example a map context, a data source table or geometries

When OrbisGIS graphical interface is closed all open editors can save their state to be able to recover all theses editors on the next restart.
Before the shutdown the user can save or discard changes on unsaved editable.

The management of editors and editable is done in the [org.orbisgis.view.edition.EditorManager](https://github.com/irstv/orbisgis/blob/feature/monomap/orbisgis-view/src/main/java/org/orbisgis/view/edition/EditorManager.java) .

# Open an editable element
Each editors and editor factory manage at least one kind of [EditableElement](https://github.com/irstv/orbisgis/blob/feature/monomap/orbisgis-view/src/main/java/org/orbisgis/view/edition/EditableElement.java)

The following sample open a new Map Context

```java
import org.orbisgis.core.Services;
import org.orbisgis.view.edition.EditorManager;
..
private void openMapContext(MapContext mapContext,File documentPath) {
    //Create a map document for this map context
    //This document will be saved at the provided filename
    MapElement mapElement = new MapElement(mapContext, documentPath);
    //Retrieve the EditorManager service
    EditorManager editorManager = (EditorManager) Services.getService(EditorManager.class);
    // Ask the manager to find the appropriate(s) editor(s) for this document
    // and open a new window if it is necessary
    editorManager.openEditable(mapElement);
}
```