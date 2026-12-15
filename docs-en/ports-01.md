# IPAdapter Plus · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [IPAdapter](#node-1) | `IPAdapter` | 7 / 1 | `MODEL` |
| [IPAdapter Advanced](#node-2) | `IPAdapterAdvanced` | 9 / 3 | `MODEL` |
| [IPAdapter Batch (Adv.)](#node-3) | `IPAdapterBatch` | 9 / 3 | `MODEL` |
| [IPAdapter Precise Composition](#node-4) | `IPAdapterPreciseComposition` | 9 / 3 | `MODEL` |
| [IPAdapter Precise Composition Batch](#node-5) | `IPAdapterPreciseCompositionBatch` | 9 / 3 | `MODEL` |
| [IPAdapter Precise Style Transfer](#node-6) | `IPAdapterPreciseStyleTransfer` | 9 / 3 | `MODEL` |
| [IPAdapter Precise Style Transfer Batch](#node-7) | `IPAdapterPreciseStyleTransferBatch` | 9 / 3 | `MODEL` |
| [IPAdapter Unified Loader](#node-8) | `IPAdapterUnifiedLoader` | 2 / 1 | `MODEL` · `IPADAPTER` |
| [IPAdapter ClipVision Enhancer](#node-9) | `IPAdapterClipVisionEnhancer` | 11 / 3 | `MODEL` |
| [IPAdapter ClipVision Enhancer Batch](#node-10) | `IPAdapterClipVisionEnhancerBatch` | 11 / 3 | `MODEL` |

<a name="node-1"></a>

### IPAdapter

Workflow ID `IPAdapter` · Menu `ipadapter`

![IPAdapter · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `ipadapter` | `IPADAPTER` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `weight` | `FLOAT` | -1 to 3 |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `weight_type` | `COMBO` | Dropdown |
| Optional | `attn_mask` | `MASK` | Mask |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-2"></a>

### IPAdapter Advanced

Workflow ID `IPAdapterAdvanced` · Menu `ipadapter`

![IPAdapter Advanced · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `ipadapter` | `IPADAPTER` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `weight` | `FLOAT` | -1 to 5 |
| Required | `weight_type` | `COMBO` | Dropdown |
| Required | `combine_embeds` | `COMBO` | Dropdown |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `embeds_scaling` | `COMBO` | Dropdown |
| Optional | `image_negative` | `IMAGE` | Image batch |
| Optional | `attn_mask` | `MASK` | Mask |
| Optional | `clip_vision` | `CLIP_VISION` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-3"></a>

### IPAdapter Batch (Adv.)

Workflow ID `IPAdapterBatch` · Menu `ipadapter`

![IPAdapter Batch (Adv.) · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `ipadapter` | `IPADAPTER` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `weight` | `FLOAT` | -1 to 5 |
| Required | `weight_type` | `COMBO` | Dropdown |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `embeds_scaling` | `COMBO` | Dropdown |
| Required | `encode_batch_size` | `INT` | 0 to 4096 |
| Optional | `image_negative` | `IMAGE` | Image batch |
| Optional | `attn_mask` | `MASK` | Mask |
| Optional | `clip_vision` | `CLIP_VISION` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-4"></a>

### IPAdapter Precise Composition

Workflow ID `IPAdapterPreciseComposition` · Menu `ipadapter`

![IPAdapter Precise Composition · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `ipadapter` | `IPADAPTER` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `weight` | `FLOAT` | -1 to 5 |
| Required | `composition_boost` | `FLOAT` | -5 to 5 |
| Required | `combine_embeds` | `COMBO` | Dropdown |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `embeds_scaling` | `COMBO` | Dropdown |
| Optional | `image_negative` | `IMAGE` | Image batch |
| Optional | `attn_mask` | `MASK` | Mask |
| Optional | `clip_vision` | `CLIP_VISION` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-5"></a>

### IPAdapter Precise Composition Batch

Workflow ID `IPAdapterPreciseCompositionBatch` · Menu `ipadapter`

![IPAdapter Precise Composition Batch · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `ipadapter` | `IPADAPTER` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `weight` | `FLOAT` | -1 to 5 |
| Required | `composition_boost` | `FLOAT` | -5 to 5 |
| Required | `combine_embeds` | `COMBO` | Dropdown |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `embeds_scaling` | `COMBO` | Dropdown |
| Optional | `image_negative` | `IMAGE` | Image batch |
| Optional | `attn_mask` | `MASK` | Mask |
| Optional | `clip_vision` | `CLIP_VISION` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-6"></a>

### IPAdapter Precise Style Transfer

Workflow ID `IPAdapterPreciseStyleTransfer` · Menu `ipadapter`

![IPAdapter Precise Style Transfer · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `ipadapter` | `IPADAPTER` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `weight` | `FLOAT` | -1 to 5 |
| Required | `style_boost` | `FLOAT` | -5 to 5 |
| Required | `combine_embeds` | `COMBO` | Dropdown |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `embeds_scaling` | `COMBO` | Dropdown |
| Optional | `image_negative` | `IMAGE` | Image batch |
| Optional | `attn_mask` | `MASK` | Mask |
| Optional | `clip_vision` | `CLIP_VISION` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-7"></a>

### IPAdapter Precise Style Transfer Batch

Workflow ID `IPAdapterPreciseStyleTransferBatch` · Menu `ipadapter`

![IPAdapter Precise Style Transfer Batch · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `ipadapter` | `IPADAPTER` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `weight` | `FLOAT` | -1 to 5 |
| Required | `style_boost` | `FLOAT` | -5 to 5 |
| Required | `combine_embeds` | `COMBO` | Dropdown |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `embeds_scaling` | `COMBO` | Dropdown |
| Optional | `image_negative` | `IMAGE` | Image batch |
| Optional | `attn_mask` | `MASK` | Mask |
| Optional | `clip_vision` | `CLIP_VISION` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-8"></a>

### IPAdapter Unified Loader

Workflow ID `IPAdapterUnifiedLoader` · Menu `ipadapter`

![IPAdapter Unified Loader · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `preset` | `COMBO` | Dropdown |
| Optional | `ipadapter` | `IPADAPTER` | — |
| Output 1 | `model` | `MODEL` | Diffusion model |
| Output 2 | `ipadapter` | `IPADAPTER` | — |

<a name="node-9"></a>

### IPAdapter ClipVision Enhancer

Workflow ID `IPAdapterClipVisionEnhancer` · Menu `ipadapter/dev`

![IPAdapter ClipVision Enhancer · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `ipadapter` | `IPADAPTER` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `weight` | `FLOAT` | -1 to 5 |
| Required | `weight_type` | `COMBO` | Dropdown |
| Required | `combine_embeds` | `COMBO` | Dropdown |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `embeds_scaling` | `COMBO` | Dropdown |
| Required | `enhance_tiles` | `INT` | 1 to 16 |
| Required | `enhance_ratio` | `FLOAT` | 0.0 to 1.0 |
| Optional | `image_negative` | `IMAGE` | Image batch |
| Optional | `attn_mask` | `MASK` | Mask |
| Optional | `clip_vision` | `CLIP_VISION` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-10"></a>

### IPAdapter ClipVision Enhancer Batch

Workflow ID `IPAdapterClipVisionEnhancerBatch` · Menu `ipadapter/dev`

![IPAdapter ClipVision Enhancer Batch · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `ipadapter` | `IPADAPTER` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `weight` | `FLOAT` | -1 to 5 |
| Required | `weight_type` | `COMBO` | Dropdown |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `embeds_scaling` | `COMBO` | Dropdown |
| Required | `enhance_tiles` | `INT` | 1 to 16 |
| Required | `enhance_ratio` | `FLOAT` | 0.0 to 1.0 |
| Required | `encode_batch_size` | `INT` | 0 to 4096 |
| Optional | `image_negative` | `IMAGE` | Image batch |
| Optional | `attn_mask` | `MASK` | Mask |
| Optional | `clip_vision` | `CLIP_VISION` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

[Node index](nodes.md) · [Next](ports-02.md)
