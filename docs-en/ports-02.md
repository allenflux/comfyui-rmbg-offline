# RMBG · Node reference

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Image Stitch (RMBG) 🖼️](#node-11) | `AILab_ImageStitch` | 9 / 3 | `IMAGE` · `INT` |
| [Image to List (RMBG)](#node-12) | `AILab_ImageToList` | 1 / 6 | `IMAGE` · `INT` |
| [Image/Mask Converter (RMBG) 🖼️🎭](#node-13) | `AILab_ImageMaskConvert` | 0 / 3 | `IMAGE` · `MASK` |
| [Image/Mask Preview (RMBG) 🖼️🎭](#node-14) | `AILab_Preview` | 0 / 2 | `IMAGE` · `MASK` |
| [Load Image (RMBG) 🖼️](#node-15) | `AILab_LoadImage` | 7 / 0 | `IMAGE` · `MASK` · `INT` |
| [Load Image Advanced (RMBG) 🖼️](#node-16) | `AILab_LoadImageAdvanced` | 8 / 0 | `IMAGE` · `MASK` · `INT` … |
| [Load Image Basic (RMBG) 🖼️](#node-17) | `AILab_LoadImageSimple` | 2 / 0 | `IMAGE` · `MASK` · `INT` |
| [Load Image Batch (RMBG) 🖼️](#node-18) | `AILab_LoadImageBatch` | 6 / 3 | `IMAGE` · `MASK` · `INT` |
| [Mask Combiner (RMBG) 🎭](#node-19) | `AILab_MaskCombiner` | 2 / 3 | `MASK` |
| [Mask Enhancer (RMBG) 🎭](#node-20) | `AILab_MaskEnhancer` | 1 / 6 | `MASK` |

<a name="node-11"></a>

### Image Stitch (RMBG) 🖼️

Workflow ID `AILab_ImageStitch` · Menu `🧪AILab/🖼️IMAGE`

![Image Stitch (RMBG) 🖼️ · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `background_color` | `COLORCODE` | — |
| Required | `image1` | `IMAGE` | Image batch |
| Required | `match_image_size` | `BOOLEAN` | Boolean |
| Required | `max_height` | `INT` | 0 to 16384 |
| Required | `max_width` | `INT` | 0 to 16384 |
| Required | `megapixels` | `FLOAT` | 0.0 to 16.0 |
| Required | `spacing_width` | `INT` | 0 to 512 |
| Required | `stitch_mode` | `COMBO` | Dropdown |
| Required | `upscale_method` | `COMBO` | `nearest-exact` / `bilinear` / `area` / `bicubic` / `lanczos` |
| Optional | `image2` | `IMAGE` | Image batch |
| Optional | `image3` | `IMAGE` | Image batch |
| Optional | `image4` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `WIDTH` | `INT` | Integer |
| Output 3 | `HEIGHT` | `INT` | Integer |

<a name="node-12"></a>

### Image to List (RMBG)

Workflow ID `AILab_ImageToList` · Menu `🧪AILab/🖼️IMAGE`

![Image to List (RMBG) · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `resize_mode` | `COMBO` | Dropdown |
| Optional | `image_1` | `IMAGE` | Image batch |
| Optional | `image_2` | `IMAGE` | Image batch |
| Optional | `image_3` | `IMAGE` | Image batch |
| Optional | `image_4` | `IMAGE` | Image batch |
| Optional | `image_5` | `IMAGE` | Image batch |
| Optional | `image_6` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | List |
| Output 2 | `WIDTH` | `INT` | Integer |
| Output 3 | `HEIGHT` | `INT` | Integer |
| Output 4 | `BATCH_SIZE` | `INT` | Integer |

<a name="node-13"></a>

### Image/Mask Converter (RMBG) 🖼️🎭

Workflow ID `AILab_ImageMaskConvert` · Menu `🧪AILab/🖼️IMAGE`

![Image/Mask Converter (RMBG) 🖼️🎭 · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `image` | `IMAGE` | Image batch |
| Optional | `mask` | `MASK` | Mask |
| Optional | `mask_channel` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |

<a name="node-14"></a>

### Image/Mask Preview (RMBG) 🖼️🎭

Workflow ID `AILab_Preview` · Menu `🧪AILab/🖼️IMAGE`

![Image/Mask Preview (RMBG) 🖼️🎭 · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `image` | `IMAGE` | Image batch |
| Optional | `mask` | `MASK` | Mask |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |

This node can serve as a workflow output.

<a name="node-15"></a>

### Load Image (RMBG) 🖼️

Workflow ID `AILab_LoadImage` · Menu `🧪AILab/🖼️IMAGE`

![Load Image (RMBG) 🖼️ · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `COMBO` | Dropdown |
| Required | `image_path_or_URL` | `STRING` | Text |
| Required | `megapixels` | `FLOAT` | 0.0 to 16.0 |
| Required | `resize_mode` | `COMBO` | Dropdown |
| Required | `scale_by` | `FLOAT` | 0.01 to 8.0 |
| Required | `size` | `INT` | 0 to 16384 |
| Required | `upscale_method` | `COMBO` | `nearest-exact` / `bilinear` / `area` / `bicubic` / `lanczos` |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |
| Output 3 | `WIDTH` | `INT` | Integer |
| Output 4 | `HEIGHT` | `INT` | Integer |

<a name="node-16"></a>

### Load Image Advanced (RMBG) 🖼️

Workflow ID `AILab_LoadImageAdvanced` · Menu `🧪AILab/🖼️IMAGE`

![Load Image Advanced (RMBG) 🖼️ · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `COMBO` | Dropdown |
| Required | `image_path_or_URL` | `STRING` | Text |
| Required | `mask_channel` | `COMBO` | Dropdown |
| Required | `megapixels` | `FLOAT` | 0.0 to 16.0 |
| Required | `resize_mode` | `COMBO` | Dropdown |
| Required | `scale_by` | `FLOAT` | 0.01 to 8.0 |
| Required | `size` | `INT` | 0 to 16384 |
| Required | `upscale_method` | `COMBO` | `nearest-exact` / `bilinear` / `area` / `bicubic` / `lanczos` |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |
| Output 3 | `MASK_IMAGE` | `IMAGE` | Image batch |
| Output 4 | `WIDTH` | `INT` | Integer |
| Output 5 | `HEIGHT` | `INT` | Integer |
| Output 6 | `METADATA` | `STRING` | Text |

<a name="node-17"></a>

### Load Image Basic (RMBG) 🖼️

Workflow ID `AILab_LoadImageSimple` · Menu `🧪AILab/🖼️IMAGE`

![Load Image Basic (RMBG) 🖼️ · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `COMBO` | Dropdown |
| Required | `image_path_or_URL` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |
| Output 3 | `WIDTH` | `INT` | Integer |
| Output 4 | `HEIGHT` | `INT` | Integer |

<a name="node-18"></a>

### Load Image Batch (RMBG) 🖼️

Workflow ID `AILab_LoadImageBatch` · Menu `🧪AILab/🖼️IMAGE`

![Load Image Batch (RMBG) 🖼️ · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `megapixels` | `FLOAT` | 0.0 to 16.0 |
| Required | `path_or_urls` | `STRING` | Text |
| Required | `resize_mode` | `COMBO` | Dropdown |
| Required | `scale_by` | `FLOAT` | 0.01 to 8.0 |
| Required | `size` | `INT` | 0 to 16384 |
| Required | `upscale_method` | `COMBO` | `nearest-exact` / `bilinear` / `area` / `bicubic` / `lanczos` |
| Optional | `batch_size` | `INT` | Integer |
| Optional | `sort_method` | `COMBO` | Dropdown |
| Optional | `start_from` | `INT` | Integer |
| Output 1 | `IMAGE` | `IMAGE` | List |
| Output 2 | `MASK` | `MASK` | List |
| Output 3 | `WIDTH` | `INT` | List |
| Output 4 | `HEIGHT` | `INT` | List |

<a name="node-19"></a>

### Mask Combiner (RMBG) 🎭

Workflow ID `AILab_MaskCombiner` · Menu `🧪AILab/🖼️IMAGE`

![Mask Combiner (RMBG) 🎭 · wiring diagram](../docs-cn/art/node-019.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask_1` | `MASK` | Mask |
| Required | `mode` | `COMBO` | `combine` / `intersection` / `difference` |
| Optional | `mask_2` | `MASK` | Mask |
| Optional | `mask_3` | `MASK` | Mask |
| Optional | `mask_4` | `MASK` | Mask |
| Output 1 | `MASK` | `MASK` | Mask |

<a name="node-20"></a>

### Mask Enhancer (RMBG) 🎭

Workflow ID `AILab_MaskEnhancer` · Menu `🧪AILab/🖼️IMAGE`

![Mask Enhancer (RMBG) 🎭 · wiring diagram](../docs-cn/art/node-020.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask` | `MASK` | Mask |
| Optional | `fill_holes` | `BOOLEAN` | Boolean |
| Optional | `invert_output` | `BOOLEAN` | Boolean |
| Optional | `mask_blur` | `INT` | 0 to 64 |
| Optional | `mask_offset` | `INT` | -64 to 64 |
| Optional | `sensitivity` | `FLOAT` | 0.0 to 1.0 |
| Optional | `smooth` | `FLOAT` | 0.0 to 128.0 |
| Output 1 | `MASK` | `MASK` | Mask |

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)
