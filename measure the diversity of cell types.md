# Prompt 1
> [!NOTE]
> what are some ways to measure the diversity of cell types inside a region of interest in a whole-slide image where each cell has been assigned one of 3 classes - tumor, stroma and immune.

With only three classes, pure composition indices saturate quickly, so it helps to separate two questions: how mixed the ROI is overall, and how the classes are arranged in space.

## 1. Composition-based indices (ignore cell positions)

Let p_i be the fraction of cells in class i (tumor, stroma, immune).

- **Shannon entropy:** H = âˆ’Î£ p_i ln p_i. It ranges from 0 (one class only) to ln 3 â‰ˆ 1.10 (equal thirds).
- **Pielou evenness:** J = H / ln 3. This rescales entropy to 0â€“1, which is easier to compare across ROIs.
- **Simpson / Gini-Simpson:** D = Î£ p_iÂ², and 1 âˆ’ D is the probability that two randomly drawn cells differ in class. It is less sensitive to rare classes than Shannon.
- **Inverse Simpson and Hill numbers:** 1/D, or more generally (Î£ p_i^q)^(1/(1âˆ’q)), gives an "effective number of cell types" between 1 and 3.
- **Simple ratios:** for example immune/tumor or tumor/stroma ratio. These are not diversity measures as such, but are often more interpretable with three classes.

Two ROIs can have identical values on these while looking completely different, for example fully intermixed versus three segregated blocks.

## 2. Spatially resolved versions of the same indices

- **Tile-based entropy:** split the ROI into a grid, compute Shannon or Simpson per tile, and summarize the mean, variance, or a heatmap.
- **Alpha/beta/gamma decomposition:** gamma is the whole-ROI diversity, alpha is the mean per-tile diversity, and beta = gamma/alpha (using Hill numbers). High beta means composition varies across the ROI (segregated); beta near 1 means it is uniformly mixed.
- **Neighborhood entropy per cell:** for each cell, compute entropy of the class mix within radius r or among its k nearest neighbors, then look at the distribution.

## 3. Pairwise co-localization measures

- **Morisita-Horn index:** measures the overlap of two classes' tile-count distributions, from 0 (segregated) to 1 (co-distributed). It is widely used for tumorâ€“immune co-localization.
- **Cross-type Ripley's K / L or pair correlation function:** tests whether class B is enriched or depleted around class A at distance r, compared with spatial randomness.
- **Cross nearest-neighbor G-function:** the distribution of distances from each tumor cell to its nearest immune cell, often summarized as an area under the curve.
- **Mixing score:** the number of tumorâ€“immune interactions within a radius divided by the number of immuneâ€“immune interactions.

## 4. Graph-based measures

Build a cell graph (Delaunay triangulation, k-NN, or radius graph), then compute:

- **Heterotypic edge fraction:** the share of edges connecting cells of different classes, overall or per class pair.
- **Assortativity coefficient:** how strongly cells connect to their own class (+1 is segregated, about 0 is random mixing).
- **Neighborhood enrichment z-scores:** observed class-pair edge counts compared with a label-permutation null, as implemented in squidpy and similar tools.

## 5. Spatial entropy and weighted diversity

- **Leibovici / Altieri spatial entropy:** entropy of class co-occurrences at given distances, which separates the compositional part from the spatial part.
- **Rao's quadratic entropy:** Î£ d_ij p_i p_j, which weights diversity by a dissimilarity between classes that you define.

## Practical considerations

- **Scale:** tile size and radius r change the results, so report several scales or choose a biologically motivated one (e.g. 20â€“50 Âµm for cellâ€“cell interaction).
- **Minimum counts:** indices are unstable in tiles with few cells, so set a threshold.
- **Density:** ROIs with different cell densities are not directly comparable on distance-based measures; k-NN or permutation nulls help.
- **Edge effects:** apply edge correction for Ripley-type statistics.
- **Classification error:** misclassified cells inflate apparent diversity, especially in neighborhood-level measures.

A reasonable minimal set is Shannon evenness for composition, beta diversity or neighborhood entropy for spatial heterogeneity, and Morisita-Horn or cross-K for specific pairs such as tumorâ€“immune.

# Prompt 2
> [!NOTE]
> Write python code to compute Shannon evenness, Neighborhood entropy, and Heterotypic edge fraction, assuming that the region of interest is represented by annotated regions in a qupath project. Use paquo to interface with qupath.

This script is untested against a real project, so check the class names and pixel size against yours before trusting the numbers. It loops over every image in the project, assigns cells to each annotation by centroid, and returns one row of metrics per annotation.

```python
"""Cell-type diversity metrics for annotated regions in a QuPath project.

Requires: paquo, numpy, scipy, pandas, shapely>=2.0
"""
import numpy as np
import pandas as pd
import shapely
from scipy.spatial import Delaunay, QhullError, cKDTree
from paquo.projects import QuPathProject

# ---------------------------------------------------------------- settings
PROJECT_PATH = "/path/to/project/project.qpproj"
PIXEL_SIZE_UM = 0.5     # microns per pixel at full resolution
RADIUS_UM = 50.0        # neighborhood radius for neighborhood entropy
MAX_EDGE_UM = 40.0      # Delaunay edges longer than this are discarded
MIN_NEIGHBORS = 5       # cells with fewer neighbors get NaN entropy
ROI_CLASS = None        # e.g. "ROI" to use only annotations of that class

# QuPath class name -> integer label. Edit to match your project.
CLASS_MAP = {"Tumor": 0, "Stroma": 1, "Immune cells": 2}
CLASS_NAMES = ["tumor", "stroma", "immune"]
K = len(CLASS_NAMES)


# ---------------------------------------------------------------- loading
def load_cells(image):
    """Return (N, 2) centroid coordinates in pixels and (N,) integer labels."""
    xs, ys, labels = [], [], []
    for det in image.hierarchy.detections:
        path_class = det.path_class
        label = CLASS_MAP.get(path_class.name) if path_class is not None else None
        if label is None:
            continue  # unclassified or a class we are not interested in
        centroid = det.roi.centroid
        xs.append(centroid.x)
        ys.append(centroid.y)
        labels.append(label)
    if not labels:
        return np.empty((0, 2)), np.empty(0, dtype=int)
    return np.column_stack([xs, ys]), np.asarray(labels, dtype=int)


# ---------------------------------------------------------------- metrics
def shannon_evenness(labels):
    """Shannon entropy divided by ln(K): 0 = one class, 1 = equal mix."""
    counts = np.bincount(labels, minlength=K)
    p = counts[counts > 0] / counts.sum()
    return float(-(p * np.log(p)).sum() / np.log(K))


def neighborhood_entropy(xy, labels, radius, min_neighbors=MIN_NEIGHBORS):
    """Per-cell normalized entropy of the class mix within `radius`.

    The cell itself is included in its own neighborhood.
    """
    n = len(labels)
    pairs = cKDTree(xy).query_pairs(radius, output_type="ndarray")
    counts = np.zeros((n, K))
    np.add.at(counts, (pairs[:, 0], labels[pairs[:, 1]]), 1)
    np.add.at(counts, (pairs[:, 1], labels[pairs[:, 0]]), 1)
    counts[np.arange(n), labels] += 1

    total = counts.sum(axis=1)
    p = counts / total[:, None]
    with np.errstate(divide="ignore", invalid="ignore"):
        entropy = -np.where(p > 0, p * np.log(p), 0.0).sum(axis=1) / np.log(K)
    entropy[(total - 1) < min_neighbors] = np.nan
    return entropy


def heterotypic_edge_fraction(xy, labels, max_edge):
    """Fraction of Delaunay edges joining cells of different classes.

    Returns the overall fraction and a dict with the fraction per class pair.
    """
    empty = (np.nan, 0, {})
    if len(labels) < 3:
        return empty
    try:
        simplices = Delaunay(xy).simplices
    except QhullError:
        return empty

    edges = np.vstack([simplices[:, [0, 1]], simplices[:, [1, 2]], simplices[:, [0, 2]]])
    edges = np.unique(np.sort(edges, axis=1), axis=0)
    lengths = np.linalg.norm(xy[edges[:, 0]] - xy[edges[:, 1]], axis=1)
    edges = edges[lengths <= max_edge]
    if len(edges) == 0:
        return empty

    a, b = labels[edges[:, 0]], labels[edges[:, 1]]
    overall = float(np.mean(a != b))

    pair_counts = np.zeros((K, K))
    np.add.at(pair_counts, (np.minimum(a, b), np.maximum(a, b)), 1)
    by_pair = {
        f"edge_frac_{CLASS_NAMES[i]}_{CLASS_NAMES[j]}": pair_counts[i, j] / len(edges)
        for i in range(K)
        for j in range(i + 1, K)
    }
    return overall, len(edges), by_pair


# ---------------------------------------------------------------- driver
def analyse_project(
    project_path,
    pixel_size_um=PIXEL_SIZE_UM,
    radius_um=RADIUS_UM,
    max_edge_um=MAX_EDGE_UM,
    roi_class=ROI_CLASS,
):
    radius_px = radius_um / pixel_size_um
    max_edge_px = max_edge_um / pixel_size_um
    rows = []

    with QuPathProject(project_path, mode="r") as qp:
        for image in qp.images:
            xy_all, labels_all = load_cells(image)
            if len(labels_all) == 0:
                continue

            for idx, ann in enumerate(image.hierarchy.annotations):
                ann_class = ann.path_class.name if ann.path_class is not None else None
                if roi_class is not None and ann_class != roi_class:
                    continue

                inside = shapely.contains_xy(ann.roi, xy_all[:, 0], xy_all[:, 1])
                xy, labels = xy_all[inside], labels_all[inside]
                if len(labels) == 0:
                    continue

                counts = np.bincount(labels, minlength=K)
                nbh = neighborhood_entropy(xy, labels, radius_px)
                has_nbh = not np.all(np.isnan(nbh))
                het, n_edges, het_by_pair = heterotypic_edge_fraction(xy, labels, max_edge_px)

                rows.append({
                    "image": image.image_name,
                    "annotation_index": idx,
                    "annotation_name": ann.name,
                    "annotation_class": ann_class,
                    "n_cells": len(labels),
                    **{f"n_{name}": int(c) for name, c in zip(CLASS_NAMES, counts)},
                    "shannon_evenness": shannon_evenness(labels),
                    "nbh_entropy_mean": np.nanmean(nbh) if has_nbh else np.nan,
                    "nbh_entropy_median": np.nanmedian(nbh) if has_nbh else np.nan,
                    "nbh_entropy_std": np.nanstd(nbh) if has_nbh else np.nan,
                    "heterotypic_edge_fraction": het,
                    "n_edges": n_edges,
                    **het_by_pair,
                })

    return pd.DataFrame(rows)


if __name__ == "__main__":
    df = analyse_project(PROJECT_PATH)
    print(df.to_string(index=False))
    df.to_csv("diversity_metrics.csv", index=False)
```

Things to check or adjust:

- **Class names:** `CLASS_MAP` must match the names in your project exactly. Cells with any other class (including derived ones like "Tumor: Positive") or no class are skipped.
- **Pixel size:** I set it by hand because I'm not certain paquo exposes the calibration directly. Take the value from QuPath's Image tab; if it differs between images, turn the constant into a per-image lookup.
- **Edge effects:** neighborhoods and the Delaunay graph use only cells inside the annotation, so cells near the border have truncated neighborhoods. To correct this, build the KD-tree on `xy_all` and report entropy only for the cells inside.
- **Evenness denominator:** both entropies are divided by ln(3) even when a class is absent, so an ROI with only two classes scores at most about 0.63.
- **Edge pruning:** `MAX_EDGE_UM` matters, because unpruned Delaunay triangulation links distant cells across gaps and along the hull, which distorts the heterotypic fraction.
- **Speed:** iterating detections through paquo can be slow for slides with hundreds of thousands of cells. If it becomes a bottleneck, export centroids and classes from QuPath to a file and read that instead.

