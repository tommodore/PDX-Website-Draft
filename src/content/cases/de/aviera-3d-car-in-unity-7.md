---
title: "3D Car in Unity 7 Beta: Aviera mit unity-cli"
description: "Interaktiver 3D-Showcase unseres Referenzfahrzeugs Aviera mit Unity 7 Beta (URP 17.7) und unity-cli als Static-Host-WebGL2-Build mit Live-3D-Digitalcockpit."
client: "PARADOX CAT (Aviera Referenzfahrzeug)"
anonymized: false
industry: "Automobil"
service: "Echtzeit-3D-Grafik"
illustration: "official-aviera-unity7-studio"
draft: false
template: false
demo:
  engine: "unity"
  src: "/demos/aviera-unity7/Build/WebGL.loader.js"
  dataUrl: "/demos/aviera-unity7/Build/WebGL.data.unityweb"
  frameworkUrl: "/demos/aviera-unity7/Build/WebGL.framework.js.unityweb"
  codeUrl: "/demos/aviera-unity7/Build/WebGL.wasm.unityweb"
  meta: "32,8 MB · Unity 7 Beta (URP 17.7, 4x MSAA + SMAA High, WebGL2)"
  poster: "official-aviera-unity7-studio"
  title: "Aviera 3D Car in Unity 7 Beta interaktiver WebGL2-Showcase"
  alt: "Aviera Konzept-Sportwagen live gerendert in Unity 7 Beta URP in einem dunklen Designstudio mit planaren Bodenreflexionen"
gallery:
  - image: "official-aviera-unity7-studio"
    alt: "Aviera in Alpine Pearl gerendert in Unity 7 Beta URP im Designstudio mit planaren Echtzeit-Bodenreflexionen"
  - image: "official-aviera-unity7-doors"
    alt: "Aviera mit geöffneten Flügeltüren im Unity-7-Studio mit Blick auf Ledercockpit und beleuchtete Displays"
  - image: "official-aviera-unity7-cockpit"
    alt: "Fahrerperspektive im Aviera-Cockpit in Unity 7 Beta mit Live-GPU-Kombiinstrument, mitlenkendem Lenkraddisplay, Zwei-Zonen-Klimapanel und 3D-München-Navigation"
  - image: "official-aviera-unity7-cluster"
    alt: "Detailansicht des animierten Unity-7-Kombiinstruments mit digitalem Tacho, Leistungs- und Rekuperationsanzeige, Live-ADAS-Spuransicht und Abbiegehinweis"
  - image: "official-aviera-unity7-nav"
    alt: "Detailansicht der animierten 3D-München-Navigation aus dem eigenen HLSL-GPU-Atlas mit aktiver Routenführung über den Isarring entlang der Isar"
  - image: "official-aviera-unity7-nav-overview"
    alt: "Übersichtsmodus der Unity-7-München-Navigation mit vollständigem Rundkurs, Wegpunkten und aktueller Fahrzeugposition"
  - image: "official-aviera-unity7-drive"
    alt: "Aviera auf dem 3D-Night-City-Boulevard in Unity 7 Beta mit volumetrischen Scheinwerfern, Neon-Reflexen auf dem Klarlack und nasser Fahrbahn"
  - image: "official-aviera-unity7-braking"
    alt: "Aktive Tür-Sicherheitsbremsung im Unity-7-Drive-Modus: Das Fahrzeug bremst vor dem Öffnen der Türen automatisch bis zum Stillstand"
  - image: "official-aviera-unity7-dakar-exterior"
    alt: "Aviera im Dakar-Rally-Modus mit LED-Zusatzscheinwerfern, Wüstenatmosphäre und Canyon-Landschaft"
  - image: "official-aviera-unity7-dakar"
    alt: "Aviera-Cockpit im Dakar-Rally-Modus mit bernsteinfarbener Telemetrie, Live-Neigungsmesser für Nick- und Rollwinkel, Kompassband und Wüsten-Höhenlinienkarte"
  - image: "official-aviera-unity7-sunset"
    alt: "Aviera in Aventurin Red auf einer alpinen Passstraße bei Sonnenuntergang mit ausgefahrenem Heckspoiler und OLED-Rücklichtband"
challenge: "Unity 7 Beta (7000.0.0b2) und den neuen Automatisierungs-Stack aus unity-cli und com.unity.pipeline an einem anspruchsvollen Automotive-Showcase validieren: vollständige Class-A-Fahrzeuggeometrie, eigene Klarlack- und Nassfahrbahn-Shader, planare Echtzeit-Reflexionen, vier interaktive Umgebungen, ein animiertes 3D-Digitalcockpit sowie ein Static-Host-kompatibler WebGL2-Build."
approach: "Wir haben das gesamte Projekt durchgängig über unity-cli (1.4.0) und com.unity.pipeline (1.1.0) gesteuert - von der Installation von Unity 7 Beta inklusive WebGL-Modul über das URP-17.7-Setup, den FBX-Export des un-dezimierten Aviera mit Raytracing-Vertex-AO aus der Blender-CLI, sieben WebGL2-gehärtete HLSL-Shader (SM 3.5) inklusive prozeduralem 2048x1024-GPU-HMI-Atlas und automatisierten Play-Mode-Screenshot-Checks bis zum Brotli-komprimierten WebGL2-Build mit JS-Dekompressions-Fallback, bei dem jede Datei unter 25 MB bleibt."
result: "Ein seriennaher Automotive-Demonstrator in Unity 7 Beta mit 128-268 FPS bei 1080p nativ auf Apple Silicon Metal sowie flüssigem WebGL2 direkt auf dieser Seite (32,8 MB gesamt, 4x MSAA + SMAA High + Specular AA, ohne spezielle Server-Header, 0 Konsolenfehler). Enthalten sind vier interaktive Szenen (Designstudio, Alpine Sunset, Night City Drive, Dakar Rally), automatische Notbremsung beim Öffnen der Türen während der Fahrt, klickbare 3D-Cockpit-Displays und eine reproduzierbare CLI-Pipeline."
stats:
  - value: "Unity 7"
    label: "7000.0.0b2 + URP 17.7 + unity-cli"
  - value: "32,8 MB"
    label: "Static-Host-WebGL2 (alle Dateien < 25 MB)"
  - value: "128-268"
    label: "Native 1080p-FPS auf Apple Silicon"
  - value: "7"
    label: "Eigene SM-3.5-HLSL-Shader + 2K-HMI-Atlas"
stack:
  - "Unity 7 Beta (7000.0.0b2)"
  - "URP 17.7.0"
  - "unity-cli 1.4.0"
  - "com.unity.pipeline 1.1.0"
  - "Custom HLSL (SM 3.5 / WebGL2)"
  - "WebGL2 + Brotli-Fallback"
  - "Blender CLI"
date: 2026-12-18
---

**KI- und CLI-natives Unity-7-Engineering.** Klassische Unity-Projekte hängen oft an manuellen Klicks im Inspector, die sich kaum automatisieren oder reproduzieren lassen. Mit **Unity 7 Beta (`7000.0.0b2`)**, **`unity-cli`** und **`com.unity.pipeline`** haben wir den gesamten Aviera-Showcase direkt über die Kommandozeile aufgebaut und verifiziert: Editor-Steuerung, Live-C#-Reloads, Szenenaufbau, automatisierte Play-Mode-Referenzcaptures und WebGL2-Builds.

**Static-Host-WebGL2 ohne Server-Konfiguration.** Viele Unity-WebGL-Builds scheitern auf statischen Hosts wie GitHub Pages, S3 oder CDN-Buckets, weil komprimierte `.br`- oder `.gz`-Dateien spezielle `Content-Encoding`-Header erfordern. Durch Härtung aller sieben eigenen Shader auf Shader Model 3.5 (OpenGL ES 3.0 / WebGL2), exakte Metal-/OpenGL-Ausrichtung der RenderTargets sowie den aktivierten Brotli-JS-Dekompressions-Fallback bei Dateigrößen unter 25 MB läuft dieser Build ohne jede Server-Anpassung.

**Dasselbe Fahrzeug, zwei Engines.** Vergleichen Sie diese Unity-7-Beta-Umsetzung direkt mit unserer ultrakompakten 6,4-MB-Rive-Variante auf exakt derselben Fahrzeugbasis: [3D Car in Rive: Aviera Echtzeit-Showcase](/de/projekte/referenzen/aviera-3d-car-in-rive/).

Passende Leistungen: [PARADOX CAT & Unity](/de/projekte/technologie-und-partner/unity/), [Echtzeit-3D-Grafik](/de/loesungen/leistungen/echtzeit-3d-grafik/) und [3D-Konfiguratoren](/de/loesungen/leistungen/echtzeit-3d-grafik/konfiguratoren/).
