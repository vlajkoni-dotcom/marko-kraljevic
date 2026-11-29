# 🏰 Marko Kraljević

Marko Kraljević is a small 2D platformer that runs in any browser. You play Prince Marko: fight through Ottoman swordsmen and archers across three levels, then face the boss **Musa Kesedžija**, the man with three hearts. The whole game is a single HTML file with no libraries and no sprites. Everything is drawn in code on an HTML5 canvas.

![HTML5](https://img.shields.io/badge/HTML5-Canvas-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)
![Platform](https://img.shields.io/badge/Platform-Web%20%7C%20Android-3DDC84?logo=android&logoColor=white)
![Dependencies](https://img.shields.io/badge/Dependencies-None-brightgreen)
![Sprites](https://img.shields.io/badge/Sprites-None-blueviolet)

▶️ **Play online:** https://vlajkoni-dotcom.github.io/marko-kraljevic/
📱 **Android APK:** see [Releases](../../releases/latest)

## 📸 Screenshots

_Add screenshots here._

## ✨ Features

- ⚔️ **Sabre** for a close-range slash in front of you
- 🔨 **Mace** that can be thrown and flies back to Marko, hitting enemies on the way out and on the way back
- 🛡️ **Shield** that blocks arrows, javelins and melee hits from the front
- 🧎 **Crouch** to duck under arrows and javelins
- 🌄 **Three levels** with their own backdrop: hills, forest and castle
- 🏹 **Two enemy types:** swordsmen that patrol and chase you, and archers that aim and shoot
- 👑 **Boss fight** with three phases
- 🩸 **Checkpoints** on every stretch of ground, so a fall into a gap only costs a heart
- 📱 **Touch controls** that appear automatically on phones and tablets

## 🗺️ Levels

| # | Level | Enemies | Notes |
|---|-------|---------|-------|
| 1 | 🌄 Hills | Swordsmen | Learn the controls and the mace |
| 2 | 🌲 Forest | Swordsmen and archers | Moonlit forest, use the shield and crouch |
| 3 | 🏰 Castle | Swordsmen, archers and the boss | The door stays locked until the boss falls |

Finishing a level restores two hearts (up to five).

## 👑 Boss: Musa Kesedžija

Musa has three hearts, and each heart is a phase of the fight:

| Phase | New attack | How to deal with it |
|-------|-----------|---------------------|
| 1st heart | Sabre slash (he flashes red and a `!` appears first) | Back off, block with the shield, or hit him after the swing |
| 2nd heart | Thrown javelins | Jump over, crouch under, or block with the shield |
| 3rd heart | Charge across the arena | Block it with the shield while facing him: he is stunned for a moment and takes double damage |

## 🕹️ Controls

| Action | Keyboard | Touch |
|--------|----------|-------|
| Move | `A` / `D` or arrow keys | D-pad (bottom left) |
| Jump | `W`, `Space` or `↑` | `↑` on the D-pad or the large button on the right |
| Crouch | `S` or `↓` | `↓` on the D-pad |
| Sabre | `J` or `Z` | Sword button |
| Throw mace | `K` or `X` | Mace button |
| Shield (hold) | `L` or `Shift` | Shield button |
| Start / continue / retry | `Enter` | Tap anywhere on the screen |

## ▶️ Run

No installation or build step is needed.

- **Online:** open the GitHub Pages link above.
- **Locally:** download `index.html` and open it in any modern browser.

## 📱 Android

A ready-made APK is available on the [Releases](../../releases/latest) page. Download it to your phone and open it. Android will ask you to allow installs from unknown sources the first time. The APK is the same game wrapped in a fullscreen WebView, locked to landscape.

> The APK is a debug build and is not signed for the Play Store.

## 🧰 Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | JavaScript (vanilla, no frameworks) |
| Rendering | HTML5 Canvas 2D, all graphics drawn in code |
| Input | Keyboard events and on-screen touch buttons (Pointer Events) |
| Game loop | `requestAnimationFrame` with a fixed time-step cap |
| Packaging | One self-contained HTML file |

## 📁 Project Structure

```
index.html   the whole game: markup, styles and code
README.md    this file
```

## ✅ Roadmap

- [x] Sabre and throwable mace
- [x] Shield and crouch
- [x] Archers
- [x] Three levels
- [x] Boss fight with three phases
- [x] Touch controls and Android APK
- [ ] Sound effects and music
- [ ] More enemy types
- [ ] Checkpoint before the boss arena
- [ ] Real sprites and animations
