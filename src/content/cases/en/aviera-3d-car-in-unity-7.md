---
title: "3D Car in Unity 7 Beta: Aviera via unity-cli"
description: "Interactive 3D showcase of our Aviera reference car built with Unity 7 Beta (URP 17.7) and unity-cli, deployed as a static-host WebGL2 build with live 3D cockpit HMI."
client: "PARADOX CAT (Aviera Reference Vehicle)"
anonymized: false
industry: "Automotive"
service: "Real-time 3D graphics"
illustration: "official-aviera-unity7-studio"
draft: false
template: false
demo:
  engine: "unity"
  src: "/demos/aviera-unity7/Build/WebGL.loader.js"
  dataUrl: "/demos/aviera-unity7/Build/WebGL.data.unityweb"
  frameworkUrl: "/demos/aviera-unity7/Build/WebGL.framework.js.unityweb"
  codeUrl: "/demos/aviera-unity7/Build/WebGL.wasm.unityweb"
  meta: "32.8 MB · Unity 7 Beta (URP 17.7, 4x MSAA + SMAA High, WebGL2)"
  poster: "official-aviera-unity7-studio"
  title: "Aviera 3D Car in Unity 7 Beta interactive WebGL2 showcase"
  alt: "Aviera concept sports car rendered live in Unity 7 Beta URP inside a dark architectural design studio with planar floor reflections"
gallery:
  - image: "official-aviera-unity7-studio"
    alt: "Aviera in Alpine Pearl rendered in Unity 7 Beta URP inside the architectural Design Studio with real-time planar floor reflections"
  - image: "official-aviera-unity7-doors"
    alt: "Aviera with both butterfly doors open in the Unity 7 studio, exposing the tan leather cabin and illuminated cockpit screens"
  - image: "official-aviera-unity7-cockpit"
    alt: "Driver cockpit view in Unity 7 Beta showing the live GPU instrument cluster, rotating steering-wheel HUD, dual-zone climate panel and 3D Munich navigation"
  - image: "official-aviera-unity7-cluster"
    alt: "Close-up of the Unity 7 animated Aviera instrument cluster with digital speedometer, power and regeneration gauge, live ADAS lane view and turn-by-turn banner"
  - image: "official-aviera-unity7-nav"
    alt: "Close-up of the animated 3D Munich navigation screen rendered by our custom HLSL GPU atlas with active route guidance along Isarring and the Isar river"
  - image: "official-aviera-unity7-nav-overview"
    alt: "Overview mode on the Unity 7 Munich navigation display showing the full closed-loop route, waypoints and live ego vehicle marker"
  - image: "official-aviera-unity7-drive"
    alt: "Aviera cruising through the 3D Night City boulevard in Unity 7 Beta with volumetric headlights, neon clearcoat sweeps and wet asphalt reflections"
  - image: "official-aviera-unity7-braking"
    alt: "Active door-open safety interlock in Unity 7 Drive mode, automatically braking the Aviera to a full stop with illuminated brake bars before opening the doors"
  - image: "official-aviera-unity7-dakar-exterior"
    alt: "Aviera in Dakar Rally desert mode with auxiliary LED pods, warm desert atmosphere and red rock canyon terrain"
  - image: "official-aviera-unity7-dakar"
    alt: "Aviera cockpit in Dakar Rally mode with amber telemetry, live pitch and roll inclinometer, compass tape and desert contour navigation"
  - image: "official-aviera-unity7-sunset"
    alt: "Aviera in Aventurin Red on an Alpine sunset mountain pass with active rear aero deployed and glowing OLED taillight bar"
challenge: "Validate Unity 7 Beta (7000.0.0b2) and the new unity-cli / com.unity.pipeline automation stack on a demanding automotive showcase: full Class-A vehicle geometry, custom clearcoat and wet-road shaders, real-time planar reflections, four interactive environments, an animated 3D digital cockpit and a zero-config static-host WebGL2 web build."
approach: "We drove the entire project end to end via unity-cli (1.4.0) and com.unity.pipeline (1.1.0) - from installing Unity 7 Beta and WebGL build support to scaffolding URP 17.7, importing the zero-decimation Aviera FBX with raytraced vertex AO from Blender CLI, authoring seven WebGL2-hardened HLSL shaders (SM 3.5) including a procedural 2048x1024 GPU HMI atlas, scripting automated Play Mode capture loops for visual QA and building a Brotli-compressed WebGL2 player with JS decompression fallback so every chunk stays under 25 MB and runs on plain static hosts without custom server headers."
result: "A production-grade Unity 7 Beta automotive demonstrator delivering 128-268 FPS at 1080p on native Apple Silicon Metal and smooth real-time WebGL2 directly inside this page (32.8 MB total, 4x MSAA + SMAA High + specular AA, zero custom server headers, zero console errors). Features include four interactive scenes (Studio, Alpine Sunset, Night City Drive, Dakar Rally), active emergency braking on door-open during driving, clickable 3D cockpit displays and a fully reproducible CLI automation pipeline."
stats:
  - value: "Unity 7"
    label: "7000.0.0b2 + URP 17.7 + unity-cli"
  - value: "32.8 MB"
    label: "Static-host WebGL2 (all files < 25 MB)"
  - value: "128-268"
    label: "Native 1080p FPS on Apple Silicon"
  - value: "7"
    label: "Custom SM 3.5 HLSL shaders + 2K HMI atlas"
stack:
  - "Unity 7 Beta (7000.0.0b2)"
  - "URP 17.7.0"
  - "unity-cli 1.4.0"
  - "com.unity.pipeline 1.1.0"
  - "Custom HLSL (SM 3.5 / WebGL2)"
  - "WebGL2 + Brotli Fallback"
  - "Blender CLI"
date: 2026-12-18
---

**AI- and CLI-native Unity 7 engineering.** Traditional Unity projects rely on manual Inspector clicks that are hard to automate or reproduce. With **Unity 7 Beta (`7000.0.0b2`)**, **`unity-cli`** and **`com.unity.pipeline`**, we scripted and verified the entire Aviera showcase directly from the command line: editor lifecycle control, live C# domain reloads, scene assembly, multi-camera Play Mode regression captures and automated WebGL2 builds.

**Static-host WebGL2 without server tuning.** Many Unity WebGL builds fail on static hosts such as GitHub Pages, S3 or CDN buckets because compressed `.br` or `.gz` assets require custom `Content-Encoding` headers. By hardening all seven custom shaders to Shader Model 3.5 (OpenGL ES 3.0 / WebGL2), matching Metal and OpenGL RenderTexture orientation and enabling Unity's Brotli JS decompression fallback with every output file under 25 MB, this build runs out of the box on any static host.

**Same vehicle, two engines.** Compare this Unity 7 Beta implementation directly with our ultra-compact 6.4 MB Rive build of the exact same vehicle: [3D Car in Rive: Aviera real-time showcase](/work/case-studies/aviera-3d-car-in-rive/).

Explore related capabilities: [PARADOX CAT & Unity](/work/technology-and-partners/unity/), [real-time 3D graphics](/solutions/services/real-time-3d-graphics/) and [3D configurators](/solutions/services/real-time-3d-graphics/configurators/).
