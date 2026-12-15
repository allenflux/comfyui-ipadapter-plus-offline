# IPAdapter Plus · Node reference

[Node index](nodes.md) · [Previous](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [IPAdapter Tiled Batch](#node-31) | `IPAdapterTiledBatch` | 10 / 3 | `MODEL` · `IMAGE` · `MASK` |
| [IPAdapter Combine Weights](#node-32) | `IPAdapterCombineWeights` | 2 / 0 | `FLOAT` · `INT` |
| [IPAdapter Noise](#node-33) | `IPAdapterNoise` | 3 / 1 | `IMAGE` |
| [Prep Image For ClipVision](#node-34) | `PrepImageForClipVision` | 4 / 0 | `IMAGE` |
| [IPAdapter Weights](#node-35) | `IPAdapterWeights` | 8 / 1 | `FLOAT` · `INT` · `IMAGE` … |
| [IPAdapter Weights From Strategy](#node-36) | `IPAdapterWeightsFromStrategy` | 1 / 1 | `FLOAT` · `INT` · `IMAGE` … |
| [Prompt Schedule From Weights Strategy](#node-37) | `IPAdapterPromptScheduleFromWeightsStrategy` | 2 / 0 | `STRING` |

<a name="node-31"></a>

### IPAdapter Tiled Batch

Workflow ID `IPAdapterTiledBatch` · Menu `ipadapter/tiled`

![IPAdapter Tiled Batch · wiring diagram](../docs-cn/art/node-031.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `ipadapter` | `IPADAPTER` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `weight` | `FLOAT` | -1 to 3 |
| Required | `weight_type` | `COMBO` | Dropdown |
| Required | `start_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_at` | `FLOAT` | 0.0 to 1.0 |
| Required | `sharpening` | `FLOAT` | 0.0 to 1.0 |
| Required | `embeds_scaling` | `COMBO` | Dropdown |
| Required | `encode_batch_size` | `INT` | 0 to 4096 |
| Optional | `image_negative` | `IMAGE` | Image batch |
| Optional | `attn_mask` | `MASK` | Mask |
| Optional | `clip_vision` | `CLIP_VISION` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `tiles` | `IMAGE` | Image batch |
| Output 3 | `masks` | `MASK` | Mask |

<a name="node-32"></a>

### IPAdapter Combine Weights

Workflow ID `IPAdapterCombineWeights` · Menu `ipadapter/utils`

![IPAdapter Combine Weights · wiring diagram](../docs-cn/art/node-032.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `weights_1` | `FLOAT` | 0.0 to 1.0 |
| Required | `weights_2` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `weights` | `FLOAT` | Float |
| Output 2 | `count` | `INT` | Integer |

<a name="node-33"></a>

### IPAdapter Noise

Workflow ID `IPAdapterNoise` · Menu `ipadapter/utils`

![IPAdapter Noise · wiring diagram](../docs-cn/art/node-033.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `type` | `COMBO` | Dropdown |
| Required | `strength` | `FLOAT` | 0 to 1 |
| Required | `blur` | `INT` | 0 to 32 |
| Optional | `image_optional` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-34"></a>

### Prep Image For ClipVision

Workflow ID `PrepImageForClipVision` · Menu `ipadapter/utils`

![Prep Image For ClipVision · wiring diagram](../docs-cn/art/node-034.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `interpolation` | `COMBO` | `LANCZOS` / `BICUBIC` / `HAMMING` / `BILINEAR` / `BOX` / `NEAREST` |
| Required | `crop_position` | `COMBO` | Dropdown |
| Required | `sharpening` | `FLOAT` | 0 to 1 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-35"></a>

### IPAdapter Weights

Workflow ID `IPAdapterWeights` · Menu `ipadapter/weights`

![IPAdapter Weights · wiring diagram](../docs-cn/art/node-035.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `weights` | `STRING` | Text |
| Required | `timing` | `COMBO` | Dropdown |
| Required | `frames` | `INT` | 0 to 9999 |
| Required | `start_frame` | `INT` | 0 to 9999 |
| Required | `end_frame` | `INT` | 0 to 9999 |
| Required | `add_starting_frames` | `INT` | 0 to 9999 |
| Required | `add_ending_frames` | `INT` | 0 to 9999 |
| Required | `method` | `COMBO` | `full batch` / `shift batches` / `alternate batches` |
| Optional | `image` | `IMAGE` | Image batch |
| Output 1 | `weights` | `FLOAT` | Float |
| Output 2 | `weights_invert` | `FLOAT` | Float |
| Output 3 | `total_frames` | `INT` | Integer |
| Output 4 | `image_1` | `IMAGE` | Image batch |
| Output 5 | `image_2` | `IMAGE` | Image batch |
| Output 6 | `weights_strategy` | `WEIGHTS_STRATEGY` | — |

<a name="node-36"></a>

### IPAdapter Weights From Strategy

Workflow ID `IPAdapterWeightsFromStrategy` · Menu `ipadapter/weights`

![IPAdapter Weights From Strategy · wiring diagram](../docs-cn/art/node-036.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `weights_strategy` | `WEIGHTS_STRATEGY` | — |
| Optional | `image` | `IMAGE` | Image batch |
| Output 1 | `weights` | `FLOAT` | Float |
| Output 2 | `weights_invert` | `FLOAT` | Float |
| Output 3 | `total_frames` | `INT` | Integer |
| Output 4 | `image_1` | `IMAGE` | Image batch |
| Output 5 | `image_2` | `IMAGE` | Image batch |
| Output 6 | `weights_strategy` | `WEIGHTS_STRATEGY` | — |

<a name="node-37"></a>

### Prompt Schedule From Weights Strategy

Workflow ID `IPAdapterPromptScheduleFromWeightsStrategy` · Menu `ipadapter/weights`

![Prompt Schedule From Weights Strategy · wiring diagram](../docs-cn/art/node-037.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `weights_strategy` | `WEIGHTS_STRATEGY` | — |
| Required | `prompt` | `STRING` | Text |
| Output 1 | `prompt_schedule` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-03.md)
