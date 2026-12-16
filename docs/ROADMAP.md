# Learning roadmap

Work through the stages in order. Keep a short note for each experiment: input dataset, processing settings, output files, what looked wrong, and what you changed.

| Stage | Learn | Build | Done when |
| --- | --- | --- | --- |
| 1. Photogrammetry basics | Image overlap, camera positions, ground sampling distance, coordinate reference systems, orthomosaics, point clouds, DEMs. | Process the 29-image **mygla** set with PyODM and NodeODM. | You can download an orthomosaic and explain its extent, CRS, resolution, and visible artifacts in QGIS. |
| 2. Reliable processing | Task states, logs, processing options, data organization, failed runs. | Make the first run repeatable with a script or well documented notebook. Try one setting change and compare outputs. | A fresh run produces the expected files and you can diagnose a failed task from its logs. |
| 3. Agricultural remote sensing | Reflectance versus RGB values, multispectral bands, vegetation indices, raster masking, field boundaries, and validation. | Process **mf_old_orchard**; then use a suitable multispectral sample for an index map. | You can state which bands and calibration steps an index needs and avoid claiming crop health from an unvalidated image alone. |
| 4. GeoAI | Label quality, train/validation splits by location, false positives, spatial error, and model evaluation. | Count trees or detect field features on imagery with labeled examples. | You can compare predictions with manually checked ground truth and report error, not only a visual result. |
| 5. Customer workflow | Accuracy requirements, repeatability, quality review, deliverable formats, and provenance. | Package orthomosaic, map, metadata, settings, and a short limitations note for one example site. | Another person can understand how the result was produced and whether it is fit for their decision. |

## Next three sessions

1. **Connect:** Start NodeODM on host port 3001, run the PyODM notebook, and confirm `http://localhost:3001/info` responds. Port 3000 on this machine serves WebUI, whose dashboard is not the NodeODM API.
2. **Process:** Extract **mygla**, submit its 29 photos, wait for completion, and download the assets. Follow [First project](FIRST_PROJECT.md).
3. **Inspect:** Open the orthomosaic in QGIS. Record its CRS, pixel size, footprint, missing areas, seams, and any alignment concerns.

## Questions to answer as you go

- What does each image's GPS location contribute to the reconstruction?
- Why does image overlap matter, and what happens when it is weak?
- What is the difference between an orthomosaic, a DSM, and a point cloud?
- Which claims can be supported by RGB imagery, and which require calibrated multispectral measurements or field observations?
- What accuracy does the intended customer decision require?
