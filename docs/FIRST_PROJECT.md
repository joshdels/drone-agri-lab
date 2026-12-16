# First project: 29 images to an orthomosaic

## Goal

Use the **mygla** sample to submit a processing task through PyODM, download its assets, and inspect the orthomosaic in QGIS. This guide assumes Docker, uv, and QGIS are installed.

## Prepare

1. Run `uv sync` in the repository root.
2. Extract `data/odm_mygla_dataset-master.zip` into `data/`. The photographs are in `data/odm_mygla_dataset-master/images/`. Avoid submitting thumbnails or previously generated output images.
3. In another terminal, run `docker run --rm -p 3001:3000 opendronemap/nodeodm` and wait for it to start. Host port 3000 is already used by OpenDroneMap WebUI on this machine.
4. Open `http://localhost:3001/info` to confirm that NodeODM responds, then run the connection cell in `01-photogrammetry/02_pyodm_check.ipynb`. If it reports HTTP 404, check that the chosen port serves NodeODM rather than WebUI.

## Submit and download

In a Python notebook using the `.venv` kernel, run:

```python
from pathlib import Path
from pyodm import Node

image_dir = Path("data/odm_mygla_dataset-master/images")
photos = sorted(p for p in image_dir.iterdir() if p.suffix.lower() in {".jpg", ".jpeg"})
assert len(photos) == 29, f"Expected 29 photos, found {len(photos)} in {image_dir}"

node = Node("localhost", 3001)
print(node.info())
task = node.create_task([str(p) for p in photos])
task.wait_for_completion()
result_dir = Path(task.download_assets(str(Path("data/results/mygla"))))
print(result_dir)
print(list(result_dir.rglob("*.tif")))
```

Run the notebook from the repository root, or make `image_dir` an absolute path. Processing can take time and needs enough disk space and memory. If a task fails, inspect its status and logs before changing settings. See the [PyODM documentation](https://pyodm.readthedocs.io/en/stable/) for task options and asset methods.

## Inspect in QGIS

Open the orthomosaic GeoTIFF from the downloaded `odm_orthophoto` assets. Check that it appears in the expected location. In layer properties, note the CRS, pixel size, and extent. Zoom through the image for gaps, seams, blur, and distorted features. Save a brief record of findings and the settings used; this is the evidence for completing roadmap stage 1.
