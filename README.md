# IPAdapter Plus

简体中文 · [English](README.en.md)

## 简介

用 IP-Adapter 为生成过程加入图像参考。

**主要功能**

- 分别输出正向和负向图像特征
- 单个组合节点最多接收五组特征
- 支持注意力遮罩、权重曲线和生效区间

<details>
<summary>常用参数的可选值</summary>

- [IPAdapter Combine Embeds](docs-cn/ports-02.md#node-12) · `method`  
  `concat` · `add` · `subtract` · `average` · `norm average` · `max` · `min`

</details>

<a name="catalog"></a>

[查看全部 37 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>混合多张参考图的特征</summary>

想让两张参考图共同影响结果时，可先分别编码，再组合图像特征并调整各自权重。处理人像时也可以单独提取人脸特征。

相关节点　[IPAdapter Encoder](docs-cn/ports-02.md#node-15) · [IPAdapter Combine Embeds](docs-cn/ports-02.md#node-12) · [IPAdapter Embeds](docs-cn/ports-02.md#node-13)

![混合多张参考图的特征](docs-cn/art/workflow.svg)

![IPAdapter Encoder 接线图](docs-cn/art/node-015.svg)

</details>

<details>
<summary>视觉编码前的中心裁切</summary>

对横向图像做中心裁切，使用 `BILINEAR` 插值，并将锐化强度设为 `0.0`。

示例节点　[Prep Image For ClipVision](docs-cn/ports-04.md#node-34)

![视觉编码前的中心裁切](docs-cn/art/node-034.svg)

</details>

## ComfyUI 工作流

[视觉编码前的中心裁切 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/054-ipadapter-vision-crop.json)

预览图尺寸应为 `224 × 224` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-ipadapter-plus-offline@2.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `IPAdapter Combine Embeds`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-ipadapter-plus-offline

Offline-ready, memory-guarded repackaging of [ComfyUI_IPAdapter_plus](https://github.com/cubiq/ComfyUI_IPAdapter_plus) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`13` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `4` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
