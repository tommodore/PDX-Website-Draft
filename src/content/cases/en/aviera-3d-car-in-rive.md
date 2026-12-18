---
title: "3D Car in Rive: Aviera real-time showcase"
description: "Interactive 3D showcase of our Aviera reference car in a single 6.4 MB Rive file with custom WGSL PBR shaders, four live environments and an interactive 3D digital cockpit."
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
  - image: "official-aviera-rive-cockpit"
    alt: "Driver cockpit view inside the Aviera showing the live animated instrument cluster, steering-wheel display, dual-zone climate panel and 2.5D Munich navigation screen"
  - image: "official-aviera-rive-cluster"
    alt: "Close-up of the animated Aviera instrument cluster with digital speedometer, power and regeneration dial, live ADAS lane visualization and turn-by-turn banner"
  - image: "official-aviera-rive-nav"
    alt: "Close-up of the 2.5D animated Munich navigation screen with active route guidance, Isar river, city blocks, highway interchange, turn-by-turn card and compass"
  - image: "official-aviera-rive-nav-overview"
    alt: "Overview mode on the animated Munich navigation display showing the complete closed-loop route, waypoints 1 to 6, Isar river and live ego position"
  - image: "official-aviera-rive-dakar"
    alt: "Aviera cockpit in Dakar Rally mode with amber telemetry, live pitch and roll inclinometer, compass tape and desert contour route navigation"
  - image: "official-aviera-rive-doors"
    alt: "Aviera in Portimao Blue seen from above, with both doors open and the leather cockpit and digital instruments visible"
  - image: "official-aviera-rive-drive"
    alt: "Aviera cruising through a 3D Night City boulevard at 53 km/h with volumetric headlights and wet asphalt reflections"
  - image: "official-aviera-rive-sunset"
    alt: "Aviera in Aventurin Red on an Alpine sunset mountain pass with active rear aero deployed and OLED taillights"
challenge: "Show how far a lightweight vector-and-runtime tool like Rive can go when pushed into photorealistic 3D automotive visualization and live in-car HMI: full Class-A vehicle geometry, articulated doors, rotating steering wheel, active aero, four rich environments, an interactive animated 3D cockpit (instrument cluster and multi-mode navigation) and a native vector HUD inside a single compact web-deliverable package."
approach: "We exported our Aviera reference vehicle directly from Blender via CLI, packing un-decimated Class-A octahedral normals, 16-bit quantized geometry, 48-ray per-vertex ambient occlusion and compact HDR IBL into a lean binary payload. In Rive, AnimaScript (Wasm) drives custom WGSL PBR clearcoat shaders with real-time planar floor reflections, smoked-lens volumetric lighting, moving night-city streetlamp sweeps, four interactive environments (Design Studio, Alpine Sunset, 3D Night City Drive and Dakar Rally) and an anisotropically filtered 2048x1024 GPU cockpit HMI atlas rendering the live instrument cluster, ADAS view, Dakar inclinometer, rotating steering-wheel display, OLED glass Fresnel + light-spill and clickable 3D/2D/Overview navigation directly onto the cabin screens."
result: "A self-contained 6.4 MB signed .riv showcase with HDR lighting, dynamic shadows, bloom, active emergency braking on door-open during driving and direct 3D cockpit clicks (START button, cluster focus and multi-mode navigation). Both exterior and live cockpit views sustain 60 FPS across native Rive, Chrome WebGPU and WebGL2. Aviera serves as our cross-engine reference vehicle: this case demonstrates the Rive implementation, alongside upcoming builds in additional real-time 3D technologies."
stats:
  - value: "6.4 MB"
    label: "Single signed .riv file"
  - value: "60 FPS"
    label: "Live exterior & 3D cockpit HMI"
  - value: "4"
    label: "Live 3D environments + cockpit view"
  - value: "100%"
    label: "Class-A CAD normals preserved"
stack:
  - "Rive CLI"
  - "AnimaScript (Wasm)"
  - "WGSL (WebGPU / WebGL2)"
  - "Blender CLI"
  - "Python"
  - "PBR Clearcoat + 2048x1024 HMI Atlas"
date: 2026-12-18
---

**Aviera across engines.** We use our Aviera reference vehicle to benchmark and demonstrate real-time 3D stacks side by side on the exact same automotive asset. This case focuses on **Rive** as a unified runtime combining custom 3D GPU rendering with a razor-sharp native vector HUD; compare it directly with our [Unity 7 Beta (`unity-cli`) WebGL2 case study](/work/case-studies/aviera-3d-car-in-unity-7/) or browse all [Demos](/work/demos/).

Explore related capabilities: [real-time 3D graphics](/solutions/services/real-time-3d-graphics/), [3D configurators](/solutions/services/real-time-3d-graphics/configurators/) and [technology & partners](/work/technology-and-partners/).
