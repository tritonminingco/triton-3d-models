# Triton 3D Models

![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
![Git LFS](https://img.shields.io/badge/Git-LFS-blue.svg)
![Prettier](https://img.shields.io/badge/code_style-Prettier-informational.svg)

High-quality, standards-compliant library of 3D assets for Triton Mining Co.'s marine robotics fleet, including AUVs, buoys, ROVs, and components.

## ✨ Features

- **Production-ready models** in `.glb` (glTF 2.0) and `.usdz` (AR) formats
- **Git LFS** for efficient large file management
- **Automated validation** with Khronos glTF Validator
- **CI/CD pipelines** for quality assurance and deployment
- **Interactive viewer** built with Next.js and Three.js
- **AR-ready** with `<model-viewer>` support for WebXR and Quick Look

## 🚀 Quick Start

### Prerequisites

- [Git LFS](https://git-lfs.github.com/) installed and initialized
- [Node.js](https://nodejs.org/) 20+ and [pnpm](https://pnpm.io/) 9+
- [Python](https://www.python.org/) 3.11+ (for automation scripts)
- [Blender](https://www.blender.org/) 3.6+ (for model authoring)

### Installation

```bash
# Clone the repository
git clone https://github.com/tritonminingco/triton-3d-models.git
cd triton-3d-models

# Install Git LFS and fetch large files
git lfs install
git lfs pull

# Install dependencies
pnpm install
```

### Development

```bash
# Run the viewer locally
pnpm run site:dev

# Validate all glTF models
pnpm run validate:gltf

# Generate thumbnails
pnpm run thumbs

# Convert models to USDZ
pnpm run convert:usdz

# Format code
pnpm run format
```

## 📦 Using the Models

### In Web Applications

```html
<!-- Using model-viewer for WebXR and Quick Look AR -->
<script type="module" src="https://unpkg.com/@google/model-viewer/dist/model-viewer.min.js"></script>

<model-viewer
  src="https://tritonminingco.github.io/triton-3d-models/models/auv-luna/glb/auv-luna.glb"
  ios-src="https://tritonminingco.github.io/triton-3d-models/models/auv-luna/usdz/auv-luna.usdz"
  alt="Luna AUV"
  ar
  ar-modes="webxr quick-look"
  camera-controls
  exposure="1"
  shadow-intensity="1"
  style="width: 100%; height: 600px;"
>
</model-viewer>
```

### In Three.js

```javascript
import { GLTFLoader } from "three/examples/jsm/loaders/GLTFLoader.js";

const loader = new GLTFLoader();
loader.load("/models/auv-luna/glb/auv-luna.glb", (gltf) => {
  scene.add(gltf.scene);
});
```

### AR Usage

For iOS Quick Look AR:

```html
<a rel="ar" href="models/auv-luna/usdz/auv-luna.usdz">
  <img src="models/auv-luna/thumbnails/auv-luna.png" alt="View in AR" />
</a>
```

For WebXR (Android):

```html
<model-viewer src="..." ar ar-modes="webxr" camera-controls></model-viewer>
```

## 📁 Directory Structure

```
triton-3d-models/
├── .github/              # GitHub Actions workflows and templates
├── apps/
│   └── viewer-next/      # Next.js interactive model viewer
├── blender/              # Blender templates and notes
├── docs/                 # Documentation
├── models/               # 3D model library
│   ├── auv-luna/
│   │   ├── src/          # Source .blend files
│   │   ├── glb/          # Exported .glb files
│   │   ├── usdz/         # USDZ for AR
│   │   ├── textures/     # Texture maps
│   │   ├── thumbnails/   # Preview images
│   │   ├── metadata.json # Model metadata
│   │   └── MODEL_CARD.md # Model documentation
│   └── sealink-buoy/
│       └── ...
├── schemas/              # JSON schemas for metadata
├── scripts/              # Automation scripts
└── tools/                # Tooling documentation
```

## 🎨 Model Standards

All models in this library follow strict quality standards:

- **Units**: Meters
- **Orientation**: +Z up, +Y forward
- **Materials**: PBR Metallic-Roughness workflow
- **Textures**: Power-of-two dimensions, sRGB for color, linear for ORM/normals
- **Format**: glTF 2.0 (.glb) as primary, USDZ for AR
- **Validation**: Must pass Khronos glTF Validator
- **Thumbnails**: 1600×900 PNG with neutral HDRI lighting

See [docs/model-standards.md](docs/model-standards.md) for complete specifications.

## 🏷️ Versioning

Models are versioned using [Semantic Versioning](https://semver.org/):

- **MAJOR**: Breaking changes (topology, UV layout, material slots)
- **MINOR**: Non-breaking additions (new LODs, texture variants)
- **PATCH**: Bug fixes, optimization

Git tags follow the pattern `model-name/v1.0.0`.

## 🤝 Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for:

- Branch and PR workflow
- Model authoring guidelines
- Naming conventions
- Quality checklist
- Submission process

## 📄 License

This repository is licensed under the [MIT License](LICENSE).

Individual models may have different licenses specified in their `MODEL_CARD.md` files. Most models are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## 🔒 Security

See [SECURITY.md](SECURITY.md) for our security policy and how to report vulnerabilities.

## 📚 Documentation

- [Getting Started](docs/getting-started.md)
- [Authoring Guide](docs/authoring-guide.md)
- [Model Standards](docs/model-standards.md)
- [API Documentation](docs/index.md)

## 🌐 Live Viewer

Browse all models interactively at:
**[https://tritonminingco.github.io/triton-3d-models/](https://tritonminingco.github.io/triton-3d-models/)**

## 💬 Support

- **Issues**: [GitHub Issues](https://github.com/tritonminingco/triton-3d-models/issues)
- **Discussions**: [GitHub Discussions](https://github.com/tritonminingco/triton-3d-models/discussions)

---

Made with ⚡ by [Triton Mining Co.](https://github.com/tritonminingco)

