# ✈️ City Flight — Vibe Coding Game

<p align="center">
  <img src="docs/banner1.png" alt="City Flight — Neon Skyline Adventure" width="100%">
</p>

<h3 align="center">Fly • Fight • Explore</h3>

<p align="center">
  A 3D aerial adventure featuring dynamic weather, aerial combat, challenging missions, and local multiplayer.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Playable-brightgreen?style=for-the-badge" alt="Status">
  <img src="https://img.shields.io/badge/JavaScript-Vanilla-yellow?style=for-the-badge&logo=javascript" alt="JavaScript">
  <img src="https://img.shields.io/badge/Three.js-3D%20Engine-black?style=for-the-badge&logo=threedotjs" alt="Three.js">
  <img src="https://img.shields.io/badge/Platform-Web-blue?style=for-the-badge" alt="Platform">
</p>

---

## 🌆 About The Game

**City Flight** is a browser-based 3D flight and aerial combat game built with JavaScript and Three.js.

Take control of a fighter aircraft, explore a procedurally arranged neon city, complete challenging missions, engage enemy aircraft, and experience changing weather conditions.

Whether you prefer peaceful free flight or intense aerial combat, the sky is yours to explore.

## Test it NOW !!!
https://parhamcmd.github.io/City-Flight/

## ✨ Features

### 🛩️ Flight & Environment
- Real-time 3D aircraft movement.
- A large, continuously arranged voxel-style city environment.
- Dynamic buildings with illuminated windows.
- Procedurally generated clouds and environmental details.
- Aircraft acceleration, turning, climbing, and diving.
- Afterburner-style boost effects.
- Mobile touch controls.

### ⚔️ Aerial Combat
- AI-controlled enemy aircraft.
- Enemy targeting and tracking.
- Projectile-based aerial combat.
- Guided projectiles against nearby enemies.
- Aircraft health and damage system.
- Explosions, impact effects, and visual feedback.
- Enemy radar indicators.

### 🌦️ Dynamic Weather System
Experience different atmospheric conditions:

- Sunset skies.
- Clear and bright weather.
- Stormy and rainy conditions.
- Dark nighttime skies.
- Dynamic weather transitions in Free Flight.
- Rain particles, lightning flashes, and thunder effects.

### 🎯 Mission System

City Flight includes six different missions:

| Mission | Objective |
|---|---|
| Ring Training | Pass through 10 checkpoints. |
| Aerial Combat | Destroy 8 enemy aircraft. |
| Landing Challenge | Successfully land on the runway. |
| Storm Flight | Pass through 15 rings during stormy weather. |
| Night Hunt | Destroy 12 enemy aircraft at night. |
| Free Flight | Explore freely with changing weather. |

Missions feature progressive unlocking and saved completion status.

### 👥 Two-Player Multiplayer

Challenge a friend using the local split-screen multiplayer mode.

- Two aircraft in one shared 3D environment.
- Independent player controls.
- Split-screen camera rendering.
- Aircraft collision detection.
- Round-based competitive gameplay.
- First player to win three rounds becomes the champion.

### 📷 Camera System
- Third-person chase camera.
- First-person cockpit camera.
- Cockpit-style artificial horizon indicator.
- Dynamic camera movement and boost effects.

### 🏆 Progression & Scoring
- Checkpoint-based scoring.
- Combo multipliers.
- Experience points (XP).
- Player levels.
- Mission progression.
- Best-score tracking.
- Automatic local progress saving.

### 🎵 Audio System
- Background audio support.
- Upload your own music from your device.
- Persistent music selection.
- Engine sound effects.
- Shooting and explosion sounds.
- Environmental wind and thunder audio.
- Music mute/unmute controls.

### 📊 Flight HUD
Monitor your aircraft with an interactive heads-up display:

- Flight speed.
- Altitude.
- Aircraft health.
- Radar.
- Enemy distance indicators.
- Targeting crosshair.
- Mission progress.
- Live score counter.

---

## 🎮 Controls

### Single Player

| Input | Action |
|---|---|
| W / ↑ | Pitch up |
| S / ↓ | Pitch down / Fire |
| A / ← | Turn left |
| D / → | Turn right |
| Space | Boost |
| Shift | Boost |
| F / Enter | Fire |
| C | Toggle cockpit camera |
| Mouse / Touch drag | Control aircraft |
| 🎯 Button | Fire |
| 🔥 Button | Boost |
| 🎥 Button | Change camera |

### Two Players

| Player | Controls |
|---|---|
| Player 1 | Arrow keys |
| Player 2 | W, A, D, S |

- Up / W: Climb
- Left / A: Turn left
- Right / D: Turn right
- Down / S: Fire

**Additional controls:**
- `Enter` — Restart multiplayer match.
- `Escape` — Return to the main menu.

---

## 🚀 Getting Started

### Requirements

- A modern web browser.
- WebGL support.
- Internet connection for loading Three.js from the CDN, unless a local copy is provided.

### Installation

1. Clone the repository:

```bash
git clone https://github.com/ParhamCMD/City-Flight.git
```

2. Open the project directory:

```bash
cd City-Flight
```

3. Open `index.html` in your browser.

Alternatively, run a local development server:

```bash
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

> **Note:** The game uses Three.js r128. A local `three.min.js` fallback is supported if the CDN is unavailable.

---

## 🛠️ Built With

| Technology | Purpose |
|---|---|
| HTML5 | Game structure |
| CSS3 | Interface and visual styling |
| JavaScript | Game logic and interactions |
| Three.js | Real-time 3D rendering |
| WebGL | Hardware-accelerated graphics |
| Web Audio API | Sound and music |
| LocalStorage | Scores and mission progress |
| IndexedDB | Persistent custom music storage |

---

## 📁 Project Structure

```text
City-Flight/
│
├── index.html
├── three.min.js          # Optional local Three.js fallback
│
├── docs/
│   └── banner.png        # Game promotional banner
│
└── README.md
```

---

## 💾 Data & Privacy

City Flight stores gameplay progress locally in your browser.

- Best scores and mission progress use LocalStorage.
- Uploaded music is stored locally using IndexedDB.
- No game account is required.
- No external game backend is required.

Clearing browser storage may erase saved game progress and uploaded music.

---

## 🧑‍💻 Developer

Created by **ParhamCMD**.

This project is an independent game development project focused on browser-based 3D graphics, interactive gameplay, and JavaScript development.

---

## 📜 License

Add your preferred open-source license before distributing the project.

---

<p align="center">
  **Fly high. Fight hard. Explore beyond the skyline.** ✈️
</p>
