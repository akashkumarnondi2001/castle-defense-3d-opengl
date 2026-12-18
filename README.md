# 🏰 Castle Defense 3D (PyOpenGL & GLUT)

An interactive **3D Computer Graphics & Archery Defense Game** built from scratch in **Python** using **PyOpenGL**, **GLU**, and **GLUT**. Players defend a procedurally rendered 3D medieval fortress from advancing waves of enemies using realistic 3D projectile physics, switchable first-person/third-person camera perspectives, and toggleable autonomous AI archers (**God Mode**).

---

### ✨ Key Features

* **Procedural 3D Castle & Environment:**
  * Constructs a multi-part 3D medieval fortress (`draw_castle`) complete with corner towers, battlements/merlons, curtain walls, a fortified gatehouse, and a central keep using OpenGL geometric primitives (`glutSolidCube`, `gluCylinder`, `glutSolidSphere`).
  * Renders a checkered terrain grid, dynamic sky color cycling (`sky_time`), drifting voxel clouds, and a flickering particle fire perimeter (`draw_fire_line`).
* **3D Projectile Physics & Swept Collision Detection:**
  * Calculates 3D bow world coordinates and forward direction vectors using pitch and yaw rotation matrices.
  * Simulates arrow flight with gravitational drop (`vz -= 0.35`) and performs **5-step swept trajectory collision checks** (`check_arrow_enemy_collision`) to prevent fast-moving arrows from tunneling through enemies.
* **Dual Camera Modes (`First-Person` & `Third-Person`):**
  * **Third-Person View:** Orbiting/panning overview camera (`gluLookAt`) with arrow-key movement.
  * **First-Person View (`Right-Click`):** Over-the-shoulder archer perspective aligned dynamically with the player's bow orientation.
* **Autonomous AI Turrets (`God Mode` — Press `G`):**
  * Deploys two automated AI archers on the flanking castle towers that continuously scan `360°`, lock onto incoming enemies within a `5°` firing cone, and fire cooldown-regulated arrows automatically.
* **HUD & Game Loop:**
  * Real-time 2D orthographic HUD (`gluOrtho2D`) tracking **Kills**, **Castle Health (`10` HP)**, and **Missed Arrows (`40` limit)** with instant game-over reset (`R`).

---

### 🎮 Controls

| **Input** | **Action** |
|---|---|
| `W` / `S` | Adjust bow pitch (aim up / down, `-45°` to `+45°`) |
| `A` / `D` | Rotate archer yaw (aim left / right) |
| `Left Mouse Click` | Fire arrow |
| `Right Mouse Click` | Toggle **First-Person** / **Third-Person** camera |
| `Arrow Keys` (`↑ ↓ ← →`) | Pan third-person camera position |
| `G` | Toggle **God Mode** (autonomous flanking AI archers) |
| `R` | Restart game after Game Over |

---

### 🛠️ Tech Stack & Concepts

* **Language:** Python 3.8+
* **Graphics APIs:** `PyOpenGL` (`OpenGL.GL`, `OpenGL.GLU`, `OpenGL.GLUT`)
* **Core Concepts:** 3D Matrix Transformations (`glPushMatrix`, `glTranslatef`, `glRotatef`, `glScalef`), Perspective & Orthographic Projections, Trigonometry/Vector Math, Swept Ray-Sphere Collision Detection, Particle Simulation

---

### 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd castle-defense-3d-opengl
   ```
2. **Install PyOpenGL dependencies:**
   ```bash
   pip install PyOpenGL PyOpenGL_accelerate
   ```
   *(Note: On Windows, if `freeglut.dll` is required by your Python environment, install the wheel from PyPI or ensure FreeGLUT is available in your system PATH.)*
3. **Run the game:**
   ```bash
   python castle_defense_3d.py
   ```
