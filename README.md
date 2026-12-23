# 🏓 NEON BOUNCE

A fast-paced neon brick-breaker and bounce arcade game built with **HTML5 Canvas**, **CSS3**, and **Vanilla JavaScript**—featuring power-up drops, combo multipliers, progressive stages, and zero-dependency Web Audio sound effects.

**[▶ Play Neon Bounce Live](https://argha2007.github.io/neon-bounce/)** · **[Repository](https://github.com/argha2007/neon-bounce)**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-7C3AED?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=111)
![GitHub Pages](https://img.shields.io/badge/Hosted%20On-GitHub%20Pages-39ff14?style=flat-square&logo=githubpages&logoColor=111)

---

## Gameplay Loop

Clear glowing brick formations across escalating levels while keeping neon balls in play and chaining hits for high scores:

* **Angle-Based Physics:** Where the ball strikes the paddle controls its rebound angle—center hits send it steep, while edge hits carve wide angles.
* **Chain Combos:** Breaking bricks back-to-back before touching the paddle boosts point rewards (`10 × Combo`) with floating popups and hit shake.
* **Armored Stages:** Higher levels introduce tougher top-row bricks and faster base ball speeds.
* **Local High Score:** Automatically saves your top score in browser `localStorage`.

## Power-Ups & Controls

| Power-Up / Control | How It Works |
| :--- | :--- |
| **`W` — Wide Paddle** | Temporarily widens your paddle for a countdown window shown in the HUD |
| **`M` — Multi-Ball** | Splits action by launching extra balls into the arena simultaneously |
| **Move Paddle** | Slide your **Mouse**, or press **`A` / `D`** or **Left / Right Arrow Keys** |
| **Launch & Audio** | Press **`Space`** or **Click** to launch; toggle **`SFX: ON / OFF`** anytime in the HUD |

## Local Setup

1. Clone the project:
   ```bash
   git clone [https://github.com/argha2007/neon-bounce.git](https://github.com/argha2007/neon-bounce.git)
