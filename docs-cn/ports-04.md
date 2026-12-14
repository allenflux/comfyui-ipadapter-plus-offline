# ComfyUI\_IPAdapter\_plus · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `IPAdapterTiledBatch`　·　菜单 `ipadapter/tiled`

```mermaid
flowchart LR
    N["IPAdapter Tiled Batch"]
    A["model · MODEL<br/>ipadapter · IPADAPTER<br/>image · IMAGE<br/>weight · FLOAT<br/>另有 6 项"] -->|必填| N
    B["image_negative · IMAGE<br/>attn_mask · MASK<br/>clip_vision · CLIP_VISION"] -->|可选| N
    N -->|输出| Z["MODEL<br/>tiles · IMAGE<br/>masks · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `ipadapter` | `IPADAPTER` | — |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `weight` | `FLOAT` | -1 ～ 3 |
| 必填 | `weight_type` | `COMBO` | 下拉选项 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `sharpening` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `embeds_scaling` | `COMBO` | 下拉选项 |
| 必填 | `encode_batch_size` | `INT` | 0 ～ 4096 |
| 可选 | `image_negative` | `IMAGE` | 图像批次 |
| 可选 | `attn_mask` | `MASK` | 遮罩 |
| 可选 | `clip_vision` | `CLIP_VISION` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `tiles` | `IMAGE` | 图像批次 |
| 输出 3 | `masks` | `MASK` | 遮罩 |

<a name="node-32"></a>

### IPAdapter Combine Weights

工作流标识 `IPAdapterCombineWeights`　·　菜单 `ipadapter/utils`

```mermaid
flowchart LR
    N["IPAdapter Combine Weights"]
    A["weights_1 · FLOAT<br/>weights_2 · FLOAT"] -->|必填| N
    N -->|输出| Z["weights · FLOAT<br/>count · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `weights_1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `weights_2` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `weights` | `FLOAT` | 浮点数 |
| 输出 2 | `count` | `INT` | 整数 |

<a name="node-33"></a>

### IPAdapter Noise

工作流标识 `IPAdapterNoise`　·　菜单 `ipadapter/utils`

```mermaid
flowchart LR
    N["IPAdapter Noise"]
    A["type · COMBO<br/>strength · FLOAT<br/>blur · INT"] -->|必填| N
    B["image_optional · IMAGE"] -->|可选| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `type` | `COMBO` | 下拉选项 |
| 必填 | `strength` | `FLOAT` | 0 ～ 1 |
| 必填 | `blur` | `INT` | 0 ～ 32 |
| 可选 | `image_optional` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-34"></a>

### Prep Image For ClipVision

工作流标识 `PrepImageForClipVision`　·　菜单 `ipadapter/utils`

```mermaid
flowchart LR
    N["Prep Image For ClipVision"]
    A["image · IMAGE<br/>interpolation · COMBO<br/>crop_position · COMBO<br/>sharpening · FLOAT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `interpolation` | `COMBO` | `LANCZOS` / `BICUBIC` / `HAMMING` / `BILINEAR` / `BOX` / `NEAREST` |
| 必填 | `crop_position` | `COMBO` | 下拉选项 |
| 必填 | `sharpening` | `FLOAT` | 0 ～ 1 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-35"></a>

### IPAdapter Weights

工作流标识 `IPAdapterWeights`　·　菜单 `ipadapter/weights`

```mermaid
flowchart LR
    N["IPAdapter Weights"]
    A["weights · STRING<br/>timing · COMBO<br/>frames · INT<br/>start_frame · INT<br/>另有 4 项"] -->|必填| N
    B["image · IMAGE"] -->|可选| N
    N -->|输出| Z["weights · FLOAT<br/>weights_invert · FLOAT<br/>total_frames · INT<br/>image_1 · IMAGE<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `weights` | `STRING` | 文本 |
| 必填 | `timing` | `COMBO` | 下拉选项 |
| 必填 | `frames` | `INT` | 0 ～ 9999 |
| 必填 | `start_frame` | `INT` | 0 ～ 9999 |
| 必填 | `end_frame` | `INT` | 0 ～ 9999 |
| 必填 | `add_starting_frames` | `INT` | 0 ～ 9999 |
| 必填 | `add_ending_frames` | `INT` | 0 ～ 9999 |
| 必填 | `method` | `COMBO` | `full batch` / `shift batches` / `alternate batches` |
| 可选 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `weights` | `FLOAT` | 浮点数 |
| 输出 2 | `weights_invert` | `FLOAT` | 浮点数 |
| 输出 3 | `total_frames` | `INT` | 整数 |
| 输出 4 | `image_1` | `IMAGE` | 图像批次 |
| 输出 5 | `image_2` | `IMAGE` | 图像批次 |
| 输出 6 | `weights_strategy` | `WEIGHTS_STRATEGY` | — |

<a name="node-36"></a>

### IPAdapter Weights From Strategy

工作流标识 `IPAdapterWeightsFromStrategy`　·　菜单 `ipadapter/weights`

```mermaid
flowchart LR
    N["IPAdapter Weights From Strategy"]
    A["weights_strategy · WEIGHTS_STRATEGY"] -->|必填| N
    B["image · IMAGE"] -->|可选| N
    N -->|输出| Z["weights · FLOAT<br/>weights_invert · FLOAT<br/>total_frames · INT<br/>image_1 · IMAGE<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `weights_strategy` | `WEIGHTS_STRATEGY` | — |
| 可选 | `image` | `IMAGE` | 图像批次 |
| 输出 1 | `weights` | `FLOAT` | 浮点数 |
| 输出 2 | `weights_invert` | `FLOAT` | 浮点数 |
| 输出 3 | `total_frames` | `INT` | 整数 |
| 输出 4 | `image_1` | `IMAGE` | 图像批次 |
| 输出 5 | `image_2` | `IMAGE` | 图像批次 |
| 输出 6 | `weights_strategy` | `WEIGHTS_STRATEGY` | — |

<a name="node-37"></a>

### Prompt Schedule From Weights Strategy

工作流标识 `IPAdapterPromptScheduleFromWeightsStrategy`　·　菜单 `ipadapter/weights`

```mermaid
flowchart LR
    N["Prompt Schedule From Weights Strategy"]
    A["weights_strategy · WEIGHTS_STRATEGY<br/>prompt · STRING"] -->|必填| N
    N -->|输出| Z["prompt_schedule · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `weights_strategy` | `WEIGHTS_STRATEGY` | — |
| 必填 | `prompt` | `STRING` | 文本 |
| 输出 1 | `prompt_schedule` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)
