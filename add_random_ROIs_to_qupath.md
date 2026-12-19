# Prompt 1
> [!NOTE]
> write a python script to add a specified number of rectangular regions of interest to an image in a qupath project as annotation objects at random non-overlapping locations using paquo

This script places a given number of fixed-size rectangles at random non-overlapping positions in one image of a QuPath project and adds them as annotations with paquo. I wrote it from memory of the paquo API and have not run it, so test it on a copy of your project first.

```python
#!/usr/bin/env python
"""Add N random, non-overlapping rectangular annotations to an image in a QuPath project."""
import argparse
import random

from shapely.geometry import box
from paquo.projects import QuPathProject
from paquo.classes import QuPathPathClass


def place_rectangles(n, img_w, img_h, w, h, obstacles=(), gap=0,
                     max_attempts=10000, rng=None):
    """Return n shapely boxes of size w x h that overlap neither each other nor the obstacles."""
    rng = rng or random.Random()
    if w > img_w or h > img_h:
        raise ValueError(f"Rectangle {w}x{h} does not fit in image {img_w}x{img_h}")

    occupied = list(obstacles)
    placed = []
    attempts = 0
    while len(placed) < n:
        if attempts >= max_attempts:
            raise RuntimeError(
                f"Only placed {len(placed)} of {n} rectangles after {max_attempts} attempts. "
                "Try fewer or smaller rectangles, or a smaller gap."
            )
        attempts += 1
        x = rng.randint(0, img_w - w)
        y = rng.randint(0, img_h - h)
        # Test with a padded box so rectangles stay at least `gap` pixels apart
        padded = box(x - gap, y - gap, x + w + gap, y + h + gap)
        if any(padded.intersects(other) for other in occupied):
            continue
        rect = box(x, y, x + w, y + h)
        placed.append(rect)
        occupied.append(rect)
    return placed


def find_image(qp, image):
    """Find a project image by name, falling back to a 0-based index."""
    for entry in qp.images:
        if entry.image_name == image:
            return entry
    if image.isdigit() and int(image) < len(qp.images):
        return qp.images[int(image)]
    names = ", ".join(e.image_name for e in qp.images)
    raise SystemExit(f"Image '{image}' not found. Available images: {names}")


def main():
    p = argparse.ArgumentParser(description=__doc__)
    p.add_argument("project", help="Path to the QuPath project folder or project.qpproj")
    p.add_argument("image", help="Image name as shown in QuPath, or 0-based index")
    p.add_argument("-n", "--num", type=int, required=True, help="Number of rectangles")
    p.add_argument("--width", type=int, required=True, help="Rectangle width in pixels")
    p.add_argument("--height", type=int, required=True, help="Rectangle height in pixels")
    p.add_argument("--gap", type=int, default=0, help="Minimum spacing in pixels (default 0)")
    p.add_argument("--class-name", default=None, help="Optional classification for the annotations")
    p.add_argument("--ignore-existing", action="store_true",
                   help="Allow overlap with annotations already on the image")
    p.add_argument("--seed", type=int, default=None, help="Random seed for reproducibility")
    p.add_argument("--max-attempts", type=int, default=10000)
    args = p.parse_args()

    rng = random.Random(args.seed)

    with QuPathProject(args.project, mode="r+") as qp:
        entry = find_image(qp, args.image)

        obstacles = []
        if not args.ignore_existing:
            obstacles = [a.roi for a in entry.hierarchy.annotations]

        rects = place_rectangles(
            args.num, entry.width, entry.height, args.width, args.height,
            obstacles=obstacles, gap=args.gap,
            max_attempts=args.max_attempts, rng=rng,
        )

        path_class = QuPathPathClass(args.class_name) if args.class_name else None
        for i, rect in enumerate(rects, start=1):
            annotation = entry.hierarchy.add_annotation(roi=rect, path_class=path_class)
            annotation.name = f"Random ROI {i}"

        qp.save()
        print(f"Added {len(rects)} annotations to '{entry.image_name}'")


if __name__ == "__main__":
    main()
```

Example usage:

```bash
pip install paquo
python add_random_rois.py /path/to/project "slide_01.svs" -n 20 --width 2000 --height 2000 --gap 100 --class-name Region --seed 42
```

A few things to know:

- **QuPath install:** paquo needs a local QuPath installation. If it doesn't find it automatically, set the `PAQUO_QUPATH_DIR` environment variable or put the path in a `.paquo.toml` file.
- **Close the project in QuPath first:** otherwise QuPath may overwrite the changes when it saves.
- **Coordinates:** widths, heights and the gap are in full-resolution pixels.
- **Existing annotations:** by default the new rectangles also avoid annotations already on the image; pass `--ignore-existing` to turn that off.
- **Crowded images:** placement uses random retries, so the script stops with an error after `--max-attempts` tries if the rectangles can't all fit. Nothing is written in that case.
- **Touching edges:** rectangles that share an edge count as overlapping, so with `--gap 0` they will never touch.

# Prompt 2
> [!NOTE]
> modify the script to  remove any existing classified annotations although not any unclassfied tissue annotations before adding the ROIs as new annotations

The script now deletes every annotation that has a classification before adding the new ROIs, and leaves unclassified annotations (such as your tissue outlines) in place. As before, I wrote this from memory of the paquo API and have not run it, so try it on a copy of the project first.

```python
#!/usr/bin/env python
"""Replace classified annotations on a QuPath project image with N random,
non-overlapping rectangular annotations. Unclassified annotations are kept."""
import argparse
import random

from shapely.geometry import box
from paquo.projects import QuPathProject
from paquo.classes import QuPathPathClass


def place_rectangles(n, img_w, img_h, w, h, obstacles=(), gap=0,
                     max_attempts=10000, rng=None):
    """Return n shapely boxes of size w x h that overlap neither each other nor the obstacles."""
    rng = rng or random.Random()
    if w > img_w or h > img_h:
        raise ValueError(f"Rectangle {w}x{h} does not fit in image {img_w}x{img_h}")

    occupied = list(obstacles)
    placed = []
    attempts = 0
    while len(placed) < n:
        if attempts >= max_attempts:
            raise RuntimeError(
                f"Only placed {len(placed)} of {n} rectangles after {max_attempts} attempts. "
                "Try fewer or smaller rectangles, or a smaller gap."
            )
        attempts += 1
        x = rng.randint(0, img_w - w)
        y = rng.randint(0, img_h - h)
        # Test with a padded box so rectangles stay at least `gap` pixels apart
        padded = box(x - gap, y - gap, x + w + gap, y + h + gap)
        if any(padded.intersects(other) for other in occupied):
            continue
        rect = box(x, y, x + w, y + h)
        placed.append(rect)
        occupied.append(rect)
    return placed


def find_image(qp, image):
    """Find a project image by name, falling back to a 0-based index."""
    for entry in qp.images:
        if entry.image_name == image:
            return entry
    if image.isdigit() and int(image) < len(qp.images):
        return qp.images[int(image)]
    names = ", ".join(e.image_name for e in qp.images)
    raise SystemExit(f"Image '{image}' not found. Available images: {names}")


def main():
    p = argparse.ArgumentParser(description=__doc__)
    p.add_argument("project", help="Path to the QuPath project folder or project.qpproj")
    p.add_argument("image", help="Image name as shown in QuPath, or 0-based index")
    p.add_argument("-n", "--num", type=int, required=True, help="Number of rectangles")
    p.add_argument("--width", type=int, required=True, help="Rectangle width in pixels")
    p.add_argument("--height", type=int, required=True, help="Rectangle height in pixels")
    p.add_argument("--gap", type=int, default=0, help="Minimum spacing in pixels (default 0)")
    p.add_argument("--class-name", default=None, help="Optional classification for the new annotations")
    p.add_argument("--avoid-existing", action="store_true",
                   help="Do not let new ROIs overlap the unclassified annotations that are kept")
    p.add_argument("--seed", type=int, default=None, help="Random seed for reproducibility")
    p.add_argument("--max-attempts", type=int, default=10000)
    args = p.parse_args()

    rng = random.Random(args.seed)

    with QuPathProject(args.project, mode="r+") as qp:
        entry = find_image(qp, args.image)
        annotations = entry.hierarchy.annotations

        # Split existing annotations: classified ones go, unclassified ones stay
        classified = [a for a in annotations if a.path_class is not None]
        unclassified = [a for a in annotations if a.path_class is None]

        # Work out the placement first, so a failure leaves the project untouched
        obstacles = [a.roi for a in unclassified] if args.avoid_existing else []
        rects = place_rectangles(
            args.num, entry.width, entry.height, args.width, args.height,
            obstacles=obstacles, gap=args.gap,
            max_attempts=args.max_attempts, rng=rng,
        )

        # Remove the classified annotations
        for annotation in classified:
            annotations.discard(annotation)

        # Add the new ROIs
        path_class = QuPathPathClass(args.class_name) if args.class_name else None
        for i, rect in enumerate(rects, start=1):
            annotation = entry.hierarchy.add_annotation(roi=rect, path_class=path_class)
            annotation.name = f"Random ROI {i}"

        qp.save()
        print(f"Removed {len(classified)} classified annotations, kept {len(unclassified)} "
              f"unclassified, added {len(rects)} new ROIs to '{entry.image_name}'")


if __name__ == "__main__":
    main()
```

Three things behave differently from the first version:

- **Overlap with kept annotations:** new ROIs now avoid only each other by default. The old default of avoiding all existing annotations would have pushed every ROI off the tissue. Pass `--avoid-existing` if you do want them kept clear of the unclassified annotations; this replaces the old `--ignore-existing` flag.
- **Re-running:** if you pass `--class-name`, the next run removes the previous run's ROIs along with the other classified annotations. Without it, the new ROIs are unclassified, so they survive later runs and accumulate.
- **Deletion is permanent:** the removed annotations are not backed up anywhere.

The ROIs are still placed anywhere in the image, not specifically inside the tissue annotations. If you want them constrained to fall within the tissue, that is a small change to the placement test.

# Prompt 3
> [!NOTE]
> modify the script so all ROIs are entirely contained inside the tissue annotations

Every ROI must now lie completely inside the unclassified (tissue) annotations, and the script stops with an error if the image has none. As before, this is written from memory of the paquo API and not run, so try it on a copy of the project first.

```python
#!/usr/bin/env python
"""Replace classified annotations on a QuPath project image with N random,
non-overlapping rectangular annotations placed entirely inside the tissue.
Tissue = the unclassified annotations on the image, which are kept."""
import argparse
import math
import random

from shapely.geometry import box
from shapely.ops import unary_union
from shapely.prepared import prep
from paquo.projects import QuPathProject
from paquo.classes import QuPathPathClass


def tissue_region(annotations):
    """Merge the ROIs of the given annotations into one shapely geometry (None if no area)."""
    geoms = []
    for annotation in annotations:
        geom = annotation.roi
        if not geom.is_valid:
            geom = geom.buffer(0)  # repair self-intersecting outlines
        if geom.area > 0:          # skip points and lines
            geoms.append(geom)
    return unary_union(geoms) if geoms else None


def place_rectangles(n, tissue, img_w, img_h, w, h, gap=0,
                     max_attempts=100000, rng=None):
    """Return n shapely boxes of size w x h that lie inside `tissue` and do not overlap each other."""
    rng = rng or random.Random()

    # Only sample positions within the tissue's bounding box (clipped to the image)
    minx, miny, maxx, maxy = tissue.bounds
    x_lo, y_lo = max(0, math.ceil(minx)), max(0, math.ceil(miny))
    x_hi = min(img_w, math.floor(maxx)) - w
    y_hi = min(img_h, math.floor(maxy)) - h
    if x_hi < x_lo or y_hi < y_lo:
        raise ValueError(f"Rectangle {w}x{h} is larger than the tissue area")

    tissue_prepared = prep(tissue)  # speeds up the repeated containment tests
    placed = []
    attempts = 0
    while len(placed) < n:
        if attempts >= max_attempts:
            raise RuntimeError(
                f"Only placed {len(placed)} of {n} rectangles after {max_attempts} attempts. "
                "Try fewer or smaller rectangles, or a smaller gap."
            )
        attempts += 1
        x = rng.randint(x_lo, x_hi)
        y = rng.randint(y_lo, y_hi)
        rect = box(x, y, x + w, y + h)
        if not tissue_prepared.contains(rect):
            continue
        # Test with a padded box so rectangles stay at least `gap` pixels apart
        padded = box(x - gap, y - gap, x + w + gap, y + h + gap)
        if any(padded.intersects(other) for other in placed):
            continue
        placed.append(rect)
    return placed


def find_image(qp, image):
    """Find a project image by name, falling back to a 0-based index."""
    for entry in qp.images:
        if entry.image_name == image:
            return entry
    if image.isdigit() and int(image) < len(qp.images):
        return qp.images[int(image)]
    names = ", ".join(e.image_name for e in qp.images)
    raise SystemExit(f"Image '{image}' not found. Available images: {names}")


def main():
    p = argparse.ArgumentParser(description=__doc__)
    p.add_argument("project", help="Path to the QuPath project folder or project.qpproj")
    p.add_argument("image", help="Image name as shown in QuPath, or 0-based index")
    p.add_argument("-n", "--num", type=int, required=True, help="Number of rectangles")
    p.add_argument("--width", type=int, required=True, help="Rectangle width in pixels")
    p.add_argument("--height", type=int, required=True, help="Rectangle height in pixels")
    p.add_argument("--gap", type=int, default=0, help="Minimum spacing between ROIs in pixels (default 0)")
    p.add_argument("--class-name", default="ROI",
                   help="Classification for the new annotations (default 'ROI')")
    p.add_argument("--seed", type=int, default=None, help="Random seed for reproducibility")
    p.add_argument("--max-attempts", type=int, default=100000)
    args = p.parse_args()

    rng = random.Random(args.seed)

    with QuPathProject(args.project, mode="r+") as qp:
        entry = find_image(qp, args.image)
        annotations = entry.hierarchy.annotations

        # Split existing annotations: classified ones go, unclassified ones are the tissue
        classified = [a for a in annotations if a.path_class is not None]
        unclassified = [a for a in annotations if a.path_class is None]

        tissue = tissue_region(unclassified)
        if tissue is None:
            raise SystemExit(f"No unclassified (tissue) annotations found on '{entry.image_name}'")

        # Work out the placement first, so a failure leaves the project untouched
        rects = place_rectangles(
            args.num, tissue, entry.width, entry.height, args.width, args.height,
            gap=args.gap, max_attempts=args.max_attempts, rng=rng,
        )

        # Remove the classified annotations
        for annotation in classified:
            annotations.discard(annotation)

        # Add the new ROIs
        path_class = QuPathPathClass(args.class_name)
        for i, rect in enumerate(rects, start=1):
            annotation = entry.hierarchy.add_annotation(roi=rect, path_class=path_class)
            annotation.name = f"Random ROI {i}"

        qp.save()
        print(f"Removed {len(classified)} classified annotations, kept {len(unclassified)} "
              f"tissue annotations, added {len(rects)} new ROIs to '{entry.image_name}'")


if __name__ == "__main__":
    main()
```

What changed in behaviour:

- **New ROIs are always classified:** `--class-name` now defaults to `ROI`. Unclassified ROIs would be mistaken for tissue on the next run, so I removed the option to leave them unclassified.
- **Tissue is treated as one merged area:** a ROI may straddle two tissue annotations that touch or overlap, but it never extends outside them or over a hole in the tissue.
- **`--avoid-existing` is gone:** it no longer makes sense now that ROIs must sit inside the kept annotations.
- **More retries:** the default `--max-attempts` is now 100000, because many random positions are rejected when tissue covers only part of its bounding box.

The `--gap` spacing applies between ROIs only, so a ROI can still touch the tissue edge.

