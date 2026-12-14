# ComfyUI\_IPAdapter\_plus · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [IPAdapter Mad Scientist](#node-11) | `IPAdapterMS` | 11 / 4 | `MODEL` |
| [IPAdapter Combine Embeds](#node-12) | `IPAdapterCombineEmbeds` | 2 / 4 | `EMBEDS` |
| [IPAdapter Embeds](#node-13) | `IPAdapterEmbeds` | 8 / 3 | `MODEL` |
| [IPAdapter Embeds Batch](#node-14) | `IPAdapterEmbedsBatch` | 8 / 3 | `MODEL` |
| [IPAdapter Encoder](#node-15) | `IPAdapterEncoder` | 3 / 2 | `EMBEDS` |
| [IPAdapter Load Embeds](#node-16) | `IPAdapterLoadEmbeds` | 1 / 0 | `EMBEDS` |
| [IPAdapter Save Embeds](#node-17) | `IPAdapterSaveEmbeds` | 2 / 0 | 执行终点 |
| [IPAdapter FaceID](#node-18) | `IPAdapterFaceID` | 10 / 4 | `MODEL` · `IMAGE` |
| [IPAdapter FaceID Batch](#node-19) | `IPAAdapterFaceIDBatch` | 10 / 4 | `MODEL` · `IMAGE` |
| [IPAdapter FaceID Kolors](#node-20) | `IPAdapterFaceIDKolors` | 11 / 4 | `MODEL` · `IMAGE` |

<a name="node-11"></a>

### IPAdapter Mad Scientist

工作流标识 `IPAdapterMS`　·　菜单 `ipadapter/dev`

```mermaid
flowchart LR
    N["IPAdapter Mad Scientist"]
    A["model · MODEL<br/>ipadapter · IPADAPTER<br/>image · IMAGE<br/>weight · FLOAT<br/>另有 7 项"] -->|必填| N
    B["image_negative · IMAGE<br/>attn_mask · MASK<br/>clip_vision · CLIP_VISION<br/>insightface · INSIGHTFACE"] -->|可选| N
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
| 必填 | `weight_faceidv2` | `FLOAT` | -1 ～ 5.0 |
| 必填 | `weight_type` | `COMBO` | 下拉选项 |
| 必填 | `combine_embeds` | `COMBO` | 下拉选项 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `embeds_scaling` | `COMBO` | 下拉选项 |
| 必填 | `layer_weights` | `STRING` | 文本 |
| 可选 | `image_negative` | `IMAGE` | 图像批次 |
| 可选 | `attn_mask` | `MASK` | 遮罩 |
| 可选 | `clip_vision` | `CLIP_VISION` | — |
| 可选 | `insightface` | `INSIGHTFACE` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-12"></a>

### IPAdapter Combine Embeds

工作流标识 `IPAdapterCombineEmbeds`　·　菜单 `ipadapter/embeds`

```mermaid
flowchart LR
    N["IPAdapter Combine Embeds"]
    A["embed1 · EMBEDS<br/>method · COMBO"] -->|必填| N
    B["embed2 · EMBEDS<br/>embed3 · EMBEDS<br/>embed4 · EMBEDS<br/>embed5 · EMBEDS"] -->|可选| N
    N -->|输出| Z["EMBEDS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `embed1` | `EMBEDS` | — |
| 必填 | `method` | `COMBO` | `concat` / `add` / `subtract` / `average` / `norm average` / `max` / `min` |
| 可选 | `embed2` | `EMBEDS` | — |
| 可选 | `embed3` | `EMBEDS` | — |
| 可选 | `embed4` | `EMBEDS` | — |
| 可选 | `embed5` | `EMBEDS` | — |
| 输出 1 | `EMBEDS` | `EMBEDS` | — |

<a name="node-13"></a>

### IPAdapter Embeds

工作流标识 `IPAdapterEmbeds`　·　菜单 `ipadapter/embeds`

```mermaid
flowchart LR
    N["IPAdapter Embeds"]
    A["model · MODEL<br/>ipadapter · IPADAPTER<br/>pos_embed · EMBEDS<br/>weight · FLOAT<br/>另有 4 项"] -->|必填| N
    B["neg_embed · EMBEDS<br/>attn_mask · MASK<br/>clip_vision · CLIP_VISION"] -->|可选| N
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
| 必填 | `pos_embed` | `EMBEDS` | — |
| 必填 | `weight` | `FLOAT` | -1 ～ 3 |
| 必填 | `weight_type` | `COMBO` | 下拉选项 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `embeds_scaling` | `COMBO` | 下拉选项 |
| 可选 | `neg_embed` | `EMBEDS` | — |
| 可选 | `attn_mask` | `MASK` | 遮罩 |
| 可选 | `clip_vision` | `CLIP_VISION` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-14"></a>

### IPAdapter Embeds Batch

工作流标识 `IPAdapterEmbedsBatch`　·　菜单 `ipadapter/embeds`

```mermaid
flowchart LR
    N["IPAdapter Embeds Batch"]
    A["model · MODEL<br/>ipadapter · IPADAPTER<br/>pos_embed · EMBEDS<br/>weight · FLOAT<br/>另有 4 项"] -->|必填| N
    B["neg_embed · EMBEDS<br/>attn_mask · MASK<br/>clip_vision · CLIP_VISION"] -->|可选| N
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
| 必填 | `pos_embed` | `EMBEDS` | — |
| 必填 | `weight` | `FLOAT` | -1 ～ 3 |
| 必填 | `weight_type` | `COMBO` | 下拉选项 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `embeds_scaling` | `COMBO` | 下拉选项 |
| 可选 | `neg_embed` | `EMBEDS` | — |
| 可选 | `attn_mask` | `MASK` | 遮罩 |
| 可选 | `clip_vision` | `CLIP_VISION` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-15"></a>

### IPAdapter Encoder

工作流标识 `IPAdapterEncoder`　·　菜单 `ipadapter/embeds`

```mermaid
flowchart LR
    N["IPAdapter Encoder"]
    A["ipadapter · IPADAPTER<br/>image · IMAGE<br/>weight · FLOAT"] -->|必填| N
    B["mask · MASK<br/>clip_vision · CLIP_VISION"] -->|可选| N
    N -->|输出| Z["pos_embed · EMBEDS<br/>neg_embed · EMBEDS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `ipadapter` | `IPADAPTER` | — |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `weight` | `FLOAT` | -1.0 ～ 3.0 |
| 可选 | `mask` | `MASK` | 遮罩 |
| 可选 | `clip_vision` | `CLIP_VISION` | — |
| 输出 1 | `pos_embed` | `EMBEDS` | — |
| 输出 2 | `neg_embed` | `EMBEDS` | — |

<a name="node-16"></a>

### IPAdapter Load Embeds

工作流标识 `IPAdapterLoadEmbeds`　·　菜单 `ipadapter/embeds`

```mermaid
flowchart LR
    N["IPAdapter Load Embeds"]
    A["embeds · COMBO"] -->|必填| N
    N -->|输出| Z["EMBEDS"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `embeds` | `COMBO` | 下拉选项 |
| 输出 1 | `EMBEDS` | `EMBEDS` | — |

<a name="node-17"></a>

### IPAdapter Save Embeds

工作流标识 `IPAdapterSaveEmbeds`　·　菜单 `ipadapter/embeds`

```mermaid
flowchart LR
    N["IPAdapter Save Embeds"]
    A["embeds · EMBEDS<br/>filename_prefix · STRING"] -->|必填| N
    N --> Z["执行终点"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `embeds` | `EMBEDS` | — |
| 必填 | `filename_prefix` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-18"></a>

### IPAdapter FaceID

工作流标识 `IPAdapterFaceID`　·　菜单 `ipadapter/faceid`

```mermaid
flowchart LR
    N["IPAdapter FaceID"]
    A["model · MODEL<br/>ipadapter · IPADAPTER<br/>image · IMAGE<br/>weight · FLOAT<br/>另有 6 项"] -->|必填| N
    B["image_negative · IMAGE<br/>attn_mask · MASK<br/>clip_vision · CLIP_VISION<br/>insightface · INSIGHTFACE"] -->|可选| N
    N -->|输出| Z["MODEL<br/>face_image · IMAGE"]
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
| 必填 | `weight_faceidv2` | `FLOAT` | -1 ～ 5.0 |
| 必填 | `weight_type` | `COMBO` | 下拉选项 |
| 必填 | `combine_embeds` | `COMBO` | 下拉选项 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `embeds_scaling` | `COMBO` | 下拉选项 |
| 可选 | `image_negative` | `IMAGE` | 图像批次 |
| 可选 | `attn_mask` | `MASK` | 遮罩 |
| 可选 | `clip_vision` | `CLIP_VISION` | — |
| 可选 | `insightface` | `INSIGHTFACE` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `face_image` | `IMAGE` | 图像批次 |

<a name="node-19"></a>

### IPAdapter FaceID Batch

工作流标识 `IPAAdapterFaceIDBatch`　·　菜单 `ipadapter/faceid`

```mermaid
flowchart LR
    N["IPAdapter FaceID Batch"]
    A["model · MODEL<br/>ipadapter · IPADAPTER<br/>image · IMAGE<br/>weight · FLOAT<br/>另有 6 项"] -->|必填| N
    B["image_negative · IMAGE<br/>attn_mask · MASK<br/>clip_vision · CLIP_VISION<br/>insightface · INSIGHTFACE"] -->|可选| N
    N -->|输出| Z["MODEL<br/>face_image · IMAGE"]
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
| 必填 | `weight_faceidv2` | `FLOAT` | -1 ～ 5.0 |
| 必填 | `weight_type` | `COMBO` | 下拉选项 |
| 必填 | `combine_embeds` | `COMBO` | 下拉选项 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `embeds_scaling` | `COMBO` | 下拉选项 |
| 可选 | `image_negative` | `IMAGE` | 图像批次 |
| 可选 | `attn_mask` | `MASK` | 遮罩 |
| 可选 | `clip_vision` | `CLIP_VISION` | — |
| 可选 | `insightface` | `INSIGHTFACE` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `face_image` | `IMAGE` | 图像批次 |

<a name="node-20"></a>

### IPAdapter FaceID Kolors

工作流标识 `IPAdapterFaceIDKolors`　·　菜单 `ipadapter/faceid`

```mermaid
flowchart LR
    N["IPAdapter FaceID Kolors"]
    A["model · MODEL<br/>ipadapter · IPADAPTER<br/>image · IMAGE<br/>weight · FLOAT<br/>另有 7 项"] -->|必填| N
    B["image_negative · IMAGE<br/>attn_mask · MASK<br/>clip_vision · CLIP_VISION<br/>insightface · INSIGHTFACE"] -->|可选| N
    N -->|输出| Z["MODEL<br/>face_image · IMAGE"]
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
| 必填 | `weight_faceidv2` | `FLOAT` | -1 ～ 5.0 |
| 必填 | `weight_kolors` | `FLOAT` | -1 ～ 5.0 |
| 必填 | `weight_type` | `COMBO` | 下拉选项 |
| 必填 | `combine_embeds` | `COMBO` | 下拉选项 |
| 必填 | `start_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_at` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `embeds_scaling` | `COMBO` | 下拉选项 |
| 可选 | `image_negative` | `IMAGE` | 图像批次 |
| 可选 | `attn_mask` | `MASK` | 遮罩 |
| 可选 | `clip_vision` | `CLIP_VISION` | — |
| 可选 | `insightface` | `INSIGHTFACE` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `face_image` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
