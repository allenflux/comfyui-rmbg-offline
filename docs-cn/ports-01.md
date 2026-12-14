# ComfyUI-RMBG · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `AILab_ReferenceLatentMask`　·　菜单 `🧪AILab/🎭Inpaint`

```mermaid
flowchart LR
    N["Reference Latent Mask (RMBG)"]
    A["blur · FLOAT<br/>conditioning · CONDITIONING<br/>expand · INT<br/>latent · LATENT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["CONDITIONING<br/>LATENT<br/>MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `blur` | `FLOAT` | 0.0 ～ 64.0 |
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `expand` | `INT` | -64 ～ 64 |
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `mask_only` | `BOOLEAN` | 布尔值 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |
| 输出 2 | `LATENT` | `LATENT` | 潜空间样本 |
| 输出 3 | `MASK` | `MASK` | 遮罩 |

<a name="node-2"></a>

### Canvas (RMBG)

工作流标识 `AILab_Canvas`　·　菜单 `🧪AILab/🖼️IMAGE`

```mermaid
flowchart LR
    N["Canvas (RMBG)"]
    A["background · COMBO<br/>background_color · COLORCODE<br/>canvas_height · INT<br/>canvas_state · STRING<br/>另有 2 项"] -->|必填| N
    B["Background · IMAGE<br/>layer_1 · IMAGE"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `background` | `COMBO` | 下拉选项 |
| 必填 | `background_color` | `COLORCODE` | — |
| 必填 | `canvas_height` | `INT` | 64 ～ 8192 |
| 必填 | `canvas_state` | `STRING` | 文本 |
| 必填 | `canvas_width` | `INT` | 64 ～ 8192 |
| 必填 | `fit_background_size` | `BOOLEAN` | 布尔值 |
| 可选 | `Background` | `IMAGE` | 图像批次 |
| 可选 | `layer_1` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |

可作为工作流执行终点。

<a name="node-3"></a>

### Crop To Object (RMBG) 🖼️🎭

工作流标识 `AILab_CropObject`　·　菜单 `🧪AILab/🖼️IMAGE`

```mermaid
flowchart LR
    N["Crop To Object (RMBG)"]
    B["image · IMAGE<br/>mask · MASK<br/>padding · INT"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `image` | `IMAGE` | 图像批次 |
| 可选 | `mask` | `MASK` | 遮罩 |
| 可选 | `padding` | `INT` | 0 ～ 256 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |

<a name="node-4"></a>

### IC LoRA Concat (RMBG) 🖼️🎭

工作流标识 `AILab_ICLoRAConcat`　·　菜单 `🧪AILab/🖼️IMAGE`

```mermaid
flowchart LR
    N["IC LoRA Concat (RMBG)"]
    A["custom_size · INT<br/>layout · COMBO<br/>object_image · IMAGE"] -->|必填| N
    B["base_image · IMAGE<br/>base_mask · MASK<br/>object_mask · MASK"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>OBJECT_MASK · MASK<br/>BASE_MASK · MASK<br/>WIDTH · INT<br/>另有 3 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `custom_size` | `INT` | 0 ～ 16384 |
| 必填 | `layout` | `COMBO` | 下拉选项 |
| 必填 | `object_image` | `IMAGE` | 图像批次 |
| 可选 | `base_image` | `IMAGE` | 图像批次 |
| 可选 | `base_mask` | `MASK` | 遮罩 |
| 可选 | `object_mask` | `MASK` | 遮罩 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `OBJECT_MASK` | `MASK` | 遮罩 |
| 输出 3 | `BASE_MASK` | `MASK` | 遮罩 |
| 输出 4 | `WIDTH` | `INT` | 整数 |
| 输出 5 | `HEIGHT` | `INT` | 整数 |
| 输出 6 | `X` | `INT` | 整数 |
| 输出 7 | `Y` | `INT` | 整数 |

<a name="node-5"></a>

### Image and Mask to List (RMBG)

工作流标识 `AILab_ImageMaskToList`　·　菜单 `🧪AILab/🖼️IMAGE`

```mermaid
flowchart LR
    N["Image and Mask to List (RMBG)"]
    A["resize_mode · COMBO"] -->|必填| N
    B["image_1 · IMAGE<br/>image_2 · IMAGE<br/>image_3 · IMAGE<br/>image_4 · IMAGE<br/>另有 8 项"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>WIDTH · INT<br/>HEIGHT · INT<br/>另有 1 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `resize_mode` | `COMBO` | 下拉选项 |
| 可选 | `image_1` | `IMAGE` | 图像批次 |
| 可选 | `image_2` | `IMAGE` | 图像批次 |
| 可选 | `image_3` | `IMAGE` | 图像批次 |
| 可选 | `image_4` | `IMAGE` | 图像批次 |
| 可选 | `image_5` | `IMAGE` | 图像批次 |
| 可选 | `image_6` | `IMAGE` | 图像批次 |
| 可选 | `mask_1` | `MASK` | 遮罩 |
| 可选 | `mask_2` | `MASK` | 遮罩 |
| 可选 | `mask_3` | `MASK` | 遮罩 |
| 可选 | `mask_4` | `MASK` | 遮罩 |
| 可选 | `mask_5` | `MASK` | 遮罩 |
| 可选 | `mask_6` | `MASK` | 遮罩 |
| 输出 1 | `IMAGE` | `IMAGE` | 列表 |
| 输出 2 | `MASK` | `MASK` | 列表 |
| 输出 3 | `WIDTH` | `INT` | 整数 |
| 输出 4 | `HEIGHT` | `INT` | 整数 |
| 输出 5 | `BATCH_SIZE` | `INT` | 整数 |

<a name="node-6"></a>

### Image Combiner (RMBG) 🖼️

工作流标识 `AILab_ImageCombiner`　·　菜单 `🧪AILab/🖼️IMAGE`

```mermaid
flowchart LR
    N["Image Combiner (RMBG)"]
    A["background · IMAGE<br/>foreground · IMAGE<br/>foreground_opacity · FLOAT<br/>foreground_scale · FLOAT<br/>另有 3 项"] -->|必填| N
    B["foreground_mask · MASK"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>WIDTH · INT<br/>HEIGHT · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `background` | `IMAGE` | 图像批次 |
| 必填 | `foreground` | `IMAGE` | 图像批次 |
| 必填 | `foreground_opacity` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `foreground_scale` | `FLOAT` | 0.1 ～ 5.0 |
| 必填 | `mode` | `COMBO` | `normal` / `multiply` / `screen` / `overlay` / `add` / `subtract` |
| 必填 | `position_x` | `INT` | 0 ～ 100 |
| 必填 | `position_y` | `INT` | 0 ～ 100 |
| 可选 | `foreground_mask` | `MASK` | 遮罩 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `WIDTH` | `INT` | 整数 |
| 输出 3 | `HEIGHT` | `INT` | 整数 |

<a name="node-7"></a>

### Image Compare (RMBG) 🔀🖼️

工作流标识 `AILab_ImageCompareView`　·　菜单 `🧪AILab/🖼️IMAGE`

```mermaid
flowchart LR
    N["Image Compare (RMBG)"]
    A["image1 · IMAGE<br/>image2 · IMAGE<br/>match_size · BOOLEAN<br/>mode · COMBO"] -->|必填| N
    N -->|输出| Z["IMAGE<br/>DIFF_MASK · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image1` | `IMAGE` | 图像批次 |
| 必填 | `image2` | `IMAGE` | 图像批次 |
| 必填 | `match_size` | `BOOLEAN` | 布尔值 |
| 必填 | `mode` | `COMBO` | `left_right` / `up_down` / `overlay` / `difference` / `side_by_side` / `highlight_diff` |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `DIFF_MASK` | `MASK` | 遮罩 |

可作为工作流执行终点。

<a name="node-8"></a>

### Image Crop (RMBG) 🖼️

工作流标识 `AILab_ImageCrop`　·　菜单 `🧪AILab/🖼️IMAGE`

```mermaid
flowchart LR
    N["Image Crop (RMBG)"]
    A["height · INT<br/>image · IMAGE<br/>position · COMBO<br/>split · BOOLEAN<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["CROP · IMAGE<br/>REST · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `height` | `INT` | 0 ～ 16384 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `position` | `COMBO` | 下拉选项 |
| 必填 | `split` | `BOOLEAN` | 布尔值 |
| 必填 | `width` | `INT` | 0 ～ 16384 |
| 必填 | `x_offset` | `INT` | 整数 |
| 必填 | `y_offset` | `INT` | 整数 |
| 输出 1 | `CROP` | `IMAGE` | 图像批次 |
| 输出 2 | `REST` | `IMAGE` | 图像批次 |

<a name="node-9"></a>

### Image Preview (RMBG) 🖼️

工作流标识 `AILab_ImagePreview`　·　菜单 `🧪AILab/🖼️IMAGE`

```mermaid
flowchart LR
    N["Image Preview (RMBG)"]
    A["image · IMAGE"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

可作为工作流执行终点。

<a name="node-10"></a>

### Image Resize (RMBG) 🖼️🎭

工作流标识 `AILab_ImageResize`　·　菜单 `🧪AILab/🖼️IMAGE`

```mermaid
flowchart LR
    N["Image Resize (RMBG)"]
    A["crop_position · COMBO<br/>custom_height · INT<br/>custom_width · INT<br/>device · COMBO<br/>另有 9 项"] -->|必填| N
    B["mask · MASK"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>WIDTH · INT<br/>HEIGHT · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `crop_position` | `COMBO` | 下拉选项 |
| 必填 | `custom_height` | `INT` | 0 ～ 16384 |
| 必填 | `custom_width` | `INT` | 0 ～ 16384 |
| 必填 | `device` | `COMBO` | `cpu` / `gpu` |
| 必填 | `divisible_by` | `INT` | 1 ～ 512 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `megapixels` | `FLOAT` | 0.0 ～ 16.0 |
| 必填 | `output_mode` | `COMBO` | 下拉选项 |
| 必填 | `pad_color` | `COLORCODE` | — |
| 必填 | `resize_mode` | `COMBO` | 下拉选项 |
| 必填 | `resize_value` | `INT` | 0 ～ 16384 |
| 必填 | `scale_by` | `FLOAT` | 0.01 ～ 8.0 |
| 必填 | `upscale_method` | `COMBO` | `nearest-exact` / `bilinear` / `area` / `bicubic` / `lanczos` |
| 可选 | `mask` | `MASK` | 遮罩 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `WIDTH` | `INT` | 整数 |
| 输出 4 | `HEIGHT` | `INT` | 整数 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
