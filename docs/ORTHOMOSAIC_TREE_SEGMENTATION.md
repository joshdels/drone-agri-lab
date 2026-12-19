# Orchard tree segmentation pipeline

This practice runs in [`02-remote-sensing/orthomosaic.ipynb`](../02-remote-sensing/orthomosaic.ipynb). It uses the RGB orthomosaic `elies_rgb.tif`. Band 4 is alpha, so this image cannot be used to calculate NDVI.

```mermaid
flowchart TD
    A[RGB orthomosaic] --> B[Crop orchard: orchard]
    B --> C[Convert RGB to grayscale: gray]
    C --> D[Subtract small blur from broad blur: dark_blob_score]
    D --> E[Find local dark peaks: shadow_peaks]
    E --> F[Shift points toward canopies: centres]
    F --> G[Number each centre: markers]
    G --> H[Restrict to nearby, sufficiently bright pixels: candidate_pixels]
    H --> I[Marker controlled watershed: tree_labels]
    I --> J[Overall candidate crown mask: tree_labels greater than 0]
    I --> K[Individual numbered crown zones and centre overlay]
```

## What each stage does

1. **Crop:** Pixel bounds `y0:y1` and `x0:x1` isolate the orchard and exclude the road. The upper bound includes the first tree row, which was clipped by the earlier crop. These bounds are specific to this raster.
2. **Find dark peaks:** `dark_blob_score` compares a broad Gaussian blur (`sigma=35`) with a smaller one (`sigma=9`). `peak_local_max` finds separated local maxima. Here, those peaks land on tree shadows.
3. **Place target points:** `shadow_to_canopy_pixels=28` moves each peak downward in image rows. The shifted points, `centres`, are candidate canopy centres. This direction and distance follow the shadows in this particular image.
4. **Create markers and a mask:** Each centre receives a unique integer in `markers`. `candidate_pixels` keeps pixels within `crown_radius_pixels=32` of a centre and with grayscale brightness above `0.22`. The brightness check suppresses very dark shadow pixels; it can also remove dark foliage.
5. **Watershed:** `watershed(-gaussian_filter(gray, sigma=4), markers, mask=candidate_pixels)` grows a separate labelled zone from each marker. `tree_labels == 0` is background; positive values identify proposed tree zones.
6. **Review:** `overall_crowns = tree_labels > 0` combines every proposed region into one mask. The separate coloured label view distinguishes individual zones; cyan dots show candidate centres and red lines show boundaries on the RGB crop. Compare both with the image. A detection count is not a verified tree count, and these zones are not precise crown polygons.

## Adjusting the result

- If points still fall on shadows, adjust `shadow_to_canopy_pixels` after checking shadow direction in the RGB crop.
- If nearby trees merge or extra points appear, adjust `min_distance` and `threshold_abs` in `peak_local_max`.
- If zones include shadows or cut off foliage, adjust `crown_radius_pixels` and the `gray > 0.22` threshold, then inspect the overlay again.

For a different image or flight lighting, reselect the orchard crop and recalibrate these values. The method is an image-specific practice exercise, not a general tree crown model.
