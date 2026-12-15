# RMBG · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Reference Latent Mask (RMBG) 🖼️🎭](#node-1) | `AILab_ReferenceLatentMask` | 6 / 0 | `CONDITIONING` · `LATENT` · `MASK` |
| [Canvas (RMBG)](#node-2) | `AILab_Canvas` | 6 / 2 | `IMAGE` · `MASK` |
| [Crop To Object (RMBG) 🖼️🎭](#node-3) | `AILab_CropObject` | 0 / 3 | `IMAGE` · `MASK` |
| [IC LoRA Concat (RMBG) 🖼️🎭](#node-4) | `AILab_ICLoRAConcat` | 3 / 3 | `IMAGE` · `MASK` · `INT` |
| [Image and Mask to List (RMBG)](#node-5) | `AILab_ImageMaskToList` | 1 / 12 | `IMAGE` · `MASK` · `INT` |
| [Image Combiner (RMBG) 🖼️](#node-6) | `AILab_ImageCombiner` | 7 / 1 | `IMAGE` · `INT` |
| [Image Compare (RMBG) 🔀🖼️](#node-7) | `AILab_ImageCompareView` | 4 / 0 | `IMAGE` · `MASK` |
| [Image Crop (RMBG) 🖼️](#node-8) | `AILab_ImageCrop` | 7 / 0 | `IMAGE` |
| [Image Preview (RMBG) 🖼️](#node-9) | `AILab_ImagePreview` | 1 / 0 | `IMAGE` |
| [Image Resize (RMBG) 🖼️🎭](#node-10) | `AILab_ImageResize` | 13 / 1 | `IMAGE` · `MASK` · `INT` |

<a name="node-1"></a>

### Reference Latent Mask (RMBG) 🖼️🎭

Workflow ID `AILab_ReferenceLatentMask` · Menu `🧪AILab/🎭Inpaint`

![Reference Latent Mask (RMBG) 🖼️🎭 · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `blur` | `FLOAT` | 0.0 to 64.0 |
| Required | `conditioning` | `CONDITIONING` | Conditioning |
| Required | `expand` | `INT` | -64 to 64 |
| Required | `latent` | `LATENT` | Latent samples |
| Required | `mask` | `MASK` | Mask |
| Required | `mask_only` | `BOOLEAN` | Boolean |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |
| Output 2 | `LATENT` | `LATENT` | Latent samples |
| Output 3 | `MASK` | `MASK` | Mask |

<a name="node-2"></a>

### Canvas (RMBG)

Workflow ID `AILab_Canvas` · Menu `🧪AILab/🖼️IMAGE`

![Canvas (RMBG) · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `background` | `COMBO` | Dropdown |
| Required | `background_color` | `COLORCODE` | — |
| Required | `canvas_height` | `INT` | 64 to 8192 |
| Required | `canvas_state` | `STRING` | Text |
| Required | `canvas_width` | `INT` | 64 to 8192 |
| Required | `fit_background_size` | `BOOLEAN` | Boolean |
| Optional | `Background` | `IMAGE` | Image batch |
| Optional | `layer_1` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |

This node can serve as a workflow output.

<a name="node-3"></a>

### Crop To Object (RMBG) 🖼️🎭

Workflow ID `AILab_CropObject` · Menu `🧪AILab/🖼️IMAGE`

![Crop To Object (RMBG) 🖼️🎭 · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `image` | `IMAGE` | Image batch |
| Optional | `mask` | `MASK` | Mask |
| Optional | `padding` | `INT` | 0 to 256 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |

<a name="node-4"></a>

### IC LoRA Concat (RMBG) 🖼️🎭

Workflow ID `AILab_ICLoRAConcat` · Menu `🧪AILab/🖼️IMAGE`

![IC LoRA Concat (RMBG) 🖼️🎭 · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `custom_size` | `INT` | 0 to 16384 |
| Required | `layout` | `COMBO` | Dropdown |
| Required | `object_image` | `IMAGE` | Image batch |
| Optional | `base_image` | `IMAGE` | Image batch |
| Optional | `base_mask` | `MASK` | Mask |
| Optional | `object_mask` | `MASK` | Mask |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `OBJECT_MASK` | `MASK` | Mask |
| Output 3 | `BASE_MASK` | `MASK` | Mask |
| Output 4 | `WIDTH` | `INT` | Integer |
| Output 5 | `HEIGHT` | `INT` | Integer |
| Output 6 | `X` | `INT` | Integer |
| Output 7 | `Y` | `INT` | Integer |

<a name="node-5"></a>

### Image and Mask to List (RMBG)

Workflow ID `AILab_ImageMaskToList` · Menu `🧪AILab/🖼️IMAGE`

![Image and Mask to List (RMBG) · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `resize_mode` | `COMBO` | Dropdown |
| Optional | `image_1` | `IMAGE` | Image batch |
| Optional | `image_2` | `IMAGE` | Image batch |
| Optional | `image_3` | `IMAGE` | Image batch |
| Optional | `image_4` | `IMAGE` | Image batch |
| Optional | `image_5` | `IMAGE` | Image batch |
| Optional | `image_6` | `IMAGE` | Image batch |
| Optional | `mask_1` | `MASK` | Mask |
| Optional | `mask_2` | `MASK` | Mask |
| Optional | `mask_3` | `MASK` | Mask |
| Optional | `mask_4` | `MASK` | Mask |
| Optional | `mask_5` | `MASK` | Mask |
| Optional | `mask_6` | `MASK` | Mask |
| Output 1 | `IMAGE` | `IMAGE` | List |
| Output 2 | `MASK` | `MASK` | List |
| Output 3 | `WIDTH` | `INT` | Integer |
| Output 4 | `HEIGHT` | `INT` | Integer |
| Output 5 | `BATCH_SIZE` | `INT` | Integer |

<a name="node-6"></a>

### Image Combiner (RMBG) 🖼️

Workflow ID `AILab_ImageCombiner` · Menu `🧪AILab/🖼️IMAGE`

![Image Combiner (RMBG) 🖼️ · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `background` | `IMAGE` | Image batch |
| Required | `foreground` | `IMAGE` | Image batch |
| Required | `foreground_opacity` | `FLOAT` | 0.0 to 1.0 |
| Required | `foreground_scale` | `FLOAT` | 0.1 to 5.0 |
| Required | `mode` | `COMBO` | `normal` / `multiply` / `screen` / `overlay` / `add` / `subtract` |
| Required | `position_x` | `INT` | 0 to 100 |
| Required | `position_y` | `INT` | 0 to 100 |
| Optional | `foreground_mask` | `MASK` | Mask |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `WIDTH` | `INT` | Integer |
| Output 3 | `HEIGHT` | `INT` | Integer |

<a name="node-7"></a>

### Image Compare (RMBG) 🔀🖼️

Workflow ID `AILab_ImageCompareView` · Menu `🧪AILab/🖼️IMAGE`

![Image Compare (RMBG) 🔀🖼️ · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image1` | `IMAGE` | Image batch |
| Required | `image2` | `IMAGE` | Image batch |
| Required | `match_size` | `BOOLEAN` | Boolean |
| Required | `mode` | `COMBO` | `left_right` / `up_down` / `overlay` / `difference` / `side_by_side` / `highlight_diff` |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `DIFF_MASK` | `MASK` | Mask |

This node can serve as a workflow output.

<a name="node-8"></a>

### Image Crop (RMBG) 🖼️

Workflow ID `AILab_ImageCrop` · Menu `🧪AILab/🖼️IMAGE`

![Image Crop (RMBG) 🖼️ · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `height` | `INT` | 0 to 16384 |
| Required | `image` | `IMAGE` | Image batch |
| Required | `position` | `COMBO` | Dropdown |
| Required | `split` | `BOOLEAN` | Boolean |
| Required | `width` | `INT` | 0 to 16384 |
| Required | `x_offset` | `INT` | Integer |
| Required | `y_offset` | `INT` | Integer |
| Output 1 | `CROP` | `IMAGE` | Image batch |
| Output 2 | `REST` | `IMAGE` | Image batch |

<a name="node-9"></a>

### Image Preview (RMBG) 🖼️

Workflow ID `AILab_ImagePreview` · Menu `🧪AILab/🖼️IMAGE`

![Image Preview (RMBG) 🖼️ · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

This node can serve as a workflow output.

<a name="node-10"></a>

### Image Resize (RMBG) 🖼️🎭

Workflow ID `AILab_ImageResize` · Menu `🧪AILab/🖼️IMAGE`

![Image Resize (RMBG) 🖼️🎭 · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `crop_position` | `COMBO` | Dropdown |
| Required | `custom_height` | `INT` | 0 to 16384 |
| Required | `custom_width` | `INT` | 0 to 16384 |
| Required | `device` | `COMBO` | `cpu` / `gpu` |
| Required | `divisible_by` | `INT` | 1 to 512 |
| Required | `image` | `IMAGE` | Image batch |
| Required | `megapixels` | `FLOAT` | 0.0 to 16.0 |
| Required | `output_mode` | `COMBO` | Dropdown |
| Required | `pad_color` | `COLORCODE` | — |
| Required | `resize_mode` | `COMBO` | Dropdown |
| Required | `resize_value` | `INT` | 0 to 16384 |
| Required | `scale_by` | `FLOAT` | 0.01 to 8.0 |
| Required | `upscale_method` | `COMBO` | `nearest-exact` / `bilinear` / `area` / `bicubic` / `lanczos` |
| Optional | `mask` | `MASK` | Mask |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |
| Output 3 | `WIDTH` | `INT` | Integer |
| Output 4 | `HEIGHT` | `INT` | Integer |

[Node index](nodes.md) · [Next](ports-02.md)
