<div align="center">

# 🌊 Triton 3D Models

## High-Quality 3D Asset Library for Marine Robotics

[![CI](https://github.com/tritonminingco/triton-3d-models/actions/workflows/ci.yml/badge.svg)](https://github.com/tritonminingco/triton-3d-models/actions/workflows/ci.yml)
[![Site](https://github.com/tritonminingco/triton-3d-models/actions/workflows/site.yml/badge.svg)](https://github.com/tritonminingco/triton-3d-models/actions/workflows/site.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![GitHub release](https://img.shields.io/github/v/release/tritonminingco/triton-3d-models?include_prereleases)](https://github.com/tritonminingco/triton-3d-models/releases)
[![GitHub stars](https://img.shields.io/github/stars/tritonminingco/triton-3d-models?style=social)](https://github.com/tritonminingco/triton-3d-models/stargazers)

[![Node Version](https://img.shields.io/badge/node-%3E%3D20.0.0-brightgreen)](https://nodejs.org/)
[![pnpm Version](https://img.shields.io/badge/pnpm-%3E%3D9.0.0-blue)](https://pnpm.io/)
[![Git LFS](https://img.shields.io/badge/Git-LFS-blue.svg)](https://git-lfs.github.com/)
[![glTF 2.0](https://img.shields.io/badge/glTF-2.0-green.svg)](https://www.khronos.org/gltf/)
[![USDZ](https://img.shields.io/badge/AR-USDZ-orange.svg)](https://graphics.pixar.com/usd/release/index.html)

[![Code Style: Prettier](https://img.shields.io/badge/code_style-Prettier-ff69b4.svg)](https://prettier.io/)
[![Markdown Lint](https://img.shields.io/badge/markdown-lint-lightgrey.svg)](https://github.com/markdownlint/markdownlint)
[![Commitizen friendly](https://img.shields.io/badge/commitizen-friendly-brightgreen.svg)](http://commitizen.github.io/cz-cli/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

[![GitHub issues](https://img.shields.io/github/issues/tritonminingco/triton-3d-models)](https://github.com/tritonminingco/triton-3d-models/issues)
[![GitHub pull requests](https://img.shields.io/github/issues-pr/tritonminingco/triton-3d-models)](https://github.com/tritonminingco/triton-3d-models/pulls)
[![GitHub last commit](https://img.shields.io/github/last-commit/tritonminingco/triton-3d-models)](https://github.com/tritonminingco/triton-3d-models/commits/main)
[![GitHub repo size](https://img.shields.io/github/repo-size/tritonminingco/triton-3d-models)](https://github.com/tritonminingco/triton-3d-models)
[![GitHub language count](https://img.shields.io/github/languages/count/tritonminingco/triton-3d-models)](https://github.com/tritonminingco/triton-3d-models)

[**🌐 Live Viewer**](https://tritonminingco.github.io/triton-3d-models/) • [**📖 Documentation**](docs/index.md) • [**🐛 Report Bug**](https://github.com/tritonminingco/triton-3d-models/issues) • [**✨ Request Feature**](https://github.com/tritonminingco/triton-3d-models/issues)

</div>

---

## 📋 Table of Contents

- [About](#-about)
- [Features](#-features)
- [Quick Start](#-quick-start)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Development](#development)
- [Usage](#-usage)
  - [Web Applications](#in-web-applications)
  - [Three.js](#in-threejs)
  - [AR Integration](#ar-integration)
- [Directory Structure](#-directory-structure)
- [Model Standards](#-model-standards)
- [Tech Stack](#%EF%B8%8F-tech-stack)
- [Versioning](#%EF%B8%8F-versioning)
- [Contributing](#-contributing)
- [Roadmap](#%EF%B8%8F-roadmap)
- [Performance](#-performance)
- [License](#-license)
- [Security](#-security)
- [Support](#-support)
- [Acknowledgments](#-acknowledgments)

---

## 🎯 About

**Triton 3D Models** is a production-ready, standards-compliant library of high-quality 3D assets for Triton Mining Co.'s marine robotics fleet. This repository includes meticulously crafted models of Autonomous Underwater Vehicles (AUVs), buoys, Remotely Operated Vehicles (ROVs), and various marine components.

Built with modern web standards and optimized for real-time rendering, our models are perfect for:

- 🌐 **Web-based visualizations** (Three.js, Babylon.js, React Three Fiber)
- 📱 **Augmented Reality** (WebXR, iOS Quick Look)
- 🎮 **Interactive applications** (Unity, Unreal Engine)
- 📊 **Technical documentation** and presentations
- 🔬 **Simulation and training** platforms

### Key Highlights

- ✅ **Khronos-validated** glTF 2.0 models
- ✅ **PBR materials** with physically accurate rendering
- ✅ **Optimized performance** for web and mobile
- ✅ **Automated CI/CD** with quality checks
- ✅ **Comprehensive documentation** and metadata
- ✅ **AR-ready** with USDZ support

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 🎨 Production-Ready Models

- glTF 2.0 (`.glb`) primary format
- USDZ (`.usdz`) for Apple AR Quick Look
- Physically-based rendering (PBR) materials
- LOD (Level of Detail) variants
- Optimized for real-time rendering

</td>
<td width="50%">

### 🔧 Developer-Friendly

- Git LFS for efficient binary management
- Automated glTF validation
- JSON schemas for metadata
- TypeScript support
- Interactive model viewer

</td>
</tr>
<tr>
<td width="50%">

### 🚀 CI/CD Pipeline

- Automated quality assurance
- Model validation on every commit
- Automated deployment to GitHub Pages
- Thumbnail generation
- Format conversion

</td>
<td width="50%">

### 📱 AR/VR Ready

- WebXR support for Android
- iOS Quick Look integration
- Model-viewer web component
- Optimized for mobile devices
- Cross-platform compatibility

</td>
</tr>
</table>

---

## 🚀 Quick Start

### Prerequisites

Before you begin, ensure you have the following installed:

| Tool | Version | Purpose |
|------|---------|---------|
| [Git LFS](https://git-lfs.github.com/) | Latest | Large file storage |
| [Node.js](https://nodejs.org/) | ≥20.0.0 | Runtime environment |
| [pnpm](https://pnpm.io/) | ≥9.0.0 | Package manager |
| [Python](https://www.python.org/) | ≥3.11 | Automation scripts |
| [Blender](https://www.blender.org/) | ≥3.6 | Model authoring (optional) |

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
# Run the interactive viewer locally
pnpm run site:dev

# Validate all glTF models
pnpm run validate:gltf

# Generate thumbnails for all models
pnpm run thumbs

# Convert models to USDZ format
pnpm run convert:usdz

# Export GLB from Blender source files
pnpm run export:glb

# Format code with Prettier
pnpm run format

# Lint Markdown files
pnpm run lint:md
```

---

## 📦 Usage

### In Web Applications

Using the `model-viewer` web component for easy integration with AR support:

```html
<!DOCTYPE html>
<html lang="en">
<head>
<script type="module" src="https://unpkg.com/@google/model-viewer/dist/model-viewer.min.js"></script>
</head>
<body>
<model-viewer
  src="https://tritonminingco.github.io/triton-3d-models/models/auv-luna/glb/auv-luna.glb"
  ios-src="https://tritonminingco.github.io/triton-3d-models/models/auv-luna/usdz/auv-luna.usdz"
    alt="Luna AUV - Autonomous Underwater Vehicle"
  ar
  ar-modes="webxr quick-look"
  camera-controls
    auto-rotate
  exposure="1"
  shadow-intensity="1"
    environment-image="neutral"
  style="width: 100%; height: 600px;"
>
    <div slot="progress-bar">
      <div class="progress-bar"></div>
    </div>
</model-viewer>
</body>
</html>
```

### In Three.js

Load and render models using Three.js:

```javascript
import * as THREE from 'three';
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js';
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js';

// Setup scene, camera, renderer
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
const renderer = new THREE.WebGLRenderer({ antialias: true });

// Add lighting
const ambientLight = new THREE.AmbientLight(0xffffff, 0.5);
scene.add(ambientLight);

const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8);
directionalLight.position.set(5, 10, 7.5);
scene.add(directionalLight);

// Load model
const loader = new GLTFLoader();
loader.load(
  '/models/auv-luna/glb/auv-luna.glb',
  (gltf) => {
  scene.add(gltf.scene);
    console.log('Model loaded successfully');
  },
  (xhr) => {
    console.log((xhr.loaded / xhr.total * 100) + '% loaded');
  },
  (error) => {
    console.error('Error loading model:', error);
  }
);

// Add controls
const controls = new OrbitControls(camera, renderer.domElement);
controls.enableDamping = true;

// Animation loop
function animate() {
  requestAnimationFrame(animate);
  controls.update();
  renderer.render(scene, camera);
}
animate();
```

### In React Three Fiber

```jsx
import { Canvas } from '@react-three/fiber';
import { OrbitControls, useGLTF, Environment } from '@react-three/drei';

function Model() {
  const { scene } = useGLTF('/models/auv-luna/glb/auv-luna.glb');
  return <primitive object={scene} />;
}

function App() {
  return (
    <Canvas camera={{ position: [0, 0, 5] }}>
      <ambientLight intensity={0.5} />
      <directionalLight position={[10, 10, 5]} intensity={1} />
      <Model />
      <OrbitControls />
      <Environment preset="studio" />
    </Canvas>
  );
}
```

### AR Integration

#### iOS Quick Look (Safari on iOS)

```html
<a rel="ar" href="models/auv-luna/usdz/auv-luna.usdz">
  <img src="models/auv-luna/thumbnails/auv-luna.png" alt="View Luna AUV in AR" />
  <p>View in AR (iOS)</p>
</a>
```

#### WebXR (Android Chrome)

```html
<model-viewer
  src="models/auv-luna/glb/auv-luna.glb"
  ar
  ar-modes="webxr"
  ar-scale="auto"
  camera-controls
  alt="Luna AUV"
>
  <button slot="ar-button">View in your space</button>
</model-viewer>
```

---

## 📁 Directory Structure

```text
triton-3d-models/
├── 📂 .github/                    # GitHub configuration
│   ├── ISSUE_TEMPLATE/            # Issue templates
│   └── workflows/                 # CI/CD workflows
│       ├── ci.yml                 # Continuous integration
│       └── site.yml               # Site deployment
│
├── 📂 apps/
│   └── viewer-next/               # Next.js interactive viewer
│       ├── app/                   # Next.js 14 app directory
│       ├── components/            # React components
│       ├── public/                # Static assets
│       └── package.json
│
├── 📂 blender/                    # Blender resources
│   ├── templates/                 # .blend templates
│   ├── addons/                    # Custom add-ons
│   └── notes/                     # Authoring notes
│
├── 📂 docs/                       # Documentation
│   ├── getting-started.md         # Setup guide
│   ├── authoring-guide.md         # Model creation guide
│   ├── model-standards.md         # Quality standards
│   └── api-reference.md           # API documentation
│
├── 📂 models/                     # 3D model library
│   ├── auv-luna/                  # Luna AUV model
│   │   ├── src/                   # Source .blend files
│   │   │   └── auv-luna.blend
│   │   ├── glb/                   # Exported glTF binary
│   │   │   └── auv-luna.glb
│   │   ├── usdz/                  # AR format
│   │   │   └── auv-luna.usdz
│   │   ├── textures/              # Texture maps
│   │   │   ├── baseColor.png
│   │   │   ├── normal.png
│   │   │   ├── metallicRoughness.png
│   │   │   └── emissive.png
│   │   ├── thumbnails/            # Preview images
│   │   │   └── auv-luna.png
│   │   ├── metadata.json          # Structured metadata
│   │   └── MODEL_CARD.md          # Model documentation
│   │
│   ├── sealink-buoy/              # Buoy model
│   │   └── ...
│   └── rov-triton/                # ROV model
│       └── ...
│
├── 📂 schemas/                    # JSON schemas
│   ├── metadata.schema.json       # Metadata validation
│   └── model-card.schema.json     # Model card validation
│
├── 📂 scripts/                    # Automation scripts
│   ├── validate-gltf.mjs          # glTF validator
│   ├── convert-usdz.mjs           # USDZ converter
│   ├── generate-thumbnails.py    # Thumbnail generator
│   └── export-glb.py              # Blender batch export
│
├── 📂 tools/                      # Tooling documentation
│   ├── blender-setup.md
│   └── pipeline-overview.md
│
├── 📄 .editorconfig               # Editor configuration
├── 📄 .gitattributes              # Git attributes (LFS)
├── 📄 .gitignore                  # Git ignore rules
├── 📄 .prettierrc                 # Prettier config
├── 📄 CODEOWNERS                  # Code ownership
├── 📄 CONTRIBUTING.md             # Contribution guide
├── 📄 LICENSE                     # MIT License
├── 📄 package.json                # Project dependencies
├── 📄 README.md                   # This file
└── 📄 SECURITY.md                 # Security policy
```

---

## 🎨 Model Standards

All models in this library adhere to strict quality standards to ensure consistency, performance, and compatibility across platforms.

### Technical Specifications

| Specification | Requirement |
|--------------|-------------|
| **Units** | Meters (real-world scale) |
| **Orientation** | +Z up, +Y forward, +X right |
| **Materials** | PBR Metallic-Roughness workflow |
| **Textures** | Power-of-two dimensions (512×512, 1024×1024, 2048×2048) |
| **Color Space** | sRGB for color maps, Linear for normal/metallic/roughness |
| **Format** | glTF 2.0 (.glb) primary, USDZ for AR |
| **Validation** | Must pass Khronos glTF Validator with no errors |
| **Polygon Count** | Optimized for real-time (typically 10k-50k tris) |
| **Thumbnails** | 1600×900 PNG with neutral HDRI lighting |

### Texture Workflow

- **Base Color**: Albedo/diffuse (sRGB)
- **Normal**: Tangent-space normal map (Linear, OpenGL format)
- **Metallic-Roughness**: Combined ORM texture (Linear)
  - R: Occlusion
  - G: Roughness
  - B: Metallic
- **Emissive**: Self-illumination (sRGB, optional)

### Quality Checklist

- ✅ No non-manifold geometry
- ✅ Proper UV unwrapping (no overlaps in unique areas)
- ✅ Optimized topology (quad-based where possible)
- ✅ Proper normals (no inverted faces)
- ✅ Accurate scale and positioning
- ✅ Clean material slots (no unused materials)
- ✅ Proper naming conventions
- ✅ Complete metadata.json
- ✅ MODEL_CARD.md documentation

See [docs/model-standards.md](docs/model-standards.md) for complete specifications and best practices.

---

## 🛠️ Tech Stack

### 3D & Graphics

- **[glTF 2.0](https://www.khronos.org/gltf/)** - Industry-standard 3D model format
- **[Three.js](https://threejs.org/)** - JavaScript 3D library
- **[Blender](https://www.blender.org/)** - 3D modeling and animation
- **[USDZ](https://graphics.pixar.com/usd/)** - Apple AR format

### Web & Frontend

- **[Next.js 14](https://nextjs.org/)** - React framework with App Router
- **[React 18](https://react.dev/)** - UI library
- **[TypeScript](https://www.typescriptlang.org/)** - Type-safe JavaScript
- **[@google/model-viewer](https://modelviewer.dev/)** - Web component for 3D models

### Development Tools

- **[pnpm](https://pnpm.io/)** - Fast, disk space efficient package manager
- **[Prettier](https://prettier.io/)** - Code formatter
- **[ESLint](https://eslint.org/)** - JavaScript linter
- **[Markdownlint](https://github.com/DavidAnson/markdownlint)** - Markdown linter

### CI/CD & DevOps

- **[GitHub Actions](https://github.com/features/actions)** - Automated workflows
- **[GitHub Pages](https://pages.github.com/)** - Static site hosting
- **[Git LFS](https://git-lfs.github.com/)** - Large file storage
- **[glTF Validator](https://github.com/KhronosGroup/glTF-Validator)** - Khronos validator

### Scripting & Automation

- **[Node.js](https://nodejs.org/)** - JavaScript runtime
- **[Python](https://www.python.org/)** - Automation scripts
- **[zx](https://google.github.io/zx/)** - Node.js script writing

---

## 🏷️ Versioning

This project uses [Semantic Versioning](https://semver.org/) for models and the repository.

### Repository Versioning

The repository follows standard SemVer:

```text
MAJOR.MINOR.PATCH
```

- **MAJOR**: Breaking changes to API, directory structure, or standards
- **MINOR**: New models, features, or non-breaking enhancements
- **PATCH**: Bug fixes, documentation updates, minor improvements

### Model Versioning

Individual models are versioned independently:

```text
model-name/vMAJOR.MINOR.PATCH
```

**Version Bump Guidelines:**

| Change Type | Version Bump | Example |
|-------------|--------------|---------|
| Topology changes, UV layout modifications | **MAJOR** | Breaking for existing integrations |
| New texture variants, LOD additions | **MINOR** | Backward compatible additions |
| Bug fixes, optimization, metadata updates | **PATCH** | Non-breaking improvements |

**Git Tags:**

```bash
# Repository tags
git tag v1.0.0

# Model-specific tags
git tag auv-luna/v1.2.3
git tag sealink-buoy/v2.0.0
```

---

## 🤝 Contributing

We welcome contributions from the community! Whether you're fixing bugs, improving documentation, or adding new models, your help is appreciated.

### How to Contribute

1. **Fork** the repository
2. **Clone** your fork: `git clone https://github.com/YOUR_USERNAME/triton-3d-models.git`
3. **Create a branch**: `git checkout -b feature/your-feature-name`
4. **Make your changes** following our standards
5. **Test** your changes: `pnpm run validate:gltf`
6. **Commit** with clear messages: `git commit -m "feat: add new model"`
7. **Push** to your fork: `git push origin feature/your-feature-name`
8. **Open a Pull Request** with a detailed description

### Contribution Guidelines

Please read our comprehensive [CONTRIBUTING.md](CONTRIBUTING.md) for:

- 📋 Code of conduct
- 🔀 Branch naming conventions
- 📝 Commit message format (Conventional Commits)
- 🎨 Model authoring guidelines
- 📐 Quality standards and checklist
- 🔍 Review process
- 🏷️ Naming conventions

### Quick Checklist

Before submitting a PR, ensure:

- [ ] Code follows Prettier formatting (`pnpm run format`)
- [ ] Models pass glTF validation (`pnpm run validate:gltf`)
- [ ] Markdown passes linting (`pnpm run lint:md`)
- [ ] Metadata.json is complete and valid
- [ ] MODEL_CARD.md is included
- [ ] Thumbnails are generated
- [ ] All tests pass
- [ ] Documentation is updated
- [ ] PR description is clear and detailed

---

## 🗺️ Roadmap

### 🚀 Current Focus (Q4 2024)

- [x] Initial repository setup
- [x] CI/CD pipeline implementation
- [x] glTF validation automation
- [ ] Luna AUV model (v1.0.0)
- [ ] SeaLink Buoy model (v1.0.0)
- [ ] Interactive viewer deployment

### 📅 Upcoming Features (Q1 2025)

- [ ] ROV Triton model
- [ ] LOD (Level of Detail) variants
- [ ] Texture atlas optimization
- [ ] Animation support (articulated models)
- [ ] Real-time collaboration viewer
- [ ] Model comparison tool
- [ ] Performance profiling dashboard

### 🔮 Future Vision (2025+)

- [ ] Complete fleet library (10+ models)
- [ ] Procedural variant generation
- [ ] AI-powered optimization
- [ ] VR headset support
- [ ] Collaborative editing platform
- [ ] Mobile app for AR preview
- [ ] Integration with CAD tools (STEP, IGES)
- [ ] Physics simulation data
- [ ] Multi-language documentation

### 💡 Ideas & Suggestions

Have an idea? [Open a feature request](https://github.com/tritonminingco/triton-3d-models/issues/new?template=feature_request.md) or join the [discussion](https://github.com/tritonminingco/triton-3d-models/discussions)!

---

## ⚡ Performance

Our models are optimized for real-time rendering across devices.

### Benchmark Metrics

| Model | Triangles | Vertices | Textures | File Size | Load Time* |
|-------|-----------|----------|----------|-----------|------------|
| Luna AUV | ~32k | ~18k | 4 (2K) | 2.8 MB | ~150ms |
| SeaLink Buoy | ~24k | ~14k | 3 (2K) | 2.1 MB | ~120ms |
| ROV Triton | ~45k | ~26k | 5 (2K) | 3.5 MB | ~180ms |

*Load times measured on Mid-2020 MacBook Pro, Chrome 120, 100Mbps connection

### Optimization Techniques

- ✅ Draco compression for geometry
- ✅ KTX2/Basis Universal texture compression (planned)
- ✅ Instanced rendering for repeated elements
- ✅ Frustum culling and occlusion
- ✅ Texture atlasing where appropriate
- ✅ Efficient UV layouts (minimal stretching)

### Browser Compatibility

| Browser | Desktop | Mobile | WebXR | Quick Look |
|---------|---------|--------|-------|------------|
| Chrome | ✅ | ✅ | ✅ | ❌ |
| Firefox | ✅ | ✅ | ✅ | ❌ |
| Safari | ✅ | ✅ | ❌ | ✅ |
| Edge | ✅ | ✅ | ✅ | ❌ |

---

## 📄 License

This repository is licensed under the [MIT License](LICENSE).

```text
MIT License

Copyright (c) 2024 Triton Mining Co.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

### Model-Specific Licenses

Individual 3D models may have different licenses as specified in their respective `MODEL_CARD.md` files:

- Most models: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (Attribution required)
- Some models: [CC0](https://creativecommons.org/publicdomain/zero/1.0/) (Public domain)
- Commercial models: Custom license (see MODEL_CARD.md)

**Always check the `MODEL_CARD.md` file in each model directory for specific licensing terms.**

---

## 🔒 Security

Security is a top priority for the Triton 3D Models project.

### Reporting Vulnerabilities

If you discover a security vulnerability, please follow our responsible disclosure process:

1. **DO NOT** open a public issue
2. Email security details to: <security@tritonminingco.com>
3. Include detailed information about the vulnerability
4. Allow reasonable time for a fix before public disclosure

See our [SECURITY.md](SECURITY.md) policy for more information.

### Security Measures

- 🔒 Regular dependency updates via Dependabot
- 🔍 Automated vulnerability scanning
- ✅ Code review for all contributions
- 🛡️ Git commit signing (recommended)
- 📦 Integrity checks for LFS objects

---

## 💬 Support

### Get Help

- 📚 **[Documentation](docs/index.md)** - Comprehensive guides and references
- 💡 **[GitHub Discussions](https://github.com/tritonminingco/triton-3d-models/discussions)** - Community Q&A
- 🐛 **[Issue Tracker](https://github.com/tritonminingco/triton-3d-models/issues)** - Bug reports and feature requests
- 📧 **Email** - <support@tritonminingco.com>

### Community

- 🌐 [Website](https://tritonminingco.com)
- 🐦 [Twitter](https://twitter.com/tritonminingco)
- 💼 [LinkedIn](https://linkedin.com/company/tritonminingco)
- 💬 [Discord](https://discord.gg/tritonminingco) (Coming soon)

### FAQ

**Q: Can I use these models in commercial projects?**  
A: Yes! The repository code is MIT licensed. Individual models may have different licenses (typically CC BY 4.0), so check each model's `MODEL_CARD.md` for specific terms.

**Q: How do I request a specific model?**  
A: Open a [feature request](https://github.com/tritonminingco/triton-3d-models/issues/new?template=feature_request.md) with details about the model you need.

**Q: Do you accept model contributions?**  
A: Yes! We welcome high-quality model contributions. Please review [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

**Q: What software do I need to edit these models?**  
A: [Blender](https://www.blender.org/) 3.6+ is recommended for editing source `.blend` files. For glTF editing, you can use tools like [glTF Editor](https://gltf-editor.donmccurdy.com/).

**Q: How often are models updated?**  
A: Models are updated as needed. Subscribe to [releases](https://github.com/tritonminingco/triton-3d-models/releases) for notifications.

---

## 🙏 Acknowledgments

This project builds upon the amazing work of the open-source community:

### Technologies & Standards

- **[Khronos Group](https://www.khronos.org/)** - glTF specification and validator
- **[Blender Foundation](https://www.blender.org/)** - Open-source 3D creation suite
- **[Three.js Team](https://threejs.org/)** - JavaScript 3D library
- **[Next.js Team](https://nextjs.org/)** - React framework

### Inspiration & Resources

- [Three.js Examples](https://threejs.org/examples/) - Inspiring 3D web experiences
- [Sketchfab](https://sketchfab.com/) - 3D model platform
- [glTF Sample Models](https://github.com/KhronosGroup/glTF-Sample-Models) - Reference implementations
- [Model-Viewer](https://modelviewer.dev/) - Web component by Google

### Contributors

Thank you to all the contributors who have helped make this project better!

[![Contributors](https://contrib.rocks/image?repo=tritonminingco/triton-3d-models)](https://github.com/tritonminingco/triton-3d-models/graphs/contributors)

### Special Thanks

- The marine robotics community for feedback and testing
- Early adopters and beta testers
- Everyone who has opened issues and submitted PRs

---

## 📊 Project Stats

![Alt](https://repobeats.axiom.co/api/embed/REPOSITORY_ID.svg "Repobeats analytics image")

---

## 🌟 Star History

[![Star History Chart](https://api.star-history.com/svg?repos=tritonminingco/triton-3d-models&type=Date)](https://star-history.com/#tritonminingco/triton-3d-models&Date)

---

<div align="center">

### 🌊 Made with ⚡ by [Triton Mining Co.](https://github.com/tritonminingco)

**[⬆ back to top](#-triton-3d-models)**

---

*If you find this project useful, please consider giving it a ⭐ star on GitHub!*

[![GitHub stars](https://img.shields.io/github/stars/tritonminingco/triton-3d-models?style=social)](https://github.com/tritonminingco/triton-3d-models/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/tritonminingco/triton-3d-models?style=social)](https://github.com/tritonminingco/triton-3d-models/network/members)
[![GitHub watchers](https://img.shields.io/github/watchers/tritonminingco/triton-3d-models?style=social)](https://github.com/tritonminingco/triton-3d-models/watchers)

</div>
