# RMBG · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<details>
<summary>Jump to a menu</summary>

- [🧪AILab/🎭Inpaint](#group-1) (1)
- [🧪AILab/🖼️IMAGE](#group-2) (25)
- [🧪AILab/🛠️UTIL/🔄IO](#group-3) (1)
- [🧪AILab/🦠MASK](#group-4) (1)
- [🧪AILab/🧽RMBG](#group-5) (16)

</details>

<a name="group-1"></a>

### 🧪AILab/🎭Inpaint

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Reference Latent Mask (RMBG) 🖼️🎭](ports-01.md#node-1) | `AILab_ReferenceLatentMask` | 6 / 0 | `CONDITIONING` · `LATENT` · `MASK` |

<a name="group-2"></a>

### 🧪AILab/🖼️IMAGE

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Canvas (RMBG)](ports-01.md#node-2) | `AILab_Canvas` | 6 / 2 | `IMAGE` · `MASK` |
| [Crop To Object (RMBG) 🖼️🎭](ports-01.md#node-3) | `AILab_CropObject` | 0 / 3 | `IMAGE` · `MASK` |
| [IC LoRA Concat (RMBG) 🖼️🎭](ports-01.md#node-4) | `AILab_ICLoRAConcat` | 3 / 3 | `IMAGE` · `MASK` · `INT` |
| [Image and Mask to List (RMBG)](ports-01.md#node-5) | `AILab_ImageMaskToList` | 1 / 12 | `IMAGE` · `MASK` · `INT` |
| [Image Combiner (RMBG) 🖼️](ports-01.md#node-6) | `AILab_ImageCombiner` | 7 / 1 | `IMAGE` · `INT` |
| [Image Compare (RMBG) 🔀🖼️](ports-01.md#node-7) | `AILab_ImageCompareView` | 4 / 0 | `IMAGE` · `MASK` |
| [Image Crop (RMBG) 🖼️](ports-01.md#node-8) | `AILab_ImageCrop` | 7 / 0 | `IMAGE` |
| [Image Preview (RMBG) 🖼️](ports-01.md#node-9) | `AILab_ImagePreview` | 1 / 0 | `IMAGE` |
| [Image Resize (RMBG) 🖼️🎭](ports-01.md#node-10) | `AILab_ImageResize` | 13 / 1 | `IMAGE` · `MASK` · `INT` |
| [Image Stitch (RMBG) 🖼️](ports-02.md#node-11) | `AILab_ImageStitch` | 9 / 3 | `IMAGE` · `INT` |
| [Image to List (RMBG)](ports-02.md#node-12) | `AILab_ImageToList` | 1 / 6 | `IMAGE` · `INT` |
| [Image/Mask Converter (RMBG) 🖼️🎭](ports-02.md#node-13) | `AILab_ImageMaskConvert` | 0 / 3 | `IMAGE` · `MASK` |
| [Image/Mask Preview (RMBG) 🖼️🎭](ports-02.md#node-14) | `AILab_Preview` | 0 / 2 | `IMAGE` · `MASK` |
| [Load Image (RMBG) 🖼️](ports-02.md#node-15) | `AILab_LoadImage` | 7 / 0 | `IMAGE` · `MASK` · `INT` |
| [Load Image Advanced (RMBG) 🖼️](ports-02.md#node-16) | `AILab_LoadImageAdvanced` | 8 / 0 | `IMAGE` · `MASK` · `INT` … |
| [Load Image Basic (RMBG) 🖼️](ports-02.md#node-17) | `AILab_LoadImageSimple` | 2 / 0 | `IMAGE` · `MASK` · `INT` |
| [Load Image Batch (RMBG) 🖼️](ports-02.md#node-18) | `AILab_LoadImageBatch` | 6 / 3 | `IMAGE` · `MASK` · `INT` |
| [Mask Combiner (RMBG) 🎭](ports-02.md#node-19) | `AILab_MaskCombiner` | 2 / 3 | `MASK` |
| [Mask Enhancer (RMBG) 🎭](ports-02.md#node-20) | `AILab_MaskEnhancer` | 1 / 6 | `MASK` |
| [Mask Extractor (RMBG) 🎭](ports-03.md#node-21) | `AILab_MaskExtractor` | 4 / 1 | `IMAGE` |
| [Mask Overlay (RMBG) 🖼️🎭](ports-03.md#node-22) | `AILab_MaskOverlay` | 2 / 2 | `IMAGE` · `MASK` |
| [Mask Preview (RMBG) 🎭](ports-03.md#node-23) | `AILab_MaskPreview` | 1 / 0 | `MASK` |
| [Resolution Selector (RMBG) ⛶](ports-03.md#node-24) | `AILab_Resolution_Selector` | 4 / 0 | `LATENT` · `INT` |
| [Side By Side Compare (RMBG) 🖼️🖼️](ports-03.md#node-25) | `AILab_ImageCompare` | 6 / 3 | `IMAGE` |
| [Unbatch Images (RMBG) 🖼️](ports-03.md#node-26) | `AILab_UnbatchImages` | 1 / 0 | `IMAGE` |

<a name="group-3"></a>

### 🧪AILab/🛠️UTIL/🔄IO

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Color Input (RMBG) 🎨](ports-03.md#node-27) | `AILab_ColorInput` | 2 / 0 | `COLORCODE` |

<a name="group-4"></a>

### 🧪AILab/🦠MASK

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Mask to List (RMBG)](ports-03.md#node-28) | `AILab_MaskToList` | 1 / 6 | `MASK` |

<a name="group-5"></a>

### 🧪AILab/🧽RMBG

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Accessories Segment (RMBG)](ports-03.md#node-29) | `FashionSegmentAccessories` | 0 / 28 | `ACCESSORIES_OPTIONS` |
| [BiRefNet (RMBG)](ports-03.md#node-30) | `BiRefNetRMBG` | 2 / 8 | `IMAGE` · `MASK` |
| [Body Segment (RMBG)](ports-04.md#node-31) | `BodySegment` | 1 / 18 | `IMAGE` · `MASK` |
| [Clothes Segment (RMBG)](ports-04.md#node-32) | `ClothesSegment` | 1 / 25 | `IMAGE` · `MASK` |
| [Color to Mask (RMBG) 🎭](ports-04.md#node-33) | `AILab_ColorToMask` | 4 / 0 | `MASK` |
| [Face Segment (RMBG)](ports-04.md#node-34) | `FaceSegment` | 1 / 22 | `IMAGE` · `MASK` |
| [Fashion Segment (RMBG)](ports-04.md#node-35) | `FashionSegmentClothing` | 1 / 26 | `IMAGE` · `MASK` |
| [Finegrain Box Segmenter (RMBG)](ports-04.md#node-36) | `AILab_FinegrainBoxSegment` | 1 / 9 | `IMAGE` · `MASK` |
| [Florence2 (RMBG)](ports-04.md#node-37) | `AILab_Florence2` | 7 / 3 | `IMAGE` · `MASK` · `JSON` … |
| [Lama Remover (RMBG)](ports-04.md#node-38) | `AILab_LamaRemover` | 4 / 1 | `IMAGE` |
| [Remove Background (RMBG)](ports-04.md#node-39) | `RMBG` | 2 / 9 | `IMAGE` · `MASK` |
| [SDMatte Matting (RMBG)](ports-04.md#node-40) | `AILab_SDMatte` | 4 / 10 | `IMAGE` · `MASK` |
| [VRMBG (Video Background Removal)](ports-05.md#node-41) | `AILab_VRMBG` | 1 / 7 | `IMAGE` · `MASK` |
| [YOLO Segmentation (RMBG)](ports-05.md#node-42) | `AILab_Yolo` | 3 / 15 | `IMAGE` · `MASK` |
| [YOLOv8 (RMBG)](ports-05.md#node-43) | `AILab_YoloV8` | 3 / 2 | `IMAGE` · `MASK` |
| [YOLOv8 Adv (RMBG)](ports-05.md#node-44) | `AILab_YoloV8Adv` | 3 / 9 | `IMAGE` · `MASK` |
