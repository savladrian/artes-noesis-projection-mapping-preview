# The Holokrom · Projection Mapping

**Public taxonomy preview · In development**

Projection-oriented visual studies and spatial optical composition. This page presents the planned creative workflow and taxonomy. Taxonomy and workflow design are being validated; the generative application is not publicly released. No model checkpoints, weights or inference access are distributed here.

## Taxonomy map

```mermaid
flowchart TD
  P["The Holokrom · Projection Mapping"]
  P --> F0["Projection Surface Study"]
  P --> F1["Geometric Projection Content"]
  P --> F2["Optical Illusion Engine"]
  P --> F3["Mapping Simulation"]
  P --> F4["Mapping Calibration Assets"]
  F0 --> V1["Flat Plane"]
  F0 --> V2["Architectural Facade"]
```

The branches show creative families. The two leaves illustrate variants of the first family, not the complete catalog.

## How the planned workflow is organized

```mermaid
flowchart LR
  A[Project] --> B[Family & variant]
  B --> C[View & style]
  R[Optional reference image] --> D[Reference roles]
  C --> E[Prompt composition]
  D --> E
  E --> F[Text-to-image or image-to-image plan]
```

- **Text-to-image:** describe the creative intent and choose a family, variant, view and style.
- **Image-to-image:** add an explicitly scoped reference and specify what to preserve or adapt.
- **Project priorities:** Receiver geometry, light boundaries, perspective and registration.
- **Prompt plan:** combine the selected intent with preservation and exclusion constraints; compatibility depends on the eventual executor.

## Status

This is a documentation-only preview. The taxonomy is subject to revision during validation. No downloadable checkpoints, model weights, generation service or released application are included. A public release may follow after qualification.
