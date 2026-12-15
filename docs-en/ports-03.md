# RMBG · Node reference

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Mask Extractor (RMBG) 🎭](#node-21) | `AILab_MaskExtractor` | 4 / 1 | `IMAGE` |
| [Mask Overlay (RMBG) 🖼️🎭](#node-22) | `AILab_MaskOverlay` | 2 / 2 | `IMAGE` · `MASK` |
| [Mask Preview (RMBG) 🎭](#node-23) | `AILab_MaskPreview` | 1 / 0 | `MASK` |
| [Resolution Selector (RMBG) ⛶](#node-24) | `AILab_Resolution_Selector` | 4 / 0 | `LATENT` · `INT` |
| [Side By Side Compare (RMBG) 🖼️🖼️](#node-25) | `AILab_ImageCompare` | 6 / 3 | `IMAGE` |
| [Unbatch Images (RMBG) 🖼️](#node-26) | `AILab_UnbatchImages` | 1 / 0 | `IMAGE` |
| [Color Input (RMBG) 🎨](#node-27) | `AILab_ColorInput` | 2 / 0 | `COLORCODE` |
| [Mask to List (RMBG)](#node-28) | `AILab_MaskToList` | 1 / 6 | `MASK` |
| [Accessories Segment (RMBG)](#node-29) | `FashionSegmentAccessories` | 0 / 28 | `ACCESSORIES_OPTIONS` |
| [BiRefNet (RMBG)](#node-30) | `BiRefNetRMBG` | 2 / 8 | `IMAGE` · `MASK` |

<a name="node-21"></a>

### Mask Extractor (RMBG) 🎭

Workflow ID `AILab_MaskExtractor` · Menu `🧪AILab/🖼️IMAGE`

![Mask Extractor (RMBG) 🎭 · wiring diagram](../docs-cn/art/node-021.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `background` | `COMBO` | Dropdown |
| Required | `background_color` | `COLORCODE` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `mode` | `COMBO` | `extract_masked_area` / `apply_mask` / `invert_mask` |
| Optional | `mask` | `MASK` | Mask |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-22"></a>

### Mask Overlay (RMBG) 🖼️🎭

Workflow ID `AILab_MaskOverlay` · Menu `🧪AILab/🖼️IMAGE`

![Mask Overlay (RMBG) 🖼️🎭 · wiring diagram](../docs-cn/art/node-022.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask_color` | `COLORCODE` | — |
| Required | `mask_opacity` | `FLOAT` | 0.0 to 1.0 |
| Optional | `image` | `IMAGE` | Image batch |
| Optional | `mask` | `MASK` | Mask |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |

This node can serve as a workflow output.

<a name="node-23"></a>

### Mask Preview (RMBG) 🎭

Workflow ID `AILab_MaskPreview` · Menu `🧪AILab/🖼️IMAGE`

![Mask Preview (RMBG) 🎭 · wiring diagram](../docs-cn/art/node-023.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask` | `MASK` | Mask |
| Output 1 | `MASK` | `MASK` | Mask |

This node can serve as a workflow output.

<a name="node-24"></a>

### Resolution Selector (RMBG) ⛶

Workflow ID `AILab_Resolution_Selector` · Menu `🧪AILab/🖼️IMAGE`

![Resolution Selector (RMBG) ⛶ · wiring diagram](../docs-cn/art/node-024.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `aspect_ratio` | `COMBO` | Dropdown |
| Required | `batch_size` | `INT` | 1 to 4096 |
| Required | `megapixels` | `FLOAT` | 0.01 to 16.0 |
| Required | `multiple` | `INT` | 8 to 128 |
| Output 1 | `latent` | `LATENT` | Latent samples |
| Output 2 | `width` | `INT` | Integer |
| Output 3 | `height` | `INT` | Integer |

<a name="node-25"></a>

### Side By Side Compare (RMBG) 🖼️🖼️

Workflow ID `AILab_ImageCompare` · Menu `🧪AILab/🖼️IMAGE`

![Side By Side Compare (RMBG) 🖼️🖼️ · wiring diagram](../docs-cn/art/node-025.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `bg_color` | `COLORCODE` | — |
| Required | `size_base` | `COMBO` | Dropdown |
| Required | `text1` | `STRING` | Text |
| Required | `text2` | `STRING` | Text |
| Required | `text3` | `STRING` | Text |
| Required | `text_color` | `COLORCODE` | — |
| Optional | `image1` | `IMAGE` | Image batch |
| Optional | `image2` | `IMAGE` | Image batch |
| Optional | `image3` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-26"></a>

### Unbatch Images (RMBG) 🖼️

Workflow ID `AILab_UnbatchImages` · Menu `🧪AILab/🖼️IMAGE`

![Unbatch Images (RMBG) 🖼️ · wiring diagram](../docs-cn/art/node-026.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Output 1 | `image_1` | `IMAGE` | Image batch |
| Output 2 | `image_2` | `IMAGE` | Image batch |
| Output 3 | `image_3` | `IMAGE` | Image batch |
| Output 4 | `image_4` | `IMAGE` | Image batch |
| Output 5 | `image_5` | `IMAGE` | Image batch |
| Output 6 | `image_6` | `IMAGE` | Image batch |
| Output 7 | `image_7` | `IMAGE` | Image batch |
| Output 8 | `image_8` | `IMAGE` | Image batch |

This node can serve as a workflow output.

<a name="node-27"></a>

### Color Input (RMBG) 🎨

Workflow ID `AILab_ColorInput` · Menu `🧪AILab/🛠️UTIL/🔄IO`

![Color Input (RMBG) 🎨 · wiring diagram](../docs-cn/art/node-027.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `color` | `STRING` | Text |
| Required | `preset` | `COMBO` | Dropdown |
| Output 1 | `COLOR` | `COLORCODE` | — |

<a name="node-28"></a>

### Mask to List (RMBG)

Workflow ID `AILab_MaskToList` · Menu `🧪AILab/🦠MASK`

![Mask to List (RMBG) · wiring diagram](../docs-cn/art/node-028.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `resize_mode` | `COMBO` | Dropdown |
| Optional | `mask_1` | `MASK` | Mask |
| Optional | `mask_2` | `MASK` | Mask |
| Optional | `mask_3` | `MASK` | Mask |
| Optional | `mask_4` | `MASK` | Mask |
| Optional | `mask_5` | `MASK` | Mask |
| Optional | `mask_6` | `MASK` | Mask |
| Output 1 | `MASK` | `MASK` | List |

<a name="node-29"></a>

### Accessories Segment (RMBG)

Workflow ID `FashionSegmentAccessories` · Menu `🧪AILab/🧽RMBG`

![Accessories Segment (RMBG) · wiring diagram](../docs-cn/art/node-029.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `applique` | `BOOLEAN` | Boolean |
| Optional | `bag, wallet` | `BOOLEAN` | Boolean |
| Optional | `bead` | `BOOLEAN` | Boolean |
| Optional | `belt` | `BOOLEAN` | Boolean |
| Optional | `bow` | `BOOLEAN` | Boolean |
| Optional | `buckle` | `BOOLEAN` | Boolean |
| Optional | `collar` | `BOOLEAN` | Boolean |
| Optional | `epaulette` | `BOOLEAN` | Boolean |
| Optional | `flower` | `BOOLEAN` | Boolean |
| Optional | `fringe` | `BOOLEAN` | Boolean |
| Optional | `glasses` | `BOOLEAN` | Boolean |
| Optional | `glove` | `BOOLEAN` | Boolean |
| Optional | `hat` | `BOOLEAN` | Boolean |
| Optional | `headband, head covering, hair accessory` | `BOOLEAN` | Boolean |
| Optional | `lapel` | `BOOLEAN` | Boolean |
| Optional | `leg warmer` | `BOOLEAN` | Boolean |
| Optional | `neckline` | `BOOLEAN` | Boolean |
| Optional | `pocket` | `BOOLEAN` | Boolean |
| Optional | `ribbon` | `BOOLEAN` | Boolean |
| Optional | `rivet` | `BOOLEAN` | Boolean |
| Optional | `ruffle` | `BOOLEAN` | Boolean |
| Optional | `scarf` | `BOOLEAN` | Boolean |
| Optional | `sequin` | `BOOLEAN` | Boolean |
| Optional | `tassel` | `BOOLEAN` | Boolean |
| Optional | `tie` | `BOOLEAN` | Boolean |
| Optional | `umbrella` | `BOOLEAN` | Boolean |
| Optional | `watch` | `BOOLEAN` | Boolean |
| Optional | `zipper` | `BOOLEAN` | Boolean |
| Output 1 | `accessories_options` | `ACCESSORIES_OPTIONS` | — |

<a name="node-30"></a>

### BiRefNet (RMBG)

Workflow ID `BiRefNetRMBG` · Menu `🧪AILab/🧽RMBG`

![BiRefNet (RMBG) · wiring diagram](../docs-cn/art/node-030.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `model` | `COMBO` | Dropdown |
| Optional | `background` | `COMBO` | Dropdown |
| Optional | `background_color` | `COLORCODE` | — |
| Optional | `invert_output` | `BOOLEAN` | Boolean |
| Optional | `mask_blur` | `INT` | 0 to 64 |
| Optional | `mask_offset` | `INT` | -20 to 20 |
| Optional | `refine_foreground` | `BOOLEAN` | Boolean |
| Optional | `sensitivity` | `FLOAT` | 0.0 to 1.0 |
| Optional | `unload_model` | `BOOLEAN` | Boolean |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |
| Output 3 | `MASK_IMAGE` | `IMAGE` | Image batch |

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)
