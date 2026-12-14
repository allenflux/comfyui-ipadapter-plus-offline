# IPAdapter Plus · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [IPAdapter Unified Loader FaceID](#node-21) | `IPAdapterUnifiedLoaderFaceID` | 4 / 1 | `MODEL` · `IPADAPTER` |
| [IPAdapter InsightFace Loader](#node-22) | `IPAdapterInsightFaceLoader` | 2 / 0 | `INSIGHTFACE` |
| [IPAdapter Model Loader](#node-23) | `IPAdapterModelLoader` | 1 / 0 | `IPADAPTER` |
| [IPAdapter Unified Loader Community](#node-24) | `IPAdapterUnifiedLoaderCommunity` | 2 / 1 | `MODEL` · `IPADAPTER` |
| [IPAdapter Combine Params](#node-25) | `IPAdapterCombineParams` | 2 / 3 | `IPADAPTER_PARAMS` |
| [IPAdapter from Params](#node-26) | `IPAdapterFromParams` | 5 / 2 | `MODEL` |
| [IPAdapter Regional Conditioning](#node-27) | `IPAdapterRegionalConditioning` | 6 / 3 | `IPADAPTER_PARAMS` · `CONDITIONING` |
| [IPAdapter Style &amp; Composition Batch SDXL](#node-28) | `IPAdapterStyleCompositionBatch` | 10 / 3 | `MODEL` |
| [IPAdapter Style &amp; Composition SDXL](#node-29) | `IPAdapterStyleComposition` | 11 / 3 | `MODEL` |
| [IPAdapter Tiled](#node-30) | `IPAdapterTiled` | 10 / 3 | `MODEL` · `IMAGE` · `MASK` |

<a name="node-21"></a>

### IPAdapter Unified Loader FaceID

工作流标识 `IPAdapterUnifiedLoaderFaceID`　·　菜单 `ipadapter/faceid`

![IPAdapter Unified Loader FaceID · 接线图](art/node-021.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `preset` | `COMBO` | 下拉选项 |
| 必填 | `lora_strength` | `FLOAT` | 0 ～ 1 |
| 必填 | `provider` | `COMBO` | 下拉选项 |
| 可选 | `ipadapter` | `IPADAPTER` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `ipadapter` | `IPADAPTER` | — |

<a name="node-22"></a>

### IPAdapter InsightFace Loader

工作流标识 `IPAdapterInsightFaceLoader`　·　菜单 `ipadapter/loaders`

![IPAdapter InsightFace Loader · 接线图](art/node-022.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `provider` | `COMBO` | 下拉选项 |
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `INSIGHTFACE` | `INSIGHTFACE` | — |

<a name="node-23"></a>

### IPAdapter Model Loader

工作流标识 `IPAdapterModelLoader`　·　菜单 `ipadapter/loaders`

![IPAdapter Model Loader · 接线图](art/node-023.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ipadapter_file` | `COMBO` | 下拉选项 |
| 输出 1 | `IPADAPTER` | `IPADAPTER` | — |

<a name="node-24"></a>

### IPAdapter Unified Loader Community

工作流标识 `IPAdapterUnifiedLoaderCommunity`　·　菜单 `ipadapter/loaders`

![IPAdapter Unified Loader Community · 接线图](art/node-024.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `preset` | `COMBO` | 下拉选项 |
| 可选 | `ipadapter` | `IPADAPTER` | — |
| 输出 1 | `model` | `MODEL` | 扩散模型 |
| 输出 2 | `ipadapter` | `IPADAPTER` | — |

<a name="node-25"></a>

### IPAdapter Combine Params

工作流标识 `IPAdapterCombineParams`　·　菜单 `ipadapter/params`

![IPAdapter Combine Params · 接线图](art/node-025.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `params_1` | `IPADAPTER_PARAMS` | — |
| 必填 | `params_2` | `IPADAPTER_PARAMS` | — |
| 可选 | `params_3` | `IPADAPTER_PARAMS` | — |
| 可选 | `params_4` | `IPADAPTER_PARAMS` | — |
| 可选 | `params_5` | `IPADAPTER_PARAMS` | — |
| 输出 1 | `IPADAPTER_PARAMS` | `IPADAPTER_PARAMS` | — |

<a name="node-26"></a>

### IPAdapter from Params

工作流标识 `IPAdapterFromParams`　·　菜单 `ipadapter/params`

![IPAdapter from Params · 接线图](art/node-026.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `ipadapter` | `IPADAPTER` | — |
| 必填 | `ipadapter_params` | `IPADAPTER_PARAMS` | — |
| 必填 | `combine_embeds` | `COMBO` | 下拉选项 |
| 必填 | `embeds_scaling` | `COMBO` | 下拉选项 |
| 可选 | `image_negative` | `IMAGE` | 图像批次 |
| 可选 | `clip_vision` | `CLIP_VISION` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-27"></a>

### IPAdapter Regional Conditioning

工作流标识 `IPAdapterRegionalConditioning`　·　菜单 `ipadapter/params`

![IPAdapter Regional Conditioning · 接线图](art/node-027.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `image_weight` | `FLOAT` | -1.0 ～ 3.0 |
| 必填 | `prompt_weight` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `weight_type` | `COMBO` | 下拉选项 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `mask` | `MASK` | 遮罩 |
| 可选 | `positive` | `CONDITIONING` | 条件数据 |
| 可选 | `negative` | `CONDITIONING` | 条件数据 |
| 输出 1 | `IPADAPTER_PARAMS` | `IPADAPTER_PARAMS` | — |
| 输出 2 | `POSITIVE` | `CONDITIONING` | 条件数据 |
| 输出 3 | `NEGATIVE` | `CONDITIONING` | 条件数据 |

<a name="node-28"></a>

### IPAdapter Style &amp; Composition Batch SDXL

工作流标识 `IPAdapterStyleCompositionBatch`　·　菜单 `ipadapter/style_composition`

![IPAdapter Style & Composition Batch SDXL · 接线图](art/node-028.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `ipadapter` | `IPADAPTER` | — |
| 必填 | `image_style` | `IMAGE` | 图像批次 |
| 必填 | `image_composition` | `IMAGE` | 图像批次 |
| 必填 | `weight_style` | `FLOAT` | -1 ～ 5 |
| 必填 | `weight_composition` | `FLOAT` | -1 ～ 5 |
| 必填 | `expand_style` | `BOOLEAN` | 布尔值 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `embeds_scaling` | `COMBO` | 下拉选项 |
| 可选 | `image_negative` | `IMAGE` | 图像批次 |
| 可选 | `attn_mask` | `MASK` | 遮罩 |
| 可选 | `clip_vision` | `CLIP_VISION` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-29"></a>

### IPAdapter Style &amp; Composition SDXL

工作流标识 `IPAdapterStyleComposition`　·　菜单 `ipadapter/style_composition`

![IPAdapter Style & Composition SDXL · 接线图](art/node-029.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `ipadapter` | `IPADAPTER` | — |
| 必填 | `image_style` | `IMAGE` | 图像批次 |
| 必填 | `image_composition` | `IMAGE` | 图像批次 |
| 必填 | `weight_style` | `FLOAT` | -1 ～ 5 |
| 必填 | `weight_composition` | `FLOAT` | -1 ～ 5 |
| 必填 | `expand_style` | `BOOLEAN` | 布尔值 |
| 必填 | `combine_embeds` | `COMBO` | 下拉选项 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `embeds_scaling` | `COMBO` | 下拉选项 |
| 可选 | `image_negative` | `IMAGE` | 图像批次 |
| 可选 | `attn_mask` | `MASK` | 遮罩 |
| 可选 | `clip_vision` | `CLIP_VISION` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-30"></a>

### IPAdapter Tiled

工作流标识 `IPAdapterTiled`　·　菜单 `ipadapter/tiled`

![IPAdapter Tiled · 接线图](art/node-030.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `ipadapter` | `IPADAPTER` | — |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `weight` | `FLOAT` | -1 ～ 3 |
| 必填 | `weight_type` | `COMBO` | 下拉选项 |
| 必填 | `combine_embeds` | `COMBO` | 下拉选项 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `sharpening` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `embeds_scaling` | `COMBO` | 下拉选项 |
| 可选 | `image_negative` | `IMAGE` | 图像批次 |
| 可选 | `attn_mask` | `MASK` | 遮罩 |
| 可选 | `clip_vision` | `CLIP_VISION` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `tiles` | `IMAGE` | 图像批次 |
| 输出 3 | `masks` | `MASK` | 遮罩 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)
