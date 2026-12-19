# Learn the drone imagery pipeline, from first pixels to research level

You do not need to master every library before making a map. Work on a small crop, understand one idea, inspect the output, then move up. Keep the same crop and a few manually marked trees so you can compare methods fairly.

## The four kinds of output

| Question | Method | Output | Limitation |
| --- | --- | --- | --- |
| Which pixels look green? | RGB index and threshold | Binary vegetation mask | Green objects may be mistaken for vegetation. |
| How many separate blobs are there? | Morphology and connected components | Labeled regions and areas | Touching crowns become one blob. |
| Where might each tree be? | DeepForest object detection | Bounding box, label, confidence | A box is not the crown boundary. |
| What is each crown's outline? | Watershed or SAMGeo segmentation | Pixel mask or polygon | A plausible outline still needs validation. |

## Level 0 — Python arrays (start here)

**Theory:** An image is a grid of numbers. A color pixel has red, green, and blue values. Understand `shape`, `dtype`, zero-based indexing, slices, axis order, and Boolean comparisons. Rasterio reads `(bands, rows, columns)`; Matplotlib displays RGB as `(rows, columns, 3)`. `transpose(1, 2, 0)` moves the band axis to the end.

**Practice:** Make a 2 × 2 RGB array by hand. Print its shape and each channel. Predict the result of `2 * green - red - blue` for one pixel before running NumPy. Repeat on a 400 × 400 orthomosaic crop.

**Read:** [NumPy for beginners](https://numpy.org/doc/stable/user/absolute_beginners) and [NumPy broadcasting](https://numpy.org/doc/stable/user/basics.broadcasting.html).

**Level up when:** You can explain `rgb[:, :, 1]`, `image[:3]`, `astype(float)`, and why a comparison produces a Boolean mask.

## Level 1 — Georeferenced imagery and drone mapping

**Theory:** Learn pixel resolution, CRS, affine transform, NoData, orthomosaic versus DSM/DTM, and how image overlap affects reconstruction. RGB pixel values are usually display intensities, not calibrated reflectance. Read a raster in windows when it is too large for memory.

**Practice:** Inspect `count`, `shape`, `crs`, `res`, `bounds`, `transform`, and band descriptions with Rasterio. Open the same file in QGIS. Read a small window and locate its corners on the map.

**Read:** [Rasterio quickstart](https://rasterio.readthedocs.io/en/stable/quickstart.html), [windowed reads](https://rasterio.readthedocs.io/en/stable/topics/windowed-rw.html), [ODM documentation](https://docs.opendronemap.org/), and *Remote Sensing Digital Image Analysis* by Richards ([book page](https://link.springer.com/book/10.1007/978-3-030-82327-6)). For drone applications, see *Unmanned Aerial Vehicle: Applications in Agriculture and Environment* ([book page](https://link.springer.com/book/10.1007/978-3-030-27157-2)).

**Level up when:** You can explain what one pixel covers on the ground and convert a pixel row/column to map coordinates.

## Level 2 — RGB vegetation indices and thresholds

**Theory:** Excess Green (ExG) emphasizes green relative to red and blue: `2G - R - B`. A threshold such as `exg > 20` is an experiment, not a universal vegetation law. The original ExG study uses normalized chromatic coordinates; raw 0–255 channels change the numerical scale. RGB ExG is not NDVI, which needs a near-infrared band.

**Practice:** Plot the RGB crop, ExG values, and masks for several thresholds side by side. Manually mark 20 vegetation and 20 background points; count false positives and missed vegetation. Record lighting and shadow failures.

**Read:** [Woebbecke et al. (1995), the ExG source](https://pure.psu.edu/en/publications/color-indices-for-weed-identification-under-various-soil-residue-/) and *Remote Sensing of Vegetation* by Jones and Vaughan ([book page](https://books.google.com/books/about/Remote_Sensing_of_Vegetation.html?id=sTmcAQAAQBAJ)).

**Level up when:** You can justify a threshold from checked examples and explain why it may fail at another site.

## Level 3 — scikit-image: cleaning, labeling, and classic segmentation

**Theory:** A binary mask is a yes/no grid. Morphology removes small foreground objects or fills small holes. Connected-component labeling assigns an ID to each touching region; `regionprops` measures its area and shape. Watershed can split touching regions using markers, but poor markers can over-split or merge crowns. Pixel area becomes square metres only after using the raster's x and y resolution.

**Practice:** On the same crop, compare raw mask, cleaned mask, labeled components, and watershed result. Change the minimum object size and record which real crowns disappear. Count 20 hand-marked trees and compare with the algorithm.

**Read:** [scikit-image examples](https://scikit-image.org/docs/stable/auto_examples/), especially [removing objects](https://scikit-image.org/docs/stable/auto_examples/features_detection/plot_remove_objects.html) and [region measurements](https://scikit-image.org/docs/stable/auto_examples/segmentation/plot_regionprops.html). For deeper theory, read the morphology and segmentation chapters of Gonzalez and Woods, *Digital Image Processing* ([publisher](https://www.pearson.com/en-gb/subject-catalog/p/Gonzalez-Digital-Image-Processing-e-Book-Global-Edition-4th-Edition/P200000004313)). Check the installed scikit-image API: argument names change between versions.

**Level up when:** You can explain why touching crowns count as one component and show an example where watershed helps or fails.

## Level 4 — DeepForest: learned tree detection

**Theory:** A model learns patterns from labeled examples. DeepForest's pretrained tree model outputs bounding boxes and confidence scores. `predict_image` is for a small image; `predict_tile` divides a large orthomosaic into overlapping patches and combines detections. `patch_size` is pixels per patch; `patch_overlap` is the fractional overlap. Compare model predictions with manual labels before treating the count as real.

**Practice:** Run one small RGB crop first. Then use `predict_tile` on the orthomosaic. Inspect 20 high-confidence and 20 low-confidence detections. Record false positives, missed trees, duplicate boxes, and the effect of patch size. DeepForest 2.1.0 does not accept the older `return_plot` argument.

**Read:** [prebuilt models](https://deepforest.readthedocs.io/en/stable/user_guide/02_prebuilt.html), [single-image tutorial](https://deepforest.readthedocs.io/en/stable/getting_started/intro_tutorials/03_use_pretrained_model.html), [large-tile prediction](https://deepforest.readthedocs.io/en/stable/user_guide/16_prediction.html), and the [2.1.0 Python API](https://deepforest.readthedocs.io/en/stable/source/deepforest.html). The model's [Hugging Face page](https://huggingface.co/weecology/deepforest-tree) identifies the weights.

**Level up when:** You can explain a box versus a mask, interpret a confidence score, and report detection errors against hand-checked trees.

## Level 5 — SAMGeo: crown boundaries

**Theory:** Segmentation assigns pixels to an object; instance segmentation distinguishes individual objects. SAMGeo adapts Segment Anything to geospatial imagery. A prompt (point or box) can guide a mask; a DeepForest box can be a starting prompt, but the mask is not automatically a verified tree crown. Preserve CRS and transform when exporting polygons.

**Practice:** Select 10 confirmed DeepForest boxes on one crop. Prompt SAMGeo for masks, overlay each mask on RGB, and manually judge the boundary. Export polygons and compare their areas with hand-drawn crowns. Start with the documented example matching your installed SAMGeo/SAM version; its API and model weights change across releases.

**Read:** [SAMGeo documentation](https://samgeo.gishub.org/), [prompt example](https://samgeo.gishub.org/examples/input_prompts/), and Qiusheng Wu's *GeoAI with Python* ([online book](https://book.opengeoai.org/)). For broader theory, see Szeliski's *Computer Vision: Algorithms and Applications* ([author's book page](https://szeliski.org/Book/)).

**Level up when:** You can distinguish detection boxes, semantic vegetation masks, and individual crown polygons, and identify bad boundaries yourself.

## Level 6 — Hard mode: validation, training, and change over time

**Theory:** Study precision, recall, intersection over union (IoU), annotation quality, spatially separated train/validation/test sites, uncertainty, and domain shift. For tree height, align DSM and DTM before subtraction. For health or drought claims, learn sensor calibration, repeat flight conditions, multispectral/thermal bands, and field measurements. A pretty map is not evidence of accuracy.

**Practice:** Build a small labeled set from more than one site. Compare ExG, scikit-image, DeepForest, and SAMGeo on the same held-out area. Report counts and boundary scores with examples of failure. Only then consider fine-tuning a detector or segmenter, canopy height, or time-series monitoring.

**Read:** *GeoAI with Python* ([online book](https://book.opengeoai.org/)), Szeliski's *Computer Vision* ([book page](https://szeliski.org/Book/)), and Goodfellow, Bengio, and Courville's *Deep Learning* ([free online book](https://www.deeplearningbook.org/)). These are later references; you do not need to finish them before Level 0–4.

**Level up when:** Someone else can reproduce your output and understand its measured error and limitations.

## A simple notebook habit

For every experiment write: **question → input and units → method and parameters → visual check → measured errors → next change**. Save a few representative successes and failures. That habit matters more than collecting library calls.
