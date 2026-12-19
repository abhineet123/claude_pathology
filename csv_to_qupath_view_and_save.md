# Prompt 1
> [!NOTE]
> how to create a bash script that will start qupath, open a specific project and image and zoom to a certain location in the image

QuPath's command line can open a project (`-p`) and an image (`-i`), but it has no option for setting the viewer position or zoom. The workaround is a small Groovy startup script that QuPath runs on launch, with the bash script passing parameters to it through environment variables.

This relies on the startup script preference, which I believe was added in QuPath v0.5. I haven't tested this against your installation, so check the preference name in your version.

## 1. Groovy script (save as e.g. `~/qupath_goto.groovy`)

```groovy
import javafx.application.Platform
import java.awt.image.BufferedImage
import qupath.lib.gui.QuPathGUI
import qupath.lib.projects.ProjectIO

def projectPath = System.getenv("QP_PROJECT")
if (!projectPath) return   // do nothing on a normal QuPath launch

def imageName  = System.getenv("QP_IMAGE")
double x       = (System.getenv("QP_X") ?: "0") as double
double y       = (System.getenv("QP_Y") ?: "0") as double
double ds      = (System.getenv("QP_DOWNSAMPLE") ?: "1") as double

Platform.runLater {
    def qupath = QuPathGUI.getInstance()

    // Open the project
    def project = ProjectIO.loadProject(new File(projectPath), BufferedImage.class)
    qupath.setProject(project)

    // Find and open the image by its name in the project
    def entry = project.getImageList().find { it.getImageName() == imageName }
    if (entry == null) {
        println "Image not found in project: ${imageName}"
        return
    }
    qupath.openImageEntry(entry)

    // Set zoom and position once the image has loaded
    Platform.runLater {
        def viewer = qupath.getViewer()
        viewer.setDownsampleFactor(ds)
        viewer.setCenterPixelLocation(x, y)
    }
}
```

## 2. Register it in QuPath (one time)

In QuPath, go to **Edit â†’ Preferences â†’ General â†’ Startup script path** and select `qupath_goto.groovy`. Because the script exits when `QP_PROJECT` isn't set, it won't affect normal launches.

## 3. Bash script (`open_qupath.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail

# Adjust to your installation:
#   Linux: /opt/QuPath/bin/QuPath
#   macOS: /Applications/QuPath-0.5.1-arm64.app/Contents/MacOS/QuPath-0.5.1-arm64
QUPATH="/opt/QuPath/bin/QuPath"

export QP_PROJECT="${1:-/path/to/project/project.qpproj}"
export QP_IMAGE="${2:-my_slide.svs}"
export QP_X="${3:-25000}"          # center x, in full-resolution pixels
export QP_Y="${4:-18000}"          # center y, in full-resolution pixels
export QP_DOWNSAMPLE="${5:-2}"     # 1 = full resolution, higher = zoomed out

"$QUPATH" &
```

Make it executable and run it:

```bash
chmod +x open_qupath.sh
./open_qupath.sh /data/myproj/project.qpproj slide_01.svs 30500 12200 1.5
```

## Notes

- **Coordinates:** x and y are in full-resolution pixels. If yours are in Âµm, divide them by the pixel size (`viewer.getServer().getPixelCalibration().getAveragedPixelSizeMicrons()`) inside the Groovy script.
- **Image name:** this must match the name shown in QuPath's project pane, which may differ from the file name.
- **Older versions (before v0.5):** there is no startup script option, so you would launch with `QuPath -p project.qpproj` and run the Groovy script by hand from **Automate â†’ Script editor**.
- **`QuPath script` won't work:** that subcommand runs headless, with no viewer to zoom.

# Prompt 2
> [!NOTE]
> modify the groovy script so it can read the project location, image name, and zoom location from the attached csv. The respective column headers are project, image and cx, cy   
> 

The script below reads `project`, `image`, `cx` and `cy` from the CSV, with two things your file made necessary:

- **Row selection:** the CSV has one row per cell, so the script takes a row number (`QP_ROW`) to choose which one to open.
- **Project path:** the `project` column holds a name (`phase_1`), not a path, so the script looks for `<project root>/phase_1/project.qpproj`.

As before, I haven't tested this against your QuPath installation.

## Groovy script (replaces `qupath_goto.groovy`)

```groovy
import javafx.application.Platform
import java.awt.image.BufferedImage
import qupath.lib.gui.QuPathGUI
import qupath.lib.projects.ProjectIO

def csvPath = System.getenv("QP_CSV")
if (!csvPath) return   // do nothing on a normal QuPath launch

int rowIndex    = (System.getenv("QP_ROW") ?: "1") as int          // 1 = first data row
double ds       = (System.getenv("QP_DOWNSAMPLE") ?: "1") as double
def projectRoot = System.getenv("QP_PROJECT_ROOT")

// ---- Read the requested row from the CSV ----
def csvFile = new File(csvPath)
def lines   = csvFile.readLines().findAll { it.trim() }
def header  = lines[0].replace('\uFEFF', '').split(',', -1)*.trim()

if (rowIndex < 1 || rowIndex >= lines.size()) {
    println "QP_ROW=${rowIndex} is out of range (CSV has ${lines.size() - 1} data rows)"
    return
}
def values = lines[rowIndex].split(',', -1)*.trim()

def col = { String name ->
    int i = header.indexOf(name)
    if (i < 0)
        throw new IllegalArgumentException("Column '${name}' not found in ${csvPath}")
    return values[i]
}

def projectName = col("project")
def imageName   = col("image")
double x        = col("cx") as double
double y        = col("cy") as double

// ---- Resolve the project file ----
// Accepts a full path to a .qpproj, a project folder, or a folder name under the project root
def projectFile = new File(projectName)
if (!projectFile.isAbsolute())
    projectFile = new File(projectRoot ?: csvFile.absoluteFile.parent, projectName)
if (projectFile.isDirectory())
    projectFile = new File(projectFile, "project.qpproj")
if (!projectFile.exists()) {
    println "Project file not found: ${projectFile}"
    return
}

println "Opening ${imageName} in ${projectFile} at (${x}, ${y}), downsample ${ds}"

Platform.runLater {
    def qupath = QuPathGUI.getInstance()

    def project = ProjectIO.loadProject(projectFile, BufferedImage.class)
    qupath.setProject(project)

    // Exact name match first, then a looser match (e.g. "slide.svs - Series 0")
    def images = project.getImageList()
    def entry = images.find { it.getImageName() == imageName } ?:
                images.find { it.getImageName().startsWith(imageName) }
    if (entry == null) {
        println "Image not found in project: ${imageName}"
        return
    }
    qupath.openImageEntry(entry)

    // Set zoom and position once the image has loaded
    Platform.runLater {
        def viewer = qupath.getViewer()
        viewer.setDownsampleFactor(ds)
        viewer.setCenterPixelLocation(x, y)
    }
}
```

## Updated bash script

```bash
#!/usr/bin/env bash
set -euo pipefail

QUPATH="/opt/QuPath/bin/QuPath"   # adjust to your installation

if [ $# -lt 1 ]; then
    echo "Usage: $0 file.csv [row] [downsample] [project_root]" >&2
    exit 1
fi

export QP_CSV="$(realpath "$1")"
export QP_ROW="${2:-1}"                             # 1 = first row after the header
export QP_DOWNSAMPLE="${3:-1}"                      # 1 = full resolution
export QP_PROJECT_ROOT="${4:-/path/to/projects}"    # folder that contains phase_1/

"$QUPATH" &
```

For example, this opens the cell in the 500th data row at full resolution:

```bash
./open_qupath.sh cells.csv 500 1 /data/qupath_projects
```

## Notes

- **Row numbering:** `QP_ROW=1` is the first line after the header, so spreadsheet row N is `QP_ROW = N - 1`.
- **Coordinates:** I assumed `cx` and `cy` are in pixels, because values around 125,000 would be 125 mm if they were Âµm, which is wider than a slide. If they are in Âµm, add these lines before `setCenterPixelLocation`:
  ```groovy
  def cal = viewer.getServer().getPixelCalibration()
  x = x / cal.getPixelWidthMicrons()
  y = y / cal.getPixelHeightMicrons()
  ```
- **Project root:** if you leave `QP_PROJECT_ROOT` unset, the script looks for the `phase_1` folder next to the CSV file.
- **CSV parsing:** the script splits on plain commas, which works for your file. It would break if a field ever contained a quoted comma.

# Prompt 3
> [!NOTE]
> modify the groovy script so it checks if an image is already open before opening the project from csv and, if yes, closes this image without saving changes  
> so the user does not get a prompt asking to save changes to image

The script now closes any open image without saving before it loads the project, so the save prompt never appears. The only change is the block marked `NEW` inside `Platform.runLater`; the bash script stays the same. As before, this is untested against your installation.

```groovy
import javafx.application.Platform
import java.awt.image.BufferedImage
import qupath.lib.gui.QuPathGUI
import qupath.lib.projects.ProjectIO

def csvPath = System.getenv("QP_CSV")
if (!csvPath) return   // do nothing on a normal QuPath launch

int rowIndex    = (System.getenv("QP_ROW") ?: "1") as int          // 1 = first data row
double ds       = (System.getenv("QP_DOWNSAMPLE") ?: "1") as double
def projectRoot = System.getenv("QP_PROJECT_ROOT")

// ---- Read the requested row from the CSV ----
def csvFile = new File(csvPath)
def lines   = csvFile.readLines().findAll { it.trim() }
def header  = lines[0].replace('\uFEFF', '').split(',', -1)*.trim()

if (rowIndex < 1 || rowIndex >= lines.size()) {
    println "QP_ROW=${rowIndex} is out of range (CSV has ${lines.size() - 1} data rows)"
    return
}
def values = lines[rowIndex].split(',', -1)*.trim()

def col = { String name ->
    int i = header.indexOf(name)
    if (i < 0)
        throw new IllegalArgumentException("Column '${name}' not found in ${csvPath}")
    return values[i]
}

def projectName = col("project")
def imageName   = col("image")
double x        = col("cx") as double
double y        = col("cy") as double

// ---- Resolve the project file ----
def projectFile = new File(projectName)
if (!projectFile.isAbsolute())
    projectFile = new File(projectRoot ?: csvFile.absoluteFile.parent, projectName)
if (projectFile.isDirectory())
    projectFile = new File(projectFile, "project.qpproj")
if (!projectFile.exists()) {
    println "Project file not found: ${projectFile}"
    return
}

println "Opening ${imageName} in ${projectFile} at (${x}, ${y}), downsample ${ds}"

Platform.runLater {
    def qupath = QuPathGUI.getInstance()

    // ---- NEW: close any open image(s) WITHOUT saving, to avoid the save prompt ----
    for (viewer in qupath.getAllViewers()) {
        def openImageData = viewer.getImageData()
        if (openImageData != null) {
            println "Closing open image without saving: ${openImageData.getServer().getMetadata().getName()}"
            viewer.setImageData(null)          // bypasses QuPath's "save changes?" check
            try {
                openImageData.getServer().close()
            } catch (Exception e) {
                println "Could not close image server: ${e.getMessage()}"
            }
        }
    }

    // ---- Open the project ----
    def project = ProjectIO.loadProject(projectFile, BufferedImage.class)
    qupath.setProject(project)

    // Exact name match first, then a looser match (e.g. "slide.svs - Series 0")
    def images = project.getImageList()
    def entry = images.find { it.getImageName() == imageName } ?:
                images.find { it.getImageName().startsWith(imageName) }
    if (entry == null) {
        println "Image not found in project: ${imageName}"
        return
    }
    qupath.openImageEntry(entry)

    // Set zoom and position once the image has loaded
    Platform.runLater {
        def viewer = qupath.getViewer()
        viewer.setDownsampleFactor(ds)
        viewer.setCenterPixelLocation(x, y)
    }
}
```

## Notes

- **Unsaved changes are lost:** any unsaved annotations or detections on the open image are discarded silently.
- **QuPath version:** `getAllViewers()` is the v0.5 name. On v0.4, use `qupath.getViewers()` instead.
- **Running QuPath instance:** when QuPath is launched fresh by the bash script, no image is open yet, so the new block only matters if you re-run the script from the script editor in a running session. In that case the `QP_*` environment variables keep the values from when that QuPath instance was launched, so it would re-open the same CSV row.

If you want to step through many rows in one running session, I can change the script to ask for the row number in a dialog instead of reading `QP_ROW`.

# Prompt 4
> [!NOTE]
> modify the groovy script to repeat the process for each row in the csv and save each zoomed in view as a separate jpeg file

The script now loops over every row and writes one JPEG per row, but it reads each view directly from the image file instead of taking a screenshot of the viewer. I chose this because the viewer loads tiles asynchronously, so screenshots can capture half-loaded views, and re-opening the image in the viewer for each of your thousands of rows would be very slow. As before, this is untested against your installation.

This changes three things:

- **No overlays:** the JPEGs show the image pixels only, without cell outlines or annotations.
- **Viewer not used:** images are never opened in the viewer, so no save prompt can occur and the close-without-saving block is gone.
- **Each slide opened once:** rows are grouped by project and image, and `QP_ROW` is no longer used.

## Groovy script (replaces `qupath_goto.groovy`)

```groovy
import java.awt.image.BufferedImage
import javax.imageio.ImageIO
import org.slf4j.LoggerFactory
import qupath.lib.gui.QuPathGUI
import qupath.lib.projects.ProjectIO
import qupath.lib.regions.RegionRequest

def csvPath = System.getenv("QP_CSV")
if (!csvPath) return   // do nothing on a normal QuPath launch

def logger = LoggerFactory.getLogger("csv-export")

double ds       = (System.getenv("QP_DOWNSAMPLE") ?: "1") as double
int viewWidth   = (System.getenv("QP_VIEW_WIDTH") ?: "512") as int    // JPEG width in pixels
int viewHeight  = (System.getenv("QP_VIEW_HEIGHT") ?: "512") as int   // JPEG height in pixels
def projectRoot = System.getenv("QP_PROJECT_ROOT")

def csvFile   = new File(csvPath).absoluteFile
def outputDir = new File(System.getenv("QP_OUTPUT_DIR") ?: new File(csvFile.parentFile, "snapshots").path)

// ---- Read all rows from the CSV ----
def lines  = csvFile.readLines().findAll { it.trim() }
def header = lines[0].replace('\uFEFF', '').split(',', -1)*.trim()

def idx = [:]
for (name in ["project", "image", "cx", "cy"]) {
    int i = header.indexOf(name)
    if (i < 0) {
        logger.error("Column '{}' not found in {}", name, csvFile)
        return
    }
    idx[name] = i
}

def rows = []
for (int r = 1; r < lines.size(); r++) {
    def v = lines[r].split(',', -1)*.trim()
    if (v.size() < header.size()) {
        logger.warn("Skipping row {}: wrong number of columns", r)
        continue
    }
    try {
        rows << [row: r, project: v[idx.project], image: v[idx.image],
                 cx: v[idx.cx] as double, cy: v[idx.cy] as double]
    } catch (Exception e) {
        logger.warn("Skipping row {}: {}", r, e.message)
    }
}

// ---- Helpers ----
def resolveProject = { String name ->
    def f = new File(name)
    if (!f.isAbsolute())
        f = new File(projectRoot ?: csvFile.parent, name)
    if (f.isDirectory())
        f = new File(f, "project.qpproj")
    return f
}

def toRGB = { BufferedImage img ->      // JPEG cannot store an alpha channel
    if (img.getType() == BufferedImage.TYPE_INT_RGB)
        return img
    def rgb = new BufferedImage(img.getWidth(), img.getHeight(), BufferedImage.TYPE_INT_RGB)
    def g = rgb.createGraphics()
    g.drawImage(img, 0, 0, null)
    g.dispose()
    return rgb
}

// ---- Export one JPEG per row ----
def exportAll = {
    outputDir.mkdirs()
    int saved = 0, skipped = 0
    int regionW = (int) Math.round(viewWidth * ds)
    int regionH = (int) Math.round(viewHeight * ds)

    rows.groupBy { it.project }.each { projectName, projectRows ->
        def projectFile = resolveProject(projectName)
        if (!projectFile.exists()) {
            logger.error("Project file not found: {} ({} rows skipped)", projectFile, projectRows.size())
            skipped += projectRows.size()
            return
        }
        def project = ProjectIO.loadProject(projectFile, BufferedImage.class)
        def images  = project.getImageList()

        projectRows.groupBy { it.image }.each { imageName, imageRows ->
            def entry = images.find { it.getImageName() == imageName } ?:
                        images.find { it.getImageName().startsWith(imageName) }
            if (entry == null) {
                logger.error("Image not found in project: {} ({} rows skipped)", imageName, imageRows.size())
                skipped += imageRows.size()
                return
            }

            logger.info("Exporting {} views from {}", imageRows.size(), imageName)
            def server   = entry.getServerBuilder().build()   // pixels only; no objects loaded
            def baseName = imageName.replaceAll(/\.[^.]+$/, '').replaceAll(/[^\w.-]+/, '_')
            try {
                for (row in imageRows) {
                    try {
                        // Region centered on (cx, cy), clipped to the image bounds
                        int x0 = Math.max(0, (int) Math.round(row.cx - regionW / 2))
                        int y0 = Math.max(0, (int) Math.round(row.cy - regionH / 2))
                        int x1 = Math.min(server.getWidth(),  (int) Math.round(row.cx + regionW / 2))
                        int y1 = Math.min(server.getHeight(), (int) Math.round(row.cy + regionH / 2))
                        if (x1 <= x0 || y1 <= y0) {
                            logger.warn("Row {}: location is outside the image, skipped", row.row)
                            skipped++
                            continue
                        }
                        def request = RegionRequest.createInstance(server.getPath(), ds, x0, y0, x1 - x0, y1 - y0)
                        def img     = toRGB(server.readRegion(request))

                        def fileName = String.format("row%05d_%s_x%d_y%d.jpg",
                                row.row, baseName, Math.round(row.cx), Math.round(row.cy))
                        if (!ImageIO.write(img, "jpg", new File(outputDir, fileName)))
                            throw new IOException("No JPEG writer available")

                        saved++
                        if (saved % 100 == 0)
                            logger.info("{} of {} views saved", saved, rows.size())
                    } catch (Exception e) {
                        logger.error("Row {} failed: {}", row.row, e.message)
                        skipped++
                    }
                }
            } finally {
                server.close()
            }
        }
    }
    logger.info("Done: saved {} JPEGs to {} ({} rows skipped)", saved, outputDir, skipped)
}

// Run in the background when the GUI is open, so QuPath does not freeze
if (QuPathGUI.getInstance() != null)
    Thread.start {
        try {
            exportAll()
        } catch (Throwable t) {
            logger.error("Export failed", t)
        }
    }
else
    exportAll()
```

## Updated bash script

```bash
#!/usr/bin/env bash
set -euo pipefail

QUPATH="/opt/QuPath/bin/QuPath"   # adjust to your installation

if [ $# -lt 1 ]; then
    echo "Usage: $0 file.csv [output_dir] [project_root] [downsample] [width] [height]" >&2
    exit 1
fi

export QP_CSV="$(realpath "$1")"
export QP_OUTPUT_DIR="${2:-$(dirname "$QP_CSV")/snapshots}"
export QP_PROJECT_ROOT="${3:-/path/to/projects}"    # folder that contains phase_1/
export QP_DOWNSAMPLE="${4:-1}"                      # 1 = full resolution
export QP_VIEW_WIDTH="${5:-512}"                    # JPEG size in pixels
export QP_VIEW_HEIGHT="${6:-512}"

"$QUPATH" &
```

## Notes

- **File names:** each file is named by CSV row, image and location, e.g. `row00001_CHS24-007401_ER_0_x125859_y3899.jpg`. Row 1 is the first line after the header.
- **View size:** each JPEG is `QP_VIEW_WIDTH` Ã— `QP_VIEW_HEIGHT` pixels and covers that size times the downsample in the slide, centered on `cx`, `cy`. Views at the image edge are cropped smaller.
- **Progress:** messages go to QuPath's log (**View â†’ Show log**), with a count every 100 files and a final summary.
- **Coordinates:** `cx` and `cy` are still assumed to be in pixels.
- **Headless option:** since the viewer isn't needed, replacing the last line of the bash script with `"$QUPATH" script /path/to/qupath_goto.groovy` should run the export without opening the GUI or needing the startup script preference.

If you do want the cell outlines or annotations drawn on the JPEGs, I can change the script to render the overlays too.

# Prompt 5
> [!NOTE]
> I do want the cell outlines or annotations drawn on the JPEGs

The script below now draws the outlines of all cells and annotations in each view onto the JPEG, using the colours QuPath displays them in (classification colours where set). The bash script is unchanged. As before, this is untested against your installation.

The script draws the outlines itself, so you get outlines only: no fills or name labels, and QuPath's show/hide overlay settings are not applied.

## Groovy script (replaces `qupath_goto.groovy`)

```groovy
import java.awt.BasicStroke
import java.awt.Color
import java.awt.RenderingHints
import java.awt.image.BufferedImage
import javax.imageio.ImageIO
import org.slf4j.LoggerFactory
import qupath.lib.gui.QuPathGUI
import qupath.lib.gui.tools.ColorToolsFX
import qupath.lib.projects.ProjectIO
import qupath.lib.regions.ImageRegion
import qupath.lib.regions.RegionRequest

def csvPath = System.getenv("QP_CSV")
if (!csvPath) return   // do nothing on a normal QuPath launch

def logger = LoggerFactory.getLogger("csv-export")

double ds       = (System.getenv("QP_DOWNSAMPLE") ?: "1") as double
int viewWidth   = (System.getenv("QP_VIEW_WIDTH") ?: "512") as int    // JPEG width in pixels
int viewHeight  = (System.getenv("QP_VIEW_HEIGHT") ?: "512") as int   // JPEG height in pixels
def projectRoot = System.getenv("QP_PROJECT_ROOT")

// Outline thickness, in JPEG pixels
double detectionLineWidth  = 1.5
double annotationLineWidth = 2.0

def csvFile   = new File(csvPath).absoluteFile
def outputDir = new File(System.getenv("QP_OUTPUT_DIR") ?: new File(csvFile.parentFile, "snapshots").path)

// ---- Read all rows from the CSV ----
def lines  = csvFile.readLines().findAll { it.trim() }
def header = lines[0].replace('\uFEFF', '').split(',', -1)*.trim()

def idx = [:]
for (name in ["project", "image", "cx", "cy"]) {
    int i = header.indexOf(name)
    if (i < 0) {
        logger.error("Column '{}' not found in {}", name, csvFile)
        return
    }
    idx[name] = i
}

def rows = []
for (int r = 1; r < lines.size(); r++) {
    def v = lines[r].split(',', -1)*.trim()
    if (v.size() < header.size()) {
        logger.warn("Skipping row {}: wrong number of columns", r)
        continue
    }
    try {
        rows << [row: r, project: v[idx.project], image: v[idx.image],
                 cx: v[idx.cx] as double, cy: v[idx.cy] as double]
    } catch (Exception e) {
        logger.warn("Skipping row {}: {}", r, e.message)
    }
}

// ---- Helpers ----
def resolveProject = { String name ->
    def f = new File(name)
    if (!f.isAbsolute())
        f = new File(projectRoot ?: csvFile.parent, name)
    if (f.isDirectory())
        f = new File(f, "project.qpproj")
    return f
}

// Always copy to a new RGB image: JPEG has no alpha channel, and we must not
// draw on an image that may be held in QuPath's tile cache
def copyToRGB = { BufferedImage img ->
    def rgb = new BufferedImage(img.getWidth(), img.getHeight(), BufferedImage.TYPE_INT_RGB)
    def g = rgb.createGraphics()
    g.drawImage(img, 0, 0, null)
    g.dispose()
    return rgb
}

// Draw the outlines of all objects that intersect the region onto the image
def drawOutlines = { BufferedImage img, hierarchy, int x0, int y0, int w, int h ->
    def region  = ImageRegion.createInstance(x0, y0, w, h, 0, 0)
    def objects = hierarchy.getObjectsForRegion(null, region, null)
            .findAll { it.hasROI() && !it.getROI().isPoint() }
            .sort { it.isAnnotation() ? 1 : 0 }        // annotations drawn last, on top

    def g = img.createGraphics()
    g.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON)
    g.scale(1.0 / ds, 1.0 / ds)       // image coordinates -> JPEG pixels
    g.translate(-x0, -y0)

    for (obj in objects) {
        Integer argb = ColorToolsFX.getDisplayedColorARGB(obj)
        g.setColor(argb == null ? Color.YELLOW : new Color(argb))
        double lineWidth = obj.isAnnotation() ? annotationLineWidth : detectionLineWidth
        g.setStroke(new BasicStroke((float) (lineWidth * ds)))
        g.draw(obj.getROI().getShape())
        if (obj.isCell() && obj.getNucleusROI() != null)
            g.draw(obj.getNucleusROI().getShape())
    }
    g.dispose()
}

// ---- Export one JPEG per row ----
def exportAll = {
    outputDir.mkdirs()
    int saved = 0, skipped = 0
    int regionW = (int) Math.round(viewWidth * ds)
    int regionH = (int) Math.round(viewHeight * ds)

    rows.groupBy { it.project }.each { projectName, projectRows ->
        def projectFile = resolveProject(projectName)
        if (!projectFile.exists()) {
            logger.error("Project file not found: {} ({} rows skipped)", projectFile, projectRows.size())
            skipped += projectRows.size()
            return
        }
        def project = ProjectIO.loadProject(projectFile, BufferedImage.class)
        def images  = project.getImageList()

        projectRows.groupBy { it.image }.each { imageName, imageRows ->
            def entry = images.find { it.getImageName() == imageName } ?:
                        images.find { it.getImageName().startsWith(imageName) }
            if (entry == null) {
                logger.error("Image not found in project: {} ({} rows skipped)", imageName, imageRows.size())
                skipped += imageRows.size()
                return
            }

            // Load the image together with its saved objects (read-only; nothing is saved back)
            logger.info("Loading {} and its objects...", imageName)
            def imageData = entry.readImageData()
            def server    = imageData.getServer()
            def hierarchy = imageData.getHierarchy()
            if (hierarchy.isEmpty())
                logger.warn("{} has no saved objects - views will have no outlines", imageName)

            logger.info("Exporting {} views from {}", imageRows.size(), imageName)
            def baseName = imageName.replaceAll(/\.[^.]+$/, '').replaceAll(/[^\w.-]+/, '_')
            try {
                for (row in imageRows) {
                    try {
                        // Region centered on (cx, cy), clipped to the image bounds
                        int x0 = Math.max(0, (int) Math.round(row.cx - regionW / 2))
                        int y0 = Math.max(0, (int) Math.round(row.cy - regionH / 2))
                        int x1 = Math.min(server.getWidth(),  (int) Math.round(row.cx + regionW / 2))
                        int y1 = Math.min(server.getHeight(), (int) Math.round(row.cy + regionH / 2))
                        if (x1 <= x0 || y1 <= y0) {
                            logger.warn("Row {}: location is outside the image, skipped", row.row)
                            skipped++
                            continue
                        }
                        def request = RegionRequest.createInstance(server.getPath(), ds, x0, y0, x1 - x0, y1 - y0)
                        def img     = copyToRGB(server.readRegion(request))
                        drawOutlines(img, hierarchy, x0, y0, x1 - x0, y1 - y0)

                        def fileName = String.format("row%05d_%s_x%d_y%d.jpg",
                                row.row, baseName, Math.round(row.cx), Math.round(row.cy))
                        if (!ImageIO.write(img, "jpg", new File(outputDir, fileName)))
                            throw new IOException("No JPEG writer available")

                        saved++
                        if (saved % 100 == 0)
                            logger.info("{} of {} views saved", saved, rows.size())
                    } catch (Exception e) {
                        logger.error("Row {} failed: {}", row.row, e.message)
                        skipped++
                    }
                }
            } finally {
                server.close()
            }
        }
    }
    logger.info("Done: saved {} JPEGs to {} ({} rows skipped)", saved, outputDir, skipped)
}

// Run in the background when the GUI is open, so QuPath does not freeze
if (QuPathGUI.getInstance() != null)
    Thread.start {
        try {
            exportAll()
        } catch (Throwable t) {
            logger.error("Export failed", t)
        }
    }
else
    exportAll()
```

## Notes

- **Saved objects only:** the outlines come from the objects saved in the project. Nothing is modified or written back to the project.
- **Slower start per slide:** each slide's objects are now loaded once before its views are exported, which can take a while and needs more memory on slides with many cells.
- **Line thickness:** set by `detectionLineWidth` and `annotationLineWidth` near the top, in JPEG pixels.
- **QuPath version:** `getObjectsForRegion` is the v0.5 name. If a newer version reports it as missing, try `hierarchy.getAllObjectsForRegion(region)` instead.
- **Target cell:** every cell in the view is outlined, and the cell from the CSV row is the one at the centre. I can mark it with a different colour or a crosshair if you want it to stand out.

