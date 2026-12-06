<div align="center">

<!-- Replace with your logo: assets/logo.svg -->
<img src="assets/logo.svg" alt="WayOut logo" width="120" />

# WayOut

### *Guiding you through the chaos.*

**A real-time, emergency-first evacuation platform for buildings.**

![Status](https://img.shields.io/badge/status-prototype-af9d8f?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-web%20%7C%20mobile-424242?style=for-the-badge)
![Vedathon](https://img.shields.io/badge/Vedathon-Top%2025%20Finalist-d0d7dd?style=for-the-badge&labelColor=424242)

[Overview](#-overview) • [Features](#-features) • [How It Works](#-how-it-works) • [Getting Started](#-getting-started) • [Roadmap](#-roadmap) • [Team](#-team)

</div>

---

## 📖 Overview

In an emergency, every second counts, and most people don't know the building they're in. **WayOut** alerts everyone on site, shows every possible route to the exits on a live 3D map, and sounds an alarm, so people can leave early and safely.

Indoor navigation apps already exist, but they are built for *convenience*: finding a shop. WayOut is built for *survival*: its core purpose is **emergency-first evacuation and crowd management**, with everyday wayfinding as the layer on top.

## ✨ Features

| | Feature | Description |
|---|---|---|
| 🚨 | **Instant Alerts** | Notifies all occupants to exit early and triggers an alarm. |
| 🗺️ | **Live 3D Building Map** | Day-to-day wayfinding that switches to evacuation guidance in an emergency. |
| 🧭 | **Emergency Mode** | Shows *all* possible routes to the main exits so people choose their own, spreading the crowd across exits instead of funnelling everyone down one path. |
| 📍 | **Nearest Exit** | One tap to find the closest way out. |
| 🎙️ | **Voice Assist** | Hands-free interaction when it matters most. |
| 📱 | **Web + Mobile** | One consistent experience across website and app. |

## 🔄 How It Works

```mermaid
flowchart LR
    A[Normal mode<br/>3D wayfinding] -->|Emergency detected| B[Alert all occupants]
    B --> C[Alarm triggered]
    B --> D[Emergency mode<br/>all exit routes shown]
    D --> E[User picks a route]
    E --> F[Safe exit]
```

## 🏬 Demo

The prototype uses **DLF Mall of India** as the demo building with a 3D wayfinder.

| Splash | Day-to-day map | Emergency mode |
|:---:|:---:|:---:|
| `assets/splash.png` | `assets/map.png` | `assets/emergency.png` |

<!-- Replace the table cells with real screenshots: ![Splash](assets/splash.png) -->

## 🛠️ Tech Stack

<table>
<tr>
<td valign="top" width="50%">

### 🌐 Website

| Layer | Technology |
|---|---|
| Frontend | Vanilla HTML, CSS, JavaScript |
| 3D View | Three.js (WebGL, InstancedMesh) |
| Backend | Client-side app (no server) |
| Storage | Service Worker cache (offline support) |
| Maps | SVG |
| Hosting | Netlify |

</td>
<td valign="top" width="50%">

### 📱 Mobile App

| Layer | Technology |
|---|---|
| App Development | Capacitor (Android) |
| Alerts | Push notifications (FCM) |
| Maps | 3D floor plans (shared codebase) |
| Voice | ComVoice Agent |

</td>
</tr>
</table>

## 🚀 Getting Started

### Prerequisites
- Git
- A modern browser with WebGL support
- Node.js + Android Studio (only for building the Android app with Capacitor)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/wayout.git
cd wayout

# 2. Install dependencies
<install command>

# 3. Start the app
<run command>
```

## 📂 Project Structure

```
wayout/
├── web/          # Website (HTML, CSS, JS, Three.js)
├── app/          # Android app (Capacitor)
├── assets/       # Logo, SVG icons, screenshots
└── README.md
```

## 🎨 Brand

| Role | Color | Hex |
|---|---|---|
| Primary | ![#424242](https://placehold.co/16x16/424242/424242.png) | `#424242` |
| Secondary | ![#d0d7dd](https://placehold.co/16x16/d0d7dd/d0d7dd.png) | `#d0d7dd` |
| Secondary | ![#af9d8f](https://placehold.co/16x16/af9d8f/af9d8f.png) | `#af9d8f` |

## 🗓️ Roadmap

- [x] 3D building map with day-to-day navigation
- [x] Emergency mode with multiple exit routes
- [x] Mobile app prototype
- [ ] Live GPS integration in the mobile app
- [ ] Kiosk-style website hosting 3D maps of multiple buildings
- [ ] Building onboarding flow (map upload / admin panel)

## 🏆 Recognition

**Top 25 Finalist at Vedathon**, out of 1000+ participating teams.

## 👥 Team

| Name | Role |
|---|---|
| Prateek Bansal | _add role_ |
| _Teammate_ | _add role_ |

## 📄 License

Distributed under the _MIT_ License. See `LICENSE` for more information.

---

<div align="center">

**WayOut**: *Guiding you through the chaos.*

</div>
