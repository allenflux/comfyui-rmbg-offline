# RMBG

[简体中文](README.md) · English

## About

Separate subjects from their backgrounds and reuse the resulting masks for compositing, cropping, or local edits.

**Features**

- Choose a segmentation model and background color
- Tune mask blur, edge offset, and sensitivity independently
- Get the processed image, mask, and mask preview together

<details>
<summary>Supported options for common parameters</summary>

- [Load Image (RMBG) 🖼️](docs-en/ports-02.md#node-15) · `resize_mode`  
  `longest_side` · `shortest_side` · `width` · `height`
- [Load Image (RMBG) 🖼️](docs-en/ports-02.md#node-15) · `upscale_method`  
  `nearest-exact` · `bilinear` · `area` · `bicubic` · `lanczos`

</details>

<a name="catalog"></a>

[Browse all 44 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Replace a product photo background</summary>

1. Load a product photo.
2. Separate the subject from its background.
3. Composite a new background using the mask.
4. Compare the product edges.

Nodes · [Load Image (RMBG) 🖼️](docs-en/ports-02.md#node-15) · [Remove Background (RMBG)](docs-en/ports-04.md#node-39) · [Side By Side Compare (RMBG) 🖼️🖼️](docs-en/ports-03.md#node-25)

![Replace a product photo background (Chinese diagram)](docs-cn/art/workflow.svg)

![Load Image (RMBG) 🖼️ wiring diagram](docs-cn/art/node-015.svg)

</details>

<details>
<summary>Extract a color mask</summary>

Match `#4280D4` with a threshold of `4` and `invert` set to `false`.

Example node · [Color to Mask (RMBG) 🎭](docs-en/ports-04.md#node-33)

![Extract a color mask](docs-cn/art/node-033.svg)

</details>

## ComfyUI workflow

[Extract a color mask · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/083-rmbg-color-mask.json)

The preview should measure `64 × 64` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-rmbg-offline@3.3.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Remove Background (RMBG)`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
