# IPAdapter Plus · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<details>
<summary>跳转到菜单分组</summary>

- [ipadapter](#group-1) (8)
- [ipadapter/dev](#group-2) (3)
- [ipadapter/embeds](#group-3) (6)
- [ipadapter/faceid](#group-4) (4)
- [ipadapter/loaders](#group-5) (3)
- [ipadapter/params](#group-6) (3)
- [ipadapter/style_composition](#group-7) (2)
- [ipadapter/tiled](#group-8) (2)
- [ipadapter/utils](#group-9) (3)
- [ipadapter/weights](#group-10) (3)

</details>

<a name="group-1"></a>

### ipadapter

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [IPAdapter](ports-01.md#node-1) | `IPAdapter` | 7 / 1 | `MODEL` |
| [IPAdapter Advanced](ports-01.md#node-2) | `IPAdapterAdvanced` | 9 / 3 | `MODEL` |
| [IPAdapter Batch (Adv.)](ports-01.md#node-3) | `IPAdapterBatch` | 9 / 3 | `MODEL` |
| [IPAdapter Precise Composition](ports-01.md#node-4) | `IPAdapterPreciseComposition` | 9 / 3 | `MODEL` |
| [IPAdapter Precise Composition Batch](ports-01.md#node-5) | `IPAdapterPreciseCompositionBatch` | 9 / 3 | `MODEL` |
| [IPAdapter Precise Style Transfer](ports-01.md#node-6) | `IPAdapterPreciseStyleTransfer` | 9 / 3 | `MODEL` |
| [IPAdapter Precise Style Transfer Batch](ports-01.md#node-7) | `IPAdapterPreciseStyleTransferBatch` | 9 / 3 | `MODEL` |
| [IPAdapter Unified Loader](ports-01.md#node-8) | `IPAdapterUnifiedLoader` | 2 / 1 | `MODEL` · `IPADAPTER` |

<a name="group-2"></a>

### ipadapter/dev

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [IPAdapter ClipVision Enhancer](ports-01.md#node-9) | `IPAdapterClipVisionEnhancer` | 11 / 3 | `MODEL` |
| [IPAdapter ClipVision Enhancer Batch](ports-01.md#node-10) | `IPAdapterClipVisionEnhancerBatch` | 11 / 3 | `MODEL` |
| [IPAdapter Mad Scientist](ports-02.md#node-11) | `IPAdapterMS` | 11 / 4 | `MODEL` |

<a name="group-3"></a>

### ipadapter/embeds

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [IPAdapter Combine Embeds](ports-02.md#node-12) | `IPAdapterCombineEmbeds` | 2 / 4 | `EMBEDS` |
| [IPAdapter Embeds](ports-02.md#node-13) | `IPAdapterEmbeds` | 8 / 3 | `MODEL` |
| [IPAdapter Embeds Batch](ports-02.md#node-14) | `IPAdapterEmbedsBatch` | 8 / 3 | `MODEL` |
| [IPAdapter Encoder](ports-02.md#node-15) | `IPAdapterEncoder` | 3 / 2 | `EMBEDS` |
| [IPAdapter Load Embeds](ports-02.md#node-16) | `IPAdapterLoadEmbeds` | 1 / 0 | `EMBEDS` |
| [IPAdapter Save Embeds](ports-02.md#node-17) | `IPAdapterSaveEmbeds` | 2 / 0 | 执行终点 |

<a name="group-4"></a>

### ipadapter/faceid

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [IPAdapter FaceID](ports-02.md#node-18) | `IPAdapterFaceID` | 10 / 4 | `MODEL` · `IMAGE` |
| [IPAdapter FaceID Batch](ports-02.md#node-19) | `IPAAdapterFaceIDBatch` | 10 / 4 | `MODEL` · `IMAGE` |
| [IPAdapter FaceID Kolors](ports-02.md#node-20) | `IPAdapterFaceIDKolors` | 11 / 4 | `MODEL` · `IMAGE` |
| [IPAdapter Unified Loader FaceID](ports-03.md#node-21) | `IPAdapterUnifiedLoaderFaceID` | 4 / 1 | `MODEL` · `IPADAPTER` |

<a name="group-5"></a>

### ipadapter/loaders

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [IPAdapter InsightFace Loader](ports-03.md#node-22) | `IPAdapterInsightFaceLoader` | 2 / 0 | `INSIGHTFACE` |
| [IPAdapter Model Loader](ports-03.md#node-23) | `IPAdapterModelLoader` | 1 / 0 | `IPADAPTER` |
| [IPAdapter Unified Loader Community](ports-03.md#node-24) | `IPAdapterUnifiedLoaderCommunity` | 2 / 1 | `MODEL` · `IPADAPTER` |

<a name="group-6"></a>

### ipadapter/params

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [IPAdapter Combine Params](ports-03.md#node-25) | `IPAdapterCombineParams` | 2 / 3 | `IPADAPTER_PARAMS` |
| [IPAdapter from Params](ports-03.md#node-26) | `IPAdapterFromParams` | 5 / 2 | `MODEL` |
| [IPAdapter Regional Conditioning](ports-03.md#node-27) | `IPAdapterRegionalConditioning` | 6 / 3 | `IPADAPTER_PARAMS` · `CONDITIONING` |

<a name="group-7"></a>

### ipadapter/style_composition

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [IPAdapter Style &amp; Composition Batch SDXL](ports-03.md#node-28) | `IPAdapterStyleCompositionBatch` | 10 / 3 | `MODEL` |
| [IPAdapter Style &amp; Composition SDXL](ports-03.md#node-29) | `IPAdapterStyleComposition` | 11 / 3 | `MODEL` |

<a name="group-8"></a>

### ipadapter/tiled

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [IPAdapter Tiled](ports-03.md#node-30) | `IPAdapterTiled` | 10 / 3 | `MODEL` · `IMAGE` · `MASK` |
| [IPAdapter Tiled Batch](ports-04.md#node-31) | `IPAdapterTiledBatch` | 10 / 3 | `MODEL` · `IMAGE` · `MASK` |

<a name="group-9"></a>

### ipadapter/utils

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [IPAdapter Combine Weights](ports-04.md#node-32) | `IPAdapterCombineWeights` | 2 / 0 | `FLOAT` · `INT` |
| [IPAdapter Noise](ports-04.md#node-33) | `IPAdapterNoise` | 3 / 1 | `IMAGE` |
| [Prep Image For ClipVision](ports-04.md#node-34) | `PrepImageForClipVision` | 4 / 0 | `IMAGE` |

<a name="group-10"></a>

### ipadapter/weights

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [IPAdapter Weights](ports-04.md#node-35) | `IPAdapterWeights` | 8 / 1 | `FLOAT` · `INT` · `IMAGE` … |
| [IPAdapter Weights From Strategy](ports-04.md#node-36) | `IPAdapterWeightsFromStrategy` | 1 / 1 | `FLOAT` · `INT` · `IMAGE` … |
| [Prompt Schedule From Weights Strategy](ports-04.md#node-37) | `IPAdapterPromptScheduleFromWeightsStrategy` | 2 / 0 | `STRING` |
