# Exoplanets in the Galaxy 3D

## Overview

Thousands of exoplanets have been discovered, most of them not so far from the Sun considering the galactic scale. This distribution is mostly because the methods used for detection can more easily detect exoplanets close to us or exoplanets with certain characteristics, not because all exoplanets are really distributed close to us. Curious about what area of our Galaxy we were able to map for exoplanets, I made this interactive visualization. You may see that, until now, we just mapped a very small region of our Galaxy.

There have been <!--EXOPLANETS-->6473<!--EXOPLANETS--> exoplanets discovered around <!--STARS-->4865<!--STARS--> stars. But only <!--SDIST-->4837<!--SDIST--> of those stars have had their distances to us determined, totaling <!--PDIST-->6445<!--PDIST--> exoplanets in the visualization.

Access the interactive visualization in your browser going to [https://ferdesmello.github.io/exoplanets-in-the-galaxy-3d/](https://ferdesmello.github.io/exoplanets-in-the-galaxy-3d/) or clicking on the image below.

Also, the files are being update monthly with the newly discovered exoplanets in the [exoplanet archive](https://exoplanetarchive.ipac.caltech.edu/).

Date of the last (automatic) update: <!--LAST_UPDATE-->2026-12-03<!--END_LAST_UPDATE-->

![Update Exoplanet Data](https://github.com/ferdesmello/exoplanets-in-the-galaxy-3d/actions/workflows/update.yml/badge.svg)

[![Interactive visualization](./images/Visualization.jpg)](https://ferdesmello.github.io/exoplanets-in-the-galaxy-3d)

## Repository structure

```text
├──.github/
│  └──workflows/
│         update.yml               # Github actions to automatize deployments
├──data/                           # Where all the data donwloaded, reduced and transformed is stored
├──images/                         # Where the image assets used or created are stored
├──data_transformer.py             # Transforms the data to the format and coordinates to be used
├──exoplanets_in_the_galaxy_3d.nb  # The original notebook. Creates transparent asset image
├──exoplanet_data.py               # Connects to the API to donwload exoplanet data
├──favicon.ico
├──flat_maps.py                    # Makes simples face-on and edge-on maps of the exoplanets in the galaxy
├──index.html                      # The static page
├──LICENSE
├──README.md
└──requirements.txt
````
  
## What the code does

The scripts and notebooks are intended to be run from the repository root, because their input and output paths are relative to it.

### Refresh the exoplanet data

Install the Python dependencies, then run the data pipeline:

```bash
python -m pip install -r requirements.txt
python exoplanet_data.py
python flat_maps.py
python data_transformer.py
```

`exoplanet_data.py` downloads the current planetary-system data from the [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu/), keeps entries with known distances, converts their galactic positions to Cartesian coordinates, and writes the text data described below. It also updates the counts and update date in this README.

`flat_maps.py` overlays the planets on two static galaxy maps. Its face-on background is the Gaia image `images/The_best_Milky_Way_map_by_Gaia_small.jpg`; its edge-on background is `images/Milky_Way_edge_on.jpg`. It writes `images/MW_fo_dots_gaia.jpg` and `images/MW_eo_dots.jpg`.

`data_transformer.py` converts the coordinate text files into JSON. The interactive page currently reads `data/exoplanets_coordinates_methods.json`.

These are also the three commands run by the monthly GitHub Actions workflow in `.github/workflows/update.yml`.

### Build the 3D galaxy images

The current 3D artwork is Gaia-based. Open `exoplanets_in_the_galaxy_3d_gaia.nb` in [Mathematica](https://www.wolfram.com/notebooks/) and evaluate its cells from the repository root to regenerate the transparent galaxy PNGs in `images/`. The website also uses the additional Gaia textures listed below.

`exoplanets_in_the_galaxy_3d.nb` is the older notebook for the previous galaxy artwork. It is retained for reference; it does not generate the current Gaia-based website assets.

### Run the visualization locally

After the data JSON and required image assets are present, start a static server from the repository root:

```bash
python -m http.server 8000
```

Open `http://localhost:8000` in a browser. The visualization loads data and images from the local `data/` and `images/` folders; opening `index.html` directly as a file may prevent those requests from working.

## Data files

All generated data files are in `data/`.

| File | Created by | Contents and use |
| --- | --- | --- |
| `exoplanets_coordinates.txt` | `exoplanet_data.py` | One space-separated X, Y, Z position per planet with a known distance. Used by `flat_maps.py` and `data_transformer.py`. |
| `exoplanets_coordinates_methods.txt` | `exoplanet_data.py` | Semicolon-separated X, Y, Z position and discovery method. Converted to JSON; the interactive page reads the JSON version. |
| `exoplanets_coordinates_l_b.txt` | `exoplanet_data.py` | Space-separated galactic longitude and latitude. Used by `flat_maps.py` for the edge-on map. |
| `exoplanets_coordinates.json` | `data_transformer.py` | JSON array of X, Y, Z positions, converted from `exoplanets_coordinates.txt`. Available for consumers that need coordinates without discovery methods. |
| `exoplanets_coordinates_methods.json` | `data_transformer.py` | JSON array of X, Y, Z positions and discovery-method labels, with the Sun added as a reference point. This is the data file loaded by `index.html`. |
| `last_update.txt` | `exoplanet_data.py` and the update workflow | Date of the latest data refresh. The page reads this file to show the update date. |

## Image files

All image assets are in `images/`. The Gaia-based 3D page uses the `_gaia` galaxy, mask, and sprite assets; older artwork and work files are retained but are not used by the current page.

| File | Purpose and use |
| --- | --- |
| `Artist's_impression_of_the_Milky_Way_gna.jpg` | Older, non-Gaia galaxy artwork retained for the legacy Mathematica notebook; not used by the current page. |
| `Artist's_impression_of_the_Milky_Way_gna_annotated.jpg` | Annotated version of the older artwork, retained for the legacy notebook. |
| `MW_eo_dots.jpg` | Generated edge-on map with exoplanet positions; output of `flat_maps.py`. |
| `MW_fo_dots_gaia.jpg` | Generated Gaia-based face-on map with exoplanet positions; output of `flat_maps.py`. |
| `MW_nebula_mask_small_gaia.png` | Small Gaia-based nebula mask loaded by `index.html` as a texture for the 3D nebula effect. |
| `MW_transparent_annotated_gaia.png` | Full-size annotated transparent Gaia galaxy image used by the page when galaxy annotations are enabled on larger screens. |
| `MW_transparent_annotated_preview_gaia.png` | Preview version of the annotated Gaia galaxy, preloaded and displayed while the full-size image is prepared. |
| `MW_transparent_annotated_small_gaia.png` | Smaller annotated Gaia galaxy image used on mobile screens. |
| `MW_transparent_gaia.png` | Full-size transparent Gaia galaxy image used by the page when annotations are off on larger screens. |
| `MW_transparent_preview_gaia.png` | Preview version of the unannotated Gaia galaxy, preloaded and displayed while the full-size image is prepared. |
| `MW_transparent_small_BW_gaia.png` | Small black-and-white Gaia image used by `index.html` as the height map for the 3D galaxy shape. |
| `MW_transparent_small_gaia.png` | Smaller transparent Gaia galaxy image used on mobile screens when annotations are off. |
| `Milky_Way_edge_on.jpg` | Edge-on galaxy background used by `flat_maps.py` and both Mathematica notebooks. |
| `Nebula mask gaia.af` | Editable Gaia nebula-mask project file; a source/work file, not loaded by the page. |
| `The_best_Milky_Way_map_by_Gaia.jpg` | Full-size Gaia source artwork used by the current Mathematica notebook to build the 3D galaxy image. |
| `The_best_Milky_Way_map_by_Gaia_labelled.jpg` | Annotated Gaia source artwork used by the current Mathematica notebook for the labelled 3D image. |
| `The_best_Milky_Way_map_by_Gaia_labelled_small.jpg` | Smaller annotated Gaia source artwork used by the current Mathematica notebook. |
| `The_best_Milky_Way_map_by_Gaia_small.jpg` | Smaller Gaia source artwork used by `flat_maps.py` and the current Mathematica notebook. |
| `Visualization.jpg` | Static thumbnail linked to the live visualization near the top of this README. |
| `fuzzy_circle.psd` | Editable sprite artwork file retained in the image folder; not loaded by the current page. |
| `fuzzy_circle_gaia.png` | Sprite texture loaded by `index.html` for the 3D nebula and planet-halo effects. |

The current Gaia galaxy artwork is from [ESA's Gaia Milky Way map](https://www.esa.int/media/the-best-milky-way-map-by-gaia). The edge-on image is from [ESO](https://www.eso.org/public/images/eso0932a/). The older galaxy illustrations came from [ESO image eso1339g](https://www.eso.org/public/images/eso1339g/) and [ESO image eso1339e](https://www.eso.org/public/images/eso1339e/).

For information about the archive query and its returned columns, see the [Exoplanet Archive documentation](https://exoplanetarchive.ipac.caltech.edu/applications/DocSet/index.html?doctree=/docs/docmenu.xml&startdoc=item_1_01), [TAP guide](https://exoplanetarchive.ipac.caltech.edu/docs/TAP/usingTAP.html), and [planetary-systems table column reference](https://exoplanetarchive.ipac.caltech.edu/docs/API_PS_columns.html).
