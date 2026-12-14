# ComfyUI\_IPAdapter\_plus · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `IPAdapter`　·　菜单 `ipadapter`

```mermaid
flowchart LR
    N["IPAdapter"]
    A["model · MODEL<br/>ipadapter · IPADAPTER<br/>image · IMAGE<br/>weight · FLOAT<br/>另有 3 项"] -->|必填| N
    B["attn_mask · MASK"] -->|可选| N
    N -->|输出| Z["MODEL"]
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
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `weight_type` | `COMBO` | 下拉选项 |
| 可选 | `attn_mask` | `MASK` | 遮罩 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-2"></a>

### IPAdapter Advanced

工作流标识 `IPAdapterAdvanced`　·　菜单 `ipadapter`

```mermaid
flowchart LR
    N["IPAdapter Advanced"]
    A["model · MODEL<br/>ipadapter · IPADAPTER<br/>image · IMAGE<br/>weight · FLOAT<br/>另有 5 项"] -->|必填| N
    B["image_negative · IMAGE<br/>attn_mask · MASK<br/>clip_vision · CLIP_VISION"] -->|可选| N
    N -->|输出| Z["MODEL"]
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
| 必填 | `weight` | `FLOAT` | -1 ～ 5 |
| 必填 | `weight_type` | `COMBO` | 下拉选项 |
| 必填 | `combine_embeds` | `COMBO` | 下拉选项 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `embeds_scaling` | `COMBO` | 下拉选项 |
| 可选 | `image_negative` | `IMAGE` | 图像批次 |
| 可选 | `attn_mask` | `MASK` | 遮罩 |
| 可选 | `clip_vision` | `CLIP_VISION` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-3"></a>

### IPAdapter Batch (Adv.)

工作流标识 `IPAdapterBatch`　·　菜单 `ipadapter`

```mermaid
flowchart LR
    N["IPAdapter Batch (Adv.)"]
    A["model · MODEL<br/>ipadapter · IPADAPTER<br/>image · IMAGE<br/>weight · FLOAT<br/>另有 5 项"] -->|必填| N
    B["image_negative · IMAGE<br/>attn_mask · MASK<br/>clip_vision · CLIP_VISION"] -->|可选| N
    N -->|输出| Z["MODEL"]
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
| 必填 | `weight` | `FLOAT` | -1 ～ 5 |
| 必填 | `weight_type` | `COMBO` | 下拉选项 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `embeds_scaling` | `COMBO` | 下拉选项 |
| 必填 | `encode_batch_size` | `INT` | 0 ～ 4096 |
| 可选 | `image_negative` | `IMAGE` | 图像批次 |
| 可选 | `attn_mask` | `MASK` | 遮罩 |
| 可选 | `clip_vision` | `CLIP_VISION` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-4"></a>

### IPAdapter Precise Composition

工作流标识 `IPAdapterPreciseComposition`　·　菜单 `ipadapter`

```mermaid
flowchart LR
    N["IPAdapter Precise Composition"]
    A["model · MODEL<br/>ipadapter · IPADAPTER<br/>image · IMAGE<br/>weight · FLOAT<br/>另有 5 项"] -->|必填| N
    B["image_negative · IMAGE<br/>attn_mask · MASK<br/>clip_vision · CLIP_VISION"] -->|可选| N
    N -->|输出| Z["MODEL"]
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
| 必填 | `weight` | `FLOAT` | -1 ～ 5 |
| 必填 | `composition_boost` | `FLOAT` | -5 ～ 5 |
| 必填 | `combine_embeds` | `COMBO` | 下拉选项 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `embeds_scaling` | `COMBO` | 下拉选项 |
| 可选 | `image_negative` | `IMAGE` | 图像批次 |
| 可选 | `attn_mask` | `MASK` | 遮罩 |
| 可选 | `clip_vision` | `CLIP_VISION` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-5"></a>

### IPAdapter Precise Composition Batch

工作流标识 `IPAdapterPreciseCompositionBatch`　·　菜单 `ipadapter`

```mermaid
flowchart LR
    N["IPAdapter Precise Composition Batch"]
    A["model · MODEL<br/>ipadapter · IPADAPTER<br/>image · IMAGE<br/>weight · FLOAT<br/>另有 5 项"] -->|必填| N
    B["image_negative · IMAGE<br/>attn_mask · MASK<br/>clip_vision · CLIP_VISION"] -->|可选| N
    N -->|输出| Z["MODEL"]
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
| 必填 | `weight` | `FLOAT` | -1 ～ 5 |
| 必填 | `composition_boost` | `FLOAT` | -5 ～ 5 |
| 必填 | `combine_embeds` | `COMBO` | 下拉选项 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `embeds_scaling` | `COMBO` | 下拉选项 |
| 可选 | `image_negative` | `IMAGE` | 图像批次 |
| 可选 | `attn_mask` | `MASK` | 遮罩 |
| 可选 | `clip_vision` | `CLIP_VISION` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-6"></a>

### IPAdapter Precise Style Transfer

工作流标识 `IPAdapterPreciseStyleTransfer`　·　菜单 `ipadapter`

```mermaid
flowchart LR
    N["IPAdapter Precise Style Transfer"]
    A["model · MODEL<br/>ipadapter · IPADAPTER<br/>image · IMAGE<br/>weight · FLOAT<br/>另有 5 项"] -->|必填| N
    B["image_negative · IMAGE<br/>attn_mask · MASK<br/>clip_vision · CLIP_VISION"] -->|可选| N
    N -->|输出| Z["MODEL"]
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
| 必填 | `weight` | `FLOAT` | -1 ～ 5 |
| 必填 | `style_boost` | `FLOAT` | -5 ～ 5 |
| 必填 | `combine_embeds` | `COMBO` | 下拉选项 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `embeds_scaling` | `COMBO` | 下拉选项 |
| 可选 | `image_negative` | `IMAGE` | 图像批次 |
| 可选 | `attn_mask` | `MASK` | 遮罩 |
| 可选 | `clip_vision` | `CLIP_VISION` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-7"></a>

### IPAdapter Precise Style Transfer Batch

工作流标识 `IPAdapterPreciseStyleTransferBatch`　·　菜单 `ipadapter`

```mermaid
flowchart LR
    N["IPAdapter Precise Style Transfer Batch"]
    A["model · MODEL<br/>ipadapter · IPADAPTER<br/>image · IMAGE<br/>weight · FLOAT<br/>另有 5 项"] -->|必填| N
    B["image_negative · IMAGE<br/>attn_mask · MASK<br/>clip_vision · CLIP_VISION"] -->|可选| N
    N -->|输出| Z["MODEL"]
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
| 必填 | `weight` | `FLOAT` | -1 ～ 5 |
| 必填 | `style_boost` | `FLOAT` | -5 ～ 5 |
| 必填 | `combine_embeds` | `COMBO` | 下拉选项 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `embeds_scaling` | `COMBO` | 下拉选项 |
| 可选 | `image_negative` | `IMAGE` | 图像批次 |
| 可选 | `attn_mask` | `MASK` | 遮罩 |
| 可选 | `clip_vision` | `CLIP_VISION` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-8"></a>

### IPAdapter Unified Loader

工作流标识 `IPAdapterUnifiedLoader`　·　菜单 `ipadapter`

```mermaid
flowchart LR
    N["IPAdapter Unified Loader"]
    A["model · MODEL<br/>preset · COMBO"] -->|必填| N
    B["ipadapter · IPADAPTER"] -->|可选| N
    N -->|输出| Z["model · MODEL<br/>ipadapter · IPADAPTER"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `preset` | `COMBO` | 下拉选项 |
| 可选 | `ipadapter` | `IPADAPTER` | — |
| 输出 1 | `model` | `MODEL` | 扩散模型 |
| 输出 2 | `ipadapter` | `IPADAPTER` | — |

<a name="node-9"></a>

### IPAdapter ClipVision Enhancer

工作流标识 `IPAdapterClipVisionEnhancer`　·　菜单 `ipadapter/dev`

```mermaid
flowchart LR
    N["IPAdapter ClipVision Enhancer"]
    A["model · MODEL<br/>ipadapter · IPADAPTER<br/>image · IMAGE<br/>weight · FLOAT<br/>另有 7 项"] -->|必填| N
    B["image_negative · IMAGE<br/>attn_mask · MASK<br/>clip_vision · CLIP_VISION"] -->|可选| N
    N -->|输出| Z["MODEL"]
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
| 必填 | `weight` | `FLOAT` | -1 ～ 5 |
| 必填 | `weight_type` | `COMBO` | 下拉选项 |
| 必填 | `combine_embeds` | `COMBO` | 下拉选项 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `embeds_scaling` | `COMBO` | 下拉选项 |
| 必填 | `enhance_tiles` | `INT` | 1 ～ 16 |
| 必填 | `enhance_ratio` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `image_negative` | `IMAGE` | 图像批次 |
| 可选 | `attn_mask` | `MASK` | 遮罩 |
| 可选 | `clip_vision` | `CLIP_VISION` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-10"></a>

### IPAdapter ClipVision Enhancer Batch

工作流标识 `IPAdapterClipVisionEnhancerBatch`　·　菜单 `ipadapter/dev`

```mermaid
flowchart LR
    N["IPAdapter ClipVision Enhancer Batch"]
    A["model · MODEL<br/>ipadapter · IPADAPTER<br/>image · IMAGE<br/>weight · FLOAT<br/>另有 7 项"] -->|必填| N
    B["image_negative · IMAGE<br/>attn_mask · MASK<br/>clip_vision · CLIP_VISION"] -->|可选| N
    N -->|输出| Z["MODEL"]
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
| 必填 | `weight` | `FLOAT` | -1 ～ 5 |
| 必填 | `weight_type` | `COMBO` | 下拉选项 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `embeds_scaling` | `COMBO` | 下拉选项 |
| 必填 | `enhance_tiles` | `INT` | 1 ～ 16 |
| 必填 | `enhance_ratio` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `encode_batch_size` | `INT` | 0 ～ 4096 |
| 可选 | `image_negative` | `IMAGE` | 图像批次 |
| 可选 | `attn_mask` | `MASK` | 遮罩 |
| 可选 | `clip_vision` | `CLIP_VISION` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
