# Lazor Reflektor

**Lazor Reflektor** is an arcade puzzle-shooter built with [Phaser](https://phaser.io/) (v2.0.2). Your laser shooter patrols the perimeter of a grid—fire lasers through rotatable and draggable triangle reflectors to collect prize blocks, rack up multi-bounce combos, and survive against deadly blue reflector boxes and ticking time bombs.

---

## Running Locally

Because the game loads images, bitmap fonts, and audio assets over HTTP, serve the repository with a local web server rather than opening `index.html` via `file://`:

```bash
python3 -m http.server 8123
```

Then open [http://localhost:8123/](http://localhost:8123/) in your browser.

---

## How to Play

### Starting a Game
On the title screen, pick a starting level (**1–5**) by clicking a level button or pressing keys **`1`–`5`** (or press **`Space`** / click anywhere to start at the default level).

### Controls
| Action | Input |
| --- | --- |
| **Fire Laser / Confirm Level Transition** | `Space` or click/tap the `FIRE` button |
| **Reverse Shooter Direction** | `Z` |
| **Rotate Triangle Reflector (90°)** | Click/tap a white triangle |
| **Move Triangle Reflector** | Drag and drop onto an empty grid cell |
| **Neutralize Blue Reflector Box (10s)** | Click/tap a blue box *(costs 10 seconds of game time)* |
| **Pause / Resume** | `P` |
| **Fullscreen** | `\` |

---

## Game Elements

- **Green Prize Boxes**: Award **+1 point** (and bonus time in Level 2+). Bouncing the laser off multiple triangles before hitting prizes increases your score per hit.
- **Special Green Boxes (`10` / `10s`)**: Award **+10 points** or **+10 seconds**.
- **Red Bonus Boxes**: Appear periodically in groups of 3. Hit all 3 in a single laser shot for a **+100 point** bonus.
- **White Triangle Reflectors**: Bounce the laser 90° to redirect your shot around the grid.
- **Blue Reflector Boxes**: Reflect the laser straight back along its path, costing **1 life** (out of **5**). Clicking a blue box neutralizes it for **10 seconds** (displayed as a countdown inside the box) at the cost of **10 seconds** from your timer.
- **Time Bombs**: Appear starting in Level 3 with a **22-second** fuse countdown. Shoot a time bomb to defuse it before it explodes and deducts **25 points**.

---

## Level Progression

1. **Level 1 (Intro)**: A safe 100-second introduction with looping on-screen instructions, **no blue reflector boxes**, and **no time bombs**. Reach **100 points** (or wait out the timer) to advance.
2. **Level 2+**: Begins with **1 blue reflector box** and adds **+100 seconds** to your timer. Every **100 points** earned adds another blue box (up to **5** maximum) and grants another **+100 seconds** after a confirmation pause (`Space`).
3. **Level 3+**: Time bombs unlock partway through Level 3 (max 1 active at a time, spawning at most once every 60 seconds—and every 20–30 seconds after Level 5).

The game ends when you lose all **5 lives** or your timer reaches **0**.
