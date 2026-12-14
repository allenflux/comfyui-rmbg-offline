# ComfyUI-RMBG · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `AILab_ImageStitch`　·　菜单 `🧪AILab/🖼️IMAGE`

```mermaid
flowchart LR
    N["Image Stitch (RMBG)"]
    A["background_color · COLORCODE<br/>image1 · IMAGE<br/>match_image_size · BOOLEAN<br/>max_height · INT<br/>另有 5 项"] -->|必填| N
    B["image2 · IMAGE<br/>image3 · IMAGE<br/>image4 · IMAGE"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>WIDTH · INT<br/>HEIGHT · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `background_color` | `COLORCODE` | — |
| 必填 | `image1` | `IMAGE` | 图像批次 |
| 必填 | `match_image_size` | `BOOLEAN` | 布尔值 |
| 必填 | `max_height` | `INT` | 0 ～ 16384 |
| 必填 | `max_width` | `INT` | 0 ～ 16384 |
| 必填 | `megapixels` | `FLOAT` | 0.0 ～ 16.0 |
| 必填 | `spacing_width` | `INT` | 0 ～ 512 |
| 必填 | `stitch_mode` | `COMBO` | 下拉选项 |
| 必填 | `upscale_method` | `COMBO` | `nearest-exact` / `bilinear` / `area` / `bicubic` / `lanczos` |
| 可选 | `image2` | `IMAGE` | 图像批次 |
| 可选 | `image3` | `IMAGE` | 图像批次 |
| 可选 | `image4` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `WIDTH` | `INT` | 整数 |
| 输出 3 | `HEIGHT` | `INT` | 整数 |

<a name="node-12"></a>

### Image to List (RMBG)

工作流标识 `AILab_ImageToList`　·　菜单 `🧪AILab/🖼️IMAGE`

```mermaid
flowchart LR
    N["Image to List (RMBG)"]
    A["resize_mode · COMBO"] -->|必填| N
    B["image_1 · IMAGE<br/>image_2 · IMAGE<br/>image_3 · IMAGE<br/>image_4 · IMAGE<br/>另有 2 项"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>WIDTH · INT<br/>HEIGHT · INT<br/>BATCH_SIZE · INT"]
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
| 输出 1 | `IMAGE` | `IMAGE` | 列表 |
| 输出 2 | `WIDTH` | `INT` | 整数 |
| 输出 3 | `HEIGHT` | `INT` | 整数 |
| 输出 4 | `BATCH_SIZE` | `INT` | 整数 |

<a name="node-13"></a>

### Image/Mask Converter (RMBG) 🖼️🎭

工作流标识 `AILab_ImageMaskConvert`　·　菜单 `🧪AILab/🖼️IMAGE`

```mermaid
flowchart LR
    N["Image/Mask Converter (RMBG)"]
    B["image · IMAGE<br/>mask · MASK<br/>mask_channel · COMBO"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `image` | `IMAGE` | 图像批次 |
| 可选 | `mask` | `MASK` | 遮罩 |
| 可选 | `mask_channel` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |

<a name="node-14"></a>

### Image/Mask Preview (RMBG) 🖼️🎭

工作流标识 `AILab_Preview`　·　菜单 `🧪AILab/🖼️IMAGE`

```mermaid
flowchart LR
    N["Image/Mask Preview (RMBG)"]
    B["image · IMAGE<br/>mask · MASK"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `image` | `IMAGE` | 图像批次 |
| 可选 | `mask` | `MASK` | 遮罩 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |

可作为工作流执行终点。

<a name="node-15"></a>

### Load Image (RMBG) 🖼️

工作流标识 `AILab_LoadImage`　·　菜单 `🧪AILab/🖼️IMAGE`

```mermaid
flowchart LR
    N["Load Image (RMBG)"]
    A["image · COMBO<br/>image_path_or_URL · STRING<br/>megapixels · FLOAT<br/>resize_mode · COMBO<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>WIDTH · INT<br/>HEIGHT · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `COMBO` | 下拉选项 |
| 必填 | `image_path_or_URL` | `STRING` | 文本 |
| 必填 | `megapixels` | `FLOAT` | 0.0 ～ 16.0 |
| 必填 | `resize_mode` | `COMBO` | 下拉选项 |
| 必填 | `scale_by` | `FLOAT` | 0.01 ～ 8.0 |
| 必填 | `size` | `INT` | 0 ～ 16384 |
| 必填 | `upscale_method` | `COMBO` | `nearest-exact` / `bilinear` / `area` / `bicubic` / `lanczos` |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `WIDTH` | `INT` | 整数 |
| 输出 4 | `HEIGHT` | `INT` | 整数 |

<a name="node-16"></a>

### Load Image Advanced (RMBG) 🖼️

工作流标识 `AILab_LoadImageAdvanced`　·　菜单 `🧪AILab/🖼️IMAGE`

```mermaid
flowchart LR
    N["Load Image Advanced (RMBG)"]
    A["image · COMBO<br/>image_path_or_URL · STRING<br/>mask_channel · COMBO<br/>megapixels · FLOAT<br/>另有 4 项"] -->|必填| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>MASK_IMAGE · IMAGE<br/>WIDTH · INT<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `COMBO` | 下拉选项 |
| 必填 | `image_path_or_URL` | `STRING` | 文本 |
| 必填 | `mask_channel` | `COMBO` | 下拉选项 |
| 必填 | `megapixels` | `FLOAT` | 0.0 ～ 16.0 |
| 必填 | `resize_mode` | `COMBO` | 下拉选项 |
| 必填 | `scale_by` | `FLOAT` | 0.01 ～ 8.0 |
| 必填 | `size` | `INT` | 0 ～ 16384 |
| 必填 | `upscale_method` | `COMBO` | `nearest-exact` / `bilinear` / `area` / `bicubic` / `lanczos` |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `MASK_IMAGE` | `IMAGE` | 图像批次 |
| 输出 4 | `WIDTH` | `INT` | 整数 |
| 输出 5 | `HEIGHT` | `INT` | 整数 |
| 输出 6 | `METADATA` | `STRING` | 文本 |

<a name="node-17"></a>

### Load Image Basic (RMBG) 🖼️

工作流标识 `AILab_LoadImageSimple`　·　菜单 `🧪AILab/🖼️IMAGE`

```mermaid
flowchart LR
    N["Load Image Basic (RMBG)"]
    A["image · COMBO<br/>image_path_or_URL · STRING"] -->|必填| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>WIDTH · INT<br/>HEIGHT · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `COMBO` | 下拉选项 |
| 必填 | `image_path_or_URL` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `WIDTH` | `INT` | 整数 |
| 输出 4 | `HEIGHT` | `INT` | 整数 |

<a name="node-18"></a>

### Load Image Batch (RMBG) 🖼️

工作流标识 `AILab_LoadImageBatch`　·　菜单 `🧪AILab/🖼️IMAGE`

```mermaid
flowchart LR
    N["Load Image Batch (RMBG)"]
    A["megapixels · FLOAT<br/>path_or_urls · STRING<br/>resize_mode · COMBO<br/>scale_by · FLOAT<br/>另有 2 项"] -->|必填| N
    B["batch_size · INT<br/>sort_method · COMBO<br/>start_from · INT"] -->|可选| N
    N -->|输出| Z["IMAGE<br/>MASK<br/>WIDTH · INT<br/>HEIGHT · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `megapixels` | `FLOAT` | 0.0 ～ 16.0 |
| 必填 | `path_or_urls` | `STRING` | 文本 |
| 必填 | `resize_mode` | `COMBO` | 下拉选项 |
| 必填 | `scale_by` | `FLOAT` | 0.01 ～ 8.0 |
| 必填 | `size` | `INT` | 0 ～ 16384 |
| 必填 | `upscale_method` | `COMBO` | `nearest-exact` / `bilinear` / `area` / `bicubic` / `lanczos` |
| 可选 | `batch_size` | `INT` | 整数 |
| 可选 | `sort_method` | `COMBO` | 下拉选项 |
| 可选 | `start_from` | `INT` | 整数 |
| 输出 1 | `IMAGE` | `IMAGE` | 列表 |
| 输出 2 | `MASK` | `MASK` | 列表 |
| 输出 3 | `WIDTH` | `INT` | 列表 |
| 输出 4 | `HEIGHT` | `INT` | 列表 |

<a name="node-19"></a>

### Mask Combiner (RMBG) 🎭

工作流标识 `AILab_MaskCombiner`　·　菜单 `🧪AILab/🖼️IMAGE`

```mermaid
flowchart LR
    N["Mask Combiner (RMBG)"]
    A["mask_1 · MASK<br/>mode · COMBO"] -->|必填| N
    B["mask_2 · MASK<br/>mask_3 · MASK<br/>mask_4 · MASK"] -->|可选| N
    N -->|输出| Z["MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask_1` | `MASK` | 遮罩 |
| 必填 | `mode` | `COMBO` | `combine` / `intersection` / `difference` |
| 可选 | `mask_2` | `MASK` | 遮罩 |
| 可选 | `mask_3` | `MASK` | 遮罩 |
| 可选 | `mask_4` | `MASK` | 遮罩 |
| 输出 1 | `MASK` | `MASK` | 遮罩 |

<a name="node-20"></a>

### Mask Enhancer (RMBG) 🎭

工作流标识 `AILab_MaskEnhancer`　·　菜单 `🧪AILab/🖼️IMAGE`

```mermaid
flowchart LR
    N["Mask Enhancer (RMBG)"]
    A["mask · MASK"] -->|必填| N
    B["fill_holes · BOOLEAN<br/>invert_output · BOOLEAN<br/>mask_blur · INT<br/>mask_offset · INT<br/>另有 2 项"] -->|可选| N
    N -->|输出| Z["MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 可选 | `fill_holes` | `BOOLEAN` | 布尔值 |
| 可选 | `invert_output` | `BOOLEAN` | 布尔值 |
| 可选 | `mask_blur` | `INT` | 0 ～ 64 |
| 可选 | `mask_offset` | `INT` | -64 ～ 64 |
| 可选 | `sensitivity` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `smooth` | `FLOAT` | 0.0 ～ 128.0 |
| 输出 1 | `MASK` | `MASK` | 遮罩 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
