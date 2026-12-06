<div align="center">
  <img width="501" height="177" alt="wayout-logo" src="https://github.com/user-attachments/assets/bcbcbe0f-1cc1-44c1-b345-3fb16a124f2f">
</div>

<div align="center">

<img alt="WayOut — Guiding you through the chaos" width="100%">

<br>

![JavaScript](https://img.shields.io/badge/JavaScript-ES2020-424242?style=flat-square&logo=javascript&logoColor=d0d7dd)
![Three.js](https://img.shields.io/badge/Three.js-r128-424242?style=flat-square&logo=threedotjs&logoColor=d0d7dd)
![Capacitor](https://img.shields.io/badge/Capacitor-7-424242?style=flat-square&logo=capacitor&logoColor=d0d7dd)
![PWA](https://img.shields.io/badge/PWA-offline--ready-424242?style=flat-square&logo=pwa&logoColor=d0d7dd)
![Backend](https://img.shields.io/badge/Backend-none-af9d8f?style=flat-square)

**An emergency-first 3D indoor navigator for large buildings.**
Everyday wayfinding by day. Clear, choosable exit routes when it matters.

[Features](#features) · [Emergency mode](#emergency-mode) · [How it works](#how-it-works) · [Tech stack](#tech-stack) · [Getting started](#getting-started) · [Future scope](#future-scope)

</div>

---

## Overview

**WayOut** turns a building's floor plans into an interactive 3D map that guides people to shops, facilities and exits. It is useful every day, so people already know how to use it when an emergency happens.

The same engine powers two modes:

| Mode | Purpose |
|---|---|
| **Navigate** | Search any shop, pick a starting point by tapping, typing or speaking, and get a step-by-step route across floors. |
| **Emergency** | Show **every possible route to the exits** at once, so people can choose for themselves and spread out instead of crowding a single path. |

The included demo uses **DLF Mall of India** as the sample venue: 5 floors, 162 shops, 2 exits and 11 vertical connectors.

<div align="center">
<img src="docs/screenshot-navigate.png" alt="WayOut navigation view on desktop" width="92%">
</div>

## Features

### Navigation
- **3D building model** with all floors stacked. Drag to rotate, scroll or pinch to zoom, reset the view in one tap.
- **Search across every floor** with live suggestions, plus a place card with *Directions* and *I'm here* actions.
- **Tap any shop** on the model to set it as the start or destination.
- **Shop-to-shop routing** across floors using stairs, escalators and lifts, with distance and walking-time estimates.
- **Step-by-step directions** and an animated route you can replay.
- **Route options:** cut through shops via their doors, step-free (lifts only), or avoid lifts.
- **Alternate routes** on request ("show me another route").
- **Out-of-service handling:** mark a lift, escalator or staircase as unavailable and the route is recalculated instantly. Restore it with one tap.
- **Nearest exit** shortcut from anywhere in the building.

### Voice control
Speak or type natural commands, for example:

> "I'm on the Lower Ground Floor, give me a route to Starbucks on the Third Floor."
> "I'm outside Starbucks on the Third Floor, route to the exit."
> "Show me another route."
> "Lift A is not working."

Shop names are matched with a tolerant (fuzzy) matcher, so small speech-recognition errors still resolve correctly. If a name is ambiguous, the app offers tappable choices.

### Mobile and offline
- Responsive layout with a **bottom sheet**, floor selector, floating microphone button and safe-area support.
- **Installable PWA** that works offline after the first load. All libraries and fonts are bundled locally.
- **Android app** through Capacitor, with native speech recognition.

### Accessibility
- Labelled controls, visible keyboard focus and screen-reader friendly status messages.
- Respects the system "reduce motion" setting.

## Emergency mode

Switch on **Emergency mode** from the sidebar or the red button on the map. The map gets a red frame so the state is always clear.

<div align="center">
<img src="docs/screenshot-emergency.png" alt="Emergency mode showing multiple routes to the exits" width="92%">
</div>

- **All routes, not one.** Every distinct route from your location to each open exit is drawn on the map and labelled A, B, C and so on. Routes are listed by distance and are **not ranked or recommended**, so the person decides.
- **Built for crowd management.** Choosing different routes and different exits spreads people across the building.
- **Safety rules built in.** Lifts are never used, and routes never cut through shops, only corridors.
- **Tap a route to focus it.** The selected route is highlighted, the others fade, and its steps appear in the panel.
- **Show more or fewer.** The three most direct routes per exit are shown by default, and **Show all** reveals every alternative.
- **Live changes.** Mark an exit as **Blocked**, or mark a staircase or escalator as unusable, and all routes are recomputed immediately.

## Mobile experience

<div align="center">
<img src="docs/screenshot-mobile.png" alt="WayOut on a phone: navigation and emergency mode" width="78%">
</div>

## How it works

```mermaid
flowchart LR
    A["Tap · Search · Voice"] --> B["Command parser"]
    B --> C["Multi-floor graph builder"]
    C --> D["Dijkstra<br/>(binary min-heap)"]
    D --> E["Route + step list"]
    E --> F["3D rendering<br/>(Three.js)"]
```

**Map model.** Each floor is a 50 × 80 walkable grid generated from the floor plan. Shops, corridors, doors and walls are encoded per cell. Stairs, escalators and lifts are linked between floors as vertical edges.

**Routing.** A multi-floor graph is built on demand and searched with **Dijkstra's algorithm** using a custom binary min-heap. Movement is 8-directional. Vertical connectors carry different costs, so stairs and escalators are preferred over lifts, and out-of-service connectors are removed from the graph.

**Alternatives.** To find a genuinely different route, cells and connectors of the previous route are penalised and the search runs again. Routes are accepted only when they differ in the connectors used or overlap the earlier route by less than 60%.

**Emergency mode.** For each open exit the engine collects alternative routes with lifts and shop shortcuts disabled, removes near-duplicates, then draws all of them with nested tubes in distinct colours.

**Voice and text commands.** A rule-based parser normalises the text, detects floor names and "inside / outside" with regular expressions, matches shop names with longest-match plus Levenshtein fuzzy matching, and executes the request. No cloud AI service is involved in understanding commands.

## Tech stack

| Layer | Technology |
|---|---|
| Interface | HTML5, CSS3 (custom properties, responsive layout), vanilla JavaScript. No framework and no build step. |
| 3D rendering | Three.js r128 (WebGL): `InstancedMesh`, `TubeGeometry`, `CatmullRomCurve3`, `Raycaster`, canvas-texture sprites |
| Routing | Dijkstra with binary min-heap on a per-floor grid graph |
| Language understanding | Rule-based parser: regular expressions, longest-match, Levenshtein distance |
| Voice input | Web Speech API in browsers, `@capacitor-community/speech-recognition` on Android |
| Offline and install | Web App Manifest and Service Worker (cache-first) |
| Mobile app | Capacitor 7 (Android WebView). iOS is possible with Xcode. |
| Icons and type | Inline SVG icon sprite, self-hosted Bricolage Grotesque and Instrument Sans (WOFF2) |
| Backend | None. The app runs entirely on the device. |
| Hosting | Any static host (Netlify, Vercel, GitHub Pages) |

## Demo venue data

| Item | Count |
|---|---|
| Floors | 5 (Lower Ground, Ground, First, Second, Third) |
| Shops | 162 (22 / 30 / 35 / 44 / 31 per floor, lowest to highest) |
| Exits | 2 (Main exit on the west, Exit 2 on the east) |
| Staircases / escalators / lifts | 3 / 5 / 3 |
| Grid per floor | 50 × 80 cells |

## Project structure

```text
wayout/
├── www/                        # The complete app (web, PWA and Capacitor web root)
│   ├── index.html              # UI, 3D scene, routing engine, voice parser
│   ├── sw.js                   # Service worker (offline cache)
│   ├── manifest.webmanifest    # PWA manifest
│   ├── lib/three.min.js        # Three.js r128, bundled locally
│   ├── fonts/                  # Self-hosted WOFF2 fonts
│   └── icons/                  # App icons and logo
├── docs/                       # README banner and screenshots
├── capacitor.config.json       # Capacitor configuration
├── package.json                # Capacitor dependencies and scripts
├── icon-source-1024.png        # Source image for Android icon generation
└── README.md
```

## Getting started

### Run in the browser

```bash
npm run serve            # serves ./www at http://localhost:8080
# or, without npm:
cd www && python3 -m http.server 8080
```

Open `http://localhost:8080`. Use `localhost` or HTTPS, because service workers and speech input need a secure context.

### Install as a PWA

1. Deploy the `www/` folder to any HTTPS static host.
2. Open the link in Chrome on the phone.
3. Choose **Add to Home screen** or **Install app**.

After the first load the app works offline.

### Build the Android app

Requirements: Node.js 20 or newer and Android Studio.

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android      # then Run, or Build > Build APK in Android Studio
```

For voice input, add this line inside `<manifest>` in `android/app/src/main/AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

To generate launcher icons from `icon-source-1024.png`:

```bash
npx @capacitor/assets generate --android
```

### iOS (optional)

```bash
npm i @capacitor/ios
npx cap add ios
npx cap open ios          # requires a Mac with Xcode
```

### Before you publish

- Set your own `appId` and `appName` in `capacitor.config.json`.
- Update `name`, `short_name` and colours in `www/manifest.webmanifest`.
- Bump the cache name in `www/sw.js` (`wayfinder-vN`) whenever you ship changes so installed apps update.

## Using your own building

Floor plans, shops, exits and vertical connectors are defined as data inside `www/index.html` (floor definitions, shop lists and the `ESS`, `STS` and `LFS` connector arrays). Replace them with your own layout, and the routing, search, voice and emergency features adapt automatically.

## Browser support

| Capability | Chrome / Edge | Safari | Firefox | Android app |
|---|---|---|---|---|
| 3D map and routing | Yes | Yes | Yes | Yes |
| Offline (PWA) | Yes | Yes | Limited | Yes |
| Voice input | Yes | Yes | No (type instead) | Yes (native) |

## Privacy

WayOut has no accounts, no analytics and no server. Everything runs on the device. When voice input is used in a browser, audio is processed by that browser's own speech service.

## Limitations

- The user's position is chosen by tapping, searching or speaking. There is **no live GPS or indoor positioning yet** (see [Future scope](#future-scope)).
- The map is static data and does not reflect real-time conditions in the building.
- Distances and walking times are estimates based on a fixed walking speed.
- Browser voice recognition usually needs an internet connection.

## Future scope

> Everything in this section is **planned**. None of it is implemented in the current prototype.

### Live GPS and positioning

Today the user's starting point is chosen by tapping, searching or speaking. The next major step is to make the map aware of where the user actually is.

GPS alone is unreliable inside buildings, so WayOut will use a **hybrid approach**: GPS outside, and a blend of indoor signals once the user is inside.

```mermaid
flowchart LR
    G["GPS<br/>(outdoors)"] --> F["Venue geofence"]
    F --> H["Entrance handoff"]
    H --> S["Sensor fusion"]
    B["BLE beacons"] --> S
    W["Wi-Fi RTT"] --> S
    M["Motion sensors<br/>(step and heading)"] --> S
    P["Barometer<br/>(floor detection)"] --> S
    S --> MM["Map matching<br/>on the walkable grid"]
    MM --> L["Live 'you are here'"]
    L --> R["Routing engine<br/>(live re-route)"]
```

| Stage | Plan |
|---|---|
| **1. Outdoor positioning** | Use the device's GPS (browser Geolocation API, and the Capacitor Geolocation plugin in the Android app) to locate the user relative to the venue. |
| **2. Geofencing and entrance handoff** | Detect when the user approaches or enters the venue, open the correct building automatically and guide them to the nearest entrance or parking area. |
| **3. Georeferencing** | Align each floor plan to real-world latitude and longitude using anchor points, so that a GPS fix maps to a cell on the existing walkable grid. |
| **4. Indoor positioning** | Combine BLE beacon signals, Wi-Fi round-trip-time (802.11mc), and phone motion sensors (step detection and heading) using a Kalman or particle filter. |
| **5. Floor detection** | Use the barometer together with beacon or Wi-Fi hints to detect which floor the user is on. |
| **6. Map matching** | Snap the estimated position onto walkable cells of the floor grid, so the dot never drifts through walls or shops. The current grid graph is already suited to this. |
| **7. Live navigation** | Show a moving "you are here" marker, highlight the current step, update the remaining distance and time, and re-route automatically when the user leaves the planned path. |
| **8. Fallback** | If positioning is unavailable or denied, the app keeps working with manual start selection exactly as it does today. |

**What live location adds to Emergency mode**

- Start emergency routing automatically from the user's real position, with no manual selection.
- Show which of the displayed routes the user is currently following, with a live ETA to the exit.
- Re-route instantly if a corridor, staircase or exit becomes blocked while the user is moving.
- Guide people from the exit to the outdoor assembly point using GPS, and allow a quick "I'm safe" check-in.

**Privacy for location features**

- Strictly opt-in with an explicit permission prompt and a clear explanation.
- Position is processed on the device and used only while the app is in use.
- Designed around the principles of data minimisation and purpose limitation (DPDP Act).

### Alerts and building administration

- [ ] **Admin-triggered alerts** that notify every occupant to leave early, with push notifications through Firebase Cloud Messaging and an in-app full-screen alert.
- [ ] **Building-admin panel** to update floor plans, mark hazards, close corridors and block exits in real time.
- [ ] **Broadcast of live status** so every phone updates its routes the moment an exit or connector is closed.
- [ ] **Alarm and audio guidance** with spoken, step-by-step directions and haptic cues.

### Sensors and crowd intelligence

- [ ] **Fire and smoke detector integration** that automatically marks affected zones as unsafe and re-routes occupants away from them.
- [ ] **Crowd-aware routing**, where congestion adds a cost to a corridor or exit so people are steered towards less crowded options.
- [ ] **Live crowd heat-map** for building staff, based on anonymised and aggregated positions.
- [ ] **Integration with building management systems** and public-address systems.

### Platform and experience

- [ ] **Multiple buildings** with a building picker, plus a kiosk-style display mode for lobbies and entrances.
- [ ] **Multilingual voice and text** (Hindi, Hinglish and other regional languages).
- [ ] **Accessibility upgrades**: full screen-reader audio guidance, high-contrast theme and larger touch targets.
- [ ] **Offline map packs** that can be downloaded in advance for each venue.
- [ ] **Augmented-reality guidance** that overlays the route on the camera view.
- [ ] **Splash screen and unified brand theme** across the website and the app.

### Suggested phases

| Phase | Focus |
|---|---|
| **Phase 1** | Live GPS, geofencing, entrance handoff, live "you are here" and auto re-route |
| **Phase 2** | Admin panel, push alerts and real-time blocked-exit updates |
| **Phase 3** | Indoor positioning (BLE or Wi-Fi RTT), sensor integration and crowd-aware routing |
| **Phase 4** | Multi-building support, multilingual voice, AR guidance and analytics |

## Important notice

WayOut is a prototype and a **supplement to, not a replacement for**, certified fire-alarm systems, official evacuation plans, signage and the instructions of emergency personnel. DLF Mall of India is used purely as a demonstration venue. This project is independent and not affiliated with or endorsed by DLF or any of the brands shown. Shop names appear for illustration only.

## Acknowledgements

- [Three.js](https://threejs.org/) for 3D rendering
- [Capacitor](https://capacitorjs.com/) for the native mobile shell
- [Fontsource](https://fontsource.org/) distributions of Bricolage Grotesque and Instrument Sans (SIL Open Font License)
- Outline icon style inspired by [Lucide](https://lucide.dev/)

---

<div align="center">

**WayOut** · Guiding you through the chaos

</div>
