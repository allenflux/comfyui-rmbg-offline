# RMBG · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `AILab_MaskExtractor`　·　菜单 `🧪AILab/🖼️IMAGE`

![Mask Extractor (RMBG) 🎭 · 接线图](art/node-021.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `background` | `COMBO` | 下拉选项 |
| 必填 | `background_color` | `COLORCODE` | — |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `mode` | `COMBO` | `extract_masked_area` / `apply_mask` / `invert_mask` |
| 可选 | `mask` | `MASK` | 遮罩 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-22"></a>

### Mask Overlay (RMBG) 🖼️🎭

工作流标识 `AILab_MaskOverlay`　·　菜单 `🧪AILab/🖼️IMAGE`

![Mask Overlay (RMBG) 🖼️🎭 · 接线图](art/node-022.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask_color` | `COLORCODE` | — |
| 必填 | `mask_opacity` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `image` | `IMAGE` | 图像批次 |
| 可选 | `mask` | `MASK` | 遮罩 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |

可作为工作流执行终点。

<a name="node-23"></a>

### Mask Preview (RMBG) 🎭

工作流标识 `AILab_MaskPreview`　·　菜单 `🧪AILab/🖼️IMAGE`

![Mask Preview (RMBG) 🎭 · 接线图](art/node-023.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 输出 1 | `MASK` | `MASK` | 遮罩 |

可作为工作流执行终点。

<a name="node-24"></a>

### Resolution Selector (RMBG) ⛶

工作流标识 `AILab_Resolution_Selector`　·　菜单 `🧪AILab/🖼️IMAGE`

![Resolution Selector (RMBG) ⛶ · 接线图](art/node-024.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `aspect_ratio` | `COMBO` | 下拉选项 |
| 必填 | `batch_size` | `INT` | 1 ～ 4096 |
| 必填 | `megapixels` | `FLOAT` | 0.01 ～ 16.0 |
| 必填 | `multiple` | `INT` | 8 ～ 128 |
| 输出 1 | `latent` | `LATENT` | 潜空间样本 |
| 输出 2 | `width` | `INT` | 整数 |
| 输出 3 | `height` | `INT` | 整数 |

<a name="node-25"></a>

### Side By Side Compare (RMBG) 🖼️🖼️

工作流标识 `AILab_ImageCompare`　·　菜单 `🧪AILab/🖼️IMAGE`

![Side By Side Compare (RMBG) 🖼️🖼️ · 接线图](art/node-025.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `bg_color` | `COLORCODE` | — |
| 必填 | `size_base` | `COMBO` | 下拉选项 |
| 必填 | `text1` | `STRING` | 文本 |
| 必填 | `text2` | `STRING` | 文本 |
| 必填 | `text3` | `STRING` | 文本 |
| 必填 | `text_color` | `COLORCODE` | — |
| 可选 | `image1` | `IMAGE` | 图像批次 |
| 可选 | `image2` | `IMAGE` | 图像批次 |
| 可选 | `image3` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-26"></a>

### Unbatch Images (RMBG) 🖼️

工作流标识 `AILab_UnbatchImages`　·　菜单 `🧪AILab/🖼️IMAGE`

![Unbatch Images (RMBG) 🖼️ · 接线图](art/node-026.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 输出 1 | `image_1` | `IMAGE` | 图像批次 |
| 输出 2 | `image_2` | `IMAGE` | 图像批次 |
| 输出 3 | `image_3` | `IMAGE` | 图像批次 |
| 输出 4 | `image_4` | `IMAGE` | 图像批次 |
| 输出 5 | `image_5` | `IMAGE` | 图像批次 |
| 输出 6 | `image_6` | `IMAGE` | 图像批次 |
| 输出 7 | `image_7` | `IMAGE` | 图像批次 |
| 输出 8 | `image_8` | `IMAGE` | 图像批次 |

可作为工作流执行终点。

<a name="node-27"></a>

### Color Input (RMBG) 🎨

工作流标识 `AILab_ColorInput`　·　菜单 `🧪AILab/🛠️UTIL/🔄IO`

![Color Input (RMBG) 🎨 · 接线图](art/node-027.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `color` | `STRING` | 文本 |
| 必填 | `preset` | `COMBO` | 下拉选项 |
| 输出 1 | `COLOR` | `COLORCODE` | — |

<a name="node-28"></a>

### Mask to List (RMBG)

工作流标识 `AILab_MaskToList`　·　菜单 `🧪AILab/🦠MASK`

![Mask to List (RMBG) · 接线图](art/node-028.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `resize_mode` | `COMBO` | 下拉选项 |
| 可选 | `mask_1` | `MASK` | 遮罩 |
| 可选 | `mask_2` | `MASK` | 遮罩 |
| 可选 | `mask_3` | `MASK` | 遮罩 |
| 可选 | `mask_4` | `MASK` | 遮罩 |
| 可选 | `mask_5` | `MASK` | 遮罩 |
| 可选 | `mask_6` | `MASK` | 遮罩 |
| 输出 1 | `MASK` | `MASK` | 列表 |

<a name="node-29"></a>

### Accessories Segment (RMBG)

工作流标识 `FashionSegmentAccessories`　·　菜单 `🧪AILab/🧽RMBG`

![Accessories Segment (RMBG) · 接线图](art/node-029.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `applique` | `BOOLEAN` | 布尔值 |
| 可选 | `bag, wallet` | `BOOLEAN` | 布尔值 |
| 可选 | `bead` | `BOOLEAN` | 布尔值 |
| 可选 | `belt` | `BOOLEAN` | 布尔值 |
| 可选 | `bow` | `BOOLEAN` | 布尔值 |
| 可选 | `buckle` | `BOOLEAN` | 布尔值 |
| 可选 | `collar` | `BOOLEAN` | 布尔值 |
| 可选 | `epaulette` | `BOOLEAN` | 布尔值 |
| 可选 | `flower` | `BOOLEAN` | 布尔值 |
| 可选 | `fringe` | `BOOLEAN` | 布尔值 |
| 可选 | `glasses` | `BOOLEAN` | 布尔值 |
| 可选 | `glove` | `BOOLEAN` | 布尔值 |
| 可选 | `hat` | `BOOLEAN` | 布尔值 |
| 可选 | `headband, head covering, hair accessory` | `BOOLEAN` | 布尔值 |
| 可选 | `lapel` | `BOOLEAN` | 布尔值 |
| 可选 | `leg warmer` | `BOOLEAN` | 布尔值 |
| 可选 | `neckline` | `BOOLEAN` | 布尔值 |
| 可选 | `pocket` | `BOOLEAN` | 布尔值 |
| 可选 | `ribbon` | `BOOLEAN` | 布尔值 |
| 可选 | `rivet` | `BOOLEAN` | 布尔值 |
| 可选 | `ruffle` | `BOOLEAN` | 布尔值 |
| 可选 | `scarf` | `BOOLEAN` | 布尔值 |
| 可选 | `sequin` | `BOOLEAN` | 布尔值 |
| 可选 | `tassel` | `BOOLEAN` | 布尔值 |
| 可选 | `tie` | `BOOLEAN` | 布尔值 |
| 可选 | `umbrella` | `BOOLEAN` | 布尔值 |
| 可选 | `watch` | `BOOLEAN` | 布尔值 |
| 可选 | `zipper` | `BOOLEAN` | 布尔值 |
| 输出 1 | `accessories_options` | `ACCESSORIES_OPTIONS` | — |

<a name="node-30"></a>

### BiRefNet (RMBG)

工作流标识 `BiRefNetRMBG`　·　菜单 `🧪AILab/🧽RMBG`

![BiRefNet (RMBG) · 接线图](art/node-030.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `model` | `COMBO` | 下拉选项 |
| 可选 | `background` | `COMBO` | 下拉选项 |
| 可选 | `background_color` | `COLORCODE` | — |
| 可选 | `invert_output` | `BOOLEAN` | 布尔值 |
| 可选 | `mask_blur` | `INT` | 0 ～ 64 |
| 可选 | `mask_offset` | `INT` | -20 ～ 20 |
| 可选 | `refine_foreground` | `BOOLEAN` | 布尔值 |
| 可选 | `sensitivity` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `unload_model` | `BOOLEAN` | 布尔值 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |
| 输出 3 | `MASK_IMAGE` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)
