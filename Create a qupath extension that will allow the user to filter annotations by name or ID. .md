# Prompt 1
> [!NOTE]
> Create a qupath extension that will allow the user to filter annotations by name or ID.   
> It should add a button to the toolbar and when the user clicks this button, it should create a dialog box with separate text fields where the user can enter name and Id by which to filter the annotations.  
> All annotations not matching the filtering criteria will then be hidden.

Below is a complete extension that adds a **Filter annotations** button to the toolbar and hides every annotation that doesn't match the name and/or ID you enter. I haven't compiled or run it, so treat the first build as the test.

The easiest setup is to clone the official [qupath-extension-template](https://github.com/qupath/qupath-extension-template), which brings the Gradle wrapper, delete its demo sources, and drop in the four files below.

## `settings.gradle.kts`

```kotlin
pluginManagement {
    repositories {
        gradlePluginPortal()
        maven {
            url = uri("https://maven.scijava.org/content/repositories/releases")
        }
    }
}

qupath {
    version = "0.7.0"
}

plugins {
    id("io.github.qupath.qupath-extension-settings") version "0.2.1"
}
```

## `build.gradle.kts`

```kotlin
plugins {
    id("qupath-conventions")
}

qupathExtension {
    name = "qupath-extension-annotation-filter"
    group = "io.github.yourname"
    version = "0.1.0-SNAPSHOT"
    description = "Filter annotations by name or ID"
    automaticModule = "qupath.ext.annotationfilter"
}

dependencies {
    implementation(libs.bundles.qupath)
}
```

## `src/main/resources/META-INF/services/qupath.lib.gui.extensions.QuPathExtension`

```
qupath.ext.annotationfilter.AnnotationFilterExtension
```

## `src/main/java/qupath/ext/annotationfilter/AnnotationFilterExtension.java`

```java
package qupath.ext.annotationfilter;

import java.util.Locale;
import java.util.Optional;

import javafx.application.Platform;
import javafx.geometry.Insets;
import javafx.geometry.Orientation;
import javafx.scene.control.Button;
import javafx.scene.control.ButtonBar;
import javafx.scene.control.ButtonType;
import javafx.scene.control.Dialog;
import javafx.scene.control.Label;
import javafx.scene.control.Separator;
import javafx.scene.control.TextField;
import javafx.scene.control.Tooltip;
import javafx.scene.layout.GridPane;
import javafx.scene.layout.Priority;
import qupath.lib.common.Version;
import qupath.lib.gui.QuPathGUI;
import qupath.lib.gui.extensions.QuPathExtension;
import qupath.lib.gui.viewer.OverlayOptions;
import qupath.lib.gui.viewer.QuPathViewer;
import qupath.lib.objects.PathObject;

/**
 * Adds a toolbar button that hides all annotations not matching a name and/or ID.
 */
public class AnnotationFilterExtension implements QuPathExtension {

    private boolean isInstalled = false;

    // Remember the last filter so the dialog reopens with it
    private String lastName = "";
    private String lastId = "";

    @Override
    public void installExtension(QuPathGUI qupath) {
        if (isInstalled)
            return;
        isInstalled = true;
        if (Platform.isFxApplicationThread())
            addToolbarButton(qupath);
        else
            Platform.runLater(() -> addToolbarButton(qupath));
    }

    @Override
    public String getName() {
        return "Annotation filter";
    }

    @Override
    public String getDescription() {
        return "Hide annotations that don't match a given name or ID";
    }

    @Override
    public Version getQuPathVersion() {
        return Version.parse("v0.7.0");
    }

    private void addToolbarButton(QuPathGUI qupath) {
        Button button = new Button("Filter annotations");
        button.setTooltip(new Tooltip("Show only annotations matching a name and/or ID"));
        button.setOnAction(e -> showDialog(qupath));
        qupath.getToolBar().getItems().addAll(new Separator(Orientation.VERTICAL), button);
    }

    private void showDialog(QuPathGUI qupath) {
        TextField nameField = new TextField(lastName);
        nameField.setPromptText("Full or partial name");
        TextField idField = new TextField(lastId);
        idField.setPromptText("Full or partial object ID");
        idField.setPrefColumnCount(28);

        GridPane grid = new GridPane();
        grid.setHgap(10);
        grid.setVgap(10);
        grid.setPadding(new Insets(10));
        grid.addRow(0, new Label("Name:"), nameField);
        grid.addRow(1, new Label("ID:"), idField);
        GridPane.setHgrow(nameField, Priority.ALWAYS);
        GridPane.setHgrow(idField, Priority.ALWAYS);

        ButtonType applyType = new ButtonType("Apply", ButtonBar.ButtonData.OK_DONE);
        ButtonType showAllType = new ButtonType("Show all", ButtonBar.ButtonData.LEFT);

        Dialog<ButtonType> dialog = new Dialog<>();
        dialog.initOwner(qupath.getStage());
        dialog.setTitle("Filter annotations");
        dialog.setHeaderText("Annotations that don't match are hidden.\nEmpty fields are ignored.");
        dialog.getDialogPane().setContent(grid);
        dialog.getDialogPane().getButtonTypes().addAll(applyType, showAllType, ButtonType.CANCEL);
        Platform.runLater(nameField::requestFocus);

        Optional<ButtonType> result = dialog.showAndWait();
        if (result.isEmpty() || result.get() == ButtonType.CANCEL)
            return;

        if (result.get() == showAllType) {
            lastName = "";
            lastId = "";
        } else {
            lastName = clean(nameField.getText());
            lastId = clean(idField.getText());
        }
        applyFilter(qupath, lastName, lastId);
    }

    private static String clean(String text) {
        return text == null ? "" : text.strip();
    }

    private static void applyFilter(QuPathGUI qupath, String name, String id) {
        OverlayOptions options = qupath.getOverlayOptions();
        if (name.isEmpty() && id.isEmpty()) {
            options.resetShowObjectPredicate();
        } else {
            String nameLower = name.toLowerCase(Locale.ROOT);
            String idLower = id.toLowerCase(Locale.ROOT);
            options.setShowObjectPredicate(p -> matches(p, nameLower, idLower));
        }
        for (QuPathViewer viewer : qupath.getAllViewers())
            viewer.repaint();
    }

    /**
     * Returns true if the object should be shown.
     * Only annotations are filtered; detections, cells and TMA cores are always shown.
     */
    private static boolean matches(PathObject pathObject, String nameLower, String idLower) {
        if (!pathObject.isAnnotation())
            return true;
        if (!nameLower.isEmpty()) {
            String objectName = pathObject.getName();
            if (objectName == null || !objectName.toLowerCase(Locale.ROOT).contains(nameLower))
                return false;
        }
        if (!idLower.isEmpty()) {
            String objectId = pathObject.getID().toString().toLowerCase(Locale.ROOT);
            if (!objectId.contains(idLower))
                return false;
        }
        return true;
    }
}
```

## Build and install

1. Run `./gradlew build` (`gradlew.bat build` on Windows).
2. Drag the jar from `build/libs/` onto the QuPath window and restart QuPath.

## How it behaves

- **Matching:** both fields are case-insensitive "contains" matches. For an exact match, swap `contains` for `equals` in `matches`.
- **Both fields filled:** an annotation must match both to stay visible.
- **Both fields empty, or "Show all":** the filter is cleared and everything reappears.
- **Unnamed annotations:** they are hidden whenever a name is entered, because the name filter checks the annotation's actual name, not its class.
- **ID:** this is the object's UUID, the "Object ID" QuPath shows in measurement tables, so a partial ID such as the first few characters works.
- **Hidden, not deleted:** filtered annotations are only hidden in the viewer. They stay in the hierarchy and the Annotations list.

## Version notes

- Hiding is done with `OverlayOptions.setShowObjectPredicate`, and 


the QuPath 0.7.0 javadoc lists that setter


[void setShowObjectPredicate(Predicate<PathObject> pathObjectPredicate) Set the value of showObjectPredicateProperty(). ](https://qupath.github.io/javadoc/docs/qupath/lib/gui/viewer/OverlayOptions.html)


, so the code targets 0.7.x. On an older QuPath, check that the method exists before building.
- The settings file copies the form that 


the ABBA extension uses for QuPath 0.7.0, with settings plugin 0.2.1


[**QuPath extension** for Aligning Big Brains and Atlases - qupath-extension-abba/**settings**.gradle.kts at main · BIOP/qupath-extension-abba  ## File...](https://github.com/BIOP/qupath-extension-abba/blob/main/settings.gradle.kts)


.
- 


QuPath's docs currently name 0.7.1 as the newest release


[**The latest release is QuPath 0.7.1**. ](https://qupath.readthedocs.io/)


; an extension built against 0.7.0 should load there, though I haven't confirmed it.

# Prompt 2
> [!NOTE]
> update the toolbar button so it does not show any text; it should instead show an icon loaded from an image file named filter.png  
> also, move the button so it is near the start of the toolbar instead of being at the end

The button now shows only the icon from `filter.png` and sits at the very start of the toolbar, followed by a separator. As before, I haven't compiled or run this.

## Where to put the image

Save the icon next to the class's package in the resources folder, so it is bundled into the jar:

```
src/main/resources/qupath/ext/annotationfilter/filter.png
```

It is drawn at 16×16 pixels, so a square PNG works best (32×32 will look sharper on high-DPI screens).

## Code changes in `AnnotationFilterExtension.java`

Add these imports:

```java
import java.io.IOException;
import java.io.InputStream;
import javafx.scene.image.Image;
import javafx.scene.image.ImageView;
```

Add two constants at the top of the class:

```java
private static final int ICON_SIZE = 16;
// Position in the toolbar: 0 = very first item
private static final int TOOLBAR_INDEX = 0;
```

Replace `addToolbarButton` with this version and add the `loadIcon` helper:

```java
private void addToolbarButton(QuPathGUI qupath) {
    Button button = new Button();
    button.setTooltip(new Tooltip("Filter annotations by name or ID"));
    button.setAccessibleText("Filter annotations");
    button.setOnAction(e -> showDialog(qupath));

    Image icon = loadIcon();
    if (icon != null) {
        ImageView view = new ImageView(icon);
        view.setFitWidth(ICON_SIZE);
        view.setFitHeight(ICON_SIZE);
        view.setPreserveRatio(true);
        view.setSmooth(true);
        button.setGraphic(view);
    } else {
        // Fallback so the button is never blank if filter.png is missing
        button.setText("Filter annotations");
    }

    var items = qupath.getToolBar().getItems();
    int index = Math.min(TOOLBAR_INDEX, items.size());
    items.add(index, button);
    items.add(index + 1, new Separator(Orientation.VERTICAL));
}

private static Image loadIcon() {
    try (InputStream stream = AnnotationFilterExtension.class.getResourceAsStream("filter.png")) {
        if (stream == null)
            return null;
        Image image = new Image(stream);
        return image.isError() ? null : image;
    } catch (IOException e) {
        return null;
    }
}
```

Nothing else in the class changes.

## Notes

- **Position:** I read "near the start" as the first item. To place it after QuPath's own leading buttons instead, raise `TOOLBAR_INDEX` (separators count as items).
- **Missing image:** if the button shows the text "Filter annotations" instead of an icon, `filter.png` wasn't found in the jar. Check the folder path above and rebuild.

# Prompt 3
> [!NOTE]
> replace the "Name" text field with 6 separate fields - 3 on the right and 3 on the left  
> the 3 fields on the left will have the title "AND" above them and only annotations that match the contents of all three will be shown  
> the 3 fields on the right will have the title "OR" above them and only annotations that match the contents of at least one of the three will be shown

The Name field is now six fields, three under **AND** on the left and three under **OR** on the right, with the ID field kept below them. I still haven't compiled or run this.

Here is the full updated `AnnotationFilterExtension.java`; the Gradle files, the service file and `filter.png` are unchanged.

```java
package qupath.ext.annotationfilter;

import java.io.IOException;
import java.io.InputStream;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import java.util.Locale;
import java.util.Optional;

import javafx.application.Platform;
import javafx.geometry.HPos;
import javafx.geometry.Insets;
import javafx.geometry.Orientation;
import javafx.scene.control.Button;
import javafx.scene.control.ButtonBar;
import javafx.scene.control.ButtonType;
import javafx.scene.control.Dialog;
import javafx.scene.control.Label;
import javafx.scene.control.Separator;
import javafx.scene.control.TextField;
import javafx.scene.control.Tooltip;
import javafx.scene.image.Image;
import javafx.scene.image.ImageView;
import javafx.scene.layout.ColumnConstraints;
import javafx.scene.layout.GridPane;
import qupath.lib.common.Version;
import qupath.lib.gui.QuPathGUI;
import qupath.lib.gui.extensions.QuPathExtension;
import qupath.lib.gui.viewer.OverlayOptions;
import qupath.lib.gui.viewer.QuPathViewer;
import qupath.lib.objects.PathObject;

/**
 * Adds a toolbar button that hides all annotations not matching the name terms and/or ID.
 */
public class AnnotationFilterExtension implements QuPathExtension {

    private static final int ICON_SIZE = 16;
    // Position in the toolbar: 0 = very first item
    private static final int TOOLBAR_INDEX = 0;
    private static final int FIELDS_PER_GROUP = 3;

    private boolean isInstalled = false;

    // Remember the last filter so the dialog reopens with it
    private String[] lastAndTerms = emptyTerms();
    private String[] lastOrTerms = emptyTerms();
    private String lastId = "";

    @Override
    public void installExtension(QuPathGUI qupath) {
        if (isInstalled)
            return;
        isInstalled = true;
        if (Platform.isFxApplicationThread())
            addToolbarButton(qupath);
        else
            Platform.runLater(() -> addToolbarButton(qupath));
    }

    @Override
    public String getName() {
        return "Annotation filter";
    }

    @Override
    public String getDescription() {
        return "Hide annotations that don't match the given name terms or ID";
    }

    @Override
    public Version getQuPathVersion() {
        return Version.parse("v0.7.0");
    }

    private void addToolbarButton(QuPathGUI qupath) {
        Button button = new Button();
        button.setTooltip(new Tooltip("Filter annotations by name or ID"));
        button.setAccessibleText("Filter annotations");
        button.setOnAction(e -> showDialog(qupath));

        Image icon = loadIcon();
        if (icon != null) {
            ImageView view = new ImageView(icon);
            view.setFitWidth(ICON_SIZE);
            view.setFitHeight(ICON_SIZE);
            view.setPreserveRatio(true);
            view.setSmooth(true);
            button.setGraphic(view);
        } else {
            // Fallback so the button is never blank if filter.png is missing
            button.setText("Filter annotations");
        }

        var items = qupath.getToolBar().getItems();
        int index = Math.min(TOOLBAR_INDEX, items.size());
        items.add(index, button);
        items.add(index + 1, new Separator(Orientation.VERTICAL));
    }

    private static Image loadIcon() {
        try (InputStream stream = AnnotationFilterExtension.class.getResourceAsStream("filter.png")) {
            if (stream == null)
                return null;
            Image image = new Image(stream);
            return image.isError() ? null : image;
        } catch (IOException e) {
            return null;
        }
    }

    private void showDialog(QuPathGUI qupath) {
        TextField[] andFields = createFields(lastAndTerms);
        TextField[] orFields = createFields(lastOrTerms);
        TextField idField = new TextField(lastId);
        idField.setPromptText("Full or partial object ID");

        Label andTitle = new Label("AND");
        andTitle.setStyle("-fx-font-weight: bold;");
        andTitle.setTooltip(new Tooltip("The name must contain all of these"));
        Label orTitle = new Label("OR");
        orTitle.setStyle("-fx-font-weight: bold;");
        orTitle.setTooltip(new Tooltip("The name must contain at least one of these"));

        GridPane grid = new GridPane();
        grid.setHgap(10);
        grid.setVgap(10);
        grid.setPadding(new Insets(10));
        ColumnConstraints leftColumn = new ColumnConstraints();
        leftColumn.setPercentWidth(50);
        ColumnConstraints rightColumn = new ColumnConstraints();
        rightColumn.setPercentWidth(50);
        grid.getColumnConstraints().addAll(leftColumn, rightColumn);

        grid.add(new Label("Name contains:"), 0, 0, 2, 1);
        grid.add(andTitle, 0, 1);
        grid.add(orTitle, 1, 1);
        GridPane.setHalignment(andTitle, HPos.CENTER);
        GridPane.setHalignment(orTitle, HPos.CENTER);
        // Add one whole column at a time so Tab moves down AND, then down OR
        for (int i = 0; i < FIELDS_PER_GROUP; i++)
            grid.add(andFields[i], 0, i + 2);
        for (int i = 0; i < FIELDS_PER_GROUP; i++)
            grid.add(orFields[i], 1, i + 2);

        int nextRow = FIELDS_PER_GROUP + 2;
        grid.add(new Separator(), 0, nextRow, 2, 1);
        grid.add(new Label("ID:"), 0, nextRow + 1, 2, 1);
        grid.add(idField, 0, nextRow + 2, 2, 1);

        ButtonType applyType = new ButtonType("Apply", ButtonBar.ButtonData.OK_DONE);
        ButtonType showAllType = new ButtonType("Show all", ButtonBar.ButtonData.LEFT);

        Dialog<ButtonType> dialog = new Dialog<>();
        dialog.initOwner(qupath.getStage());
        dialog.setTitle("Filter annotations");
        dialog.setHeaderText("Annotations that don't match are hidden.\nEmpty fields are ignored.");
        dialog.getDialogPane().setContent(grid);
        dialog.getDialogPane().getButtonTypes().addAll(applyType, showAllType, ButtonType.CANCEL);
        Platform.runLater(andFields[0]::requestFocus);

        Optional<ButtonType> result = dialog.showAndWait();
        if (result.isEmpty() || result.get() == ButtonType.CANCEL)
            return;

        if (result.get() == showAllType) {
            lastAndTerms = emptyTerms();
            lastOrTerms = emptyTerms();
            lastId = "";
        } else {
            lastAndTerms = readFields(andFields);
            lastOrTerms = readFields(orFields);
            lastId = clean(idField.getText());
        }
        applyFilter(qupath, lastAndTerms, lastOrTerms, lastId);
    }

    private static String[] emptyTerms() {
        String[] terms = new String[FIELDS_PER_GROUP];
        Arrays.fill(terms, "");
        return terms;
    }

    private static TextField[] createFields(String[] values) {
        TextField[] fields = new TextField[FIELDS_PER_GROUP];
        for (int i = 0; i < FIELDS_PER_GROUP; i++) {
            fields[i] = new TextField(values[i]);
            fields[i].setPrefColumnCount(16);
        }
        return fields;
    }

    private static String[] readFields(TextField[] fields) {
        String[] values = new String[fields.length];
        for (int i = 0; i < fields.length; i++)
            values[i] = clean(fields[i].getText());
        return values;
    }

    private static String clean(String text) {
        return text == null ? "" : text.strip();
    }

    /** Drops empty entries and lower-cases the rest. */
    private static List<String> toSearchTerms(String[] values) {
        List<String> terms = new ArrayList<>();
        for (String value : values) {
            if (!value.isEmpty())
                terms.add(value.toLowerCase(Locale.ROOT));
        }
        return List.copyOf(terms);
    }

    private static void applyFilter(QuPathGUI qupath, String[] andValues, String[] orValues, String id) {
        List<String> andTerms = toSearchTerms(andValues);
        List<String> orTerms = toSearchTerms(orValues);
        String idLower = id.toLowerCase(Locale.ROOT);

        OverlayOptions options = qupath.getOverlayOptions();
        if (andTerms.isEmpty() && orTerms.isEmpty() && idLower.isEmpty())
            options.resetShowObjectPredicate();
        else
            options.setShowObjectPredicate(p -> matches(p, andTerms, orTerms, idLower));

        for (QuPathViewer viewer : qupath.getAllViewers())
            viewer.repaint();
    }

    /**
     * Returns true if the object should be shown.
     * Only annotations are filtered; detections, cells and TMA cores are always shown.
     */
    private static boolean matches(PathObject pathObject, List<String> andTerms, List<String> orTerms, String idLower) {
        if (!pathObject.isAnnotation())
            return true;

        if (!andTerms.isEmpty() || !orTerms.isEmpty()) {
            String name = pathObject.getName();
            if (name == null)
                return false;
            String nameLower = name.toLowerCase(Locale.ROOT);

            // AND group: every term must be present
            for (String term : andTerms) {
                if (!nameLower.contains(term))
                    return false;
            }

            // OR group: at least one term must be present
            if (!orTerms.isEmpty()) {
                boolean anyMatch = false;
                for (String term : orTerms) {
                    if (nameLower.contains(term)) {
                        anyMatch = true;
                        break;
                    }
                }
                if (!anyMatch)
                    return false;
            }
        }

        if (!idLower.isEmpty()) {
            String objectId = pathObject.getID().toString().toLowerCase(Locale.ROOT);
            if (!objectId.contains(idLower))
                return false;
        }
        return true;
    }
}
```

## How the filter works now

- **AND column:** the annotation's name must contain every term entered there.
- **OR column:** the name must contain at least one of the terms entered there.
- **Both columns used:** I made the two groups combine, so an annotation must pass both to stay visible. You didn't specify this; if you'd rather an annotation show when it passes either group, that is a small change in `matches`.
- **ID:** it still applies on top of the name terms when filled in.
- **Empty fields:** they are ignored, and an entirely empty column places no restriction. If all seven fields are empty, or you press "Show all", everything reappears.
- **Matching:** it is still case-insensitive "contains" on the annotation's name, so unnamed annotations are hidden whenever any name term is entered.

# Prompt 4
> [!NOTE]
> update the 6 "NAME" text fields so they are hybrid drop-down menus that also allow manual text entry  
> the menu items for these fields will be read from a text file named "filter_annotations.txt" in qupath's settings folder (e.g. ~/QuPath/v0.7); if this file does not exist, the menus should be empty  
> also, the contents of all 6 fields should be saved as qupath settings so they are automatically restored when qupath is restarted

The six name fields are now editable drop-downs filled from `filter_annotations.txt`, and their contents are saved as QuPath preferences and restored after a restart. I still haven't compiled or run this.

Here is the full updated `AnnotationFilterExtension.java`; the Gradle files, the service file and `filter.png` are unchanged.

```java
package qupath.ext.annotationfilter;

import java.io.IOException;
import java.io.InputStream;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.LinkedHashSet;
import java.util.List;
import java.util.Locale;
import java.util.Optional;
import java.util.Set;

import javafx.application.Platform;
import javafx.beans.property.StringProperty;
import javafx.collections.FXCollections;
import javafx.geometry.HPos;
import javafx.geometry.Insets;
import javafx.geometry.Orientation;
import javafx.scene.control.Button;
import javafx.scene.control.ButtonBar;
import javafx.scene.control.ButtonType;
import javafx.scene.control.ComboBox;
import javafx.scene.control.Dialog;
import javafx.scene.control.Label;
import javafx.scene.control.Separator;
import javafx.scene.control.TextField;
import javafx.scene.control.Tooltip;
import javafx.scene.image.Image;
import javafx.scene.image.ImageView;
import javafx.scene.layout.ColumnConstraints;
import javafx.scene.layout.GridPane;
import qupath.lib.common.Version;
import qupath.lib.gui.QuPathGUI;
import qupath.lib.gui.UserDirectoryManager;
import qupath.lib.gui.extensions.QuPathExtension;
import qupath.lib.gui.prefs.PathPrefs;
import qupath.lib.gui.viewer.OverlayOptions;
import qupath.lib.gui.viewer.QuPathViewer;
import qupath.lib.objects.PathObject;

/**
 * Adds a toolbar button that hides all annotations not matching the name terms and/or ID.
 */
public class AnnotationFilterExtension implements QuPathExtension {

    private static final int ICON_SIZE = 16;
    // Position in the toolbar: 0 = very first item
    private static final int TOOLBAR_INDEX = 0;
    private static final int FIELDS_PER_GROUP = 3;
    // Read from QuPath's user directory; one menu item per line
    private static final String MENU_ITEMS_FILE = "filter_annotations.txt";

    private boolean isInstalled = false;

    // Contents of the six name fields, stored in QuPath's preferences
    private final StringProperty[] andPrefs = createPrefs("annotationFilter.and");
    private final StringProperty[] orPrefs = createPrefs("annotationFilter.or");

    // The ID is only remembered until QuPath is closed
    private String lastId = "";

    @Override
    public void installExtension(QuPathGUI qupath) {
        if (isInstalled)
            return;
        isInstalled = true;
        if (Platform.isFxApplicationThread())
            addToolbarButton(qupath);
        else
            Platform.runLater(() -> addToolbarButton(qupath));
    }

    @Override
    public String getName() {
        return "Annotation filter";
    }

    @Override
    public String getDescription() {
        return "Hide annotations that don't match the given name terms or ID";
    }

    @Override
    public Version getQuPathVersion() {
        return Version.parse("v0.7.0");
    }

    private void addToolbarButton(QuPathGUI qupath) {
        Button button = new Button();
        button.setTooltip(new Tooltip("Filter annotations by name or ID"));
        button.setAccessibleText("Filter annotations");
        button.setOnAction(e -> showDialog(qupath));

        Image icon = loadIcon();
        if (icon != null) {
            ImageView view = new ImageView(icon);
            view.setFitWidth(ICON_SIZE);
            view.setFitHeight(ICON_SIZE);
            view.setPreserveRatio(true);
            view.setSmooth(true);
            button.setGraphic(view);
        } else {
            // Fallback so the button is never blank if filter.png is missing
            button.setText("Filter annotations");
        }

        var items = qupath.getToolBar().getItems();
        int index = Math.min(TOOLBAR_INDEX, items.size());
        items.add(index, button);
        items.add(index + 1, new Separator(Orientation.VERTICAL));
    }

    private static Image loadIcon() {
        try (InputStream stream = AnnotationFilterExtension.class.getResourceAsStream("filter.png")) {
            if (stream == null)
                return null;
            Image image = new Image(stream);
            return image.isError() ? null : image;
        } catch (IOException e) {
            return null;
        }
    }

    private void showDialog(QuPathGUI qupath) {
        // Re-read the file each time, so edits are picked up without restarting QuPath
        List<String> menuItems = loadMenuItems();
        List<ComboBox<String>> andCombos = createCombos(andPrefs, menuItems);
        List<ComboBox<String>> orCombos = createCombos(orPrefs, menuItems);
        TextField idField = new TextField(lastId);
        idField.setPromptText("Full or partial object ID");

        Label andTitle = new Label("AND");
        andTitle.setStyle("-fx-font-weight: bold;");
        andTitle.setTooltip(new Tooltip("The name must contain all of these"));
        Label orTitle = new Label("OR");
        orTitle.setStyle("-fx-font-weight: bold;");
        orTitle.setTooltip(new Tooltip("The name must contain at least one of these"));

        GridPane grid = new GridPane();
        grid.setHgap(10);
        grid.setVgap(10);
        grid.setPadding(new Insets(10));
        ColumnConstraints leftColumn = new ColumnConstraints();
        leftColumn.setPercentWidth(50);
        ColumnConstraints rightColumn = new ColumnConstraints();
        rightColumn.setPercentWidth(50);
        grid.getColumnConstraints().addAll(leftColumn, rightColumn);

        grid.add(new Label("Name contains:"), 0, 0, 2, 1);
        grid.add(andTitle, 0, 1);
        grid.add(orTitle, 1, 1);
        GridPane.setHalignment(andTitle, HPos.CENTER);
        GridPane.setHalignment(orTitle, HPos.CENTER);
        // Add one whole column at a time so Tab moves down AND, then down OR
        for (int i = 0; i < FIELDS_PER_GROUP; i++)
            grid.add(andCombos.get(i), 0, i + 2);
        for (int i = 0; i < FIELDS_PER_GROUP; i++)
            grid.add(orCombos.get(i), 1, i + 2);

        int nextRow = FIELDS_PER_GROUP + 2;
        grid.add(new Separator(), 0, nextRow, 2, 1);
        grid.add(new Label("ID:"), 0, nextRow + 1, 2, 1);
        grid.add(idField, 0, nextRow + 2, 2, 1);

        ButtonType applyType = new ButtonType("Apply", ButtonBar.ButtonData.OK_DONE);
        ButtonType showAllType = new ButtonType("Show all", ButtonBar.ButtonData.LEFT);

        Dialog<ButtonType> dialog = new Dialog<>();
        dialog.initOwner(qupath.getStage());
        dialog.setTitle("Filter annotations");
        dialog.setHeaderText("Annotations that don't match are hidden.\nEmpty fields are ignored.");
        dialog.getDialogPane().setContent(grid);
        dialog.getDialogPane().getButtonTypes().addAll(applyType, showAllType, ButtonType.CANCEL);
        Platform.runLater(() -> andCombos.get(0).requestFocus());

        Optional<ButtonType> result = dialog.showAndWait();
        if (result.isEmpty() || result.get() == ButtonType.CANCEL)
            return;

        if (result.get() == showAllType) {
            clearPrefs(andPrefs);
            clearPrefs(orPrefs);
            lastId = "";
        } else {
            saveCombos(andCombos, andPrefs);
            saveCombos(orCombos, orPrefs);
            lastId = clean(idField.getText());
        }
        applyFilter(qupath, readPrefs(andPrefs), readPrefs(orPrefs), lastId);
    }

    /**
     * Reads the drop-down items from filter_annotations.txt in QuPath's user directory.
     * Returns an empty list if the file is missing or can't be read.
     */
    private static List<String> loadMenuItems() {
        Path userPath = UserDirectoryManager.getInstance().getUserPath();
        if (userPath == null)
            return List.of();
        Path file = userPath.resolve(MENU_ITEMS_FILE);
        if (!Files.isRegularFile(file))
            return List.of();
        try {
            Set<String> items = new LinkedHashSet<>();
            for (String line : Files.readAllLines(file, StandardCharsets.UTF_8)) {
                // Drop the byte-order mark some Windows editors put at the start of a file
                if (line.startsWith("\uFEFF"))
                    line = line.substring(1);
                String item = line.strip();
                if (!item.isEmpty())
                    items.add(item);
            }
            return List.copyOf(items);
        } catch (IOException e) {
            return List.of();
        }
    }

    private static StringProperty[] createPrefs(String prefix) {
        StringProperty[] prefs = new StringProperty[FIELDS_PER_GROUP];
        for (int i = 0; i < FIELDS_PER_GROUP; i++)
            prefs[i] = PathPrefs.createPersistentPreference(prefix + (i + 1), "");
        return prefs;
    }

    private static List<ComboBox<String>> createCombos(StringProperty[] prefs, List<String> menuItems) {
        List<ComboBox<String>> combos = new ArrayList<>();
        for (StringProperty pref : prefs) {
            ComboBox<String> combo = new ComboBox<>(FXCollections.observableArrayList(menuItems));
            combo.setEditable(true);
            combo.setPrefWidth(200);
            combo.setMaxWidth(Double.MAX_VALUE);
            combo.setValue(clean(pref.get()));
            combos.add(combo);
        }
        return combos;
    }

    private static void saveCombos(List<ComboBox<String>> combos, StringProperty[] prefs) {
        // Read the editor text: typed text isn't committed to getValue() until Enter or focus loss
        for (int i = 0; i < prefs.length; i++)
            prefs[i].set(clean(combos.get(i).getEditor().getText()));
    }

    private static void clearPrefs(StringProperty[] prefs) {
        for (StringProperty pref : prefs)
            pref.set("");
    }

    private static String[] readPrefs(StringProperty[] prefs) {
        String[] values = new String[prefs.length];
        for (int i = 0; i < prefs.length; i++)
            values[i] = clean(prefs[i].get());
        return values;
    }

    private static String clean(String text) {
        return text == null ? "" : text.strip();
    }

    /** Drops empty entries and lower-cases the rest. */
    private static List<String> toSearchTerms(String[] values) {
        List<String> terms = new ArrayList<>();
        for (String value : values) {
            if (!value.isEmpty())
                terms.add(value.toLowerCase(Locale.ROOT));
        }
        return List.copyOf(terms);
    }

    private static void applyFilter(QuPathGUI qupath, String[] andValues, String[] orValues, String id) {
        List<String> andTerms = toSearchTerms(andValues);
        List<String> orTerms = toSearchTerms(orValues);
        String idLower = id.toLowerCase(Locale.ROOT);

        OverlayOptions options = qupath.getOverlayOptions();
        if (andTerms.isEmpty() && orTerms.isEmpty() && idLower.isEmpty())
            options.resetShowObjectPredicate();
        else
            options.setShowObjectPredicate(p -> matches(p, andTerms, orTerms, idLower));

        for (QuPathViewer viewer : qupath.getAllViewers())
            viewer.repaint();
    }

    /**
     * Returns true if the object should be shown.
     * Only annotations are filtered; detections, cells and TMA cores are always shown.
     */
    private static boolean matches(PathObject pathObject, List<String> andTerms, List<String> orTerms, String idLower) {
        if (!pathObject.isAnnotation())
            return true;

        if (!andTerms.isEmpty() || !orTerms.isEmpty()) {
            String name = pathObject.getName();
            if (name == null)
                return false;
            String nameLower = name.toLowerCase(Locale.ROOT);

            // AND group: every term must be present
            for (String term : andTerms) {
                if (!nameLower.contains(term))
                    return false;
            }

            // OR group: at least one term must be present
            if (!orTerms.isEmpty()) {
                boolean anyMatch = false;
                for (String term : orTerms) {
                    if (nameLower.contains(term)) {
                        anyMatch = true;
                        break;
                    }
                }
                if (!anyMatch)
                    return false;
            }
        }

        if (!idLower.isEmpty()) {
            String objectId = pathObject.getID().toString().toLowerCase(Locale.ROOT);
            if (!objectId.contains(idLower))
                return false;
        }
        return true;
    }
}
```

## The menu file

- **Format:** I assumed one menu item per line, since you didn't specify. Blank lines and duplicates are skipped, and the file should be saved as UTF-8.
- **Location:** the folder comes from `UserDirectoryManager.getInstance().getUserPath()`, 


the 0.7.0 call for QuPath's user path


[Path getUserPath() Get the user path where additional files may be stored.  ](https://qupath.github.io/javadoc/docs/qupath/lib/gui/UserDirectoryManager.html)


. I expect that to be `~/QuPath/v0.7` by default, or the custom user directory if one is set in Preferences.
- **Missing file:** the drop-downs are empty, and you can still type in them.
- **Reloading:** the file is re-read each time the dialog opens, so edits show up without restarting QuPath.

## Saved fields

- **Storage:** the six values go through `PathPrefs.createPersistentPreference`, whose 


0.7.0 javadoc promises a round trip through the user preferences


[Class PathPrefs: **createPersistentPreference public static StringProperty createPersistentPreference(String name, String defaultValue)** Create a per...](https://qupath.github.io/javadoc/docs/qupath/lib/gui/prefs/PathPrefs.html)


. The keys are `annotationFilter.and1`–`and3` and `annotationFilter.or1`–`or3`.
- **When they are saved:** pressing Apply saves them; Cancel leaves the saved values untouched.
- **"Show all":** it still clears the fields, so it clears the saved values too. Say if you'd rather it only remove the filter and keep the fields.
- **After a restart:** the fields are refilled, but the filter is not applied until you press Apply. I chose this so annotations aren't hidden at startup with no visible reason; applying it automatically would be a small addition.
- **ID field:** it is not saved across restarts, since you asked for the six name fields only.

# Prompt 5
> [!NOTE]
> "Show all" should only remove the filter and not clear the fields  
> add a separate button next to it labeled "Clear all" which will clear all fields

"Show all" now only removes the filter, and a new "Clear all" button next to it empties every field. As before, I haven't compiled or run this.

Only `showDialog` changes, plus one import and one small helper; everything else in `AnnotationFilterExtension.java` stays as it was.

## Add this import

```java
import javafx.event.ActionEvent;
```

## Replace `showDialog` with this version

```java
private void showDialog(QuPathGUI qupath) {
    // Re-read the file each time, so edits are picked up without restarting QuPath
    List<String> menuItems = loadMenuItems();
    List<ComboBox<String>> andCombos = createCombos(andPrefs, menuItems);
    List<ComboBox<String>> orCombos = createCombos(orPrefs, menuItems);
    TextField idField = new TextField(lastId);
    idField.setPromptText("Full or partial object ID");

    Label andTitle = new Label("AND");
    andTitle.setStyle("-fx-font-weight: bold;");
    andTitle.setTooltip(new Tooltip("The name must contain all of these"));
    Label orTitle = new Label("OR");
    orTitle.setStyle("-fx-font-weight: bold;");
    orTitle.setTooltip(new Tooltip("The name must contain at least one of these"));

    GridPane grid = new GridPane();
    grid.setHgap(10);
    grid.setVgap(10);
    grid.setPadding(new Insets(10));
    ColumnConstraints leftColumn = new ColumnConstraints();
    leftColumn.setPercentWidth(50);
    ColumnConstraints rightColumn = new ColumnConstraints();
    rightColumn.setPercentWidth(50);
    grid.getColumnConstraints().addAll(leftColumn, rightColumn);

    grid.add(new Label("Name contains:"), 0, 0, 2, 1);
    grid.add(andTitle, 0, 1);
    grid.add(orTitle, 1, 1);
    GridPane.setHalignment(andTitle, HPos.CENTER);
    GridPane.setHalignment(orTitle, HPos.CENTER);
    // Add one whole column at a time so Tab moves down AND, then down OR
    for (int i = 0; i < FIELDS_PER_GROUP; i++)
        grid.add(andCombos.get(i), 0, i + 2);
    for (int i = 0; i < FIELDS_PER_GROUP; i++)
        grid.add(orCombos.get(i), 1, i + 2);

    int nextRow = FIELDS_PER_GROUP + 2;
    grid.add(new Separator(), 0, nextRow, 2, 1);
    grid.add(new Label("ID:"), 0, nextRow + 1, 2, 1);
    grid.add(idField, 0, nextRow + 2, 2, 1);

    ButtonType applyType = new ButtonType("Apply", ButtonBar.ButtonData.OK_DONE);
    ButtonType showAllType = new ButtonType("Show all", ButtonBar.ButtonData.LEFT);
    ButtonType clearAllType = new ButtonType("Clear all", ButtonBar.ButtonData.LEFT);

    Dialog<ButtonType> dialog = new Dialog<>();
    dialog.initOwner(qupath.getStage());
    dialog.setTitle("Filter annotations");
    dialog.setHeaderText("Annotations that don't match are hidden.\nEmpty fields are ignored.");
    dialog.getDialogPane().setContent(grid);
    dialog.getDialogPane().getButtonTypes().addAll(applyType, showAllType, clearAllType, ButtonType.CANCEL);

    // "Clear all" empties the fields but keeps the dialog open
    dialog.getDialogPane().lookupButton(clearAllType).addEventFilter(ActionEvent.ACTION, event -> {
        clearCombos(andCombos);
        clearCombos(orCombos);
        idField.clear();
        event.consume();
    });

    Platform.runLater(() -> andCombos.get(0).requestFocus());

    Optional<ButtonType> result = dialog.showAndWait();
    if (result.isEmpty() || result.get() == ButtonType.CANCEL)
        return;

    // "Apply" and "Show all" both keep whatever is currently in the fields
    saveCombos(andCombos, andPrefs);
    saveCombos(orCombos, orPrefs);
    lastId = clean(idField.getText());

    if (result.get() == showAllType) {
        // Remove the filter without touching the fields
        applyFilter(qupath, new String[0], new String[0], "");
    } else {
        applyFilter(qupath, readPrefs(andPrefs), readPrefs(orPrefs), lastId);
    }
}
```

## Add this helper and delete `clearPrefs`

`clearPrefs` is no longer used, so it can be removed.

```java
private static void clearCombos(List<ComboBox<String>> combos) {
    for (ComboBox<String> combo : combos) {
        combo.setValue("");
        // Also clear typed text that hasn't been committed to the value yet
        combo.getEditor().setText("");
    }
}
```

## How the buttons behave now

- **Show all:** removes the filter and closes the dialog. Whatever is in the fields at that moment is saved, so the dialog reopens the same way and one click on Apply restores the filter.
- **Clear all:** empties all seven fields, including ID, and leaves the dialog open so you can type new values. It does not change what is shown in the viewer.
- **Clear all, then Cancel:** the previously saved values come back next time, because Cancel discards all changes. To make the clearing stick, press Apply or Show all afterwards.
- **Clear all, then Apply:** this shows everything, since an empty filter hides nothing.
- **Position:** both buttons use the left-hand slot of the button bar, so they should sit side by side, apart from Apply and Cancel.

