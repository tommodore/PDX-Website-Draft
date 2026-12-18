---
title: "3D Car in Rive: Aviera Echtzeit-Showcase"
description: "Interaktiver 3D-Fahrzeug-Showcase unseres Referenzfahrzeugs Aviera aus Blender in einer einzelnen 10,0-MB-Rive-Datei mit eigenen WGSL-PBR-Shadern, vier Live-Szenen und animiertem 3D-Digitalcockpit."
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
  - image: "official-aviera-rive-cockpit"
    alt: "Fahrerperspektive im Aviera-Cockpit mit animiertem Kombiinstrument, Lenkraddisplay, Zwei-Zonen-Klimapanel und 2,5D-Navigation durch München"
  - image: "official-aviera-rive-cluster"
    alt: "Detailansicht des animierten Aviera-Kombiinstruments mit digitalem Tacho, Leistungs- und Rekuperationsanzeige, Live-ADAS-Spuransicht und Abbiegehinweis"
  - image: "official-aviera-rive-nav"
    alt: "Detailansicht der animierten 2,5D-Navigation durch München mit aktiver Routenführung, Isar, Stadtblöcken, Autobahnkreuz, Abbiegekarte und Kompass"
  - image: "official-aviera-rive-dakar"
    alt: "Aviera-Cockpit im Dakar-Rally-Modus mit bernsteinfarbener Telemetrie, Live-Neigungsmesser für Nick- und Rollwinkel, Kompassband und Wüsten-Höhenlinienkarte"
  - image: "official-aviera-rive-doors"
    alt: "Aviera in Portimao Blue von oben mit geöffneten Flügeltüren, Ledercockpit und digitalen Instrumenten"
  - image: "official-aviera-rive-drive"
    alt: "Aviera bei 53 km/h auf einem 3D-Night-City-Boulevard mit volumetrischen Scheinwerfern und nasser Fahrbahn"
  - image: "official-aviera-rive-sunset"
    alt: "Aviera in Aventurin Red auf einer alpinen Passstraße bei Sonnenuntergang mit ausgefahrenem Heckspoiler und OLED-Rücklicht"
challenge: "Zeigen, wie weit eine schlanke Runtime wie Rive in der fotorealistischen 3D-Automobilvisualisierung und im Live-HMI geht: vollständige Class-A-Fahrzeuggeometrie, bewegliche Türen, Räder und aktive Aerodynamik, vier detaillierte Umgebungen, ein animiertes 3D-Cockpit (Kombiinstrument und 2,5D-Navigation) sowie ein natives Vektor-HUD in einem einzigen webfähigen Paket."
approach: "Wir haben unser Referenzfahrzeug Aviera direkt über die Blender-CLI exportiert und dabei un-dezimierte Class-A-Normalen, 48-Ray-Ambient-Occlusion pro Vertex und eine gebackene Raytraced-Bodenschatten-Map kompakt binär gepackt. In Rive steuert AnimaScript (Wasm) eigene WGSL-PBR-Klarlack-Shader mit planaren Bodenreflexionen, volumetrischem Licht durch abgedunkelte Linsen, vier interaktiven Szenen (Designstudio, Alpine Sunset, 3D-Night-City und Dakar Rally) sowie einem eigenen 2048x1024-GPU-Cockpit-Atlas für Kombiinstrument, ADAS-Spuransicht, Dakar-Neigungsmesser, Lenkrad-Schaltblitz, Klimaanzeigen und eine laufende 2,5D-Navigation direkt auf den 3D-Innenraumdisplays."
result: "Eine eigenständige, signierte 10,0-MB-Rive-Datei mit HDR-Beleuchtung, dynamischen Schatten, Bloom und dedizierten Innenraum-Kameras (Cockpit, Kombiinstrument-Detail und Navigations-Detail). Sowohl Außenansicht als auch animiertes 3D-Cockpit laufen in unseren nativen Rive-Benchmarks konstant mit 60 FPS; dieselbe Datei läuft direkt im Browser über WebGL2/GPU-Canvas. Der Aviera dient als unser engine-übergreifendes Referenzfahrzeug: Dieser Case zeigt die Umsetzung in Rive, weitere Technologien folgen auf derselben Fahrzeugbasis."
stats:
  - value: "10,0 MB"
    label: "Einzelne signierte .riv-Datei"
  - value: "60 FPS"
    label: "Außenansicht & Live-3D-Cockpit-HMI"
  - value: "4"
    label: "Interaktive 3D-Szenen + Cockpit-Ansicht"
  - value: "100 %"
    label: "Class-A-CAD-Normalen erhalten"
stack:
  - "Rive CLI"
  - "AnimaScript (Wasm)"
  - "WGSL (WebGPU / WebGL2)"
  - "Blender CLI"
  - "Python"
  - "PBR Clearcoat + 2048x1024 HMI-Atlas"
date: 2026-12-18
---

**Aviera im Technologievergleich.** Unser Referenzfahrzeug Aviera nutzen wir, um Echtzeit-3D-Stacks auf exakt derselben Fahrzeugbasis vergleichbar zu machen. Dieser Case zeigt **Rive** als einheitliche Runtime aus eigenem 3D-GPU-Rendering und scharfem Vektor-HUD; weitere Aviera-Umsetzungen mit anderen Technologien folgen unter [Demos](/de/projekte/demos/).

Passende Leistungen: [Echtzeit-3D-Grafik](/de/loesungen/leistungen/echtzeit-3d-grafik/), [3D-Konfiguratoren](/de/loesungen/leistungen/echtzeit-3d-grafik/konfiguratoren/) und [Technologie & Partner](/de/projekte/technologie-und-partner/).
