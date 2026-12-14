---
title: "3D Car in Rive: Aviera Echtzeit-Showcase"
description: "Interaktiver 3D-Fahrzeug-Showcase unseres Referenzfahrzeugs Aviera aus Blender in einer einzelnen 9,7-MB-Rive-Datei mit eigenen WGSL-PBR-Shadern und drei Live-Szenen."
client: "PARADOX CAT (Aviera Referenzfahrzeug)"
anonymized: false
industry: "Automobil"
service: "Echtzeit-3D-Grafik"
illustration: "official-aviera-rive-studio"
draft: false
template: false
demo:
  src: "/demos/aviera-rive-showcase.riv"
  poster: "official-aviera-rive-studio"
  title: "Aviera 3D Car in Rive interaktiver Showcase"
  alt: "Aviera Konzept-Sportwagen in Echtzeit gerendert in einem dunklen Designstudio mit planarer Bodenreflexion"
gallery:
  - image: "official-aviera-rive-studio"
    alt: "Aviera in Alpine Pearl im Designstudio mit planarer Bodenreflexion und Kontaktschatten"
  - image: "official-aviera-rive-doors"
    alt: "Aviera in Portimao Blue von oben mit geöffneten Flügeltüren, Ledercockpit und digitalen Instrumenten"
  - image: "official-aviera-rive-drive"
    alt: "Aviera bei 53 km/h auf einem 3D-Night-City-Boulevard mit volumetrischen Scheinwerfern und nasser Fahrbahn"
  - image: "official-aviera-rive-sunset"
    alt: "Aviera in Aventurin Red auf einer alpinen Passstraße bei Sonnenuntergang mit ausgefahrenem Heckspoiler und OLED-Rücklicht"
challenge: "Zeigen, wie weit eine schlanke Runtime wie Rive in der fotorealistischen 3D-Automobilvisualisierung geht: vollständige Class-A-Fahrzeuggeometrie, bewegliche Türen, Räder und aktive Aerodynamik, drei detaillierte Umgebungen und ein natives Vektor-HUD in einem einzigen webfähigen Paket."
approach: "Wir haben unser Referenzfahrzeug Aviera direkt über die Blender-CLI exportiert und dabei un-dezimierte Class-A-Normalen, 48-Ray-Ambient-Occlusion pro Vertex und eine gebackene Raytraced-Bodenschatten-Map kompakt binär gepackt. In Rive steuert AnimaScript (Wasm) eigene WGSL-PBR-Klarlack-Shader mit planaren Bodenreflexionen, volumetrischem Licht durch abgedunkelte Linsen, einem 3D-Night-City-Boulevard, einer mehrschichtigen Alpen-Passstraße sowie 2x-Supersampling mit 4x MSAA und FXAA."
result: "Eine eigenständige, signierte 9,7-MB-Rive-Datei mit HDR-Beleuchtung, dynamischen Schatten und Bloom. In unserem nativen Rive-Benchmark benötigte die Studioszene im Schnitt weniger als 5 ms pro Frame. Dieselbe Datei läuft direkt im Browser über WebGL2/GPU-Canvas. Der Aviera dient als unser engine-übergreifendes Referenzfahrzeug: Dieser Case zeigt die Umsetzung in Rive, weitere Technologien folgen auf derselben Fahrzeugbasis."
stats:
  - value: "9,7 MB"
    label: "Einzelne signierte .riv-Datei"
  - value: "4,4 ms"
    label: "Mittlere native Renderzeit im Studio (2560x1440, 4x MSAA)"
  - value: "3"
    label: "Interaktive 3D-Szenen"
  - value: "100 %"
    label: "Class-A-CAD-Normalen erhalten"
stack:
  - "Rive CLI"
  - "AnimaScript (Wasm)"
  - "WGSL (WebGPU / WebGL2)"
  - "Blender CLI"
  - "Python"
  - "PBR Clearcoat + FXAA"
date: 2026-12-14
---

**Aviera im Technologievergleich.** Unser Referenzfahrzeug Aviera nutzen wir, um Echtzeit-3D-Stacks auf exakt derselben Fahrzeugbasis vergleichbar zu machen. Dieser Case zeigt **Rive** als einheitliche Runtime aus eigenem 3D-GPU-Rendering und scharfem Vektor-HUD; weitere Aviera-Umsetzungen mit anderen Technologien folgen unter [Demos](/de/projekte/demos/).

Passende Leistungen: [Echtzeit-3D-Grafik](/de/loesungen/leistungen/echtzeit-3d-grafik/), [3D-Konfiguratoren](/de/loesungen/leistungen/echtzeit-3d-grafik/konfiguratoren/) und [Technologie & Partner](/de/projekte/technologie-und-partner/).
