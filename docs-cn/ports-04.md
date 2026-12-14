# ComfyUI-RMBG · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)　·　[下一页](ports-05.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `BodySegment`　·　菜单 `🧪AILab/🧽RMBG`

```mermaid
flowchart LR
    N["Body Segment (RMBG)"]
    A["images · IMAGE"] -->|必填| N
    B["Bottom-clothes · BOOLEAN<br/>Face · BOOLEAN<br/>Glasses · BOOLEAN<br/>Hair · BOOLEAN<br/>另有 14 项"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>MASK_IMAGE · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 可选 | `Bottom-clothes` | `BOOLEAN` | 布尔值 |
| 可选 | `Face` | `BOOLEAN` | 布尔值 |
| 可选 | `Glasses` | `BOOLEAN` | 布尔值 |
| 可选 | `Hair` | `BOOLEAN` | 布尔值 |
| 可选 | `Left-arm` | `BOOLEAN` | 布尔值 |
| 可选 | `Left-foot` | `BOOLEAN` | 布尔值 |
| 可选 | `Left-leg` | `BOOLEAN` | 布尔值 |
| 可选 | `Right-arm` | `BOOLEAN` | 布尔值 |
| 可选 | `Right-foot` | `BOOLEAN` | 布尔值 |
| 可选 | `Right-leg` | `BOOLEAN` | 布尔值 |
| 可选 | `Top-clothes` | `BOOLEAN` | 布尔值 |
| 可选 | `Torso-skin` | `BOOLEAN` | 布尔值 |
| 可选 | `background` | `COMBO` | 下拉选项 |
| 可选 | `background_color` | `COLORCODE` | — |
| 可选 | `invert_output` | `BOOLEAN` | 布尔值 |
| 可选 | `mask_blur` | `INT` | 0 ～ 64 |
| 可选 | `mask_offset` | `INT` | -64 ～ 64 |
| 可选 | `unload_model` | `BOOLEAN` | 布尔值 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `MASK_IMAGE` | `IMAGE` | 图像批次 |

<a name="node-32"></a>

### Clothes Segment (RMBG)

工作流标识 `ClothesSegment`　·　菜单 `🧪AILab/🧽RMBG`

```mermaid
flowchart LR
    N["Clothes Segment (RMBG)"]
    A["images · IMAGE"] -->|必填| N
    B["Background · BOOLEAN<br/>Bag · BOOLEAN<br/>Belt · BOOLEAN<br/>Dress · BOOLEAN<br/>另有 21 项"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>MASK_IMAGE · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 可选 | `Background` | `BOOLEAN` | 布尔值 |
| 可选 | `Bag` | `BOOLEAN` | 布尔值 |
| 可选 | `Belt` | `BOOLEAN` | 布尔值 |
| 可选 | `Dress` | `BOOLEAN` | 布尔值 |
| 可选 | `Face` | `BOOLEAN` | 布尔值 |
| 可选 | `Hair` | `BOOLEAN` | 布尔值 |
| 可选 | `Hat` | `BOOLEAN` | 布尔值 |
| 可选 | `Left-arm` | `BOOLEAN` | 布尔值 |
| 可选 | `Left-leg` | `BOOLEAN` | 布尔值 |
| 可选 | `Left-shoe` | `BOOLEAN` | 布尔值 |
| 可选 | `Pants` | `BOOLEAN` | 布尔值 |
| 可选 | `Right-arm` | `BOOLEAN` | 布尔值 |
| 可选 | `Right-leg` | `BOOLEAN` | 布尔值 |
| 可选 | `Right-shoe` | `BOOLEAN` | 布尔值 |
| 可选 | `Scarf` | `BOOLEAN` | 布尔值 |
| 可选 | `Skirt` | `BOOLEAN` | 布尔值 |
| 可选 | `Sunglasses` | `BOOLEAN` | 布尔值 |
| 可选 | `Upper-clothes` | `BOOLEAN` | 布尔值 |
| 可选 | `background` | `COMBO` | 下拉选项 |
| 可选 | `background_color` | `COLORCODE` | — |
| 可选 | `invert_output` | `BOOLEAN` | 布尔值 |
| 可选 | `mask_blur` | `INT` | 0 ～ 64 |
| 可选 | `mask_offset` | `INT` | -64 ～ 64 |
| 可选 | `process_res` | `INT` | 128 ～ 2048 |
| 可选 | `unload_model` | `BOOLEAN` | 布尔值 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `MASK_IMAGE` | `IMAGE` | 图像批次 |

<a name="node-33"></a>

### Color to Mask (RMBG) 🎭

工作流标识 `AILab_ColorToMask`　·　菜单 `🧪AILab/🧽RMBG`

```mermaid
flowchart LR
    N["Color to Mask (RMBG)"]
    A["images · IMAGE<br/>invert · BOOLEAN<br/>mask_color · COLORCODE<br/>threshold · INT"] -->|必填| N
    N -->|输出| Z["MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `invert` | `BOOLEAN` | 布尔值 |
| 必填 | `mask_color` | `COLORCODE` | — |
| 必填 | `threshold` | `INT` | 0 ～ 255 |
| 输出 1 | `MASK` | `MASK` | 遮罩 |

<a name="node-34"></a>

### Face Segment (RMBG)

工作流标识 `FaceSegment`　·　菜单 `🧪AILab/🧽RMBG`

```mermaid
flowchart LR
    N["Face Segment (RMBG)"]
    A["images · IMAGE"] -->|必填| N
    B["Earring · BOOLEAN<br/>Eyeglasses · BOOLEAN<br/>Hair · BOOLEAN<br/>Left-ear · BOOLEAN<br/>另有 18 项"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>MASK_IMAGE · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 可选 | `Earring` | `BOOLEAN` | 布尔值 |
| 可选 | `Eyeglasses` | `BOOLEAN` | 布尔值 |
| 可选 | `Hair` | `BOOLEAN` | 布尔值 |
| 可选 | `Left-ear` | `BOOLEAN` | 布尔值 |
| 可选 | `Left-eye` | `BOOLEAN` | 布尔值 |
| 可选 | `Left-eyebrow` | `BOOLEAN` | 布尔值 |
| 可选 | `Lower-lip` | `BOOLEAN` | 布尔值 |
| 可选 | `Mouth` | `BOOLEAN` | 布尔值 |
| 可选 | `Neck` | `BOOLEAN` | 布尔值 |
| 可选 | `Nose` | `BOOLEAN` | 布尔值 |
| 可选 | `Right-ear` | `BOOLEAN` | 布尔值 |
| 可选 | `Right-eye` | `BOOLEAN` | 布尔值 |
| 可选 | `Right-eyebrow` | `BOOLEAN` | 布尔值 |
| 可选 | `Skin` | `BOOLEAN` | 布尔值 |
| 可选 | `Upper-lip` | `BOOLEAN` | 布尔值 |
| 可选 | `background` | `COMBO` | 下拉选项 |
| 可选 | `background_color` | `COLORCODE` | — |
| 可选 | `invert_output` | `BOOLEAN` | 布尔值 |
| 可选 | `mask_blur` | `INT` | 0 ～ 64 |
| 可选 | `mask_offset` | `INT` | -64 ～ 64 |
| 可选 | `process_res` | `INT` | 128 ～ 2048 |
| 可选 | `unload_model` | `BOOLEAN` | 布尔值 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `MASK_IMAGE` | `IMAGE` | 图像批次 |

<a name="node-35"></a>

### Fashion Segment (RMBG)

工作流标识 `FashionSegmentClothing`　·　菜单 `🧪AILab/🧽RMBG`

```mermaid
flowchart LR
    N["Fashion Segment (RMBG)"]
    A["images · IMAGE"] -->|必填| N
    B["accessories_options · ACCESSORIES_OPTIONS<br/>background · COMBO<br/>background_color · COLORCODE<br/>cape · BOOLEAN<br/>另有 22 项"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>MASK_IMAGE · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 可选 | `accessories_options` | `ACCESSORIES_OPTIONS` | — |
| 可选 | `background` | `COMBO` | 下拉选项 |
| 可选 | `background_color` | `COLORCODE` | — |
| 可选 | `cape` | `BOOLEAN` | 布尔值 |
| 可选 | `cardigan` | `BOOLEAN` | 布尔值 |
| 可选 | `coat` | `BOOLEAN` | 布尔值 |
| 可选 | `dress` | `BOOLEAN` | 布尔值 |
| 可选 | `hood` | `BOOLEAN` | 布尔值 |
| 可选 | `invert_output` | `BOOLEAN` | 布尔值 |
| 可选 | `jacket` | `BOOLEAN` | 布尔值 |
| 可选 | `jumpsuit` | `BOOLEAN` | 布尔值 |
| 可选 | `mask_blur` | `INT` | 0 ～ 64 |
| 可选 | `mask_offset` | `INT` | -64 ～ 64 |
| 可选 | `pants` | `BOOLEAN` | 布尔值 |
| 可选 | `process_res` | `INT` | 128 ～ 2048 |
| 可选 | `shirt, blouse` | `BOOLEAN` | 布尔值 |
| 可选 | `shoe` | `BOOLEAN` | 布尔值 |
| 可选 | `shorts` | `BOOLEAN` | 布尔值 |
| 可选 | `skirt` | `BOOLEAN` | 布尔值 |
| 可选 | `sleeve` | `BOOLEAN` | 布尔值 |
| 可选 | `sock` | `BOOLEAN` | 布尔值 |
| 可选 | `sweater` | `BOOLEAN` | 布尔值 |
| 可选 | `tights, stockings` | `BOOLEAN` | 布尔值 |
| 可选 | `top, t-shirt, sweatshirt` | `BOOLEAN` | 布尔值 |
| 可选 | `unload_model` | `BOOLEAN` | 布尔值 |
| 可选 | `vest` | `BOOLEAN` | 布尔值 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `MASK_IMAGE` | `IMAGE` | 图像批次 |

<a name="node-36"></a>

### Finegrain Box Segmenter (RMBG)

工作流标识 `AILab_FinegrainBoxSegment`　·　菜单 `🧪AILab/🧽RMBG`

```mermaid
flowchart LR
    N["Finegrain Box Segmenter (RMBG)"]
    A["image · IMAGE"] -->|必填| N
    B["background · COMBO<br/>background_color · COLORCODE<br/>bboxes · BBOX<br/>box_coordinates · STRING<br/>另有 5 项"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>MASK_IMAGE · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 可选 | `background` | `COMBO` | 下拉选项 |
| 可选 | `background_color` | `COLORCODE` | — |
| 可选 | `bboxes` | `BBOX` | — |
| 可选 | `box_coordinates` | `STRING` | 文本 |
| 可选 | `invert_output` | `BOOLEAN` | 布尔值 |
| 可选 | `margin` | `FLOAT` | 0.0 ～ 0.5 |
| 可选 | `mask_blur` | `INT` | 0 ～ 64 |
| 可选 | `mask_offset` | `INT` | -64 ～ 64 |
| 可选 | `unload_model` | `BOOLEAN` | 布尔值 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `MASK_IMAGE` | `IMAGE` | 图像批次 |

<a name="node-37"></a>

### Florence2 (RMBG)

工作流标识 `AILab_Florence2`　·　菜单 `🧪AILab/🧽RMBG`

```mermaid
flowchart LR
    N["Florence2 (RMBG)"]
    A["attention · COMBO<br/>fill_mask · BOOLEAN<br/>image · IMAGE<br/>mode · COMBO<br/>另有 3 项"] -->|必填| N
    B["max_new_tokens · INT<br/>output_mask_select · STRING<br/>unload_model · BOOLEAN"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>DATA · JSON<br/>BBOXES · BBOX"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `attention` | `COMBO` | 下拉选项 |
| 必填 | `fill_mask` | `BOOLEAN` | 布尔值 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `mode` | `COMBO` | 下拉选项 |
| 必填 | `model` | `COMBO` | 下拉选项 |
| 必填 | `precision` | `COMBO` | `fp16` / `bf16` / `fp32` |
| 必填 | `prompt` | `STRING` | 文本 |
| 可选 | `max_new_tokens` | `INT` | 256 ～ 4096 |
| 可选 | `output_mask_select` | `STRING` | 文本 |
| 可选 | `unload_model` | `BOOLEAN` | 布尔值 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `DATA` | `JSON` | — |
| 输出 4 | `BBOXES` | `BBOX` | — |

<a name="node-38"></a>

### Lama Remover (RMBG)

工作流标识 `AILab_LamaRemover`　·　菜单 `🧪AILab/🧽RMBG`

```mermaid
flowchart LR
    N["Lama Remover (RMBG)"]
    A["edge_smoothness · INT<br/>images · IMAGE<br/>masks · MASK<br/>removal_strength · INT"] -->|必填| N
    B["unload_model · BOOLEAN"] -->|可选| N
    N -->|输出| Z["images · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `edge_smoothness` | `INT` | 0 ～ 20 |
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `masks` | `MASK` | 遮罩 |
| 必填 | `removal_strength` | `INT` | 0 ～ 255 |
| 可选 | `unload_model` | `BOOLEAN` | 布尔值 |
| 输出 1 | `images` | `IMAGE` | 图像批次 |

<a name="node-39"></a>

### Remove Background (RMBG)

工作流标识 `RMBG`　·　菜单 `🧪AILab/🧽RMBG`

```mermaid
flowchart LR
    N["Remove Background (RMBG)"]
    A["image · IMAGE<br/>model · COMBO"] -->|必填| N
    B["background · COMBO<br/>background_color · COLORCODE<br/>invert_output · BOOLEAN<br/>mask_blur · INT<br/>另有 5 项"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>MASK_IMAGE · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `model` | `COMBO` | 下拉选项 |
| 可选 | `background` | `COMBO` | 下拉选项 |
| 可选 | `background_color` | `COLORCODE` | — |
| 可选 | `invert_output` | `BOOLEAN` | 布尔值 |
| 可选 | `mask_blur` | `INT` | 0 ～ 64 |
| 可选 | `mask_offset` | `INT` | -64 ～ 64 |
| 可选 | `process_res` | `INT` | 256 ～ 2048 |
| 可选 | `refine_foreground` | `BOOLEAN` | 布尔值 |
| 可选 | `sensitivity` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `unload_model` | `BOOLEAN` | 布尔值 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `MASK_IMAGE` | `IMAGE` | 图像批次 |

<a name="node-40"></a>

### SDMatte Matting (RMBG)

工作流标识 `AILab_SDMatte`　·　菜单 `🧪AILab/🧽RMBG`

```mermaid
flowchart LR
    N["SDMatte Matting (RMBG)"]
    A["device · COMBO<br/>image · IMAGE<br/>model · COMBO<br/>process_res · INT"] -->|必填| N
    B["background · COMBO<br/>background_color · COLORCODE<br/>invert_output · BOOLEAN<br/>mask · MASK<br/>另有 6 项"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>MASK_IMAGE · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `device` | `COMBO` | `Auto` / `CPU` / `GPU` |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `model` | `COMBO` | 下拉选项 |
| 必填 | `process_res` | `INT` | 256 ～ 2048 |
| 可选 | `background` | `COMBO` | 下拉选项 |
| 可选 | `background_color` | `COLORCODE` | — |
| 可选 | `invert_output` | `BOOLEAN` | 布尔值 |
| 可选 | `mask` | `MASK` | 遮罩 |
| 可选 | `mask_blur` | `INT` | 0 ～ 64 |
| 可选 | `mask_offset` | `INT` | -64 ～ 64 |
| 可选 | `mask_refine` | `BOOLEAN` | 布尔值 |
| 可选 | `sensitivity` | `FLOAT` | 0.1 ～ 1.0 |
| 可选 | `transparent_object` | `BOOLEAN` | 布尔值 |
| 可选 | `unload_model` | `BOOLEAN` | 布尔值 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `MASK_IMAGE` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)　·　[下一页](ports-05.md)
