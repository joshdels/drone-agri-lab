# Drone Agri Lab

A learning workspace for turning drone photographs into useful agricultural maps. The first goal is to process a small image set with Python and inspect the orthomosaic in QGIS. Later work moves into remote sensing and GeoAI.

## Start here

1. Install [uv](https://docs.astral.sh/uv/), [Docker](https://docs.docker.com/get-docker/), and [QGIS](https://qgis.org/download/).
2. In this repository, run `uv sync` to create the Python environment from `pyproject.toml` and `uv.lock`.
3. Make a NodeODM engine reachable from the host, then keep it running while processing. Either:
   - **Standalone NodeODM:** `docker run --rm -p 4000:3000 opendronemap/nodeodm`, or
   - **Bundled with the WebODM stack** (as in this workspace): in the WebODM `docker-compose.nodeodm.yml`, publish the node with `ports: ["4000:3000"]` instead of `expose: "3000"`, then `docker compose up -d node-odm-1`.
4. Open [`01-photogrammetry/02_pyodm_check.ipynb`](01-photogrammetry/02_pyodm_check.ipynb) in VS Code and select the project's `.venv` kernel. Run its connection check against `localhost:4000`. A successful Python import alone does not confirm that NodeODM is running; a 404 from `node.info()` usually means you pointed PyODM at the WebODM web UI instead of a NodeODM engine (see below).

### WebODM is not NodeODM

These are two different services, and PyODM talks only to **NodeODM**:

- **NodeODM** is the processing engine's API. PyODM submits tasks to it and downloads results. It answers `GET /info` with JSON. In this workspace it is published on host port **4000**.
- **WebODM** is a full browser application (webapp + worker + database + task broker) for managing projects and nodes by hand. Its UI runs on host port **3000**. It has no bare `/info` route, so pointing PyODM at it returns a **404**. WebODM *bundles its own NodeODM* internally — by default that engine is only reachable inside Docker's network, which is why it must be published to the host before PyODM can use it.
5. Follow the [first-project guide](docs/FIRST_PROJECT.md) to process the **mygla** images and open the orthomosaic in QGIS.

The project currently requires Python 3.15 or newer and uses [PyODM](https://pyodm.readthedocs.io/en/stable/) as its Python dependency. Processing happens in NodeODM, so Python alone cannot create an orthomosaic.

## What the tools do

| Tool | Role |
| --- | --- |
| [ODM](https://docs.opendronemap.org/) | Photogrammetry engine that reconstructs maps and models from overlapping images. |
| [NodeODM](https://github.com/OpenDroneMap/NodeODM) | Server that exposes the ODM engine through an API (host port 4000 here). PyODM talks to this. |
| [PyODM](https://pyodm.readthedocs.io/en/stable/) | Python client for submitting tasks to NodeODM and downloading results. |
| [WebODM](https://github.com/OpenDroneMap/WebODM) | Separate full web app for managing processing by hand (host port 3000 here). It bundles its own NodeODM and is **not** the same service PyODM connects to. Not needed for the Python milestone. |
| [QGIS](https://qgis.org/) | Desktop GIS for inspecting and analyzing the resulting GeoTIFF. |

Image coordinates help place a result on a map, but their accuracy depends on the source GPS and any ground control or RTK/PPK data. Do not treat the output as survey grade without checking it.

## Repository

| Path | Purpose |
| --- | --- |
| `01-photogrammetry/` | Starter notebooks and Python processing experiments. |
| `02-remote-sensing/` | Planned raster, vegetation index, and field analysis work. |
| `03-geoai/` | Planned tree counting and model experiments. |
| `data/` | Local input and generated data; ignored by Git. |
| [`docs/ROADMAP.md`](docs/ROADMAP.md) | Learning stages, practice tasks, and completion checks. |

## Learning path

**Photogrammetry → remote sensing → GeoAI → a repeatable customer workflow.** See the [roadmap](docs/ROADMAP.md) for what to learn and build at each stage. The immediate milestone is: submit all 29 **mygla** photographs with PyODM, download the resulting orthomosaic, and inspect it in QGIS.

### Books and formula references

Read these alongside the Python exercises in [`docs/GOALS.md`](docs/GOALS.md):

New to the theory? Follow the [beginner-to-hard-mode learning path](docs/LEARNING_PATH.md) for short explanations, practical exercises, official DeepForest, scikit-image, and SAMGeo references, and a check before each level up. The [roadmap](docs/ROADMAP.md) tracks the milestones.

| Resource | Use it to understand |
| --- | --- |
| [Richards, *Remote Sensing Digital Image Analysis*](https://link.springer.com/book/10.1007/978-3-030-82327-6) | Raster bands, image classification, and remote sensing analysis. |
| [Jones and Vaughan, *Remote Sensing of Vegetation*](https://books.google.com/books/about/Remote_Sensing_of_Vegetation.html?id=sTmcAQAAQBAJ) | How vegetation interacts with light and what vegetation indices can tell you. |
| [*Unmanned Aerial Vehicle: Applications in Agriculture and Environment*](https://link.springer.com/book/10.1007/978-3-030-27157-2) | Drone image processing and agricultural applications. |
| [Gonzalez and Woods, *Digital Image Processing*](https://www.pearson.com/en-gb/subject-catalog/p/Gonzalez-Digital-Image-Processing-e-Book-Global-Edition-4th-Edition/P200000004313) | Thresholding, masks, morphology, segmentation, and connected objects. |
| [Woebbecke et al. (1995), *Color indices for weed identification*](https://pure.psu.edu/en/publications/color-indices-for-weed-identification-under-various-soil-residue-/) | The original study behind the Excess Green (ExG) RGB vegetation index. |

In Python, `exg = 2 * green - red - blue` calculates a score for every pixel. `exg > 20` applies an **example threshold**, not a universal cutoff. Inspect a small image crop and compare the mask with visible vegetation before choosing a value. The original ExG formulation uses normalized RGB chromatic coordinates, so check a source's channel definitions and value scale before comparing its thresholds with raw 0–255 image values.

## Sample images and references

The [ODMdata collection](https://github.com/OpenDroneMap/ODMdata) lists **mygla** (29 images) as a good starter set. A `mygla` archive is already present under the Git-ignored `data/` folder; extract it there before running the first project. After that, use **mf_old_orchard** for agricultural imagery and a multispectral set only when you reach the remote sensing stage. Check dataset terms and image metadata before using any sample data in customer deliverables.

- [ODM documentation](https://docs.opendronemap.org/)
- [NodeODM project and setup](https://github.com/OpenDroneMap/NodeODM)
- [PyODM examples](https://pyodm.readthedocs.io/en/stable/)
- [ODMdata sample collection](https://github.com/OpenDroneMap/ODMdata)

## Current status

This is a learning repository. PyODM now connects to the NodeODM engine on host port 4000 (`node.info()` returns the node's version and resources). The end-to-end processing milestone — submitting the **mygla** set and inspecting the orthomosaic in QGIS — has not yet been recorded as complete.
