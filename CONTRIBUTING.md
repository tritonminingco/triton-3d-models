# Contributing to Triton 3D Models

Thank you for your interest in contributing to the Triton 3D Models library! This document provides guidelines and instructions for contributing high-quality 3D assets.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Branch Strategy](#branch-strategy)
- [Model Standards](#model-standards)
- [Submission Checklist](#submission-checklist)
- [Pull Request Process](#pull-request-process)

## Code of Conduct

This project adheres to a [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

## Getting Started

1. **Fork** the repository
2. **Clone** your fork locally
3. **Install Git LFS**: `git lfs install`
4. **Pull LFS files**: `git lfs pull`
5. **Install dependencies**: `pnpm install`
6. **Create a feature branch**: `git checkout -b feature/new-model-name`

## Branch Strategy

- **`main`** branch is protected and requires PR reviews
- Create feature branches from `main` using naming convention:
  - `feature/model-name` for new models
  - `fix/model-name-issue` for bug fixes
  - `docs/topic` for documentation
- Keep branches focused on a single model or issue

## Model Standards

### Units and Orientation

- **Units**: Meters (1 Blender unit = 1 meter)
- **Scale**: `1.0` (real-world scale)
- **Orientation**:
  - +Z axis: Up
  - +Y axis: Forward
  - +X axis: Right
  - Origin at geometric center or base (as appropriate)

### Geometry

- **Topology**: Quad-based where possible, clean n-gons acceptable
- **Poly Budget**:
  - Hero assets: 50k–150k triangles
  - Background props: 5k–30k triangles
  - Components: 2k–10k triangles
- **Normals**: Smooth shading with edge splits or normal maps
- **UVs**: Non-overlapping, efficient layout, 0–1 space
- **LODs**: Optional but encouraged (suffix: `_LOD0`, `_LOD1`, etc.)

### Materials and Textures

- **Workflow**: PBR Metallic-Roughness
- **Material slots**: Keep minimal (combine where possible)
- **Texture resolution**:
  - Hero assets: 2048×2048 or 4096×4096
  - Background: 1024×1024 or 2048×2048
- **Texture maps**:
  - `BaseColor` (sRGB)
  - `Normal` (linear, OpenGL format)
  - `OcclusionRoughnessMetallic` (linear, packed ORM)
  - Optional: `Emissive` (sRGB)
- **Dimensions**: Power of two (512, 1024, 2048, 4096)
- **Format**: PNG (lossless) or JPEG (base color only, high quality)

### glTF Export Settings

Use Blender's glTF 2.0 exporter with these settings:

- **Format**: glTF Binary (.glb)
- **Include**: Selected Objects (or entire scene as appropriate)
- **Transform**: +Y Up
- **Geometry**:
  - Apply Modifiers: ✓
  - UVs: ✓
  - Normals: ✓
  - Tangents: ✓
  - Vertex Colors: ✓ (if used)
- **Materials**: Export
- **Compression**: **Draco OFF** (for broad compatibility)
  - Enable Draco only if file size is critical and compatibility is assured
- **Animation**: Include if applicable

### Thumbnails

- **Resolution**: 1600×900 pixels (16:9 aspect ratio)
- **Format**: PNG
- **Lighting**: Neutral HDRI + three-point light setup
- **Camera**: 35mm lens, framed to show model clearly
- **Background**: Neutral gradient or studio setup
- **File location**: `models/<slug>/thumbnails/<slug>.png`

### Metadata

Every model **must** include a `metadata.json` file conforming to `schemas/metadata.schema.json`:

```json
{
  "name": "Luna AUV",
  "slug": "auv-luna",
  "version": "1.0.0",
  "license": "CC BY 4.0",
  "authors": ["Triton Mining Co."],
  "unit": "meter",
  "scale": 1.0,
  "dimensions": { "x": 1.9, "y": 0.6, "z": 0.6 },
  "triangleCount": 120000,
  "materials": ["Aluminum_PBR", "ABS_PBR", "Glass_PBR"],
  "tags": ["auv", "robotics", "triton"],
  "preview": "thumbnails/auv-luna.png"
}
```

**Required fields:**

- `name`: Display name
- `slug`: URL-safe identifier (lowercase, hyphens)
- `version`: Semantic version (e.g., "1.0.0")
- `license`: SPDX license identifier
- `authors`: Array of contributor names
- `unit`: "meter"
- `scale`: Number (1.0 for real-world)
- `dimensions`: Object with x, y, z in meters
- `triangleCount`: Integer
- `materials`: Array of material names
- `tags`: Array of keywords
- `preview`: Relative path to thumbnail

### Model Card

Include a `MODEL_CARD.md` in each model directory:

```markdown
# [Model Name]

**Version**: 1.0.0  
**License**: CC BY 4.0  
**Authors**: Triton Mining Co.

## Summary

Brief description of the model, its purpose, and intended use.

## Dimensions and Scale

- Length: 1.9 m
- Width: 0.6 m
- Height: 0.6 m
- Real-world scale (1:1)

## Materials

- **Aluminum_PBR**: Anodized aluminum hull
- **ABS_PBR**: Black ABS plastic components
- **Glass_PBR**: Acrylic viewport

## Part Breakdown

List of major components, assemblies, or mesh objects.

## Known Issues

- None currently

## Credits

Additional credits, references, or data sources.
```

## Submission Checklist

Before submitting a PR, ensure:

- [ ] Source `.blend` file in `models/<slug>/src/`
- [ ] Exported `.glb` in `models/<slug>/glb/`
- [ ] Model passes glTF validation: `pnpm run validate:gltf`
- [ ] USDZ conversion succeeds: `pnpm run convert:usdz`
- [ ] Thumbnail generated: `pnpm run thumbs` or manually created
- [ ] `metadata.json` complete and valid
- [ ] `MODEL_CARD.md` complete
- [ ] Textures in `models/<slug>/textures/` (if external)
- [ ] Git LFS tracking confirmed for binary files
- [ ] Code formatted: `pnpm run format`
- [ ] Markdown linted: `pnpm run lint:md`
- [ ] Site builds successfully: `pnpm run site:build`

## Pull Request Process

1. **Commit your changes** with clear, descriptive messages:

   ```bash
   git add models/your-model/
   git commit -m "Add YourModel v1.0.0"
   ```

2. **Push to your fork**:

   ```bash
   git push origin feature/your-model
   ```

3. **Open a Pull Request** against `main`

4. **Fill out the PR template** with:
   - Description of the model
   - Screenshots or GIFs
   - Checklist confirmation
   - Any special notes

5. **Respond to feedback** from reviewers

6. **Squash commits** if requested before merge

## Naming Conventions

- **Model slugs**: `lowercase-with-hyphens` (e.g., `auv-luna`, `sealink-buoy`)
- **File names**: Match slug (e.g., `auv-luna.blend`, `auv-luna.glb`)
- **Material names**: `PascalCase_Suffix` (e.g., `Aluminum_PBR`, `Glass_Emissive`)
- **Texture files**: `slug_mapType.png` (e.g., `auv-luna_BaseColor.png`)

## Versioning Strategy

Follow [Semantic Versioning](https://semver.org/):

- **MAJOR** (1.0.0 → 2.0.0): Breaking changes
  - Topology changes affecting rigging or animation
  - UV layout changes breaking custom textures
  - Material slot reordering
- **MINOR** (1.0.0 → 1.1.0): Additions
  - New LOD levels
  - New texture variants
  - Non-breaking geometry refinements
- **PATCH** (1.0.0 → 1.0.1): Fixes
  - Bug fixes
  - Optimization
  - Metadata corrections

## Questions?

- Open a [GitHub Discussion](https://github.com/tritonminingco/triton-3d-models/discussions)
- File an [Issue](https://github.com/tritonminingco/triton-3d-models/issues)

Thank you for contributing! 🙌
