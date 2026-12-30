# PalletShift

**A synthetic dataset for domain-incremental object detection: five rendered domains of pallet-handling scenes, 10,000 images, 13,998 bounding boxes, one class.**

[![Dataset DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25706183.svg)](https://doi.org/10.5281/zenodo.25706183)
[![Licence: CC BY 4.0](https://img.shields.io/badge/licence-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![arXiv](https://img.shields.io/badge/arXiv-2612.37957-b31b1b.svg)](https://arxiv.org/abs/2612.37957)

![One image from each of the five domains](assets/domains_grid.jpg)

PalletShift was built to study domain-incremental object detection, where the set of classes stays fixed and the acquisition conditions change. Each of the five domains fixes a level of three factors (illumination, occlusion and environment) as a real deployment condition would, and every domain has the same number of images, so a sequence of domains is never also a sequence of growing or shrinking amounts of data.

PalletShift was introduced in the paper [*Ordering Matters: Domain Sequence Outweighs Methods Choice in Continual Object Detection*](https://arxiv.org/abs/2612.37957).

> **Download:** the images and annotations are on Zenodo, <https://doi.org/10.5281/zenodo.25706183> (about 7 GB).

## At a glance

| | |
|---|---|
| Images | 10,000: 5 domains × 2,000 |
| Bounding boxes | 13,998 |
| Classes | 1 (`pallet`) |
| Image size and format | 1920 × 1080, JPEG |
| Rendering | Unreal Engine 5.7.4 (Movie Render Queue) |
| Annotation formats | COCO (JSON) and YOLO (TXT) |
| Boxes | amodal, axis-aligned, clipped to the frame |
| Per-image metadata | camera view, pallet model, surfaces, stack height |

## Domains

| Domain | Illumination | Occlusion | Stacking | Surfaces | Background | Camera views |
|---|---|---|---|---|---|---|
| **D1** clean indoor | Uniform (8.0) | None | None | 3 walls, 3 floors | Walls | pocket, overhead, surveillance |
| **D2** moderate indoor | Directional (5.0) | 5–35% | None | 3 walls, 3 floors | Shelving, 4 sides | pocket, overhead, surveillance |
| **D3** hard indoor | Lateral, one side (3.0) | 15–60% | 2–3 pallets, p = 0.75 | 3 walls, 3 floors | Shelving, 4 sides | pocket, overhead, surveillance |
| **D4** simple outdoor | Open sky | None | None | 3 grounds | Sky, short grass | overhead, surveillance |
| **D5** hard outdoor | Low sun, long shadows | 15–60%, vegetation | 2–5 pallets, p = 0.75 | 3 grounds | Trees, 0–5 boxes, grass | pocket, overhead, surveillance |

- The three indoor domains are set in an enclosed storage room. Their light intensities are given in parentheses, in Unreal Engine units.
- Occlusion is the fraction of the projected area of a pallet covered by an occluder, measured in screen space and capped at 35% in the pocket view.
- Stacking applies to the pocket and overhead views only: seen from nearly overhead, a stack hides itself.
- D4 has no pocket view on purpose. At fork height the camera would sit inside the grass, which would make D4 an occluded domain. Its grass is clutter, not occlusion.
- Difficulty grows within each environment, from D1 to D3 indoors and from D4 to D5 outdoors. D4 is kept easy on purpose, so that the change of environment is not confounded with a further increase in difficulty. D1 has the fewest sources of difficulty, which does not make it the easiest domain in practice: a dark wall on a dark floor gives a low-contrast image.

**Camera views**, drawn in equal proportion:

- `pocket`: 0.4–1.2 m above the ground, like the fork-level camera of a forklift;
- `overhead`: elevation between 20° and 60°;
- `surveillance`: elevation between 65° and 85°.

**Pallet models:** one wooden and two plastic (blue and red), used in every domain.

The domains are separable in appearance. A linear classifier on ResNet50 embeddings of 400 images per domain assigns an image to its own domain with an accuracy of 0.92 (chance: 0.20). Every pair of domains is separated with an accuracy of at least 0.98, except D2 and D3 (0.80), which share the room, the shelving and the objects and differ only in illumination and occlusion.



![Sample images from D1 to D5, three per domain](assets/domains_examples.jpg)

## Statistics

| Domain | Images | Boxes | Boxes per image | Stack heights (`n_levels`: images) |
|---|---:|---:|---:|---|
| D1 | 2,000 | 2,000 | 1.00 | — |
| D2 | 2,000 | 2,000 | 1.00 | — |
| D3 | 2,000 | 3,496 | 1.75 | 1: 975, 2: 554, 3: 471 |
| D4 | 2,000 | 2,000 | 1.00 | — |
| D5 | 2,000 | 4,502 | 2.25 | 1: 1,007, 2: 247, 3: 234, 4: 261, 5: 251 |
| **Total** | **10,000** | **13,998** | **1.40** | |

Every image contains at least one pallet. No box is narrower than 229 px or shorter than 27 px, and the smallest area is 6,698 px². There are therefore no small objects in the COCO sense (area below 32²), and COCO evaluation reports `AP_small` as −1.

## Download and layout

The Zenodo record holds:

| File | Content | Size |
|---|---|---:|
| `D1.zip` … `D5.zip` | images, YOLO labels and `manifest.csv` of one domain | 0.9–2.1 GB each |
| `annotations.zip` | COCO annotations, one file per domain | < 1 MB |
| `README.md` | this documentation | |

Put all the files in one folder and unzip them there:

```bash
cd PalletShift
unzip '*.zip'
```

```
PalletShift/
├── D1/
│   ├── images/          2,000 JPEG images
│   ├── labels/          2,000 YOLO label files
│   └── manifest.csv     scene parameters of every image
├── D2/ … D5/
└── annotations/
    ├── D1.json          COCO annotations of D1
    └── D2.json … D5.json
```

The dataset has no fixed split: every image is annotated, and each experiment can divide the domains as it needs.

Images are named `D<d>_<pallet>_<wall>_<floor>_<index>.jpg` in D1–D3 and `D<d>_<pallet>_<ground>_<index>.jpg` in D4–D5, with the indices used in `manifest.csv`:

- pallet: 0 `wood`, 1 `plastic_blue`, 2 `plastic_red`;
- wall: 0 `white`, 1 `green`, 2 `beige`;
- floor: 0 `white_concrete`, 1 `black_tiles`, 2 `wooden`;
- ground: 0 `grass`, 1 `dirt`, 2 `pavement`.

## Annotations

### COCO

`annotations/D<n>.json` holds the 2,000 images of domain D*n* and their boxes.

- One category, `{"id": 1, "name": "pallet", "supercategory": "pallet"}`; id 0 is left for the background.
- `bbox` is `[x, y, width, height]` in pixels from the top-left corner, `area` is `width × height`, `iscrowd` is 0, and `segmentation` is empty because the dataset has boxes only.
- `file_name` is relative to the dataset root, e.g. `D1/images/D1_0_0_0_00000.jpg`.
- Ids are unique across the five files, so they can be merged. Image id = domain × 100,000 + rank of the image in its domain; annotation id = image id × 100 + position of the box.
- Each image also carries its scene metadata, which COCO tools ignore:

| Field | Domains | Values |
|---|---|---|
| `domain` | all | `D1` … `D5` |
| `view_mode` | all | `pocket`, `overhead`, `surveillance` |
| `pallet_name` | all | `wood`, `plastic_blue`, `plastic_red` |
| `wall_name` | D1–D3 | `white`, `green`, `beige` |
| `floor_name` | D1–D3 | `white_concrete`, `black_tiles`, `wooden` |
| `shelf_side` | D2–D3 | `north`, `south`, `east`, `west`: the side of the room with the shelving |
| `ground_name` | D4–D5 | `grass`, `dirt`, `pavement` |
| `n_levels` | D3, D5 | number of pallets in the stack; 1 is a single pallet |

### YOLO

`labels/<image>.txt` has one line per box, `0 x_center y_center width height`, normalised to [0, 1]; class 0 is `pallet`. The YOLO and COCO files describe the same boxes. The `images/` and `labels/` folders follow the layout Ultralytics expects, so a `data.yaml` can point straight at them.

### What a box covers

Each box is the axis-aligned envelope of the eight projected corners of a pallet, clipped to the frame, and is computed from the scene geometry. Boxes are **amodal**: an occluded pallet keeps its full box, and each pallet of a stack has its own. Occlusion changes the appearance of an object, never its label.

## Loading

**pycocotools**

```python
from pathlib import Path
from pycocotools.coco import COCO

root = Path("PalletShift")
coco = COCO(str(root / "annotations" / "D1.json"))
image = coco.loadImgs(coco.getImgIds()[0])[0]
boxes = [a["bbox"] for a in coco.loadAnns(coco.getAnnIds(imgIds=image["id"]))]
print(root / image["file_name"], image["view_mode"], boxes)
```

**torchvision**

```python
from torchvision.datasets import CocoDetection

dataset = CocoDetection(root="PalletShift", annFile="PalletShift/annotations/D1.json")
image, targets = dataset[0]
```

## Generation

The scenes were built and rendered in Unreal Engine 5.7.4 through its Python API and the Movie Render Queue, at 1920 × 1080, as PNG files later converted to JPEG at quality 95. Bounding boxes are generated automatically from the 3D scene geometry, which ensures consistent annotations across all images. The 3D assets, most of them from Fab plus the Unreal Engine Starter Content, are not redistributed.

## Intended use 

PalletShift is meant for:

- domain-incremental (continual) object detection, including the effect of the order of the domains;
- domain adaptation and generalisation across controlled acquisition conditions;
- experiments on synthetic-to-real transfer for pallet detection.

## Licence

PalletShift is released under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) licence.

## Citation

If you use PalletShift, please cite:

```bibtex
@misc{duarte2026orderingmattersdomainsequence,
      title={Ordering Matters: Domain Sequence Outweighs Methods Choice in Continual Object Detection},
      author={Daniela Duarte and Hugo Proença},
      year={2026},
      eprint={2612.37957},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2612.37957},
}
```
