# Prompt 1
> [!NOTE]
> write a groovy script to set the class of the currently selected annotation in qupath

```groovy
// Set the class of the currently selected annotation(s) in QuPath

def className = "Tumor"   // change to the class you want

def selected = getSelectedObjects().findAll { it.isAnnotation() }
if (selected.isEmpty()) {
    println "No annotation selected!"
    return
}

def pathClass = getPathClass(className)
selected.each { it.setPathClass(pathClass) }

fireHierarchyUpdate()
println "Set class of ${selected.size()} annotation(s) to '${className}'"
```

Run it from **Automate â†’ Script editor** with an annotation selected.

- **New classes:** `getPathClass("Name")` creates the class if it doesn't already exist. To give a new class a specific color, use `getPathClass("Name", getColorRGB(255, 0, 0))`.
- **Removing a class:** use `it.setPathClass(null)` instead.
- **Multiple selections:** the script handles them and ignores any selected objects that aren't annotations (e.g. detections).
- **Single selection only:** if you only want the main selected object, replace the selection logic with `def annotation = getSelectedObject()` and call `annotation.setPathClass(pathClass)` on it.

# Prompt 2
> [!NOTE]
> update this script to set class only for annotations whose old class was "ROI"

```groovy
// Set the class of the currently selected annotation(s) in QuPath,
// but only for those whose current class is "ROI"

def oldClassName = "ROI"
def newClassName = "Tumor"   // change to the class you want

def oldClass = getPathClass(oldClassName)
def newClass = getPathClass(newClassName)

def toUpdate = getSelectedObjects().findAll {
    it.isAnnotation() && it.getPathClass() == oldClass
}

if (toUpdate.isEmpty()) {
    println "No selected annotations with class '${oldClassName}'"
    return
}

toUpdate.each { it.setPathClass(newClass) }

fireHierarchyUpdate()
println "Changed ${toUpdate.size()} annotation(s) from '${oldClassName}' to '${newClassName}'"
```

The only real change is the filter: an annotation is updated only if it is selected and its current class is exactly "ROI". Unclassified annotations and derived classes such as "ROI: Positive" are left alone.

To apply this to all "ROI" annotations in the image rather than just the selected ones, replace `getSelectedObjects()` with `getAnnotationObjects()`.

# Prompt 3
> [!NOTE]
> add code to change the name of the annotation too

```groovy
// Set the class and name of the currently selected annotation(s) in QuPath,
// but only for those whose current class is "ROI"

def oldClassName = "ROI"
def newClassName = "Tumor"        // change to the class you want
def newName      = "Tumor region" // change to the name you want

def oldClass = getPathClass(oldClassName)
def newClass = getPathClass(newClassName)

def toUpdate = getSelectedObjects().findAll {
    it.isAnnotation() && it.getPathClass() == oldClass
}

if (toUpdate.isEmpty()) {
    println "No selected annotations with class '${oldClassName}'"
    return
}

toUpdate.each {
    it.setPathClass(newClass)
    it.setName(newName)
}

fireHierarchyUpdate()
println "Changed ${toUpdate.size()} annotation(s) from '${oldClassName}' to '${newClassName}' and renamed to '${newName}'"
```

The new line is `it.setName(newName)`, which gives every updated annotation the same name. I picked "Tumor region" as a placeholder, so change `newName` to whatever you need.

If you'd rather have unique, numbered names (e.g. "Tumor region 1", "Tumor region 2"), swap the loop for:

```groovy
toUpdate.eachWithIndex { annotation, i ->
    annotation.setPathClass(newClass)
    annotation.setName("${newName} ${i + 1}")
}
```

To clear a name instead, use `it.setName(null)`.

# Prompt 4
> [!NOTE]
> construct the new name by replacing "ROI" in the old name with "Checked"

```groovy
// Set the class of the currently selected annotation(s) in QuPath,
// but only for those whose current class is "ROI".
// The name is updated by replacing "ROI" with "Checked".

def oldClassName = "ROI"
def newClassName = "Tumor"   // change to the class you want

def oldClass = getPathClass(oldClassName)
def newClass = getPathClass(newClassName)

def toUpdate = getSelectedObjects().findAll {
    it.isAnnotation() && it.getPathClass() == oldClass
}

if (toUpdate.isEmpty()) {
    println "No selected annotations with class '${oldClassName}'"
    return
}

toUpdate.each {
    it.setPathClass(newClass)
    def oldName = it.getName()
    if (oldName != null)
        it.setName(oldName.replace("ROI", "Checked"))
}

fireHierarchyUpdate()
println "Updated ${toUpdate.size()} annotation(s) from '${oldClassName}' to '${newClassName}'"
```

Each annotation's name is now built from its old name, so "ROI 1" becomes "Checked 1".

- **Unnamed annotations:** these have a `null` name, so the script skips renaming them (the class is still changed).
- **Names without "ROI":** these are left unchanged.
- **Case and multiple matches:** `replace` is case-sensitive and replaces every occurrence of "ROI" in the name. For a case-insensitive match, use `oldName.replaceAll("(?i)ROI", "Checked")` instead.

