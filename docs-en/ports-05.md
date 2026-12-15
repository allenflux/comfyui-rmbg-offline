# RMBG · Node reference

[Node index](nodes.md) · [Previous](ports-04.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [VRMBG (Video Background Removal)](#node-41) | `AILab_VRMBG` | 1 / 7 | `IMAGE` · `MASK` |
| [YOLO Segmentation (RMBG)](#node-42) | `AILab_Yolo` | 3 / 15 | `IMAGE` · `MASK` |
| [YOLOv8 (RMBG)](#node-43) | `AILab_YoloV8` | 3 / 2 | `IMAGE` · `MASK` |
| [YOLOv8 Adv (RMBG)](#node-44) | `AILab_YoloV8Adv` | 3 / 9 | `IMAGE` · `MASK` |

<a name="node-41"></a>

### VRMBG (Video Background Removal)

Workflow ID `AILab_VRMBG` · Menu `🧪AILab/🧽RMBG`

![VRMBG (Video Background Removal) · wiring diagram](../docs-cn/art/node-041.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Optional | `background` | `COMBO` | Dropdown |
| Optional | `background_color` | `COLORCODE` | — |
| Optional | `invert_output` | `BOOLEAN` | Boolean |
| Optional | `mask_blur` | `INT` | 0 to 64 |
| Optional | `mask_offset` | `INT` | -64 to 64 |
| Optional | `reset_state` | `BOOLEAN` | Boolean |
| Optional | `unload_model` | `BOOLEAN` | Boolean |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |
| Output 3 | `MASK_IMAGE` | `IMAGE` | Image batch |

<a name="node-42"></a>

### YOLO Segmentation (RMBG)

Workflow ID `AILab_Yolo` · Menu `🧪AILab/🧽RMBG`

![YOLO Segmentation (RMBG) · wiring diagram](../docs-cn/art/node-042.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `mask_count` | `COMBO` | Dropdown |
| Required | `model` | `COMBO` | Dropdown |
| Optional | `agnostic_nms` | `BOOLEAN` | Boolean |
| Optional | `annotation_mode` | `COMBO` | Dropdown |
| Optional | `background` | `COMBO` | Dropdown |
| Optional | `background_color` | `COLORCODE` | — |
| Optional | `classes` | `STRING` | Text |
| Optional | `conf` | `FLOAT` | 0.0 to 1.0 |
| Optional | `device` | `COMBO` | `auto` / `cuda` / `cpu` / `mps` |
| Optional | `invert_output` | `BOOLEAN` | Boolean |
| Optional | `iou` | `FLOAT` | 0.0 to 1.0 |
| Optional | `mask_blur` | `INT` | 0 to 64 |
| Optional | `mask_offset` | `INT` | -64 to 64 |
| Optional | `max_det` | `INT` | 1 to 1000 |
| Optional | `retina_masks` | `BOOLEAN` | Boolean |
| Optional | `select_mask_index` | `COMBO` | Dropdown |
| Optional | `unload_model` | `BOOLEAN` | Boolean |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `ANNOTATED_IMAGE` | `IMAGE` | Image batch |
| Output 3 | `MASK` | `MASK` | Mask |
| Output 4 | `MASK_LIST` | `MASK` | Mask |

<a name="node-43"></a>

### YOLOv8 (RMBG)

Workflow ID `AILab_YoloV8` · Menu `🧪AILab/🧽RMBG`

![YOLOv8 (RMBG) · wiring diagram](../docs-cn/art/node-043.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `mask_count` | `COMBO` | Dropdown |
| Required | `yolo_model` | `COMBO` | Dropdown |
| Optional | `select_mask_index` | `COMBO` | Dropdown |
| Optional | `unload_model` | `BOOLEAN` | Boolean |
| Output 1 | `ANNOTATED_IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |
| Output 3 | `MASK_LIST` | `MASK` | Mask |

<a name="node-44"></a>

### YOLOv8 Adv (RMBG)

Workflow ID `AILab_YoloV8Adv` · Menu `🧪AILab/🧽RMBG`

![YOLOv8 Adv (RMBG) · wiring diagram](../docs-cn/art/node-044.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `mask_count` | `COMBO` | Dropdown |
| Required | `yolo_model` | `COMBO` | Dropdown |
| Optional | `agnostic_nms` | `BOOLEAN` | Boolean |
| Optional | `classes` | `STRING` | Text |
| Optional | `conf` | `FLOAT` | 0.0 to 1.0 |
| Optional | `device` | `COMBO` | `auto` / `cuda` / `cpu` / `mps` |
| Optional | `iou` | `FLOAT` | 0.0 to 1.0 |
| Optional | `max_det` | `INT` | 1 to 1000 |
| Optional | `retina_masks` | `BOOLEAN` | Boolean |
| Optional | `select_mask_index` | `COMBO` | Dropdown |
| Optional | `unload_model` | `BOOLEAN` | Boolean |
| Output 1 | `ANNOTATED_IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |
| Output 3 | `MASK_LIST` | `MASK` | Mask |

[Node index](nodes.md) · [Previous](ports-04.md)
