# IPAdapter Plus · Node reference

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [IPAdapter Mad Scientist](#node-11) | `IPAdapterMS` | 11 / 4 | `MODEL` |
| [IPAdapter Combine Embeds](#node-12) | `IPAdapterCombineEmbeds` | 2 / 4 | `EMBEDS` |
| [IPAdapter Embeds](#node-13) | `IPAdapterEmbeds` | 8 / 3 | `MODEL` |
| [IPAdapter Embeds Batch](#node-14) | `IPAdapterEmbedsBatch` | 8 / 3 | `MODEL` |
| [IPAdapter Encoder](#node-15) | `IPAdapterEncoder` | 3 / 2 | `EMBEDS` |
| [IPAdapter Load Embeds](#node-16) | `IPAdapterLoadEmbeds` | 1 / 0 | `EMBEDS` |
| [IPAdapter Save Embeds](#node-17) | `IPAdapterSaveEmbeds` | 2 / 0 | Output node |
| [IPAdapter FaceID](#node-18) | `IPAdapterFaceID` | 10 / 4 | `MODEL` · `IMAGE` |
| [IPAdapter FaceID Batch](#node-19) | `IPAAdapterFaceIDBatch` | 10 / 4 | `MODEL` · `IMAGE` |
| [IPAdapter FaceID Kolors](#node-20) | `IPAdapterFaceIDKolors` | 11 / 4 | `MODEL` · `IMAGE` |

<a name="node-11"></a>

### IPAdapter Mad Scientist

Workflow ID `IPAdapterMS` · Menu `ipadapter/dev`

![IPAdapter Mad Scientist · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `ipadapter` | `IPADAPTER` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `weight` | `FLOAT` | -1 to 5 |
| Required | `weight_faceidv2` | `FLOAT` | -1 to 5.0 |
| Required | `weight_type` | `COMBO` | Dropdown |
| Required | `combine_embeds` | `COMBO` | Dropdown |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `embeds_scaling` | `COMBO` | Dropdown |
| Required | `layer_weights` | `STRING` | Text |
| Optional | `image_negative` | `IMAGE` | Image batch |
| Optional | `attn_mask` | `MASK` | Mask |
| Optional | `clip_vision` | `CLIP_VISION` | — |
| Optional | `insightface` | `INSIGHTFACE` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-12"></a>

### IPAdapter Combine Embeds

Workflow ID `IPAdapterCombineEmbeds` · Menu `ipadapter/embeds`

![IPAdapter Combine Embeds · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `embed1` | `EMBEDS` | — |
| Required | `method` | `COMBO` | `concat` / `add` / `subtract` / `average` / `norm average` / `max` / `min` |
| Optional | `embed2` | `EMBEDS` | — |
| Optional | `embed3` | `EMBEDS` | — |
| Optional | `embed4` | `EMBEDS` | — |
| Optional | `embed5` | `EMBEDS` | — |
| Output 1 | `EMBEDS` | `EMBEDS` | — |

<a name="node-13"></a>

### IPAdapter Embeds

Workflow ID `IPAdapterEmbeds` · Menu `ipadapter/embeds`

![IPAdapter Embeds · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `ipadapter` | `IPADAPTER` | — |
| Required | `pos_embed` | `EMBEDS` | — |
| Required | `weight` | `FLOAT` | -1 to 3 |
| Required | `weight_type` | `COMBO` | Dropdown |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `embeds_scaling` | `COMBO` | Dropdown |
| Optional | `neg_embed` | `EMBEDS` | — |
| Optional | `attn_mask` | `MASK` | Mask |
| Optional | `clip_vision` | `CLIP_VISION` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-14"></a>

### IPAdapter Embeds Batch

Workflow ID `IPAdapterEmbedsBatch` · Menu `ipadapter/embeds`

![IPAdapter Embeds Batch · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `ipadapter` | `IPADAPTER` | — |
| Required | `pos_embed` | `EMBEDS` | — |
| Required | `weight` | `FLOAT` | -1 to 3 |
| Required | `weight_type` | `COMBO` | Dropdown |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `embeds_scaling` | `COMBO` | Dropdown |
| Optional | `neg_embed` | `EMBEDS` | — |
| Optional | `attn_mask` | `MASK` | Mask |
| Optional | `clip_vision` | `CLIP_VISION` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-15"></a>

### IPAdapter Encoder

Workflow ID `IPAdapterEncoder` · Menu `ipadapter/embeds`

![IPAdapter Encoder · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `ipadapter` | `IPADAPTER` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `weight` | `FLOAT` | -1.0 to 3.0 |
| Optional | `mask` | `MASK` | Mask |
| Optional | `clip_vision` | `CLIP_VISION` | — |
| Output 1 | `pos_embed` | `EMBEDS` | — |
| Output 2 | `neg_embed` | `EMBEDS` | — |

<a name="node-16"></a>

### IPAdapter Load Embeds

Workflow ID `IPAdapterLoadEmbeds` · Menu `ipadapter/embeds`

![IPAdapter Load Embeds · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `embeds` | `COMBO` | Dropdown |
| Output 1 | `EMBEDS` | `EMBEDS` | — |

<a name="node-17"></a>

### IPAdapter Save Embeds

Workflow ID `IPAdapterSaveEmbeds` · Menu `ipadapter/embeds`

![IPAdapter Save Embeds · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `embeds` | `EMBEDS` | — |
| Required | `filename_prefix` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-18"></a>

### IPAdapter FaceID

Workflow ID `IPAdapterFaceID` · Menu `ipadapter/faceid`

![IPAdapter FaceID · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `ipadapter` | `IPADAPTER` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `weight` | `FLOAT` | -1 to 3 |
| Required | `weight_faceidv2` | `FLOAT` | -1 to 5.0 |
| Required | `weight_type` | `COMBO` | Dropdown |
| Required | `combine_embeds` | `COMBO` | Dropdown |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `embeds_scaling` | `COMBO` | Dropdown |
| Optional | `image_negative` | `IMAGE` | Image batch |
| Optional | `attn_mask` | `MASK` | Mask |
| Optional | `clip_vision` | `CLIP_VISION` | — |
| Optional | `insightface` | `INSIGHTFACE` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `face_image` | `IMAGE` | Image batch |

<a name="node-19"></a>

### IPAdapter FaceID Batch

Workflow ID `IPAAdapterFaceIDBatch` · Menu `ipadapter/faceid`

![IPAdapter FaceID Batch · wiring diagram](../docs-cn/art/node-019.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `ipadapter` | `IPADAPTER` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `weight` | `FLOAT` | -1 to 3 |
| Required | `weight_faceidv2` | `FLOAT` | -1 to 5.0 |
| Required | `weight_type` | `COMBO` | Dropdown |
| Required | `combine_embeds` | `COMBO` | Dropdown |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `embeds_scaling` | `COMBO` | Dropdown |
| Optional | `image_negative` | `IMAGE` | Image batch |
| Optional | `attn_mask` | `MASK` | Mask |
| Optional | `clip_vision` | `CLIP_VISION` | — |
| Optional | `insightface` | `INSIGHTFACE` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `face_image` | `IMAGE` | Image batch |

<a name="node-20"></a>

### IPAdapter FaceID Kolors

Workflow ID `IPAdapterFaceIDKolors` · Menu `ipadapter/faceid`

![IPAdapter FaceID Kolors · wiring diagram](../docs-cn/art/node-020.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `ipadapter` | `IPADAPTER` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `weight` | `FLOAT` | -1 to 3 |
| Required | `weight_faceidv2` | `FLOAT` | -1 to 5.0 |
| Required | `weight_kolors` | `FLOAT` | -1 to 5.0 |
| Required | `weight_type` | `COMBO` | Dropdown |
| Required | `combine_embeds` | `COMBO` | Dropdown |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `embeds_scaling` | `COMBO` | Dropdown |
| Optional | `image_negative` | `IMAGE` | Image batch |
| Optional | `attn_mask` | `MASK` | Mask |
| Optional | `clip_vision` | `CLIP_VISION` | — |
| Optional | `insightface` | `INSIGHTFACE` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `face_image` | `IMAGE` | Image batch |

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)
