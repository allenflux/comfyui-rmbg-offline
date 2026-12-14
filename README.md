<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="RMBG · 分离图像主体并用遮罩更换背景"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/083-rmbg-color-mask.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

从图像中分离主体和背景，生成遮罩供抠图、局部修复或重新合成使用。可裁切目标、转换遮罩格式，并对照预览处理前后的结果。

## 使用示例

![载入商品照片 → 分离主体与背景 → 用遮罩合成新背景 → 对照检查商品边缘](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **3.3.5**　·　**44** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-rmbg-offline@3.3.5 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Reference Latent Mask (RMBG) 🖼️🎭**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Reference Latent Mask (RMBG) 🖼️🎭](docs-cn/ports-01.md#node-1) | `AILab_ReferenceLatentMask` | 6 / 0 | `CONDITIONING` · `LATENT` · `MASK` |
| [Canvas (RMBG)](docs-cn/ports-01.md#node-2) | `AILab_Canvas` | 6 / 2 | `IMAGE` · `MASK` |
| [Crop To Object (RMBG) 🖼️🎭](docs-cn/ports-01.md#node-3) | `AILab_CropObject` | 0 / 3 | `IMAGE` · `MASK` |
| [IC LoRA Concat (RMBG) 🖼️🎭](docs-cn/ports-01.md#node-4) | `AILab_ICLoRAConcat` | 3 / 3 | `IMAGE` · `MASK` · `INT` |
| [Image and Mask to List (RMBG)](docs-cn/ports-01.md#node-5) | `AILab_ImageMaskToList` | 1 / 12 | `IMAGE` · `MASK` · `INT` |
| [Image Combiner (RMBG) 🖼️](docs-cn/ports-01.md#node-6) | `AILab_ImageCombiner` | 7 / 1 | `IMAGE` · `INT` |
| [Image Compare (RMBG) 🔀🖼️](docs-cn/ports-01.md#node-7) | `AILab_ImageCompareView` | 4 / 0 | `IMAGE` · `MASK` |
| [Image Crop (RMBG) 🖼️](docs-cn/ports-01.md#node-8) | `AILab_ImageCrop` | 7 / 0 | `IMAGE` |
| [Image Preview (RMBG) 🖼️](docs-cn/ports-01.md#node-9) | `AILab_ImagePreview` | 1 / 0 | `IMAGE` |
| [Image Resize (RMBG) 🖼️🎭](docs-cn/ports-01.md#node-10) | `AILab_ImageResize` | 13 / 1 | `IMAGE` · `MASK` · `INT` |
| [Image Stitch (RMBG) 🖼️](docs-cn/ports-02.md#node-11) | `AILab_ImageStitch` | 9 / 3 | `IMAGE` · `INT` |
| [Image to List (RMBG)](docs-cn/ports-02.md#node-12) | `AILab_ImageToList` | 1 / 6 | `IMAGE` · `INT` |
| [Image/Mask Converter (RMBG) 🖼️🎭](docs-cn/ports-02.md#node-13) | `AILab_ImageMaskConvert` | 0 / 3 | `IMAGE` · `MASK` |
| [Image/Mask Preview (RMBG) 🖼️🎭](docs-cn/ports-02.md#node-14) | `AILab_Preview` | 0 / 2 | `IMAGE` · `MASK` |
| [Load Image (RMBG) 🖼️](docs-cn/ports-02.md#node-15) | `AILab_LoadImage` | 7 / 0 | `IMAGE` · `MASK` · `INT` |
| [Load Image Advanced (RMBG) 🖼️](docs-cn/ports-02.md#node-16) | `AILab_LoadImageAdvanced` | 8 / 0 | `IMAGE` · `MASK` · `INT` … |
| [Load Image Basic (RMBG) 🖼️](docs-cn/ports-02.md#node-17) | `AILab_LoadImageSimple` | 2 / 0 | `IMAGE` · `MASK` · `INT` |
| [Load Image Batch (RMBG) 🖼️](docs-cn/ports-02.md#node-18) | `AILab_LoadImageBatch` | 6 / 3 | `IMAGE` · `MASK` · `INT` |
| [Mask Combiner (RMBG) 🎭](docs-cn/ports-02.md#node-19) | `AILab_MaskCombiner` | 2 / 3 | `MASK` |
| [Mask Enhancer (RMBG) 🎭](docs-cn/ports-02.md#node-20) | `AILab_MaskEnhancer` | 1 / 6 | `MASK` |
| [Mask Extractor (RMBG) 🎭](docs-cn/ports-03.md#node-21) | `AILab_MaskExtractor` | 4 / 1 | `IMAGE` |
| [Mask Overlay (RMBG) 🖼️🎭](docs-cn/ports-03.md#node-22) | `AILab_MaskOverlay` | 2 / 2 | `IMAGE` · `MASK` |
| [Mask Preview (RMBG) 🎭](docs-cn/ports-03.md#node-23) | `AILab_MaskPreview` | 1 / 0 | `MASK` |
| [Resolution Selector (RMBG) ⛶](docs-cn/ports-03.md#node-24) | `AILab_Resolution_Selector` | 4 / 0 | `LATENT` · `INT` |
| [Side By Side Compare (RMBG) 🖼️🖼️](docs-cn/ports-03.md#node-25) | `AILab_ImageCompare` | 6 / 3 | `IMAGE` |
| [Unbatch Images (RMBG) 🖼️](docs-cn/ports-03.md#node-26) | `AILab_UnbatchImages` | 1 / 0 | `IMAGE` |
| [Color Input (RMBG) 🎨](docs-cn/ports-03.md#node-27) | `AILab_ColorInput` | 2 / 0 | `COLORCODE` |
| [Mask to List (RMBG)](docs-cn/ports-03.md#node-28) | `AILab_MaskToList` | 1 / 6 | `MASK` |
| [Accessories Segment (RMBG)](docs-cn/ports-03.md#node-29) | `FashionSegmentAccessories` | 0 / 28 | `ACCESSORIES_OPTIONS` |
| [BiRefNet (RMBG)](docs-cn/ports-03.md#node-30) | `BiRefNetRMBG` | 2 / 8 | `IMAGE` · `MASK` |
| [Body Segment (RMBG)](docs-cn/ports-04.md#node-31) | `BodySegment` | 1 / 18 | `IMAGE` · `MASK` |
| [Clothes Segment (RMBG)](docs-cn/ports-04.md#node-32) | `ClothesSegment` | 1 / 25 | `IMAGE` · `MASK` |
| [Color to Mask (RMBG) 🎭](docs-cn/ports-04.md#node-33) | `AILab_ColorToMask` | 4 / 0 | `MASK` |
| [Face Segment (RMBG)](docs-cn/ports-04.md#node-34) | `FaceSegment` | 1 / 22 | `IMAGE` · `MASK` |
| [Fashion Segment (RMBG)](docs-cn/ports-04.md#node-35) | `FashionSegmentClothing` | 1 / 26 | `IMAGE` · `MASK` |
| [Finegrain Box Segmenter (RMBG)](docs-cn/ports-04.md#node-36) | `AILab_FinegrainBoxSegment` | 1 / 9 | `IMAGE` · `MASK` |
| [Florence2 (RMBG)](docs-cn/ports-04.md#node-37) | `AILab_Florence2` | 7 / 3 | `IMAGE` · `MASK` · `JSON` … |
| [Lama Remover (RMBG)](docs-cn/ports-04.md#node-38) | `AILab_LamaRemover` | 4 / 1 | `IMAGE` |
| [Remove Background (RMBG)](docs-cn/ports-04.md#node-39) | `RMBG` | 2 / 9 | `IMAGE` · `MASK` |
| [SDMatte Matting (RMBG)](docs-cn/ports-04.md#node-40) | `AILab_SDMatte` | 4 / 10 | `IMAGE` · `MASK` |
| [VRMBG (Video Background Removal)](docs-cn/ports-05.md#node-41) | `AILab_VRMBG` | 1 / 7 | `IMAGE` · `MASK` |
| [YOLO Segmentation (RMBG)](docs-cn/ports-05.md#node-42) | `AILab_Yolo` | 3 / 15 | `IMAGE` · `MASK` |
| [YOLOv8 (RMBG)](docs-cn/ports-05.md#node-43) | `AILab_YoloV8` | 3 / 2 | `IMAGE` · `MASK` |
| [YOLOv8 Adv (RMBG)](docs-cn/ports-05.md#node-44) | `AILab_YoloV8Adv` | 3 / 9 | `IMAGE` · `MASK` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-rmbg-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-RMBG](https://github.com/1038lab/ComfyUI-RMBG) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`169` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `29` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `11` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
