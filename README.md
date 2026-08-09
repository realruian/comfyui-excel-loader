# 📊 ComfyUI Excel Loader

[English](README.md) | [简体中文](README.zh-CN.md)

Load embedded images and text directly from Excel `.xlsx` files into ComfyUI.

![ComfyUI Excel Loader workflow](./Snipaste_2025-11-21_20-10-07.png)

## Overview

ComfyUI Excel Loader is a custom node for batch-generation workflows. It reads an image pasted or inserted into an Excel cell together with text from another cell in the same row.

Unlike path-based loaders, it extracts the embedded image from the workbook itself, so a spreadsheet can act as the source of truth for prompts and reference images without a separate folder of file paths.

## Features

- **Embedded image extraction** — reads images stored inside `.xlsx` cells through `openpyxl-image-loader`.
- **Text and image in one row** — returns a ComfyUI `IMAGE` and `STRING` from configurable columns.
- **Path-free spreadsheet workflow** — avoids maintaining image paths next to planning data.
- **Batch-friendly row index** — connect `row_index` to a Primitive node configured to increment through the sheet.
- **Safe empty-cell behavior** — returns a 512×512 black placeholder when an image is missing or cannot be decoded.

## Installation

Clone the repository into ComfyUI's `custom_nodes` directory:

```bash
cd /path/to/ComfyUI/custom_nodes
git clone https://github.com/realruian/comfyui-excel-loader.git
```

Install the package-specific dependencies inside the same Python environment used by ComfyUI:

```bash
cd comfyui-excel-loader
python -m pip install -r requirements.txt
```

Restart ComfyUI. The node appears as **Excel Embedded Image Loader** in the **Excel** category.

## Usage

1. Create an `.xlsx` workbook.
2. Put prompt text in one column, for example column `A`.
3. Paste or insert images into another column, for example column `B`.
4. Add **Excel Embedded Image Loader** in ComfyUI.
5. Provide the absolute workbook path and select the row and columns to read.

Keep each image within the intended cell boundaries so the workbook anchors it to the expected row.

### Inputs

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `excel_path` | String | Empty | Absolute path to the `.xlsx` workbook |
| `row_index` | Integer | `2` | Row to read, starting from `1` |
| `image_column` | String | `B` | Column containing the embedded image |
| `text_column` | String | `A` | Column containing text |

### Outputs

| Output | Type | Description |
| --- | --- | --- |
| `image` | `IMAGE` | Embedded image as a ComfyUI image tensor, or a black placeholder |
| `text` | `STRING` | Cell value converted to text; empty when the cell has no value |

## Batch processing

Convert `row_index` to an input and connect a Primitive node configured to increment. Each queued iteration can then read the next spreadsheet row while keeping the same workbook and column settings.

## Repository layout

```text
__init__.py       ComfyUI node registration
nodes.py          Excel reading and image conversion logic
requirements.txt Python dependencies specific to this node
```

## License

[MIT](LICENSE)
