# ComfyUI-RMBG · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [VRMBG (Video Background Removal)](#node-41) | `AILab_VRMBG` | 1 / 7 | `IMAGE` · `MASK` |
| [YOLO Segmentation (RMBG)](#node-42) | `AILab_Yolo` | 3 / 15 | `IMAGE` · `MASK` |
| [YOLOv8 (RMBG)](#node-43) | `AILab_YoloV8` | 3 / 2 | `IMAGE` · `MASK` |
| [YOLOv8 Adv (RMBG)](#node-44) | `AILab_YoloV8Adv` | 3 / 9 | `IMAGE` · `MASK` |

<a name="node-41"></a>

### VRMBG (Video Background Removal)

工作流标识 `AILab_VRMBG`　·　菜单 `🧪AILab/🧽RMBG`

```mermaid
flowchart LR
    N["VRMBG (Video Background Removal)"]
    A["images · IMAGE"] -->|必填| N
    B["background · COMBO<br/>background_color · COLORCODE<br/>invert_output · BOOLEAN<br/>mask_blur · INT<br/>另有 3 项"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>MASK_IMAGE · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 可选 | `background` | `COMBO` | 下拉选项 |
| 可选 | `background_color` | `COLORCODE` | — |
| 可选 | `invert_output` | `BOOLEAN` | 布尔值 |
| 可选 | `mask_blur` | `INT` | 0 ～ 64 |
| 可选 | `mask_offset` | `INT` | -64 ～ 64 |
| 可选 | `reset_state` | `BOOLEAN` | 布尔值 |
| 可选 | `unload_model` | `BOOLEAN` | 布尔值 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `MASK_IMAGE` | `IMAGE` | 图像批次 |

<a name="node-42"></a>

### YOLO Segmentation (RMBG)

工作流标识 `AILab_Yolo`　·　菜单 `🧪AILab/🧽RMBG`

```mermaid
flowchart LR
    N["YOLO Segmentation (RMBG)"]
    A["images · IMAGE<br/>mask_count · COMBO<br/>model · COMBO"] -->|必填| N
    B["agnostic_nms · BOOLEAN<br/>annotation_mode · COMBO<br/>background · COMBO<br/>background_color · COLORCODE<br/>另有 11 项"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>ANNOTATED_IMAGE · IMAGE<br/>MASK<br/>MASK_LIST · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `mask_count` | `COMBO` | 下拉选项 |
| 必填 | `model` | `COMBO` | 下拉选项 |
| 可选 | `agnostic_nms` | `BOOLEAN` | 布尔值 |
| 可选 | `annotation_mode` | `COMBO` | 下拉选项 |
| 可选 | `background` | `COMBO` | 下拉选项 |
| 可选 | `background_color` | `COLORCODE` | — |
| 可选 | `classes` | `STRING` | 文本 |
| 可选 | `conf` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `device` | `COMBO` | `auto` / `cuda` / `cpu` / `mps` |
| 可选 | `invert_output` | `BOOLEAN` | 布尔值 |
| 可选 | `iou` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `mask_blur` | `INT` | 0 ～ 64 |
| 可选 | `mask_offset` | `INT` | -64 ～ 64 |
| 可选 | `max_det` | `INT` | 1 ～ 1000 |
| 可选 | `retina_masks` | `BOOLEAN` | 布尔值 |
| 可选 | `select_mask_index` | `COMBO` | 下拉选项 |
| 可选 | `unload_model` | `BOOLEAN` | 布尔值 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `ANNOTATED_IMAGE` | `IMAGE` | 图像批次 |
| 输出 3 | `MASK` | `MASK` | 遮罩 |
| 输出 4 | `MASK_LIST` | `MASK` | 遮罩 |

<a name="node-43"></a>

### YOLOv8 (RMBG)

工作流标识 `AILab_YoloV8`　·　菜单 `🧪AILab/🧽RMBG`

```mermaid
flowchart LR
    N["YOLOv8 (RMBG)"]
    A["images · IMAGE<br/>mask_count · COMBO<br/>yolo_model · COMBO"] -->|必填| N
    B["select_mask_index · COMBO<br/>unload_model · BOOLEAN"] -->|可选| N
    N -->|输出| Z["ANNOTATED_IMAGE · IMAGE<br/>MASK<br/>MASK_LIST · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `mask_count` | `COMBO` | 下拉选项 |
| 必填 | `yolo_model` | `COMBO` | 下拉选项 |
| 可选 | `select_mask_index` | `COMBO` | 下拉选项 |
| 可选 | `unload_model` | `BOOLEAN` | 布尔值 |
| 输出 1 | `ANNOTATED_IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `MASK_LIST` | `MASK` | 遮罩 |

<a name="node-44"></a>

### YOLOv8 Adv (RMBG)

工作流标识 `AILab_YoloV8Adv`　·　菜单 `🧪AILab/🧽RMBG`

```mermaid
flowchart LR
    N["YOLOv8 Adv (RMBG)"]
    A["images · IMAGE<br/>mask_count · COMBO<br/>yolo_model · COMBO"] -->|必填| N
    B["agnostic_nms · BOOLEAN<br/>classes · STRING<br/>conf · FLOAT<br/>device · COMBO<br/>另有 5 项"] -->|可选| N
    N -->|输出| Z["ANNOTATED_IMAGE · IMAGE<br/>MASK<br/>MASK_LIST · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `mask_count` | `COMBO` | 下拉选项 |
| 必填 | `yolo_model` | `COMBO` | 下拉选项 |
| 可选 | `agnostic_nms` | `BOOLEAN` | 布尔值 |
| 可选 | `classes` | `STRING` | 文本 |
| 可选 | `conf` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `device` | `COMBO` | `auto` / `cuda` / `cpu` / `mps` |
| 可选 | `iou` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `max_det` | `INT` | 1 ～ 1000 |
| 可选 | `retina_masks` | `BOOLEAN` | 布尔值 |
| 可选 | `select_mask_index` | `COMBO` | 下拉选项 |
| 可选 | `unload_model` | `BOOLEAN` | 布尔值 |
| 输出 1 | `ANNOTATED_IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `MASK_LIST` | `MASK` | 遮罩 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)
