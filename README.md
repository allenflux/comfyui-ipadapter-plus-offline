<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="IPAdapter Plus · 融合多张参考图并分别调整引导权重"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/054-ipadapter-vision-crop.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

用 IP-Adapter 为生成过程加入图像参考。可以批量编码参考图、组合多组特征与权重，或通过 FaceID 引入人脸特征。

## 使用示例

![准备多张参考图 → 分别编码图像特征 → 组合特征并调整权重 → 应用到生成模型](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **2.0.4**　·　**37** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-ipadapter-plus-offline@2.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **IPAdapter**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [IPAdapter](docs-cn/ports-01.md#node-1) | `IPAdapter` | 7 / 1 | `MODEL` |
| [IPAdapter Advanced](docs-cn/ports-01.md#node-2) | `IPAdapterAdvanced` | 9 / 3 | `MODEL` |
| [IPAdapter Batch (Adv.)](docs-cn/ports-01.md#node-3) | `IPAdapterBatch` | 9 / 3 | `MODEL` |
| [IPAdapter Precise Composition](docs-cn/ports-01.md#node-4) | `IPAdapterPreciseComposition` | 9 / 3 | `MODEL` |
| [IPAdapter Precise Composition Batch](docs-cn/ports-01.md#node-5) | `IPAdapterPreciseCompositionBatch` | 9 / 3 | `MODEL` |
| [IPAdapter Precise Style Transfer](docs-cn/ports-01.md#node-6) | `IPAdapterPreciseStyleTransfer` | 9 / 3 | `MODEL` |
| [IPAdapter Precise Style Transfer Batch](docs-cn/ports-01.md#node-7) | `IPAdapterPreciseStyleTransferBatch` | 9 / 3 | `MODEL` |
| [IPAdapter Unified Loader](docs-cn/ports-01.md#node-8) | `IPAdapterUnifiedLoader` | 2 / 1 | `MODEL` · `IPADAPTER` |
| [IPAdapter ClipVision Enhancer](docs-cn/ports-01.md#node-9) | `IPAdapterClipVisionEnhancer` | 11 / 3 | `MODEL` |
| [IPAdapter ClipVision Enhancer Batch](docs-cn/ports-01.md#node-10) | `IPAdapterClipVisionEnhancerBatch` | 11 / 3 | `MODEL` |
| [IPAdapter Mad Scientist](docs-cn/ports-02.md#node-11) | `IPAdapterMS` | 11 / 4 | `MODEL` |
| [IPAdapter Combine Embeds](docs-cn/ports-02.md#node-12) | `IPAdapterCombineEmbeds` | 2 / 4 | `EMBEDS` |
| [IPAdapter Embeds](docs-cn/ports-02.md#node-13) | `IPAdapterEmbeds` | 8 / 3 | `MODEL` |
| [IPAdapter Embeds Batch](docs-cn/ports-02.md#node-14) | `IPAdapterEmbedsBatch` | 8 / 3 | `MODEL` |
| [IPAdapter Encoder](docs-cn/ports-02.md#node-15) | `IPAdapterEncoder` | 3 / 2 | `EMBEDS` |
| [IPAdapter Load Embeds](docs-cn/ports-02.md#node-16) | `IPAdapterLoadEmbeds` | 1 / 0 | `EMBEDS` |
| [IPAdapter Save Embeds](docs-cn/ports-02.md#node-17) | `IPAdapterSaveEmbeds` | 2 / 0 | 执行终点 |
| [IPAdapter FaceID](docs-cn/ports-02.md#node-18) | `IPAdapterFaceID` | 10 / 4 | `MODEL` · `IMAGE` |
| [IPAdapter FaceID Batch](docs-cn/ports-02.md#node-19) | `IPAAdapterFaceIDBatch` | 10 / 4 | `MODEL` · `IMAGE` |
| [IPAdapter FaceID Kolors](docs-cn/ports-02.md#node-20) | `IPAdapterFaceIDKolors` | 11 / 4 | `MODEL` · `IMAGE` |
| [IPAdapter Unified Loader FaceID](docs-cn/ports-03.md#node-21) | `IPAdapterUnifiedLoaderFaceID` | 4 / 1 | `MODEL` · `IPADAPTER` |
| [IPAdapter InsightFace Loader](docs-cn/ports-03.md#node-22) | `IPAdapterInsightFaceLoader` | 2 / 0 | `INSIGHTFACE` |
| [IPAdapter Model Loader](docs-cn/ports-03.md#node-23) | `IPAdapterModelLoader` | 1 / 0 | `IPADAPTER` |
| [IPAdapter Unified Loader Community](docs-cn/ports-03.md#node-24) | `IPAdapterUnifiedLoaderCommunity` | 2 / 1 | `MODEL` · `IPADAPTER` |
| [IPAdapter Combine Params](docs-cn/ports-03.md#node-25) | `IPAdapterCombineParams` | 2 / 3 | `IPADAPTER_PARAMS` |
| [IPAdapter from Params](docs-cn/ports-03.md#node-26) | `IPAdapterFromParams` | 5 / 2 | `MODEL` |
| [IPAdapter Regional Conditioning](docs-cn/ports-03.md#node-27) | `IPAdapterRegionalConditioning` | 6 / 3 | `IPADAPTER_PARAMS` · `CONDITIONING` |
| [IPAdapter Style &amp; Composition Batch SDXL](docs-cn/ports-03.md#node-28) | `IPAdapterStyleCompositionBatch` | 10 / 3 | `MODEL` |
| [IPAdapter Style &amp; Composition SDXL](docs-cn/ports-03.md#node-29) | `IPAdapterStyleComposition` | 11 / 3 | `MODEL` |
| [IPAdapter Tiled](docs-cn/ports-03.md#node-30) | `IPAdapterTiled` | 10 / 3 | `MODEL` · `IMAGE` · `MASK` |
| [IPAdapter Tiled Batch](docs-cn/ports-04.md#node-31) | `IPAdapterTiledBatch` | 10 / 3 | `MODEL` · `IMAGE` · `MASK` |
| [IPAdapter Combine Weights](docs-cn/ports-04.md#node-32) | `IPAdapterCombineWeights` | 2 / 0 | `FLOAT` · `INT` |
| [IPAdapter Noise](docs-cn/ports-04.md#node-33) | `IPAdapterNoise` | 3 / 1 | `IMAGE` |
| [Prep Image For ClipVision](docs-cn/ports-04.md#node-34) | `PrepImageForClipVision` | 4 / 0 | `IMAGE` |
| [IPAdapter Weights](docs-cn/ports-04.md#node-35) | `IPAdapterWeights` | 8 / 1 | `FLOAT` · `INT` · `IMAGE` … |
| [IPAdapter Weights From Strategy](docs-cn/ports-04.md#node-36) | `IPAdapterWeightsFromStrategy` | 1 / 1 | `FLOAT` · `INT` · `IMAGE` … |
| [Prompt Schedule From Weights Strategy](docs-cn/ports-04.md#node-37) | `IPAdapterPromptScheduleFromWeightsStrategy` | 2 / 0 | `STRING` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
