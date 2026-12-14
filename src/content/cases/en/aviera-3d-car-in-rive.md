---
title: "3D Car in Rive: Aviera real-time showcase"
description: "Interactive 3D vehicle showcase of our Aviera reference car built from Blender into a single 9.7 MB Rive file with custom WGSL PBR shaders and three live environments."
client: "PARADOX CAT (Aviera Reference Vehicle)"
anonymized: false
industry: "Automotive"
service: "Real-time 3D graphics"
illustration: "official-aviera-rive-studio"
draft: false
template: false
demo:
  src: "/demos/aviera-rive-showcase.riv"
  poster: "official-aviera-rive-studio"
  title: "Aviera 3D Car in Rive interactive showcase"
  alt: "Aviera concept sports car rendered live in a dark architectural design studio with planar floor reflections"
gallery:
  - image: "official-aviera-rive-studio"
    alt: "Aviera in Alpine Pearl inside the architectural Design Studio with planar floor reflections"
  - image: "official-aviera-rive-doors"
    alt: "Aviera in Portimao Blue seen from above, with both doors open and the leather cockpit and digital instruments visible"
  - image: "official-aviera-rive-drive"
    alt: "Aviera cruising through a 3D Night City boulevard at 53 km/h with volumetric headlights and wet asphalt reflections"
  - image: "official-aviera-rive-sunset"
    alt: "Aviera in Aventurin Red on an Alpine sunset mountain pass with active rear aero deployed and OLED taillights"
challenge: "Show how far a lightweight vector-and-runtime tool like Rive can go when pushed into photorealistic 3D automotive visualization: full Class-A vehicle geometry, articulated doors, wheels and active aero, three rich environments and a native vector HUD inside a single web-deliverable package."
approach: "We exported our Aviera reference vehicle directly from Blender via CLI, preserving un-decimated Class-A custom normals, 48-ray per-vertex ambient occlusion and a baked raytraced floor contact-shadow map in a compact binary mesh. In Rive, AnimaScript (Wasm) drives custom WGSL PBR clearcoat shaders with real-time planar floor reflections, smoked-lens volumetric lighting, a scrolling 3D Night City boulevard, a multi-ridge Alpine Sunset pass and 2x supersampled 4x MSAA + FXAA edge filtering."
result: "A self-contained 9.7 MB signed .riv showcase with HDR lighting, dynamic shadows and bloom. The studio scene averaged under 5 ms per frame in our native Rive benchmark. The same file runs in the browser via WebGL2/GPU Canvas. Aviera serves as our cross-engine reference vehicle: this case demonstrates the Rive implementation, alongside upcoming builds in additional real-time 3D technologies."
stats:
  - value: "9.7 MB"
    label: "Single signed .riv file"
  - value: "4.4 ms"
    label: "Mean native studio render time (2560x1440, 4x MSAA)"
  - value: "3"
    label: "Live 3D environments"
  - value: "100%"
    label: "Class-A CAD normals preserved"
stack:
  - "Rive CLI"
  - "AnimaScript (Wasm)"
  - "WGSL (WebGPU / WebGL2)"
  - "Blender CLI"
  - "Python"
  - "PBR Clearcoat + FXAA"
date: 2026-12-14
---

**Aviera across engines.** We use our Aviera reference vehicle to benchmark and demonstrate real-time 3D stacks side by side on the exact same automotive asset. This case focuses on **Rive** as a unified runtime combining custom 3D GPU rendering with a razor-sharp native vector HUD; additional Aviera implementations across other engines follow under [Demos](/work/demos/).

Explore related capabilities: [real-time 3D graphics](/solutions/services/real-time-3d-graphics/), [3D configurators](/solutions/services/real-time-3d-graphics/configurators/) and [technology & partners](/work/technology-and-partners/).
