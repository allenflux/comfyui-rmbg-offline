# RMBG · Node reference

[Node index](nodes.md) · [Previous](ports-03.md) · [Next](ports-05.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Body Segment (RMBG)](#node-31) | `BodySegment` | 1 / 18 | `IMAGE` · `MASK` |
| [Clothes Segment (RMBG)](#node-32) | `ClothesSegment` | 1 / 25 | `IMAGE` · `MASK` |
| [Color to Mask (RMBG) 🎭](#node-33) | `AILab_ColorToMask` | 4 / 0 | `MASK` |
| [Face Segment (RMBG)](#node-34) | `FaceSegment` | 1 / 22 | `IMAGE` · `MASK` |
| [Fashion Segment (RMBG)](#node-35) | `FashionSegmentClothing` | 1 / 26 | `IMAGE` · `MASK` |
| [Finegrain Box Segmenter (RMBG)](#node-36) | `AILab_FinegrainBoxSegment` | 1 / 9 | `IMAGE` · `MASK` |
| [Florence2 (RMBG)](#node-37) | `AILab_Florence2` | 7 / 3 | `IMAGE` · `MASK` · `JSON` … |
| [Lama Remover (RMBG)](#node-38) | `AILab_LamaRemover` | 4 / 1 | `IMAGE` |
| [Remove Background (RMBG)](#node-39) | `RMBG` | 2 / 9 | `IMAGE` · `MASK` |
| [SDMatte Matting (RMBG)](#node-40) | `AILab_SDMatte` | 4 / 10 | `IMAGE` · `MASK` |

<a name="node-31"></a>

### Body Segment (RMBG)

Workflow ID `BodySegment` · Menu `🧪AILab/🧽RMBG`

![Body Segment (RMBG) · wiring diagram](../docs-cn/art/node-031.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Optional | `Bottom-clothes` | `BOOLEAN` | Boolean |
| Optional | `Face` | `BOOLEAN` | Boolean |
| Optional | `Glasses` | `BOOLEAN` | Boolean |
| Optional | `Hair` | `BOOLEAN` | Boolean |
| Optional | `Left-arm` | `BOOLEAN` | Boolean |
| Optional | `Left-foot` | `BOOLEAN` | Boolean |
| Optional | `Left-leg` | `BOOLEAN` | Boolean |
| Optional | `Right-arm` | `BOOLEAN` | Boolean |
| Optional | `Right-foot` | `BOOLEAN` | Boolean |
| Optional | `Right-leg` | `BOOLEAN` | Boolean |
| Optional | `Top-clothes` | `BOOLEAN` | Boolean |
| Optional | `Torso-skin` | `BOOLEAN` | Boolean |
| Optional | `background` | `COMBO` | Dropdown |
| Optional | `background_color` | `COLORCODE` | — |
| Optional | `invert_output` | `BOOLEAN` | Boolean |
| Optional | `mask_blur` | `INT` | 0 to 64 |
| Optional | `mask_offset` | `INT` | -64 to 64 |
| Optional | `unload_model` | `BOOLEAN` | Boolean |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |
| Output 3 | `MASK_IMAGE` | `IMAGE` | Image batch |

<a name="node-32"></a>

### Clothes Segment (RMBG)

Workflow ID `ClothesSegment` · Menu `🧪AILab/🧽RMBG`

![Clothes Segment (RMBG) · wiring diagram](../docs-cn/art/node-032.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Optional | `Background` | `BOOLEAN` | Boolean |
| Optional | `Bag` | `BOOLEAN` | Boolean |
| Optional | `Belt` | `BOOLEAN` | Boolean |
| Optional | `Dress` | `BOOLEAN` | Boolean |
| Optional | `Face` | `BOOLEAN` | Boolean |
| Optional | `Hair` | `BOOLEAN` | Boolean |
| Optional | `Hat` | `BOOLEAN` | Boolean |
| Optional | `Left-arm` | `BOOLEAN` | Boolean |
| Optional | `Left-leg` | `BOOLEAN` | Boolean |
| Optional | `Left-shoe` | `BOOLEAN` | Boolean |
| Optional | `Pants` | `BOOLEAN` | Boolean |
| Optional | `Right-arm` | `BOOLEAN` | Boolean |
| Optional | `Right-leg` | `BOOLEAN` | Boolean |
| Optional | `Right-shoe` | `BOOLEAN` | Boolean |
| Optional | `Scarf` | `BOOLEAN` | Boolean |
| Optional | `Skirt` | `BOOLEAN` | Boolean |
| Optional | `Sunglasses` | `BOOLEAN` | Boolean |
| Optional | `Upper-clothes` | `BOOLEAN` | Boolean |
| Optional | `background` | `COMBO` | Dropdown |
| Optional | `background_color` | `COLORCODE` | — |
| Optional | `invert_output` | `BOOLEAN` | Boolean |
| Optional | `mask_blur` | `INT` | 0 to 64 |
| Optional | `mask_offset` | `INT` | -64 to 64 |
| Optional | `process_res` | `INT` | 128 to 2048 |
| Optional | `unload_model` | `BOOLEAN` | Boolean |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |
| Output 3 | `MASK_IMAGE` | `IMAGE` | Image batch |

<a name="node-33"></a>

### Color to Mask (RMBG) 🎭

Workflow ID `AILab_ColorToMask` · Menu `🧪AILab/🧽RMBG`

![Color to Mask (RMBG) 🎭 · wiring diagram](../docs-cn/art/node-033.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `invert` | `BOOLEAN` | Boolean |
| Required | `mask_color` | `COLORCODE` | — |
| Required | `threshold` | `INT` | 0 to 255 |
| Output 1 | `MASK` | `MASK` | Mask |

<a name="node-34"></a>

### Face Segment (RMBG)

Workflow ID `FaceSegment` · Menu `🧪AILab/🧽RMBG`

![Face Segment (RMBG) · wiring diagram](../docs-cn/art/node-034.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Optional | `Earring` | `BOOLEAN` | Boolean |
| Optional | `Eyeglasses` | `BOOLEAN` | Boolean |
| Optional | `Hair` | `BOOLEAN` | Boolean |
| Optional | `Left-ear` | `BOOLEAN` | Boolean |
| Optional | `Left-eye` | `BOOLEAN` | Boolean |
| Optional | `Left-eyebrow` | `BOOLEAN` | Boolean |
| Optional | `Lower-lip` | `BOOLEAN` | Boolean |
| Optional | `Mouth` | `BOOLEAN` | Boolean |
| Optional | `Neck` | `BOOLEAN` | Boolean |
| Optional | `Nose` | `BOOLEAN` | Boolean |
| Optional | `Right-ear` | `BOOLEAN` | Boolean |
| Optional | `Right-eye` | `BOOLEAN` | Boolean |
| Optional | `Right-eyebrow` | `BOOLEAN` | Boolean |
| Optional | `Skin` | `BOOLEAN` | Boolean |
| Optional | `Upper-lip` | `BOOLEAN` | Boolean |
| Optional | `background` | `COMBO` | Dropdown |
| Optional | `background_color` | `COLORCODE` | — |
| Optional | `invert_output` | `BOOLEAN` | Boolean |
| Optional | `mask_blur` | `INT` | 0 to 64 |
| Optional | `mask_offset` | `INT` | -64 to 64 |
| Optional | `process_res` | `INT` | 128 to 2048 |
| Optional | `unload_model` | `BOOLEAN` | Boolean |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |
| Output 3 | `MASK_IMAGE` | `IMAGE` | Image batch |

<a name="node-35"></a>

### Fashion Segment (RMBG)

Workflow ID `FashionSegmentClothing` · Menu `🧪AILab/🧽RMBG`

![Fashion Segment (RMBG) · wiring diagram](../docs-cn/art/node-035.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Optional | `accessories_options` | `ACCESSORIES_OPTIONS` | — |
| Optional | `background` | `COMBO` | Dropdown |
| Optional | `background_color` | `COLORCODE` | — |
| Optional | `cape` | `BOOLEAN` | Boolean |
| Optional | `cardigan` | `BOOLEAN` | Boolean |
| Optional | `coat` | `BOOLEAN` | Boolean |
| Optional | `dress` | `BOOLEAN` | Boolean |
| Optional | `hood` | `BOOLEAN` | Boolean |
| Optional | `invert_output` | `BOOLEAN` | Boolean |
| Optional | `jacket` | `BOOLEAN` | Boolean |
| Optional | `jumpsuit` | `BOOLEAN` | Boolean |
| Optional | `mask_blur` | `INT` | 0 to 64 |
| Optional | `mask_offset` | `INT` | -64 to 64 |
| Optional | `pants` | `BOOLEAN` | Boolean |
| Optional | `process_res` | `INT` | 128 to 2048 |
| Optional | `shirt, blouse` | `BOOLEAN` | Boolean |
| Optional | `shoe` | `BOOLEAN` | Boolean |
| Optional | `shorts` | `BOOLEAN` | Boolean |
| Optional | `skirt` | `BOOLEAN` | Boolean |
| Optional | `sleeve` | `BOOLEAN` | Boolean |
| Optional | `sock` | `BOOLEAN` | Boolean |
| Optional | `sweater` | `BOOLEAN` | Boolean |
| Optional | `tights, stockings` | `BOOLEAN` | Boolean |
| Optional | `top, t-shirt, sweatshirt` | `BOOLEAN` | Boolean |
| Optional | `unload_model` | `BOOLEAN` | Boolean |
| Optional | `vest` | `BOOLEAN` | Boolean |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |
| Output 3 | `MASK_IMAGE` | `IMAGE` | Image batch |

<a name="node-36"></a>

### Finegrain Box Segmenter (RMBG)

Workflow ID `AILab_FinegrainBoxSegment` · Menu `🧪AILab/🧽RMBG`

![Finegrain Box Segmenter (RMBG) · wiring diagram](../docs-cn/art/node-036.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Optional | `background` | `COMBO` | Dropdown |
| Optional | `background_color` | `COLORCODE` | — |
| Optional | `bboxes` | `BBOX` | — |
| Optional | `box_coordinates` | `STRING` | Text |
| Optional | `invert_output` | `BOOLEAN` | Boolean |
| Optional | `margin` | `FLOAT` | 0.0 to 0.5 |
| Optional | `mask_blur` | `INT` | 0 to 64 |
| Optional | `mask_offset` | `INT` | -64 to 64 |
| Optional | `unload_model` | `BOOLEAN` | Boolean |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |
| Output 3 | `MASK_IMAGE` | `IMAGE` | Image batch |

<a name="node-37"></a>

### Florence2 (RMBG)

Workflow ID `AILab_Florence2` · Menu `🧪AILab/🧽RMBG`

![Florence2 (RMBG) · wiring diagram](../docs-cn/art/node-037.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `attention` | `COMBO` | Dropdown |
| Required | `fill_mask` | `BOOLEAN` | Boolean |
| Required | `image` | `IMAGE` | Image batch |
| Required | `mode` | `COMBO` | Dropdown |
| Required | `model` | `COMBO` | Dropdown |
| Required | `precision` | `COMBO` | `fp16` / `bf16` / `fp32` |
| Required | `prompt` | `STRING` | Text |
| Optional | `max_new_tokens` | `INT` | 256 to 4096 |
| Optional | `output_mask_select` | `STRING` | Text |
| Optional | `unload_model` | `BOOLEAN` | Boolean |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |
| Output 3 | `DATA` | `JSON` | — |
| Output 4 | `BBOXES` | `BBOX` | — |

<a name="node-38"></a>

### Lama Remover (RMBG)

Workflow ID `AILab_LamaRemover` · Menu `🧪AILab/🧽RMBG`

![Lama Remover (RMBG) · wiring diagram](../docs-cn/art/node-038.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `edge_smoothness` | `INT` | 0 to 20 |
| Required | `images` | `IMAGE` | Image batch |
| Required | `masks` | `MASK` | Mask |
| Required | `removal_strength` | `INT` | 0 to 255 |
| Optional | `unload_model` | `BOOLEAN` | Boolean |
| Output 1 | `images` | `IMAGE` | Image batch |

<a name="node-39"></a>

### Remove Background (RMBG)

Workflow ID `RMBG` · Menu `🧪AILab/🧽RMBG`

![Remove Background (RMBG) · wiring diagram](../docs-cn/art/node-039.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `model` | `COMBO` | Dropdown |
| Optional | `background` | `COMBO` | Dropdown |
| Optional | `background_color` | `COLORCODE` | — |
| Optional | `invert_output` | `BOOLEAN` | Boolean |
| Optional | `mask_blur` | `INT` | 0 to 64 |
| Optional | `mask_offset` | `INT` | -64 to 64 |
| Optional | `process_res` | `INT` | 256 to 2048 |
| Optional | `refine_foreground` | `BOOLEAN` | Boolean |
| Optional | `sensitivity` | `FLOAT` | 0.0 to 1.0 |
| Optional | `unload_model` | `BOOLEAN` | Boolean |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |
| Output 3 | `MASK_IMAGE` | `IMAGE` | Image batch |

<a name="node-40"></a>

### SDMatte Matting (RMBG)

Workflow ID `AILab_SDMatte` · Menu `🧪AILab/🧽RMBG`

![SDMatte Matting (RMBG) · wiring diagram](../docs-cn/art/node-040.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `device` | `COMBO` | `Auto` / `CPU` / `GPU` |
| Required | `image` | `IMAGE` | Image batch |
| Required | `model` | `COMBO` | Dropdown |
| Required | `process_res` | `INT` | 256 to 2048 |
| Optional | `background` | `COMBO` | Dropdown |
| Optional | `background_color` | `COLORCODE` | — |
| Optional | `invert_output` | `BOOLEAN` | Boolean |
| Optional | `mask` | `MASK` | Mask |
| Optional | `mask_blur` | `INT` | 0 to 64 |
| Optional | `mask_offset` | `INT` | -64 to 64 |
| Optional | `mask_refine` | `BOOLEAN` | Boolean |
| Optional | `sensitivity` | `FLOAT` | 0.1 to 1.0 |
| Optional | `transparent_object` | `BOOLEAN` | Boolean |
| Optional | `unload_model` | `BOOLEAN` | Boolean |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |
| Output 3 | `MASK_IMAGE` | `IMAGE` | Image batch |

[Node index](nodes.md) · [Previous](ports-03.md) · [Next](ports-05.md)
