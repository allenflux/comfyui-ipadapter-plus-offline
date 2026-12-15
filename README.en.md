# IPAdapter Plus

[简体中文](README.md) · English

## About

Encode several image references, blend their embeddings, and apply the result through IP-Adapter. FaceID nodes also support portrait references.

**Features**

- Encode positive and negative image embeddings separately
- Combine up to five embeddings in one node
- Control the attention mask, weight schedule, and active interval

<details>
<summary>Supported options for common parameters</summary>

- [IPAdapter Combine Embeds](docs-en/ports-02.md#node-12) · `method`  
  `concat` · `add` · `subtract` · `average` · `norm average` · `max` · `min`

</details>

<a name="catalog"></a>

[Browse all 37 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Blend multiple image references</summary>

1. Gather the reference images.
2. Encode each image separately.
3. Blend embeddings and adjust weights.
4. Apply the result to the model.

Nodes · [IPAdapter Encoder](docs-en/ports-02.md#node-15) · [IPAdapter Combine Embeds](docs-en/ports-02.md#node-12) · [IPAdapter Embeds](docs-en/ports-02.md#node-13)

![Blend multiple image references (Chinese diagram)](docs-cn/art/workflow.svg)

![IPAdapter Encoder wiring diagram](docs-cn/art/node-015.svg)

</details>

<details>
<summary>Center crop for CLIP Vision</summary>

The workflow center-crops a landscape image with `BILINEAR` interpolation and `sharpening=0.0`.

Example node · [Prep Image For ClipVision](docs-en/ports-04.md#node-34)

![Center crop for CLIP Vision](docs-cn/art/node-034.svg)

</details>

## ComfyUI workflow

[Center crop for CLIP Vision · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/054-ipadapter-vision-crop.json)

The preview should measure `224 × 224` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-ipadapter-plus-offline@2.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `IPAdapter Combine Embeds`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
