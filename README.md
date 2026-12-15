# RMBG

简体中文 · [English](README.en.md)

## 简介

从图像中分离主体和背景，生成遮罩供抠图、局部修复或重新合成使用。

**主要功能**

- 可选择分割模型和背景颜色
- 独立调整遮罩模糊、边缘偏移和检测灵敏度
- 同时输出处理后的图像、遮罩和遮罩预览图

<details>
<summary>常用参数的可选值</summary>

- [Load Image (RMBG) 🖼️](docs-cn/ports-02.md#node-15) · `resize_mode`  
  `longest_side` · `shortest_side` · `width` · `height`
- [Load Image (RMBG) 🖼️](docs-cn/ports-02.md#node-15) · `upscale_method`  
  `nearest-exact` · `bilinear` · `area` · `bicubic` · `lanczos`

</details>

<a name="catalog"></a>

[查看全部 44 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>替换商品照片的背景</summary>

拍摄商品后，可以将商品从背景中分离出来，用生成的遮罩替换背景。将处理前后的图像并排预览，重点检查细小轮廓和透明边缘。

相关节点　[Load Image (RMBG) 🖼️](docs-cn/ports-02.md#node-15) · [Remove Background (RMBG)](docs-cn/ports-04.md#node-39) · [Side By Side Compare (RMBG) 🖼️🖼️](docs-cn/ports-03.md#node-25)

![替换商品照片的背景](docs-cn/art/workflow.svg)

![Load Image (RMBG) 🖼️ 接线图](docs-cn/art/node-015.svg)

</details>

<details>
<summary>按颜色提取遮罩</summary>

以 `#4280D4` 为目标色，将匹配阈值设为 `4`，保留原始遮罩方向。

示例节点　[Color to Mask (RMBG) 🎭](docs-cn/ports-04.md#node-33)

![按颜色提取遮罩](docs-cn/art/node-033.svg)

</details>

## ComfyUI 工作流

[按颜色提取遮罩 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/083-rmbg-color-mask.json)

预览图尺寸应为 `64 × 64` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-rmbg-offline@3.3.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Remove Background (RMBG)`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
