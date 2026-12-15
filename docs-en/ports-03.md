# IPAdapter Plus · Node reference

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `IPAdapterUnifiedLoaderFaceID` · Menu `ipadapter/faceid`

![IPAdapter Unified Loader FaceID · wiring diagram](../docs-cn/art/node-021.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `preset` | `COMBO` | Dropdown |
| Required | `lora_strength` | `FLOAT` | 0 to 1 |
| Required | `provider` | `COMBO` | Dropdown |
| Optional | `ipadapter` | `IPADAPTER` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `ipadapter` | `IPADAPTER` | — |

<a name="node-22"></a>

### IPAdapter InsightFace Loader

Workflow ID `IPAdapterInsightFaceLoader` · Menu `ipadapter/loaders`

![IPAdapter InsightFace Loader · wiring diagram](../docs-cn/art/node-022.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `provider` | `COMBO` | Dropdown |
| Required | `model_name` | `COMBO` | Dropdown |
| Output 1 | `INSIGHTFACE` | `INSIGHTFACE` | — |

<a name="node-23"></a>

### IPAdapter Model Loader

Workflow ID `IPAdapterModelLoader` · Menu `ipadapter/loaders`

![IPAdapter Model Loader · wiring diagram](../docs-cn/art/node-023.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ipadapter_file` | `COMBO` | Dropdown |
| Output 1 | `IPADAPTER` | `IPADAPTER` | — |

<a name="node-24"></a>

### IPAdapter Unified Loader Community

Workflow ID `IPAdapterUnifiedLoaderCommunity` · Menu `ipadapter/loaders`

![IPAdapter Unified Loader Community · wiring diagram](../docs-cn/art/node-024.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `preset` | `COMBO` | Dropdown |
| Optional | `ipadapter` | `IPADAPTER` | — |
| Output 1 | `model` | `MODEL` | Diffusion model |
| Output 2 | `ipadapter` | `IPADAPTER` | — |

<a name="node-25"></a>

### IPAdapter Combine Params

Workflow ID `IPAdapterCombineParams` · Menu `ipadapter/params`

![IPAdapter Combine Params · wiring diagram](../docs-cn/art/node-025.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `params_1` | `IPADAPTER_PARAMS` | — |
| Required | `params_2` | `IPADAPTER_PARAMS` | — |
| Optional | `params_3` | `IPADAPTER_PARAMS` | — |
| Optional | `params_4` | `IPADAPTER_PARAMS` | — |
| Optional | `params_5` | `IPADAPTER_PARAMS` | — |
| Output 1 | `IPADAPTER_PARAMS` | `IPADAPTER_PARAMS` | — |

<a name="node-26"></a>

### IPAdapter from Params

Workflow ID `IPAdapterFromParams` · Menu `ipadapter/params`

![IPAdapter from Params · wiring diagram](../docs-cn/art/node-026.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `ipadapter` | `IPADAPTER` | — |
| Required | `ipadapter_params` | `IPADAPTER_PARAMS` | — |
| Required | `combine_embeds` | `COMBO` | Dropdown |
| Required | `embeds_scaling` | `COMBO` | Dropdown |
| Optional | `image_negative` | `IMAGE` | Image batch |
| Optional | `clip_vision` | `CLIP_VISION` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-27"></a>

### IPAdapter Regional Conditioning

Workflow ID `IPAdapterRegionalConditioning` · Menu `ipadapter/params`

![IPAdapter Regional Conditioning · wiring diagram](../docs-cn/art/node-027.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `image_weight` | `FLOAT` | -1.0 to 3.0 |
| Required | `prompt_weight` | `FLOAT` | 0.0 to 10.0 |
| Required | `weight_type` | `COMBO` | Dropdown |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Optional | `mask` | `MASK` | Mask |
| Optional | `positive` | `CONDITIONING` | Conditioning |
| Optional | `negative` | `CONDITIONING` | Conditioning |
| Output 1 | `IPADAPTER_PARAMS` | `IPADAPTER_PARAMS` | — |
| Output 2 | `POSITIVE` | `CONDITIONING` | Conditioning |
| Output 3 | `NEGATIVE` | `CONDITIONING` | Conditioning |

<a name="node-28"></a>

### IPAdapter Style &amp; Composition Batch SDXL

Workflow ID `IPAdapterStyleCompositionBatch` · Menu `ipadapter/style_composition`

![IPAdapter Style & Composition Batch SDXL · wiring diagram](../docs-cn/art/node-028.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `ipadapter` | `IPADAPTER` | — |
| Required | `image_style` | `IMAGE` | Image batch |
| Required | `image_composition` | `IMAGE` | Image batch |
| Required | `weight_style` | `FLOAT` | -1 to 5 |
| Required | `weight_composition` | `FLOAT` | -1 to 5 |
| Required | `expand_style` | `BOOLEAN` | Boolean |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `embeds_scaling` | `COMBO` | Dropdown |
| Optional | `image_negative` | `IMAGE` | Image batch |
| Optional | `attn_mask` | `MASK` | Mask |
| Optional | `clip_vision` | `CLIP_VISION` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-29"></a>

### IPAdapter Style &amp; Composition SDXL

Workflow ID `IPAdapterStyleComposition` · Menu `ipadapter/style_composition`

![IPAdapter Style & Composition SDXL · wiring diagram](../docs-cn/art/node-029.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `ipadapter` | `IPADAPTER` | — |
| Required | `image_style` | `IMAGE` | Image batch |
| Required | `image_composition` | `IMAGE` | Image batch |
| Required | `weight_style` | `FLOAT` | -1 to 5 |
| Required | `weight_composition` | `FLOAT` | -1 to 5 |
| Required | `expand_style` | `BOOLEAN` | Boolean |
| Required | `combine_embeds` | `COMBO` | Dropdown |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `embeds_scaling` | `COMBO` | Dropdown |
| Optional | `image_negative` | `IMAGE` | Image batch |
| Optional | `attn_mask` | `MASK` | Mask |
| Optional | `clip_vision` | `CLIP_VISION` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-30"></a>

### IPAdapter Tiled

Workflow ID `IPAdapterTiled` · Menu `ipadapter/tiled`

![IPAdapter Tiled · wiring diagram](../docs-cn/art/node-030.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `ipadapter` | `IPADAPTER` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `weight` | `FLOAT` | -1 to 3 |
| Required | `weight_type` | `COMBO` | Dropdown |
| Required | `combine_embeds` | `COMBO` | Dropdown |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `sharpening` | `FLOAT` | 0.0 to 1.0 |
| Required | `embeds_scaling` | `COMBO` | Dropdown |
| Optional | `image_negative` | `IMAGE` | Image batch |
| Optional | `attn_mask` | `MASK` | Mask |
| Optional | `clip_vision` | `CLIP_VISION` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `tiles` | `IMAGE` | Image batch |
| Output 3 | `masks` | `MASK` | Mask |

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)
