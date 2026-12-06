
# Courbet Fighter Z

An 8-bit local 2-player fighting game built in Python with Pygame during high school, created in collaboration with **TrickyTheBird**.

**This is the final stable release from June 2025.**

## Features

* **Local 2-Player Combat:** Fight against a friend on the same keyboard.
* **Ki & Special Attacks:** Charge your Ki energy to unleash high-damage special moves.
* **Stage Selection:** Choose between the classic arena or the test stage.

## Controls

| Action                                        | Player 1 | Player 2 |
| :-------------------------------------------- | :------: | :------: |
| **Move Left**                           |  `Q`  |  `K`  |
| **Move Right**                          |  `D`  |  `M`  |
| **Jump**                                |  `Z`  |  `O`  |
| **Charge Ki**                           |  `S`  |  `L`  |
| **Basic Attack**                        |  `E`  |  `P`  |
| **Special Attack** *(requires 20 Ki)* |  `R`  |  `I`  |
| **Back to Menu**                        | `ESC` | `ESC` |

## Prerequisites & Installation

Make sure you have **Python 3.8+** installed on your system.

1. **Clone the repository:**

   ```bash
   git clone https://github.com/BLecoq/cfz_stable.git
   cd cfz_stable
   ```
2. **Create a virtual environment (optional, recommended):**

   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```
3. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

## How to Play

Run the main script from the project root directory so that all images and audio assets load properly:

```bash
python main.py
```

## Project Structure

* `main.py` - Main menu, options menu, and stage selection screen.
* `stage_test.py` - Core game loop, combat hitboxes, HUD, and victory screen.
* `poo_perso.py` - `Personnage` class handling physics, movement, sprites, and Ki management.
* `*.png` & `*.mp3` - Game sprites, backgrounds, and background music.

## Authors

* **BL / Shadowlrsp**
* **BB / TrickyTheBird**
