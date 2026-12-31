# Prompt 1
> [!NOTE]
> I would like to annotate some tiles in a large set of digital pathology whole slide images to train a cellpose classification model to classify each detected nucleus into Tumor and Non-Tumor.  
> I can only annotate a very small set of all the tiles in these WSIs.  
> What are the different ways to select which tiles to annotate ?

Tile selection strategies fall into a few families, and in practice they are usually combined. This is from general knowledge, not a literature search.

## Without a model (first batch)

- **Random sampling:** pick tiles uniformly within a tissue mask. It is unbiased and simple, but wastes budget on redundant, easy tissue and can miss rare morphologies.
- **Stratified sampling:** sample randomly within strata such as patient, slide, scanner or site, stain batch, tumor subtype or grade. You can also stratify by coarse region (tumor core, invasive margin, stroma, necrosis, lymphoid areas).
- **Expert-guided selection:** a pathologist picks representative and difficult regions, such as reactive atypia, dense lymphocytes, endothelial cells, in situ lesions and crush artifacts. This is efficient, but biased toward what the expert expects to be hard.
- **Diversity sampling on embeddings:** embed all tiles with a pathology foundation model or simple color and texture features. Then cluster (e.g. k-means) and sample from each cluster, or use core-set / farthest-point selection.
- **Nucleus-feature sampling:** run a pretrained Cellpose nuclei model on everything and compute per-tile statistics (nuclear size, shape, intensity, density). Then select tiles that span that distribution.
- **Auxiliary-signal sampling:** use existing information to target tiles, such as rough tumor outlines, slide-level diagnoses, a tumor-detection heatmap, or registered IHC (e.g. pan-cytokeratin). Tumor/stroma borders are especially worth sampling.

## With a model in the loop (later batches)

- **Uncertainty sampling:** train on the first batch, then pick tiles where predictions are least confident (entropy, margin, ensemble or MC-dropout disagreement).
- **Hybrid uncertainty and diversity:** pick uncertain tiles that are also spread across the embedding space (e.g. BADGE-style methods). This avoids selecting many near-identical uncertain tiles.
- **Error-driven selection:** review predictions on new tiles and annotate where the model is visibly wrong. Correcting predictions is much faster than annotating from scratch.
- **Rare-case mining:** use outlier detection or similarity search to find more examples of an under-represented pattern.

## What I would do

1. Mask tissue and exclude blurred, folded or pen-marked areas.
2. Build the first batch by stratifying across slides and sampling from embedding clusters, plus a few expert-chosen hard cases.
3. Train, then run two or three rounds of error-driven or hybrid active learning.

Things to watch:

- **Test set:** keep a separate, randomly sampled test set split at the patient level. Tiles chosen by active learning give biased performance estimates.
- **Low budgets:** with very few annotations, diversity sampling often beats uncertainty sampling, which tends to pick artifacts and outliers.
- **Tile size:** many small tiles from many slides usually beat a few large tiles from a few slides.
- **Budget unit:** annotation cost scales with nuclei, not tiles, so budget in nuclei and check the tumor/non-tumor balance.

Cellpose is primarily a segmentation tool, so check whether your version supports per-nucleus classes. If not, the usual workaround is Cellpose for segmentation plus a separate classifier on nucleus crops or features; the selection strategies are the same either way.

# Prompt 2
> [!NOTE]
> do a full literature search to find the best strategies that people have used.  
> cite all your sources.

No study I found compares tile-selection strategies head-to-head for tumour versus non-tumour nucleus classification. The evidence below comes from adjacent tasks (tumour segmentation, mitosis detection, patch and cell classification), so the ranking is my inference from it.

## What the literature supports

**1. First batch, no model yet: pick representative tiles, enriched for your classes**
- 


Budget size decides which query rule wins: Hacohen et al. favour typical examples at small budgets and atypical ones at large budgets.


[Our theoretical analysis shows a behavior reminiscent of phase transition: typical examples are best queried when the budget is low, while unrepresent...](https://arxiv.org/abs/2202.02794)


No competing strategy matched their typical-example method at low budgets, though the tests were on CIFAR and ImageNet subsets.


[In a comparative empirical investigation of supervised learning, using a variety of architectures and image datasets, TypiClust outperforms all other ...](https://arxiv.org/abs/2202.02794)


[Output: B typical and diverse examples to query  Figure 4: “Fully supervised” framework: comparing *TypiClust* with baseline AL strategies on CIFAR10,...](https://arxiv.org/html/2202.02794v4)


 [1]
- 


Two pneumothorax tasks gave the same picture: baselines fell behind when the starting set came from clustering foundation-model embeddings.


[Our experiments, conducted on two clinical tasks of pneumothorax classification and segmentation, revealed that the initial samples selected by founda...](https://arxiv.org/html/2402.02561)


 [2]
- 


Cluster-based diversity sampling has two weak points on WSIs, according to Qiu et al.: the cluster count is awkward to choose, and some clusters have nothing to do with the task.


[However, establishing the optimal number of clusters can be difficult and not all clusters are task-relevant. ](https://arxiv.org/abs/2407.06363)


Rare classes can also end up thinly covered when regions are drawn at random.


[While random sampling helps capture data variance by collecting annotation regions throughout the WSI, insufficient data curation may result in an ina...](https://arxiv.org/pdf/2407.06363)


 [3]
- 


Random and diversity sampling both lost to their alternative, prototype sampling, on semantic segmentation and mitotic-figure detection.


[Our results show that prototype sampling is more effective than random and diversity sampling in identifying annotation regions with valuable training...](https://arxiv.org/pdf/2407.06363)


Example images of each target class come from histopathology image-caption databases, and unlabelled regions are ranked by resemblance to them.


[The process entails recognizing class prototypes from extensive histopathology image-caption databases and detecting unlabeled image regions that rese...](https://arxiv.org/pdf/2407.06363)


Under 20% of the tissue area needed annotating to get close to full-annotation performance in two experiments, with no retraining loop.


[Notably, prototype sampling achieves near full annotation performance in CAMELYON16 (ViT_PLIP) and MITOS_WSI_CMS (ResNet18) experiments by annotating ...](https://link.springer.com/chapter/10.1007/978-3-031-72390-2_20)


 [3]

**2. Later batches: uncertainty helps only with a diversity term and a working model**
- 


Near-duplicate picks are the known failure of pure uncertainty sampling, because a network's doubts concentrate on look-alike instances.


[However, since deep learning models tend to be uncertain for similar types of instances, simply using uncertainty sampling will result in duplicated s...](https://link.springer.com/chapter/10.1007/978-3-319-66179-7_46)


Half the training data sufficed for state-of-the-art gland segmentation once Yang et al. added a representativeness step, and both random and uncertainty-only queries did worse.


[Experiments using the 2015 MICCAI Gland Challenge dataset [14] and a lymph node ultrasound image segmentation dataset [17] show that (1) annotation su...](https://link.springer.com/chapter/10.1007/978-3-319-66179-7_46)


[In step 2, we find Sa ⊆Sc that has the largest representativeness.  ](https://arxiv.org/pdf/1706.04737)


 [5]
- 


Early rounds showed no gain over random selection for entropy-based querying in a colorectal patch-classification study, and a second uncertainty measure (BALD) trailed random until round 12.


[In initial active learning iterations the Entropy *H* measure performs very similarly to random selection, but from step 7 (which contained 1440 image...](https://www.biorxiv.org/content/10.1101/658138v1.full)


 [6]
- 


A rigid tile shape wastes budget on uninformative pixels and overlooks small, isolated targets.


[5 and show that Adaptive avoids two region selection issues of Standard: small, isolated informative areas are missed, and irrelevant pixels are selec...](https://ar5iv.labs.arxiv.org/html/2307.07168)


Letting each region's size and shape adapt to the informative area raised sampling efficiency on CAMELYON16 metastasis segmentation.


[Specifically, we dynamically determine each region by first identifying an informative area and then detecting its optimal bounding box, as opposed to...](https://arxiv.org/abs/2307.07168)


 [4]
- 


Non-target content in the unlabelled pool is enough to break most active-learning methods.


[In open-set environments, active learning encounters the challenge that the unlabeled data usually contain non-target samples from the unknown classes...](https://ieeexplore.ieee.org/document/11194140/)


 [7] On WSIs I take that to mean artefacts and irrelevant tissue, so mask them out before ranking.

**3. Select cells rather than tiles**

This only works if you segment first and classify separately.
- 


Segmentation and per-nucleus feature extraction happen up front across whole slides in HistomicsML, and labelling then alternates with retraining on the full dataset.


[(C) Active learning is an iterative process: the user first labels objects guided by active learning, then the classification rule is retrained and ap...](https://www.biorxiv.org/content/10.1101/140236.full.pdf)


[### Active learning classification software for histology imaging datasets  Image segmentation algorithms are used to delineate histologic objects lik...](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5674015/)


135 labelled nuclei were enough for an AUC of 0.964 on endothelial-cell classification.


[The endothelial cell classifier trained with active learning was highly accurate (AUC = 0.964), despite labeling only 135 cell nuclei.  ](https://www.nature.com/articles/s41598-017-15092-3)


 [8]
- 


Labelling speed rose more than sevenfold in PatchSorter, where users label groups of similar objects instead of one at a time.


[Using >100,000 objects, we demonstrate a >7x improvement in labels per second over unaided labeling, with minimal impact on labeling accuracy, thus en...](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11190251/)


[PS is a user-friendly, browser-based tool, which allows the user to leverage deep learning (DL) to quickly review and apply labels at a group, as oppo...](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11190251/)


 [9]
- 


Sequential annotation came off clearly worse than cluster-guided active learning in the AnnotateAnyCell preprint.


[clustering-based active learning substantially outperformed sequential annotation, requiring 47 vs.  We presented a semi-supervised active learning fr...](https://www.biorxiv.org/content/10.1101/2025.11.02.686114v2.full)


 [10]
- 


A few hundred annotations gave an F1 of 0.82 for separating normal epithelium from look-alike tumour in a 2026 preprint using per-cell embeddings and a logistic-regression head.


[Finally, in an interactive active-learning setting, **CytoFormer’s embeddings** are markedly more label-efficient than existing pathology foundation m...](https://arxiv.org/pdf/2608.16718)


[The advantage is largest where supervision is scarce, and in an interactive active-learning setting CytoFormer detects normal epithelium amid look-ali...](https://arxiv.org/pdf/2608.16718)


 [11] This is the closest result to your task.
- 


The segmentation network stays frozen in CellViT++; only a lightweight classifier on per-cell tokens is trained for a new class scheme.


[- New cell-class schemes can be added by training a small classifier on cell tokens, with no retraining of the segmentation network and no need for a ...](https://pith.science/paper/2501.05269)


 [12]

**4. Correct predictions instead of annotating from scratch**
- 


The annotation requirement for Cellpose fine-tuning dropped from 500–1,000 ROIs offline to 100–200 when the user corrected model output in a loop.


[Models trained on 500-1000 segmented regions-of-interest (ROIs) performed nearly as well as models trained on entire datasets with up to 200,000 ROIs....](https://www.biorxiv.org/content/10.1101/2022.04.01.486764v1)


 [13] That result is for segmentation, not classification.
- 


Image order in the folder determines what the Cellpose GUI loop shows next after each retrain.


[The model will train (much faster if you have a GPU) and then auto-run on the next image in the folder. ](https://cellpose.readthedocs.io/en/latest/gui.html)


 [14] So the tile ranking has to come from you.
- 


NuCLS annotators started from machine suggestions: a rough segmentation per nucleus plus a provisional class taken from the surrounding low-power region label.


[We used simple nucleus segmentation heuristics, combined with low-power region annotations from the BCSS dataset, to obtain bootstrapped annotation su...](https://academic.oup.com/gigascience/article/doi/10.1093/gigascience/giac037/6586817)


[Region annotations were used to assign a noisy class to each segmented nucleus.](https://academic.oup.com/gigascience/article/doi/10.1093/gigascience/giac037/6586817)


Non-expert accuracy benefited from those weak suggestions.


[# Title:NuCLS: A scalable crowdsourcing, deep learning approach and dataset for nucleus classification, localization and segmentation We show how sugg...](https://arxiv.org/abs/2102.09099)


Its sampling was broad: 3,944 fields of view spread over 125 patients.


[We obtained 128,000 nucleus annotations from 3,944 fields of view (FOVs) and 125 patients with triple-negative breast cancer.  ](https://academic.oup.com/gigascience/article/doi/10.1093/gigascience/giac037/6586817)


 [18]
- 


Lizard's near half-million labelled colon nuclei came out of a multi-stage pipeline with pathologist refinement.


[Lizard was generated using a multi-stage pipeline with significant **pathologist-in-the-loop refinement** steps to enable the collection of accurate a...](https://openaccess.thecvf.com/content/ICCV2021W/CDPath/papers/Graham_Lizard_A_Large-Scale_Dataset_for_Colonic_Nuclear_Instance_Segmentation_and_ICCVW_2021_paper.pdf)


 [19] 


PanNuke likewise bootstrapped from a detector trained on existing public datasets before clinical verification.


[- • We present PanNuke^1^1 1 Download dataset here: https://jgamper.github.io/PanNukeDataset, the largest and the most diverse to date dataset for nuc...](https://arxiv.org/html/2003.10778v3)


 [20]

**5. Replace manual labels with a marker where you can**
- 


A registered p53 IHC section stood in for the pathologist in HEMnet, supplying cancer labels for H&E.


[This two-step process utilises immunohistochemistry as an initial molecular label for cancer cells on a H&E image and then we train a cancer classifie...](https://www.biorxiv.org/content/10.1101/2021.03.18.436004v1.full)


[They used the IHC stain p53 as a marker for cancer, enabling molecular label transfer. ](https://pmc.ncbi.nlm.nih.gov/articles/PMC9784641/)


Marker specificity is the catch, since p53 staining and tumour do not coincide everywhere.


[While p53 is correlated with tumor regions, some non-cancer regions stain positive and some cancer regions stain negative.](https://arxiv.org/pdf/2211.14847)


 [21, 22]
- 


Cytokeratin IHC has served as the source of tumour-epithelium masks for H&E in the same way.


[#### 3 Methods  To reduce the overall amount of manual labelling for our automated M/V-Index system, we automatically generated the training data for ...](https://arxiv.org/pdf/2311.08949)


[The IHC map was created by applying color deconvolution and then using the cytokeratin channel to generate a binary mask by first applying a Gaussian ...](https://arxiv.org/pdf/2311.08949)


 [23]
- 


Immunofluorescence registered to H&E did the same job for lymphocyte and plasma-cell classifiers in CellViT++.


[Furthermore, we show that $\text{CellViT}^{{\scriptscriptstyle ++}}$ can leverage immunofluorescence stainings to generate training datasets without t...](https://www.catalyzex.com/paper/cellvit-energy-efficient-and-adaptive-cell)


[- Automatically generated training labels, produced by registering H&E slides with immunofluorescence stains and transferring CellViT++ segmentations ...](https://pith.science/paper/2501.05269)


Manual labels turned out to be the weaker training source in their comparison.


[The automated dataset generation approach surpasses the performance of networks trained on manually labeled data, demonstrating its effectiveness in c...](https://www.catalyzex.com/paper/cellvit-energy-efficient-and-adaptive-cell)


 [12]

## Cellpose and classification

This updates my earlier note.
- 


Four nucleus classes in MoNuSAC H&E served as the test case for a class-predicting retrain of Cellpose-SAM.


[training, a Cellpose-SAM-based model outperformed the winners of the challenge both before and after the deadline, on nearly all types of cells, and s...](https://www.biorxiv.org/content/biorxiv/early/2025/05/01/2025.04.28.651001.full.pdf)


 [15]
- 


A Cellpose maintainer's advice on GitHub leans towards segment-first, classify-separately for some tasks, since class prediction is not what Cellpose is usually used for.


[Depending on your task/data it may be worth using cellpose to get segmentations and then train a separate classifier. I say this because semantic segm...](https://github.com/MouseLand/cellpose/issues/1353)


 [16]
- 


Cellpose-SAM is also the starting point for Classpose, a preprint aimed at H&E cell typing.


[Here, we present Classpose, an easily trainable analog of the Cellpose-SAM model for semantic segmentation.  ](https://www.biorxiv.org/content/10.64898/2025.12.18.695211v1.full)


 [17]

## Protocol I would follow

1. Mask tissue and artefacts, then run pretrained Cellpose on all slides.
2. Build the first batch from many slides: small tiles chosen by embedding clusters, plus tiles retrieved by similarity to a few tumour and tumour-mimic examples.
3. Pre-fill classes from any coarse tumour outline or registered IHC, and correct rather than draw.
4. Train, then add batches ranked by uncertainty with a diversity constraint.
5. If you go segment-then-classify, switch to cell-level selection in embedding space.
6. Keep a randomly sampled, patient-level test set outside all of this.

## Limits of this search

I ran about 18 web queries and read abstracts and excerpts, not full papers, so this is not a systematic review. Sources 10, 11 and 17 are preprints.

## Sources

1. Hacohen et al., "Active Learning on a Budget", ICML 2022: https://arxiv.org/abs/2202.02794
2. "Foundation Model Makes Clustering a Better Initialization for Cold-Start Active Learning": https://arxiv.org/html/2402.02561
3. Qiu et al., "Leveraging Image Captions for Selective Whole Slide Image Annotation", MICCAI 2024: https://arxiv.org/abs/2407.06363
4. Qiu et al., "Adaptive Region Selection for Active Learning in WSI Semantic Segmentation", MICCAI 2023: https://arxiv.org/abs/2307.07168
5. Yang et al., "Suggestive Annotation", MICCAI 2017: https://arxiv.org/pdf/1706.04737
6. "ARA: accurate, reliable and active histopathological image classification", Sci Rep 2019: https://www.nature.com/articles/s41598-019-50587-1
7. "Open-Set Active Learning for Nucleus Detection", IEEE: https://ieeexplore.ieee.org/document/11194140/
8. "Interactive phenotyping with HistomicsML", Sci Rep 2017: https://www.nature.com/articles/s41598-017-15092-3
9. Walker et al., "PatchSorter", npj Digit Med 2024: https://www.nature.com/articles/s41746-024-01150-4
10. "AnnotateAnyCell", bioRxiv 2025: https://www.biorxiv.org/content/10.1101/2025.11.02.686114v2.full
11. "CytoFormer", arXiv 2026: https://arxiv.org/pdf/2608.16718
12. Hörst et al., "CellViT++", arXiv 2501.05269: https://www.alphaxiv.org/overview/2501.05269v1
13. Pachitariu & Stringer, "Cellpose 2.0", Nat Methods 2022: https://www.nature.com/articles/s41592-022-01663-4
14. Cellpose GUI documentation: https://cellpose.readthedocs.io/en/latest/gui.html
15. "Cellpose-SAM", bioRxiv 2025: https://www.biorxiv.org/content/10.1101/2025.04.28.651001v1.full.pdf
16. Cellpose GitHub issue #1353: https://github.com/MouseLand/cellpose/issues/1353
17. "Classpose", bioRxiv 2025: https://www.biorxiv.org/content/10.64898/2025.12.18.695211v1.full
18. Amgad et al., "NuCLS", GigaScience 2022: https://academic.oup.com/gigascience/article/doi/10.1093/gigascience/giac037/6586817
19. Graham et al., "Lizard", ICCV Workshops 2021: https://arxiv.org/pdf/2108.11195
20. Gamper et al., "PanNuke Dataset Extension, Insights and Baselines": https://arxiv.org/pdf/2003.10778
21. "A deep learning model for molecular label transfer" (HEMnet): https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8891271/
22. "Deep Learning-Based Prediction of Molecular Tumor Biomarkers from H&E: A Practical Review": https://pmc.ncbi.nlm.nih.gov/articles/PMC9784641/
23. "Automated Volume Corrected Mitotic Index Calculation… using IHC as Reference Standard": https://arxiv.org/pdf/2311.08949

