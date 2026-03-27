# STM Image Crop Tool

Automatically detect and crop solid-color (unscanned) regions from STM (Scanning Tunneling Microscopy) images.

## Problem

STM images often contain solid-color regions where the probe hasn't scanned the area. These regions can appear on any edge (top, bottom, left, right) and may contain scalebar overlays.

**Before:**

| Unscanned bottom region | Gray borders on sides |
|---|---|
| ![before1](docs/before_bottom.png) | ![before2](docs/before_sides.png) |

**After:** The solid regions are automatically detected and cropped away.

## Algorithm

1. **Row/column analysis**: For each row (or column), compute the median color and check what fraction of pixels are within a tolerance of that median. Rows where >85% of pixels match are "solid".

2. **Block-based scanning**: Scan from each edge inward in blocks of 20 rows/columns. This is robust to scalebar and crosshair overlays that create occasional non-solid rows within the solid region.

3. **Iterative refinement**: Repeat up to 3 times — removing top/bottom edges may reveal left/right solid regions that were previously masked by edge borders.

4. **Safety checks**: Minimum crop threshold (8% of dimension) prevents false positives from thin borders. Never crops more than 90% of any dimension.

## Installation

```bash
pip install numpy Pillow
```

## Usage

```bash
# Crop all images in a directory (recursive)
python crop_solid.py ./stm_images/

# Preview without modifying files
python crop_solid.py ./stm_images/ --dry-run

# Adjust color tolerance (default: 15)
python crop_solid.py ./stm_images/ --tolerance 20

# Adjust minimum crop threshold (default: 8%)
python crop_solid.py ./stm_images/ --min-crop 0.05

# Verbose output
python crop_solid.py ./stm_images/ -v
```

### Options

| Flag | Default | Description |
|------|---------|-------------|
| `--tolerance` | 15 | Max per-channel color deviation from median to count as "same color" |
| `--min-crop` | 0.08 | Minimum crop as fraction of dimension (avoids cropping tiny borders) |
| `--block-size` | 20 | Number of rows/cols grouped into a scanning block |
| `--dry-run` | — | Preview crops without modifying files |
| `-v, --verbose` | — | Print details for each cropped image |

## How It Works

An STM image with an unscanned region might look like this:

```
┌──────────────────────────┐
│ ████ SCAN DATA ████████ │
│ ████████████████████████ │
│ ████████████████████████ │
│                          │  ← solid color (unscanned)
│            ───── 20nm    │  ← scalebar overlay
└──────────────────────────┘
```

The tool detects that the bottom rows are predominantly a single color (ignoring the scalebar, which affects <15% of pixels in those rows) and crops them:

```
┌──────────────────────────┐
│ ████ SCAN DATA ████████ │
│ ████████████████████████ │
│ ████████████████████████ │
└──────────────────────────┘
```

## Performance

- Processes ~30 images/second on a modern CPU
- Tested on a dataset of 30,000+ STM images
- Zero errors on production dataset

## License

MIT
