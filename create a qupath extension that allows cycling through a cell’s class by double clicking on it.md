# Prompt 1
> [!NOTE]
> create a qupath extension that allows cycling through a cell's class by double clicking on it

I've written the extension below, but I haven't compiled or run it here. It's written from memory of the QuPath 0.5â€“0.7 API, so treat the first build as the test.

## What it does

- **Cycling:** double-clicking a cell with the Move tool active steps it through Unclassified, then each class in your class list in order, then back to Unclassified.
- **Toggle:** *Extensions â†’ Double-click to cycle cell class* turns it on or off, and the setting is remembered between sessions.
- **Selection:** while it's on, double-clicking a cell no longer selects it, because a selected cell is drawn in the selection colour and would hide the new class. Double-clicks on anything else behave as normal.

## Setup

1. Clone the official template, `github.com/qupath/qupath-extension-template`, which already has the Gradle wiring.
2. Set the target QuPath version in `settings.gradle.kts`. 


Version 0.7.1 is the current release according to the QuPath docs.


[**The latest release is QuPath 0.7.1**. ](https://qupath.readthedocs.io/)



   ```kotlin
   qupath {
       version = "0.7.1"
   }
   ```
3. Fill in the extension details in `build.gradle.kts`. 


These two files are the only build configuration the template asks you to change.


[# QuPath extension template ## Configure the extension Edit settings.gradle.kts to specify which version of QuPath your extension should be compatible...](https://zivgitlab.uni-muenster.de/cvmls/jan/qupath-extension-martha/-/blob/0.0.1/README.md)



   ```kotlin
   qupathExtension {
       name = "qupath-extension-cycle-cell-class"
       group = "io.github.yourname"
       version = "0.1.0"
       description = "Double-click a cell to cycle its classification"
       automaticModule = "io.github.yourname.qupath.cyclecell"
   }
   ```
4. Delete the template's demo sources under `src/main`, then add the two files below.

## The extension class

`src/main/java/io/github/yourname/qupath/cyclecell/CycleCellClassExtension.java`

```java
package io.github.yourname.qupath.cyclecell;

import java.awt.geom.Point2D;
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
import java.util.List;
import java.util.Set;
import java.util.WeakHashMap;

import javafx.beans.property.BooleanProperty;
import javafx.collections.ListChangeListener;
import javafx.collections.ObservableList;
import javafx.scene.control.CheckMenuItem;
import javafx.scene.input.MouseButton;
import javafx.scene.input.MouseEvent;

import qupath.lib.gui.QuPathGUI;
import qupath.lib.gui.extensions.QuPathExtension;
import qupath.lib.gui.prefs.PathPrefs;
import qupath.lib.gui.viewer.QuPathViewer;
import qupath.lib.gui.viewer.tools.PathTools;
import qupath.lib.objects.PathObject;
import qupath.lib.objects.PathObjectTools;
import qupath.lib.objects.classes.PathClass;
import qupath.lib.objects.hierarchy.PathObjectHierarchy;

public class CycleCellClassExtension implements QuPathExtension {

    private static final BooleanProperty enabled =
            PathPrefs.createPersistentPreference("cycleCellClass.enabled", true);

    private final Set<QuPathViewer> attached =
            Collections.newSetFromMap(new WeakHashMap<>());

    private boolean installed = false;
    private QuPathGUI qupath;

    @Override
    public String getName() {
        return "Cycle cell class";
    }

    @Override
    public String getDescription() {
        return "Double-click a cell to step it through the available classifications";
    }

    @Override
    public void installExtension(QuPathGUI qupath) {
        if (installed)
            return;
        installed = true;
        this.qupath = qupath;

        var item = new CheckMenuItem("Double-click to cycle cell class");
        item.selectedProperty().bindBidirectional(enabled);
        qupath.getMenu("Extensions", true).getItems().add(item);

        // Attach to existing viewers, and to any created later (e.g. a split grid)
        List<QuPathViewer> viewers = qupath.getAllViewers();
        viewers.forEach(this::attach);
        if (viewers instanceof ObservableList<QuPathViewer> observable) {
            observable.addListener((ListChangeListener<QuPathViewer>) change -> {
                while (change.next())
                    change.getAddedSubList().forEach(this::attach);
            });
        }
    }

    private void attach(QuPathViewer viewer) {
        if (attached.add(viewer))
            viewer.getView().addEventFilter(MouseEvent.MOUSE_PRESSED, e -> handlePress(viewer, e));
    }

    private void handlePress(QuPathViewer viewer, MouseEvent e) {
        if (!enabled.get() || e.getButton() != MouseButton.PRIMARY || e.getClickCount() < 2)
            return;
        // Only with the Move tool, so double-clicks that finish a polygon etc. are untouched
        if (viewer.getActiveTool() != PathTools.MOVE)
            return;

        PathObjectHierarchy hierarchy = viewer.getHierarchy();
        if (hierarchy == null || !viewer.getOverlayOptions().getShowDetections())
            return;

        Point2D p = viewer.componentPointToImagePoint(e.getX(), e.getY(), null, false);
        double x = p.getX();
        double y = p.getY();

        // If cells overlap at this point, take the smallest one
        PathObject cell = PathObjectTools.getObjectsForLocation(
                        hierarchy, x, y, viewer.getZPosition(), viewer.getTPosition(), 0)
                .stream()
                .filter(PathObject::isCell)
                .filter(o -> o.hasROI() && o.getROI().contains(x, y))
                .min(Comparator.comparingDouble(o -> o.getROI().getArea()))
                .orElse(null);
        if (cell == null)
            return;

        // Stop the Move tool from selecting the cell
        e.consume();

        // Click counts run 2, 3, 4... during rapid clicking; act on each completed double-click
        if (e.getClickCount() % 2 != 0)
            return;

        // Cycle: unclassified -> each class in the class list -> unclassified
        List<PathClass> cycle = new ArrayList<>();
        cycle.add(null);
        for (PathClass pathClass : qupath.getAvailablePathClasses()) {
            if (pathClass != null && pathClass != PathClass.NULL_CLASS)
                cycle.add(pathClass);
        }

        int next = (cycle.indexOf(cell.getPathClass()) + 1) % cycle.size();
        cell.setPathClass(cycle.get(next));
        hierarchy.fireObjectClassificationsChangedEvent(this, List.of(cell));
    }
}
```

## The service file

`src/main/resources/META-INF/services/qupath.lib.gui.extensions.QuPathExtension`

```
io.github.yourname.qupath.cyclecell.CycleCellClassExtension
```

## Build and install

Run `./gradlew build`. 


You'll find the resulting jar in `build/libs`.


[## Building You can build the QuPath StarDist extension from source with  ``` gradlew clean build ```  The output will be under build/libs.  ](https://github.com/qupath/qupath-extension-stardist)


 Drag it onto the QuPath window to install, then restart QuPath. 


You'll need JDK 25 for Gradle when building against 0.7.x, since that is the JVM its artifacts need in order to resolve.


[QuPath 0.7.0's artifacts require a JVM 25 to resolve; the extension still targets Java 21 bytecode. ](https://github.com/uw-loci/qupath-extension-qpsc)




## Things you may want to change

- **All detections, not just cells:** replace `PathObject::isCell` with `PathObject::isDetection`.
- **Skip Unclassified:** remove the `cycle.add(null)` line.
- **If the build fails on an API name:** the two calls I'm least sure of across versions are `viewer.getActiveTool()` and `PathObjectTools.getObjectsForLocation(...)`. Send me the compiler error and I'll adjust.

# Prompt 2
> [!NOTE]
> add a print statement before every return statement so I can see in the terminal why the extension was not activated by a mouse click

Every `return` in the class now has a `System.out.println` in front of it, each prefixed with `[CycleCellClass]`. As before, I haven't compiled or run this.

I also split the combined `if` conditions into separate checks, because one shared message couldn't tell you which condition stopped the click. Only the Java file changes.

```java
package io.github.yourname.qupath.cyclecell;

import java.awt.geom.Point2D;
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
import java.util.List;
import java.util.Set;
import java.util.WeakHashMap;

import javafx.beans.property.BooleanProperty;
import javafx.collections.ListChangeListener;
import javafx.collections.ObservableList;
import javafx.scene.control.CheckMenuItem;
import javafx.scene.input.MouseButton;
import javafx.scene.input.MouseEvent;

import qupath.lib.gui.QuPathGUI;
import qupath.lib.gui.extensions.QuPathExtension;
import qupath.lib.gui.prefs.PathPrefs;
import qupath.lib.gui.viewer.QuPathViewer;
import qupath.lib.gui.viewer.tools.PathTools;
import qupath.lib.objects.PathObject;
import qupath.lib.objects.PathObjectTools;
import qupath.lib.objects.classes.PathClass;
import qupath.lib.objects.hierarchy.PathObjectHierarchy;

public class CycleCellClassExtension implements QuPathExtension {

    private static final String TAG = "[CycleCellClass] ";

    private static final BooleanProperty enabled =
            PathPrefs.createPersistentPreference("cycleCellClass.enabled", true);

    private final Set<QuPathViewer> attached =
            Collections.newSetFromMap(new WeakHashMap<>());

    private boolean installed = false;
    private QuPathGUI qupath;

    @Override
    public String getName() {
        System.out.println(TAG + "getName() called");
        return "Cycle cell class";
    }

    @Override
    public String getDescription() {
        System.out.println(TAG + "getDescription() called");
        return "Double-click a cell to step it through the available classifications";
    }

    @Override
    public void installExtension(QuPathGUI qupath) {
        if (installed) {
            System.out.println(TAG + "installExtension skipped: already installed");
            return;
        }
        installed = true;
        this.qupath = qupath;

        var item = new CheckMenuItem("Double-click to cycle cell class");
        item.selectedProperty().bindBidirectional(enabled);
        qupath.getMenu("Extensions", true).getItems().add(item);

        // Attach to existing viewers, and to any created later (e.g. a split grid)
        List<QuPathViewer> viewers = qupath.getAllViewers();
        viewers.forEach(this::attach);
        if (viewers instanceof ObservableList<QuPathViewer> observable) {
            observable.addListener((ListChangeListener<QuPathViewer>) change -> {
                while (change.next())
                    change.getAddedSubList().forEach(this::attach);
            });
        }
    }

    private void attach(QuPathViewer viewer) {
        if (attached.add(viewer))
            viewer.getView().addEventFilter(MouseEvent.MOUSE_PRESSED, e -> handlePress(viewer, e));
    }

    private void handlePress(QuPathViewer viewer, MouseEvent e) {
        if (!enabled.get()) {
            System.out.println(TAG + "ignored: switched off in the Extensions menu");
            return;
        }
        if (e.getButton() != MouseButton.PRIMARY) {
            System.out.println(TAG + "ignored: button was " + e.getButton() + ", not PRIMARY");
            return;
        }
        if (e.getClickCount() < 2) {
            System.out.println(TAG + "ignored: click count is " + e.getClickCount() + ", need a double-click");
            return;
        }
        // Only with the Move tool, so double-clicks that finish a polygon etc. are untouched
        if (viewer.getActiveTool() != PathTools.MOVE) {
            System.out.println(TAG + "ignored: active tool is " + viewer.getActiveTool() + ", not the Move tool");
            return;
        }

        PathObjectHierarchy hierarchy = viewer.getHierarchy();
        if (hierarchy == null) {
            System.out.println(TAG + "ignored: no image (hierarchy) in this viewer");
            return;
        }
        if (!viewer.getOverlayOptions().getShowDetections()) {
            System.out.println(TAG + "ignored: detections are hidden in the viewer");
            return;
        }

        Point2D p = viewer.componentPointToImagePoint(e.getX(), e.getY(), null, false);
        double x = p.getX();
        double y = p.getY();

        // If cells overlap at this point, take the smallest one
        PathObject cell = PathObjectTools.getObjectsForLocation(
                        hierarchy, x, y, viewer.getZPosition(), viewer.getTPosition(), 0)
                .stream()
                .filter(PathObject::isCell)
                .filter(o -> o.hasROI() && o.getROI().contains(x, y))
                .min(Comparator.comparingDouble(o -> o.getROI().getArea()))
                .orElse(null);
        if (cell == null) {
            System.out.println(TAG + "ignored: no cell at image position x=" + x + ", y=" + y
                    + ", z=" + viewer.getZPosition() + ", t=" + viewer.getTPosition());
            return;
        }

        // Stop the Move tool from selecting the cell
        e.consume();

        // Click counts run 2, 3, 4... during rapid clicking; act on each completed double-click
        if (e.getClickCount() % 2 != 0) {
            System.out.println(TAG + "ignored: click count is " + e.getClickCount()
                    + " (odd), waiting for the next click to complete a double-click");
            return;
        }

        // Cycle: unclassified -> each class in the class list -> unclassified
        List<PathClass> cycle = new ArrayList<>();
        cycle.add(null);
        for (PathClass pathClass : qupath.getAvailablePathClasses()) {
            if (pathClass != null && pathClass != PathClass.NULL_CLASS)
                cycle.add(pathClass);
        }

        int next = (cycle.indexOf(cell.getPathClass()) + 1) % cycle.size();
        cell.setPathClass(cycle.get(next));
        hierarchy.fireObjectClassificationsChangedEvent(this, List.of(cell));
    }
}
```

How to read the output:

- **A working double-click:** you see one "click count is 1" line from the first press and nothing from the second, because the path that changes the class has no `return` and so no print.
- **Nothing printed at all on a click:** the handler isn't being reached, so either the extension didn't load or the filter never attached to the viewer. The `getName() called` line tells you whether QuPath loaded the extension.
- **No terminal output on Windows:** the normal QuPath launcher has no console, so `System.out` goes nowhere. Start QuPath from a terminal, or use the console launcher that I believe ships alongside the main `.exe`.

# Prompt 3
> [!NOTE]
> add a new tool with a dedicated button in the toolbar so that the class cycling happens when that tool is activated instead of the move tool

The cycling now lives in its own tool with a toolbar button, and the Move tool is back to its normal behaviour. I haven't compiled or run this version either. Only the Java file changes.

- **How it's wired in:** 


the new inner class implements `PathTool`, QuPath's interface for toolbar tools.


[Interface PathTool: public interface PathTool Â· **Interface defining how a toolbar tool interacts with a viewer**.  ](https://qupath.github.io/javadoc/docs/qupath/lib/gui/viewer/tools/PathTool.html)


I install it with `qupath.getToolManager().installTool(...)`, the same call the built-in Wand tool goes through.


[That is now better reflected in the current code, with a separate handlers package: https://github.com/qupath/qupath/tree/main/qupath-gui-fx/src/main/...](https://forum.image.sc/t/qupath-v0-5-0-for-extension-writers/88075)



- **Button:** the icon is three coloured dots, and I expect the button to appear automatically once the tool is installed.
- **Trigger:** it is still a double-click on a cell, but only while this tool is selected.
- **Menu toggle removed:** selecting the tool now does that job, so the *Extensions* menu item and its saved preference are gone.
- **Debug prints:** kept before every `return`, and I added one each for when the tool is switched on or off for a viewer, since that is now the main reason a click would be ignored.

```java
package io.github.yourname.qupath.cyclecell;

import java.awt.geom.Point2D;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import javafx.application.Platform;
import javafx.beans.property.ReadOnlyObjectProperty;
import javafx.beans.property.ReadOnlyObjectWrapper;
import javafx.beans.property.ReadOnlyStringProperty;
import javafx.beans.property.ReadOnlyStringWrapper;
import javafx.event.EventHandler;
import javafx.scene.Node;
import javafx.scene.input.MouseButton;
import javafx.scene.input.MouseEvent;
import javafx.scene.layout.Pane;
import javafx.scene.paint.Color;
import javafx.scene.shape.Circle;

import qupath.lib.gui.QuPathGUI;
import qupath.lib.gui.extensions.QuPathExtension;
import qupath.lib.gui.viewer.QuPathViewer;
import qupath.lib.gui.viewer.tools.PathTool;
import qupath.lib.objects.PathObject;
import qupath.lib.objects.PathObjectTools;
import qupath.lib.objects.classes.PathClass;
import qupath.lib.objects.hierarchy.PathObjectHierarchy;

public class CycleCellClassExtension implements QuPathExtension {

    private static final String TAG = "[CycleCellClass] ";

    private boolean installed = false;
    private QuPathGUI qupath;

    @Override
    public String getName() {
        System.out.println(TAG + "getName() called");
        return "Cycle cell class";
    }

    @Override
    public String getDescription() {
        System.out.println(TAG + "getDescription() called");
        return "Adds a toolbar tool: double-click a cell to step it through the available classifications";
    }

    @Override
    public void installExtension(QuPathGUI qupath) {
        if (installed) {
            System.out.println(TAG + "installExtension skipped: already installed");
            return;
        }
        installed = true;
        this.qupath = qupath;

        PathTool tool = new CycleClassTool();
        // null = no keyboard shortcut
        Platform.runLater(() -> qupath.getToolManager().installTool(tool, null));
    }

    /**
     * Toolbar tool. QuPath calls registerTool when the tool is selected
     * and deregisterTool when another tool takes over.
     */
    private class CycleClassTool implements PathTool {

        private final ReadOnlyStringWrapper name = new ReadOnlyStringWrapper("Cycle cell class");
        private final ReadOnlyObjectWrapper<Node> icon = new ReadOnlyObjectWrapper<>(createIcon());
        private final Map<QuPathViewer, EventHandler<MouseEvent>> handlers = new HashMap<>();

        @Override
        public void registerTool(QuPathViewer viewer) {
            System.out.println(TAG + "tool activated for a viewer");
            EventHandler<MouseEvent> handler = e -> handlePress(viewer, e);
            EventHandler<MouseEvent> previous = handlers.put(viewer, handler);
            if (previous != null)
                viewer.getView().removeEventHandler(MouseEvent.MOUSE_PRESSED, previous);
            viewer.getView().addEventHandler(MouseEvent.MOUSE_PRESSED, handler);
        }

        @Override
        public void deregisterTool(QuPathViewer viewer) {
            System.out.println(TAG + "tool deactivated for a viewer");
            EventHandler<MouseEvent> handler = handlers.remove(viewer);
            if (handler != null)
                viewer.getView().removeEventHandler(MouseEvent.MOUSE_PRESSED, handler);
        }

        @Override
        public ReadOnlyStringProperty nameProperty() {
            System.out.println(TAG + "nameProperty() called");
            return name.getReadOnlyProperty();
        }

        @Override
        public ReadOnlyObjectProperty<Node> iconProperty() {
            System.out.println(TAG + "iconProperty() called");
            return icon.getReadOnlyProperty();
        }
    }

    private static Node createIcon() {
        double size = QuPathGUI.TOOLBAR_ICON_SIZE;
        double radius = size * 0.22;
        Pane pane = new Pane(
                new Circle(size * 0.50, size * 0.28, radius, Color.rgb(200, 0, 0)),
                new Circle(size * 0.27, size * 0.70, radius, Color.rgb(0, 160, 0)),
                new Circle(size * 0.73, size * 0.70, radius, Color.rgb(0, 0, 200)));
        pane.setMinSize(size, size);
        pane.setPrefSize(size, size);
        pane.setMaxSize(size, size);
        System.out.println(TAG + "toolbar icon created");
        return pane;
    }

    private void handlePress(QuPathViewer viewer, MouseEvent e) {
        if (e.getButton() != MouseButton.PRIMARY) {
            System.out.println(TAG + "ignored: button was " + e.getButton() + ", not PRIMARY");
            return;
        }
        if (e.getClickCount() < 2) {
            System.out.println(TAG + "ignored: click count is " + e.getClickCount() + ", need a double-click");
            return;
        }

        PathObjectHierarchy hierarchy = viewer.getHierarchy();
        if (hierarchy == null) {
            System.out.println(TAG + "ignored: no image (hierarchy) in this viewer");
            return;
        }
        if (!viewer.getOverlayOptions().getShowDetections()) {
            System.out.println(TAG + "ignored: detections are hidden in the viewer");
            return;
        }

        Point2D p = viewer.componentPointToImagePoint(e.getX(), e.getY(), null, false);
        double x = p.getX();
        double y = p.getY();

        // If cells overlap at this point, take the smallest one
        PathObject cell = PathObjectTools.getObjectsForLocation(
                        hierarchy, x, y, viewer.getZPosition(), viewer.getTPosition(), 0)
                .stream()
                .filter(PathObject::isCell)
                .filter(o -> o.hasROI() && o.getROI().contains(x, y))
                .min(Comparator.comparingDouble(o -> o.getROI().getArea()))
                .orElse(null);
        if (cell == null) {
            System.out.println(TAG + "ignored: no cell at image position x=" + x + ", y=" + y
                    + ", z=" + viewer.getZPosition() + ", t=" + viewer.getTPosition());
            return;
        }

        // Click counts run 2, 3, 4... during rapid clicking; act on each completed double-click
        if (e.getClickCount() % 2 != 0) {
            System.out.println(TAG + "ignored: click count is " + e.getClickCount()
                    + " (odd), waiting for the next click to complete a double-click");
            return;
        }

        // Cycle: unclassified -> each class in the class list -> unclassified
        List<PathClass> cycle = new ArrayList<>();
        cycle.add(null);
        for (PathClass pathClass : qupath.getAvailablePathClasses()) {
            if (pathClass != null && pathClass != PathClass.NULL_CLASS)
                cycle.add(pathClass);
        }

        int next = (cycle.indexOf(cell.getPathClass()) + 1) % cycle.size();
        cell.setPathClass(cycle.get(next));
        hierarchy.fireObjectClassificationsChangedEvent(this, List.of(cell));
    }
}
```

Things to know when you try it:

- **Panning:** dragging does nothing while this tool is active. Holding the spacebar should temporarily give you the Move tool for panning, as with QuPath's drawing tools, and scroll-zoom is unaffected.
- **No shortcut key:** I passed `null` as the shortcut to avoid clashing with an existing key. I believe `installTool` accepts that, but if QuPath throws an error there at startup, pass a `KeyCodeCombination` with a free key instead.
- **Single click instead:** with a dedicated tool a single click may feel more natural. To switch, delete the two click-count checks in `handlePress`.
- **Reading the prints:** if you see no "tool activated for a viewer" line after clicking the button, the tool never registered, and no click will be handled.

# Prompt 4
> [!NOTE]
> modify the extension so the user can provide a list of classes to cycle through instead of cycling through all qupath classes

The tool now cycles only through a list of class names you supply, in the order you give them. As before, I haven't compiled or run this, and only the Java file changes.

- **Setting the list:** *Extensions â†’ Set classes for cycle tool...* opens a dialog where you type class names separated by commas, for example `Tumor, Stroma, Immune cells`. The dialog shows the available class names for reference.
- **Unclassified:** this is only part of the cycle if you include `None` in the list.
- **Empty list:** if you leave it blank, the tool falls back to the old behaviour (unclassified plus every QuPath class), so it works before you've configured anything.
- **Unknown names:** names must match a class in QuPath's class list exactly, including case. Any that don't are skipped, and you get a warning listing them when you confirm the dialog.
- **Cells outside the list:** a cell whose current class isn't in your list moves to the first entry on double-click.
- **Scope:** the list is saved in QuPath's preferences, so it applies to all projects and persists between sessions.

The debug prints are still in front of every `return`, including in the new helper methods, which also print the parsed names and the resulting cycle order.

```java
package io.github.yourname.qupath.cyclecell;

import java.awt.geom.Point2D;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

import javafx.application.Platform;
import javafx.beans.property.ReadOnlyObjectProperty;
import javafx.beans.property.ReadOnlyObjectWrapper;
import javafx.beans.property.ReadOnlyStringProperty;
import javafx.beans.property.ReadOnlyStringWrapper;
import javafx.beans.property.StringProperty;
import javafx.event.EventHandler;
import javafx.scene.Node;
import javafx.scene.control.Alert;
import javafx.scene.control.MenuItem;
import javafx.scene.control.TextInputDialog;
import javafx.scene.input.MouseButton;
import javafx.scene.input.MouseEvent;
import javafx.scene.layout.Pane;
import javafx.scene.paint.Color;
import javafx.scene.shape.Circle;

import qupath.lib.gui.QuPathGUI;
import qupath.lib.gui.extensions.QuPathExtension;
import qupath.lib.gui.prefs.PathPrefs;
import qupath.lib.gui.viewer.QuPathViewer;
import qupath.lib.gui.viewer.tools.PathTool;
import qupath.lib.objects.PathObject;
import qupath.lib.objects.PathObjectTools;
import qupath.lib.objects.classes.PathClass;
import qupath.lib.objects.hierarchy.PathObjectHierarchy;

public class CycleCellClassExtension implements QuPathExtension {

    private static final String TAG = "[CycleCellClass] ";

    /** Name the user types to put "unclassified" in the cycle. */
    private static final String NONE_KEYWORD = "None";

    /** Comma-separated class names chosen by the user; empty = all classes. */
    private static final StringProperty classList =
            PathPrefs.createPersistentPreference("cycleCellClass.classList", "");

    private boolean installed = false;
    private QuPathGUI qupath;

    @Override
    public String getName() {
        System.out.println(TAG + "getName() called");
        return "Cycle cell class";
    }

    @Override
    public String getDescription() {
        System.out.println(TAG + "getDescription() called");
        return "Adds a toolbar tool: double-click a cell to step it through a user-defined list of classifications";
    }

    @Override
    public void installExtension(QuPathGUI qupath) {
        if (installed) {
            System.out.println(TAG + "installExtension skipped: already installed");
            return;
        }
        installed = true;
        this.qupath = qupath;

        PathTool tool = new CycleClassTool();
        Platform.runLater(() -> {
            // null = no keyboard shortcut
            qupath.getToolManager().installTool(tool, null);

            MenuItem item = new MenuItem("Set classes for cycle tool...");
            item.setOnAction(e -> showClassListDialog());
            qupath.getMenu("Extensions", true).getItems().add(item);
        });
    }

    // ---------------------------------------------------------------
    // User-defined class list
    // ---------------------------------------------------------------

    private void showClassListDialog() {
        String availableNames = qupath.getAvailablePathClasses().stream()
                .filter(pc -> pc != null && pc != PathClass.NULL_CLASS)
                .map(PathClass::toString)
                .collect(Collectors.joining(", "));

        TextInputDialog dialog = new TextInputDialog(classList.get());
        dialog.initOwner(qupath.getStage());
        dialog.setTitle("Cycle cell class");
        dialog.setHeaderText(
                "Classes to cycle through, in order, separated by commas.\n"
                + "Use \"" + NONE_KEYWORD + "\" for unclassified. Leave empty to cycle through all classes.\n\n"
                + "Available: " + availableNames);
        dialog.setContentText("Classes:");
        dialog.getEditor().setPrefColumnCount(40);

        dialog.showAndWait().ifPresent(text -> {
            classList.set(text.trim());

            List<String> unknown = parseNames(text).stream()
                    .filter(name -> !name.equalsIgnoreCase(NONE_KEYWORD))
                    .filter(name -> findClass(name) == null)
                    .toList();
            if (!unknown.isEmpty()) {
                Alert alert = new Alert(Alert.AlertType.WARNING,
                        "These names don't match any class in QuPath's class list and will be skipped:\n"
                        + String.join(", ", unknown));
                alert.initOwner(qupath.getStage());
                alert.setHeaderText(null);
                alert.showAndWait();
            }
        });
    }

    private static List<String> parseNames(String text) {
        List<String> names = new ArrayList<>();
        if (text != null) {
            for (String part : text.split(",")) {
                String name = part.trim();
                if (!name.isEmpty())
                    names.add(name);
            }
        }
        System.out.println(TAG + "class names in user list: " + names);
        return names;
    }

    /** Look a name up in QuPath's class list; null if there is no exact match. */
    private PathClass findClass(String name) {
        PathClass match = qupath.getAvailablePathClasses().stream()
                .filter(pc -> pc != null && pc != PathClass.NULL_CLASS && pc.toString().equals(name))
                .findFirst()
                .orElse(null);
        System.out.println(TAG + "class name '" + name + "': " + (match == null ? "no match" : "found"));
        return match;
    }

    /** Classes to step through, in order. A null entry means unclassified. */
    private List<PathClass> buildCycle() {
        List<String> names = parseNames(classList.get());
        List<PathClass> cycle = new ArrayList<>();

        if (names.isEmpty()) {
            // No user list: unclassified -> every QuPath class
            cycle.add(null);
            for (PathClass pathClass : qupath.getAvailablePathClasses()) {
                if (pathClass != null && pathClass != PathClass.NULL_CLASS)
                    cycle.add(pathClass);
            }
        } else {
            for (String name : names) {
                boolean isNone = name.equalsIgnoreCase(NONE_KEYWORD);
                PathClass pathClass = isNone ? null : findClass(name);
                boolean valid = isNone || pathClass != null;
                if (valid && !cycle.contains(pathClass))
                    cycle.add(pathClass);
            }
        }
        System.out.println(TAG + "cycle order (null = unclassified): " + cycle);
        return cycle;
    }

    // ---------------------------------------------------------------
    // Toolbar tool
    // ---------------------------------------------------------------

    /**
     * QuPath calls registerTool when the tool is selected
     * and deregisterTool when another tool takes over.
     */
    private class CycleClassTool implements PathTool {

        private final ReadOnlyStringWrapper name = new ReadOnlyStringWrapper("Cycle cell class");
        private final ReadOnlyObjectWrapper<Node> icon = new ReadOnlyObjectWrapper<>(createIcon());
        private final Map<QuPathViewer, EventHandler<MouseEvent>> handlers = new HashMap<>();

        @Override
        public void registerTool(QuPathViewer viewer) {
            System.out.println(TAG + "tool activated for a viewer");
            EventHandler<MouseEvent> handler = e -> handlePress(viewer, e);
            EventHandler<MouseEvent> previous = handlers.put(viewer, handler);
            if (previous != null)
                viewer.getView().removeEventHandler(MouseEvent.MOUSE_PRESSED, previous);
            viewer.getView().addEventHandler(MouseEvent.MOUSE_PRESSED, handler);
        }

        @Override
        public void deregisterTool(QuPathViewer viewer) {
            System.out.println(TAG + "tool deactivated for a viewer");
            EventHandler<MouseEvent> handler = handlers.remove(viewer);
            if (handler != null)
                viewer.getView().removeEventHandler(MouseEvent.MOUSE_PRESSED, handler);
        }

        @Override
        public ReadOnlyStringProperty nameProperty() {
            System.out.println(TAG + "nameProperty() called");
            return name.getReadOnlyProperty();
        }

        @Override
        public ReadOnlyObjectProperty<Node> iconProperty() {
            System.out.println(TAG + "iconProperty() called");
            return icon.getReadOnlyProperty();
        }
    }

    private static Node createIcon() {
        double size = QuPathGUI.TOOLBAR_ICON_SIZE;
        double radius = size * 0.22;
        Pane pane = new Pane(
                new Circle(size * 0.50, size * 0.28, radius, Color.rgb(200, 0, 0)),
                new Circle(size * 0.27, size * 0.70, radius, Color.rgb(0, 160, 0)),
                new Circle(size * 0.73, size * 0.70, radius, Color.rgb(0, 0, 200)));
        pane.setMinSize(size, size);
        pane.setPrefSize(size, size);
        pane.setMaxSize(size, size);
        System.out.println(TAG + "toolbar icon created");
        return pane;
    }

    private void handlePress(QuPathViewer viewer, MouseEvent e) {
        if (e.getButton() != MouseButton.PRIMARY) {
            System.out.println(TAG + "ignored: button was " + e.getButton() + ", not PRIMARY");
            return;
        }
        if (e.getClickCount() < 2) {
            System.out.println(TAG + "ignored: click count is " + e.getClickCount() + ", need a double-click");
            return;
        }

        PathObjectHierarchy hierarchy = viewer.getHierarchy();
        if (hierarchy == null) {
            System.out.println(TAG + "ignored: no image (hierarchy) in this viewer");
            return;
        }
        if (!viewer.getOverlayOptions().getShowDetections()) {
            System.out.println(TAG + "ignored: detections are hidden in the viewer");
            return;
        }

        Point2D p = viewer.componentPointToImagePoint(e.getX(), e.getY(), null, false);
        double x = p.getX();
        double y = p.getY();

        // If cells overlap at this point, take the smallest one
        PathObject cell = PathObjectTools.getObjectsForLocation(
                        hierarchy, x, y, viewer.getZPosition(), viewer.getTPosition(), 0)
                .stream()
                .filter(PathObject::isCell)
                .filter(o -> o.hasROI() && o.getROI().contains(x, y))
                .min(Comparator.comparingDouble(o -> o.getROI().getArea()))
                .orElse(null);
        if (cell == null) {
            System.out.println(TAG + "ignored: no cell at image position x=" + x + ", y=" + y
                    + ", z=" + viewer.getZPosition() + ", t=" + viewer.getTPosition());
            return;
        }

        // Click counts run 2, 3, 4... during rapid clicking; act on each completed double-click
        if (e.getClickCount() % 2 != 0) {
            System.out.println(TAG + "ignored: click count is " + e.getClickCount()
                    + " (odd), waiting for the next click to complete a double-click");
            return;
        }

        List<PathClass> cycle = buildCycle();
        if (cycle.isEmpty()) {
            System.out.println(TAG + "ignored: none of the names in your class list match a QuPath class");
            return;
        }

        int next = (cycle.indexOf(cell.getPathClass()) + 1) % cycle.size();
        cell.setPathClass(cycle.get(next));
        hierarchy.fireObjectClassificationsChangedEvent(this, List.of(cell));
    }
}
```

Two limitations of the text-based list:

- **Commas in class names:** a class whose name contains a comma can't be entered, because the comma is the separator.
- **Sub-classes:** derived classes need their full name as QuPath displays it, for example `Tumor: Positive`.

# Prompt 5
> [!NOTE]
> remove the list of of existing classes from the dialog box for entering the list of classes

The dialog no longer lists the existing classes; it now shows only the instructions and the text field. Replace `showClassListDialog()` with this version (still not compiled or run):

```java
    private void showClassListDialog() {
        TextInputDialog dialog = new TextInputDialog(classList.get());
        dialog.initOwner(qupath.getStage());
        dialog.setTitle("Cycle cell class");
        dialog.setHeaderText(
                "Classes to cycle through, in order, separated by commas.\n"
                + "Use \"" + NONE_KEYWORD + "\" for unclassified. Leave empty to cycle through all classes.");
        dialog.setContentText("Classes:");
        dialog.getEditor().setPrefColumnCount(40);

        dialog.showAndWait().ifPresent(text -> {
            classList.set(text.trim());

            List<String> unknown = parseNames(text).stream()
                    .filter(name -> !name.equalsIgnoreCase(NONE_KEYWORD))
                    .filter(name -> findClass(name) == null)
                    .toList();
            if (!unknown.isEmpty()) {
                Alert alert = new Alert(Alert.AlertType.WARNING,
                        "These names don't match any class in QuPath's class list and will be skipped:\n"
                        + String.join(", ", unknown));
                alert.initOwner(qupath.getStage());
                alert.setHeaderText(null);
                alert.showAndWait();
            }
        });
    }
```

Also delete this import at the top of the file, since nothing uses it any more:

```java
import java.util.stream.Collectors;
```

The warning for names that don't match any class is unchanged, so typos are still caught when you confirm the dialog.

# Prompt 6
> [!NOTE]
> the toolbar button for the extension shows up as blank

The blank button is most likely my mistake in the icon code. 


My three-dot icon was a plain `Pane`, and ControlsFX's button-building code only knows how to copy a graphic that is an `ImageView` or a `Duplicatable`; for anything else it hands back `null`.


[Automated mirror of my **ControlsFX** fork on BitBucket: - controlsfx/controlsfx/src/main/java/org/controlsfx/control/action/**ActionUtils**.java at m...](https://github.com/jinghai/controlsfx/blob/master/controlsfx/src/main/java/org/controlsfx/control/action/ActionUtils.java)


 I'm assuming QuPath builds its toolbar buttons through that code, which would explain why the tool works but the button has no picture.

The fix is to draw the same three dots into an image and return an `ImageView`. I haven't compiled or run this.

Replace `createIcon()` with:

```java
    private static Node createIcon() {
        int size = QuPathGUI.TOOLBAR_ICON_SIZE;
        double radius = size * 0.22;
        double[][] centres = {{0.50, 0.28}, {0.27, 0.70}, {0.73, 0.70}};
        Color[] colours = {Color.rgb(200, 0, 0), Color.rgb(0, 160, 0), Color.rgb(0, 0, 200)};

        // Draw three anti-aliased dots straight into an image
        WritableImage image = new WritableImage(size, size);
        PixelWriter writer = image.getPixelWriter();
        for (int y = 0; y < size; y++) {
            for (int x = 0; x < size; x++) {
                for (int i = 0; i < centres.length; i++) {
                    double dx = x + 0.5 - centres[i][0] * size;
                    double dy = y + 0.5 - centres[i][1] * size;
                    double coverage = Math.max(0, Math.min(1, radius + 0.5 - Math.sqrt(dx * dx + dy * dy)));
                    if (coverage > 0) {
                        Color c = colours[i];
                        writer.setColor(x, y, new Color(c.getRed(), c.getGreen(), c.getBlue(), coverage));
                    }
                }
            }
        }

        System.out.println(TAG + "toolbar icon created");
        return new ImageView(image);
    }
```

And swap the imports. Remove:

```java
import javafx.scene.layout.Pane;
import javafx.scene.shape.Circle;
```

Add:

```java
import javafx.scene.image.ImageView;
import javafx.scene.image.PixelWriter;
import javafx.scene.image.WritableImage;
```

Two things to expect:

- **Slight softness on high-resolution screens:** the image is drawn at the toolbar's base icon size, because the copy ControlsFX makes keeps only the image and not any display-size settings.
- **If the button is still blank:** my diagnosis is wrong. Tell me whether the `toolbar icon created` line appears in the terminal and I'll look at how the toolbar reads the icon instead.

# Prompt 7
> [!NOTE]
> modify the extension to allow normal panning behavior when the user clicks on a point outside any cell and drags

Pressing on a point outside any cell and dragging now pans the image while the cycle tool is active. I haven't compiled or run this version. Below is the whole file again, which also includes the dialog and icon fixes from the last two rounds.

- **On a cell:** pressing never pans; a double-click cycles the class as before.
- **Off a cell:** the image point you pressed on stays under the cursor as you drag, including on a rotated view.
- **Detections hidden:** nothing counts as a cell, so every drag pans.
- **Debug prints:** each press outside a cell prints one line; drag events print nothing, so the terminal isn't flooded.

I wrote the panning directly instead of handing these events to QuPath's Move tool. The Move tool would also select annotations on a double-click and move a selected annotation when you drag inside it, which is risky in a tool built for fast clicking. The cost is that you get plain drag-panning only, with none of the Move tool's extras.

```java
package io.github.yourname.qupath.cyclecell;

import java.awt.geom.Point2D;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import javafx.application.Platform;
import javafx.beans.property.ReadOnlyObjectProperty;
import javafx.beans.property.ReadOnlyObjectWrapper;
import javafx.beans.property.ReadOnlyStringProperty;
import javafx.beans.property.ReadOnlyStringWrapper;
import javafx.beans.property.StringProperty;
import javafx.event.EventHandler;
import javafx.event.EventType;
import javafx.scene.Node;
import javafx.scene.control.Alert;
import javafx.scene.control.MenuItem;
import javafx.scene.control.TextInputDialog;
import javafx.scene.image.ImageView;
import javafx.scene.image.PixelWriter;
import javafx.scene.image.WritableImage;
import javafx.scene.input.MouseButton;
import javafx.scene.input.MouseEvent;
import javafx.scene.paint.Color;

import qupath.lib.gui.QuPathGUI;
import qupath.lib.gui.extensions.QuPathExtension;
import qupath.lib.gui.prefs.PathPrefs;
import qupath.lib.gui.viewer.QuPathViewer;
import qupath.lib.gui.viewer.tools.PathTool;
import qupath.lib.objects.PathObject;
import qupath.lib.objects.PathObjectTools;
import qupath.lib.objects.classes.PathClass;
import qupath.lib.objects.hierarchy.PathObjectHierarchy;

public class CycleCellClassExtension implements QuPathExtension {

    private static final String TAG = "[CycleCellClass] ";

    /** Name the user types to put "unclassified" in the cycle. */
    private static final String NONE_KEYWORD = "None";

    /** Comma-separated class names chosen by the user; empty = all classes. */
    private static final StringProperty classList =
            PathPrefs.createPersistentPreference("cycleCellClass.classList", "");

    private boolean installed = false;
    private QuPathGUI qupath;

    /** Image point under the cursor when a pan began; null when not panning. */
    private Point2D panAnchor;
    private QuPathViewer panViewer;

    @Override
    public String getName() {
        System.out.println(TAG + "getName() called");
        return "Cycle cell class";
    }

    @Override
    public String getDescription() {
        System.out.println(TAG + "getDescription() called");
        return "Adds a toolbar tool: double-click a cell to step it through a user-defined list of classifications";
    }

    @Override
    public void installExtension(QuPathGUI qupath) {
        if (installed) {
            System.out.println(TAG + "installExtension skipped: already installed");
            return;
        }
        installed = true;
        this.qupath = qupath;

        PathTool tool = new CycleClassTool();
        Platform.runLater(() -> {
            // null = no keyboard shortcut
            qupath.getToolManager().installTool(tool, null);

            MenuItem item = new MenuItem("Set classes for cycle tool...");
            item.setOnAction(e -> showClassListDialog());
            qupath.getMenu("Extensions", true).getItems().add(item);
        });
    }

    // ---------------------------------------------------------------
    // User-defined class list
    // ---------------------------------------------------------------

    private void showClassListDialog() {
        TextInputDialog dialog = new TextInputDialog(classList.get());
        dialog.initOwner(qupath.getStage());
        dialog.setTitle("Cycle cell class");
        dialog.setHeaderText(
                "Classes to cycle through, in order, separated by commas.\n"
                + "Use \"" + NONE_KEYWORD + "\" for unclassified. Leave empty to cycle through all classes.");
        dialog.setContentText("Classes:");
        dialog.getEditor().setPrefColumnCount(40);

        dialog.showAndWait().ifPresent(text -> {
            classList.set(text.trim());

            List<String> unknown = parseNames(text).stream()
                    .filter(name -> !name.equalsIgnoreCase(NONE_KEYWORD))
                    .filter(name -> findClass(name) == null)
                    .toList();
            if (!unknown.isEmpty()) {
                Alert alert = new Alert(Alert.AlertType.WARNING,
                        "These names don't match any class in QuPath's class list and will be skipped:\n"
                        + String.join(", ", unknown));
                alert.initOwner(qupath.getStage());
                alert.setHeaderText(null);
                alert.showAndWait();
            }
        });
    }

    private static List<String> parseNames(String text) {
        List<String> names = new ArrayList<>();
        if (text != null) {
            for (String part : text.split(",")) {
                String name = part.trim();
                if (!name.isEmpty())
                    names.add(name);
            }
        }
        System.out.println(TAG + "class names in user list: " + names);
        return names;
    }

    /** Look a name up in QuPath's class list; null if there is no exact match. */
    private PathClass findClass(String name) {
        PathClass match = qupath.getAvailablePathClasses().stream()
                .filter(pc -> pc != null && pc != PathClass.NULL_CLASS && pc.toString().equals(name))
                .findFirst()
                .orElse(null);
        System.out.println(TAG + "class name '" + name + "': " + (match == null ? "no match" : "found"));
        return match;
    }

    /** Classes to step through, in order. A null entry means unclassified. */
    private List<PathClass> buildCycle() {
        List<String> names = parseNames(classList.get());
        List<PathClass> cycle = new ArrayList<>();

        if (names.isEmpty()) {
            // No user list: unclassified -> every QuPath class
            cycle.add(null);
            for (PathClass pathClass : qupath.getAvailablePathClasses()) {
                if (pathClass != null && pathClass != PathClass.NULL_CLASS)
                    cycle.add(pathClass);
            }
        } else {
            for (String name : names) {
                boolean isNone = name.equalsIgnoreCase(NONE_KEYWORD);
                PathClass pathClass = isNone ? null : findClass(name);
                boolean valid = isNone || pathClass != null;
                if (valid && !cycle.contains(pathClass))
                    cycle.add(pathClass);
            }
        }
        System.out.println(TAG + "cycle order (null = unclassified): " + cycle);
        return cycle;
    }

    // ---------------------------------------------------------------
    // Toolbar tool
    // ---------------------------------------------------------------

    /**
     * QuPath calls registerTool when the tool is selected
     * and deregisterTool when another tool takes over.
     */
    private class CycleClassTool implements PathTool {

        private final ReadOnlyStringWrapper name = new ReadOnlyStringWrapper("Cycle cell class");
        private final ReadOnlyObjectWrapper<Node> icon = new ReadOnlyObjectWrapper<>(createIcon());
        private final Map<QuPathViewer, EventHandler<MouseEvent>> handlers = new HashMap<>();

        @Override
        public void registerTool(QuPathViewer viewer) {
            System.out.println(TAG + "tool activated for a viewer");
            EventHandler<MouseEvent> handler = e -> {
                EventType<? extends MouseEvent> type = e.getEventType();
                if (type == MouseEvent.MOUSE_PRESSED)
                    handlePress(viewer, e);
                else if (type == MouseEvent.MOUSE_DRAGGED)
                    handleDrag(viewer, e);
                else if (type == MouseEvent.MOUSE_RELEASED)
                    stopPanning();
            };
            EventHandler<MouseEvent> previous = handlers.put(viewer, handler);
            if (previous != null)
                viewer.getView().removeEventHandler(MouseEvent.ANY, previous);
            viewer.getView().addEventHandler(MouseEvent.ANY, handler);
        }

        @Override
        public void deregisterTool(QuPathViewer viewer) {
            System.out.println(TAG + "tool deactivated for a viewer");
            stopPanning();
            EventHandler<MouseEvent> handler = handlers.remove(viewer);
            if (handler != null)
                viewer.getView().removeEventHandler(MouseEvent.ANY, handler);
        }

        @Override
        public ReadOnlyStringProperty nameProperty() {
            System.out.println(TAG + "nameProperty() called");
            return name.getReadOnlyProperty();
        }

        @Override
        public ReadOnlyObjectProperty<Node> iconProperty() {
            System.out.println(TAG + "iconProperty() called");
            return icon.getReadOnlyProperty();
        }
    }

    private static Node createIcon() {
        int size = QuPathGUI.TOOLBAR_ICON_SIZE;
        double radius = size * 0.22;
        double[][] centres = {{0.50, 0.28}, {0.27, 0.70}, {0.73, 0.70}};
        Color[] colours = {Color.rgb(200, 0, 0), Color.rgb(0, 160, 0), Color.rgb(0, 0, 200)};

        // Draw three anti-aliased dots straight into an image
        WritableImage image = new WritableImage(size, size);
        PixelWriter writer = image.getPixelWriter();
        for (int y = 0; y < size; y++) {
            for (int x = 0; x < size; x++) {
                for (int i = 0; i < centres.length; i++) {
                    double dx = x + 0.5 - centres[i][0] * size;
                    double dy = y + 0.5 - centres[i][1] * size;
                    double coverage = Math.max(0, Math.min(1, radius + 0.5 - Math.sqrt(dx * dx + dy * dy)));
                    if (coverage > 0) {
                        Color c = colours[i];
                        writer.setColor(x, y, new Color(c.getRed(), c.getGreen(), c.getBlue(), coverage));
                    }
                }
            }
        }

        System.out.println(TAG + "toolbar icon created");
        return new ImageView(image);
    }

    // ---------------------------------------------------------------
    // Mouse handling
    // ---------------------------------------------------------------

    private void stopPanning() {
        panAnchor = null;
        panViewer = null;
    }

    private void handleDrag(QuPathViewer viewer, MouseEvent e) {
        if (panAnchor != null && panViewer == viewer) {
            // Shift the view so the image point pressed on stays under the cursor
            Point2D p = viewer.componentPointToImagePoint(e.getX(), e.getY(), null, false);
            viewer.setCenterPixelLocation(
                    viewer.getCenterPixelX() + panAnchor.getX() - p.getX(),
                    viewer.getCenterPixelY() + panAnchor.getY() - p.getY());
        }
    }

    private void handlePress(QuPathViewer viewer, MouseEvent e) {
        stopPanning();

        if (e.getButton() != MouseButton.PRIMARY) {
            System.out.println(TAG + "ignored: button was " + e.getButton() + ", not PRIMARY");
            return;
        }

        PathObjectHierarchy hierarchy = viewer.getHierarchy();
        if (hierarchy == null) {
            System.out.println(TAG + "ignored: no image (hierarchy) in this viewer");
            return;
        }

        Point2D p = viewer.componentPointToImagePoint(e.getX(), e.getY(), null, false);
        double x = p.getX();
        double y = p.getY();

        // Hidden detections count as "no cell here".
        // If cells overlap at this point, take the smallest one.
        boolean detectionsShown = viewer.getOverlayOptions().getShowDetections();
        PathObject cell = null;
        if (detectionsShown) {
            cell = PathObjectTools.getObjectsForLocation(
                            hierarchy, x, y, viewer.getZPosition(), viewer.getTPosition(), 0)
                    .stream()
                    .filter(PathObject::isCell)
                    .filter(o -> o.hasROI() && o.getROI().contains(x, y))
                    .min(Comparator.comparingDouble(o -> o.getROI().getArea()))
                    .orElse(null);
        }

        if (cell == null) {
            // Not on a cell: a drag from here pans the image
            panAnchor = p;
            panViewer = viewer;
            System.out.println(TAG + "no cell at image position x=" + x + ", y=" + y
                    + ", z=" + viewer.getZPosition() + ", t=" + viewer.getTPosition()
                    + (detectionsShown ? "" : " (detections are hidden)")
                    + ": dragging will pan");
            return;
        }

        if (e.getClickCount() < 2) {
            System.out.println(TAG + "ignored: on a cell, but click count is " + e.getClickCount()
                    + ", need a double-click");
            return;
        }

        // Click counts run 2, 3, 4... during rapid clicking; act on each completed double-click
        if (e.getClickCount() % 2 != 0) {
            System.out.println(TAG + "ignored: click count is " + e.getClickCount()
                    + " (odd), waiting for the next click to complete a double-click");
            return;
        }

        List<PathClass> cycle = buildCycle();
        if (cycle.isEmpty()) {
            System.out.println(TAG + "ignored: none of the names in your class list match a QuPath class");
            return;
        }

        int next = (cycle.indexOf(cell.getPathClass()) + 1) % cycle.size();
        cell.setPathClass(cycle.get(next));
        hierarchy.fireObjectClassificationsChangedEvent(this, List.of(cell));
    }
}
```

In densely packed tissue there may be little empty space to grab. Holding the spacebar while dragging should still pan from anywhere, as it does with QuPath's drawing tools.

# Prompt 8
> [!NOTE]
> modify the extension to change cell class to a couple of specific classes if the user is holding control or shift when double clicking on the cell

Holding Ctrl or Shift while double-clicking a cell now assigns a fixed class instead of cycling. I haven't compiled or run this version; the whole file is below.

- **Choosing the classes:** two new items in the *Extensions* menu, *Set class for Ctrl+double-click...* and *Set class for Shift+double-click...*, each take one class name. `None` means unclassified, and both are saved in QuPath's preferences like the cycle list.
- **Modifier with no class set:** the double-click cycles as normal.
- **Name that matches no QuPath class:** you get a warning when you confirm the dialog, and the modified double-click does nothing.
- **Both keys held:** Ctrl wins.
- **macOS:** the "Ctrl" action uses Cmd there, because Ctrl+click on a Mac is a right-click and would open QuPath's context menu. On Windows and Linux it is Ctrl.

```java
package io.github.yourname.qupath.cyclecell;

import java.awt.geom.Point2D;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import javafx.application.Platform;
import javafx.beans.property.ReadOnlyObjectProperty;
import javafx.beans.property.ReadOnlyObjectWrapper;
import javafx.beans.property.ReadOnlyStringProperty;
import javafx.beans.property.ReadOnlyStringWrapper;
import javafx.beans.property.StringProperty;
import javafx.event.EventHandler;
import javafx.event.EventType;
import javafx.scene.Node;
import javafx.scene.control.Alert;
import javafx.scene.control.MenuItem;
import javafx.scene.control.TextInputDialog;
import javafx.scene.image.ImageView;
import javafx.scene.image.PixelWriter;
import javafx.scene.image.WritableImage;
import javafx.scene.input.MouseButton;
import javafx.scene.input.MouseEvent;
import javafx.scene.paint.Color;

import qupath.lib.gui.QuPathGUI;
import qupath.lib.gui.extensions.QuPathExtension;
import qupath.lib.gui.prefs.PathPrefs;
import qupath.lib.gui.viewer.QuPathViewer;
import qupath.lib.gui.viewer.tools.PathTool;
import qupath.lib.objects.PathObject;
import qupath.lib.objects.PathObjectTools;
import qupath.lib.objects.classes.PathClass;
import qupath.lib.objects.hierarchy.PathObjectHierarchy;

public class CycleCellClassExtension implements QuPathExtension {

    private static final String TAG = "[CycleCellClass] ";

    /** Name the user types to mean "unclassified". */
    private static final String NONE_KEYWORD = "None";

    /** Comma-separated class names chosen by the user; empty = all classes. */
    private static final StringProperty classList =
            PathPrefs.createPersistentPreference("cycleCellClass.classList", "");

    /** Class assigned on Ctrl (Cmd on macOS) + double-click; empty = not set. */
    private static final StringProperty ctrlClassName =
            PathPrefs.createPersistentPreference("cycleCellClass.ctrlClass", "");

    /** Class assigned on Shift + double-click; empty = not set. */
    private static final StringProperty shiftClassName =
            PathPrefs.createPersistentPreference("cycleCellClass.shiftClass", "");

    private boolean installed = false;
    private QuPathGUI qupath;

    /** Image point under the cursor when a pan began; null when not panning. */
    private Point2D panAnchor;
    private QuPathViewer panViewer;

    @Override
    public String getName() {
        System.out.println(TAG + "getName() called");
        return "Cycle cell class";
    }

    @Override
    public String getDescription() {
        System.out.println(TAG + "getDescription() called");
        return "Adds a toolbar tool: double-click a cell to cycle its classification, "
                + "or hold Ctrl/Shift to assign a fixed class";
    }

    @Override
    public void installExtension(QuPathGUI qupath) {
        if (installed) {
            System.out.println(TAG + "installExtension skipped: already installed");
            return;
        }
        installed = true;
        this.qupath = qupath;

        PathTool tool = new CycleClassTool();
        Platform.runLater(() -> {
            // null = no keyboard shortcut
            qupath.getToolManager().installTool(tool, null);

            MenuItem listItem = new MenuItem("Set classes for cycle tool...");
            listItem.setOnAction(e -> showClassListDialog());

            MenuItem ctrlItem = new MenuItem("Set class for Ctrl+double-click...");
            ctrlItem.setOnAction(e -> showSingleClassDialog("Ctrl (Cmd on macOS)", ctrlClassName));

            MenuItem shiftItem = new MenuItem("Set class for Shift+double-click...");
            shiftItem.setOnAction(e -> showSingleClassDialog("Shift", shiftClassName));

            qupath.getMenu("Extensions", true).getItems().addAll(listItem, ctrlItem, shiftItem);
        });
    }

    // ---------------------------------------------------------------
    // User settings
    // ---------------------------------------------------------------

    private void showClassListDialog() {
        TextInputDialog dialog = new TextInputDialog(classList.get());
        dialog.initOwner(qupath.getStage());
        dialog.setTitle("Cycle cell class");
        dialog.setHeaderText(
                "Classes to cycle through, in order, separated by commas.\n"
                + "Use \"" + NONE_KEYWORD + "\" for unclassified. Leave empty to cycle through all classes.");
        dialog.setContentText("Classes:");
        dialog.getEditor().setPrefColumnCount(40);

        dialog.showAndWait().ifPresent(text -> {
            classList.set(text.trim());

            List<String> unknown = parseNames(text).stream()
                    .filter(name -> !name.equalsIgnoreCase(NONE_KEYWORD))
                    .filter(name -> findClass(name) == null)
                    .toList();
            if (!unknown.isEmpty())
                showWarning("These names don't match any class in QuPath's class list and will be skipped:\n"
                        + String.join(", ", unknown));
        });
    }

    private void showSingleClassDialog(String modifier, StringProperty property) {
        TextInputDialog dialog = new TextInputDialog(property.get());
        dialog.initOwner(qupath.getStage());
        dialog.setTitle("Cycle cell class");
        dialog.setHeaderText(
                "Class to assign when you hold " + modifier + " and double-click a cell.\n"
                + "Use \"" + NONE_KEYWORD + "\" for unclassified. Leave empty to turn this off.");
        dialog.setContentText("Class:");
        dialog.getEditor().setPrefColumnCount(40);

        dialog.showAndWait().ifPresent(text -> {
            String name = text.trim();
            property.set(name);
            if (!name.isEmpty() && !name.equalsIgnoreCase(NONE_KEYWORD) && findClass(name) == null)
                showWarning("\"" + name + "\" doesn't match any class in QuPath's class list.\n"
                        + "Double-clicks with " + modifier + " held will do nothing until it does.");
        });
    }

    private void showWarning(String message) {
        Alert alert = new Alert(Alert.AlertType.WARNING, message);
        alert.initOwner(qupath.getStage());
        alert.setHeaderText(null);
        alert.showAndWait();
    }

    private static List<String> parseNames(String text) {
        List<String> names = new ArrayList<>();
        if (text != null) {
            for (String part : text.split(",")) {
                String name = part.trim();
                if (!name.isEmpty())
                    names.add(name);
            }
        }
        System.out.println(TAG + "class names in user list: " + names);
        return names;
    }

    /** Look a name up in QuPath's class list; null if there is no exact match. */
    private PathClass findClass(String name) {
        PathClass match = qupath.getAvailablePathClasses().stream()
                .filter(pc -> pc != null && pc != PathClass.NULL_CLASS && pc.toString().equals(name))
                .findFirst()
                .orElse(null);
        System.out.println(TAG + "class name '" + name + "': " + (match == null ? "no match" : "found"));
        return match;
    }

    /** Classes to step through, in order. A null entry means unclassified. */
    private List<PathClass> buildCycle() {
        List<String> names = parseNames(classList.get());
        List<PathClass> cycle = new ArrayList<>();

        if (names.isEmpty()) {
            // No user list: unclassified -> every QuPath class
            cycle.add(null);
            for (PathClass pathClass : qupath.getAvailablePathClasses()) {
                if (pathClass != null && pathClass != PathClass.NULL_CLASS)
                    cycle.add(pathClass);
            }
        } else {
            for (String name : names) {
                boolean isNone = name.equalsIgnoreCase(NONE_KEYWORD);
                PathClass pathClass = isNone ? null : findClass(name);
                boolean valid = isNone || pathClass != null;
                if (valid && !cycle.contains(pathClass))
                    cycle.add(pathClass);
            }
        }
        System.out.println(TAG + "cycle order (null = unclassified): " + cycle);
        return cycle;
    }

    // ---------------------------------------------------------------
    // Toolbar tool
    // ---------------------------------------------------------------

    /**
     * QuPath calls registerTool when the tool is selected
     * and deregisterTool when another tool takes over.
     */
    private class CycleClassTool implements PathTool {

        private final ReadOnlyStringWrapper name = new ReadOnlyStringWrapper("Cycle cell class");
        private final ReadOnlyObjectWrapper<Node> icon = new ReadOnlyObjectWrapper<>(createIcon());
        private final Map<QuPathViewer, EventHandler<MouseEvent>> handlers = new HashMap<>();

        @Override
        public void registerTool(QuPathViewer viewer) {
            System.out.println(TAG + "tool activated for a viewer");
            EventHandler<MouseEvent> handler = e -> {
                EventType<? extends MouseEvent> type = e.getEventType();
                if (type == MouseEvent.MOUSE_PRESSED)
                    handlePress(viewer, e);
                else if (type == MouseEvent.MOUSE_DRAGGED)
                    handleDrag(viewer, e);
                else if (type == MouseEvent.MOUSE_RELEASED)
                    stopPanning();
            };
            EventHandler<MouseEvent> previous = handlers.put(viewer, handler);
            if (previous != null)
                viewer.getView().removeEventHandler(MouseEvent.ANY, previous);
            viewer.getView().addEventHandler(MouseEvent.ANY, handler);
        }

        @Override
        public void deregisterTool(QuPathViewer viewer) {
            System.out.println(TAG + "tool deactivated for a viewer");
            stopPanning();
            EventHandler<MouseEvent> handler = handlers.remove(viewer);
            if (handler != null)
                viewer.getView().removeEventHandler(MouseEvent.ANY, handler);
        }

        @Override
        public ReadOnlyStringProperty nameProperty() {
            System.out.println(TAG + "nameProperty() called");
            return name.getReadOnlyProperty();
        }

        @Override
        public ReadOnlyObjectProperty<Node> iconProperty() {
            System.out.println(TAG + "iconProperty() called");
            return icon.getReadOnlyProperty();
        }
    }

    private static Node createIcon() {
        int size = QuPathGUI.TOOLBAR_ICON_SIZE;
        double radius = size * 0.22;
        double[][] centres = {{0.50, 0.28}, {0.27, 0.70}, {0.73, 0.70}};
        Color[] colours = {Color.rgb(200, 0, 0), Color.rgb(0, 160, 0), Color.rgb(0, 0, 200)};

        // Draw three anti-aliased dots straight into an image
        WritableImage image = new WritableImage(size, size);
        PixelWriter writer = image.getPixelWriter();
        for (int y = 0; y < size; y++) {
            for (int x = 0; x < size; x++) {
                for (int i = 0; i < centres.length; i++) {
                    double dx = x + 0.5 - centres[i][0] * size;
                    double dy = y + 0.5 - centres[i][1] * size;
                    double coverage = Math.max(0, Math.min(1, radius + 0.5 - Math.sqrt(dx * dx + dy * dy)));
                    if (coverage > 0) {
                        Color c = colours[i];
                        writer.setColor(x, y, new Color(c.getRed(), c.getGreen(), c.getBlue(), coverage));
                    }
                }
            }
        }

        System.out.println(TAG + "toolbar icon created");
        return new ImageView(image);
    }

    // ---------------------------------------------------------------
    // Mouse handling
    // ---------------------------------------------------------------

    private void stopPanning() {
        panAnchor = null;
        panViewer = null;
    }

    private void handleDrag(QuPathViewer viewer, MouseEvent e) {
        if (panAnchor != null && panViewer == viewer) {
            // Shift the view so the image point pressed on stays under the cursor
            Point2D p = viewer.componentPointToImagePoint(e.getX(), e.getY(), null, false);
            viewer.setCenterPixelLocation(
                    viewer.getCenterPixelX() + panAnchor.getX() - p.getX(),
                    viewer.getCenterPixelY() + panAnchor.getY() - p.getY());
        }
    }

    private void handlePress(QuPathViewer viewer, MouseEvent e) {
        stopPanning();

        if (e.getButton() != MouseButton.PRIMARY) {
            System.out.println(TAG + "ignored: button was " + e.getButton() + ", not PRIMARY");
            return;
        }

        PathObjectHierarchy hierarchy = viewer.getHierarchy();
        if (hierarchy == null) {
            System.out.println(TAG + "ignored: no image (hierarchy) in this viewer");
            return;
        }

        Point2D p = viewer.componentPointToImagePoint(e.getX(), e.getY(), null, false);
        double x = p.getX();
        double y = p.getY();

        // Hidden detections count as "no cell here".
        // If cells overlap at this point, take the smallest one.
        boolean detectionsShown = viewer.getOverlayOptions().getShowDetections();
        PathObject cell = null;
        if (detectionsShown) {
            cell = PathObjectTools.getObjectsForLocation(
                            hierarchy, x, y, viewer.getZPosition(), viewer.getTPosition(), 0)
                    .stream()
                    .filter(PathObject::isCell)
                    .filter(o -> o.hasROI() && o.getROI().contains(x, y))
                    .min(Comparator.comparingDouble(o -> o.getROI().getArea()))
                    .orElse(null);
        }

        if (cell == null) {
            // Not on a cell: a drag from here pans the image
            panAnchor = p;
            panViewer = viewer;
            System.out.println(TAG + "no cell at image position x=" + x + ", y=" + y
                    + ", z=" + viewer.getZPosition() + ", t=" + viewer.getTPosition()
                    + (detectionsShown ? "" : " (detections are hidden)")
                    + ": dragging will pan");
            return;
        }

        if (e.getClickCount() < 2) {
            System.out.println(TAG + "ignored: on a cell, but click count is " + e.getClickCount()
                    + ", need a double-click");
            return;
        }

        // Click counts run 2, 3, 4... during rapid clicking; act on each completed double-click
        if (e.getClickCount() % 2 != 0) {
            System.out.println(TAG + "ignored: click count is " + e.getClickCount()
                    + " (odd), waiting for the next click to complete a double-click");
            return;
        }

        // Ctrl (Cmd on macOS) or Shift held: use the fixed class for that key, if one is set
        String modifier = null;
        String fixedName = "";
        if (e.isShortcutDown()) {
            modifier = "Ctrl/Cmd";
            fixedName = ctrlClassName.get();
        } else if (e.isShiftDown()) {
            modifier = "Shift";
            fixedName = shiftClassName.get();
        }
        fixedName = fixedName == null ? "" : fixedName.trim();

        PathClass newClass;
        if (!fixedName.isEmpty()) {
            boolean isNone = fixedName.equalsIgnoreCase(NONE_KEYWORD);
            newClass = isNone ? null : findClass(fixedName);
            if (!isNone && newClass == null) {
                System.out.println(TAG + "ignored: " + modifier + " class '" + fixedName
                        + "' doesn't match a QuPath class");
                return;
            }
        } else {
            if (modifier != null)
                System.out.println(TAG + modifier + " held, but no class is set for it: cycling normally");

            List<PathClass> cycle = buildCycle();
            if (cycle.isEmpty()) {
                System.out.println(TAG + "ignored: none of the names in your class list match a QuPath class");
                return;
            }
            newClass = cycle.get((cycle.indexOf(cell.getPathClass()) + 1) % cycle.size());
        }

        cell.setPathClass(newClass);
        hierarchy.fireObjectClassificationsChangedEvent(this, List.of(cell));
    }
}
```

The fixed classes don't have to be in your cycle list. A cell given a class outside the list moves to the list's first entry on its next plain double-click.

