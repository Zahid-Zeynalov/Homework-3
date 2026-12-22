# Homework-3
# Practical Team Project & Student Guide: "Alien Invasion" Controlled and Shooting Spaceship Game

**Source:** *Python Crash Course* (Chapter 9: Classes and OOP • Chapter 12: A Ship That Fires Bullets and Pygame)

| Team Size | Duration | Tech Stack | Grading |
| :--- | :--- | :--- | :--- |
| 3 – 4 Students | 7 Days (1 Week) | Python 3.10+, Pygame, Git | 100 Points (+10 Bonus) |

---

## 1. Introduction: Why Are We Building This Project?

Up to now, you have studied Object-Oriented Programming (OOP) concepts—such as classes, objects (instances), inheritance, and composition—through small standalone examples. The real turning point in programming happens when you see those tools come together in a live, interactive project.

Game programming is a natural environment for mastering OOP because every entity on screen—the spaceship, fired bullets, and even global game settings—is an independent object with its own data (attributes) and behaviors (methods). In this assignment, you will not only build a working game prototype, but also learn to divide work into modules and collaborate in parallel just like real software teams.

Skills you will gain after completing this project:
- **OOP Design:** Modeling real entities (`Settings`, `Ship`, `Bullet`) as independent Python classes.
- **Inheritance & Composition:** Inheriting from existing library classes (`pygame.sprite.Sprite`) and passing objects into one another as parameters (composition).
- **Game Mechanics & Memory Management:** Building smooth movement physics with floats, handling keyboard events (`KEYDOWN` / `KEYUP`), and freeing memory by removing off-screen objects.
- **Modularization & Refactoring:** Splitting large code into functions and separate modules (`game_functions.py`) with clean PEP 8 architecture.
- **Team Collaboration:** Working across branches in Git and GitHub and merging code without conflicts.

---

## 2. Project Architecture and Role Distribution

The biggest challenge for beginners on a team is trying to write code in the same file at the same time and breaking each other's work. To prevent this, our project is split into 5 core Python files based on Separation of Concerns:

```text
alien_invasion/
├── alien_invasion.py      # Main entry point (game window and main while loop)
├── settings.py            # All game configuration parameters (Settings class)
├── ship.py                # Player ship and movement logic (Ship class)
├── bullet.py              # Bullet class — inherits from Sprite (Bullet class)
├── game_functions.py      # Keyboard event handling and screen update functions
├── images/                # Graphics assets for the ship and game objects (.bmp / .png)
├── requirements.txt       # Required libraries list (e.g., pygame>=2.5.0)
├── .gitignore             # Hide __pycache__ and temporary files
└── README.md              # Game description, controls, and team members
```

### Equal Workload Distribution Across Team Members

Each student acts as the owner of a specific module. Roles are planned as follows for fair distribution:

| Team Role | Responsible Files | Technical Responsibilities | OOP Focus |
| :--- | :--- | :--- | :--- |
| 1. System Architect & Project Lead | `settings.py`, `alien_invasion.py`, `requirements.txt` | Set up the GitHub repo; group screen, speed, and bullet parameters in `Settings`; write the main game loop (`run_game`) and integrate all modules. | Class design, encapsulation, object coordination |
| 2. Player & Movement Engineer | `ship.py`, `images/` | Implement `Ship`; load the image and place it at the bottom-center of the screen; implement smooth left/right movement with floats and screen boundary checks. | Composition (`ai_settings`, `screen`), attribute updates |
| 3. Weapons & Projectile Engineer | `bullet.py` | Create `Bullet` inheriting from `pygame.sprite.Sprite`; spawn bullets from the top of the ship, move them upward, and draw them on screen. | Inheritance, `super().__init__()`, method design |
| 4. Controls & Rendering Engineer | `game_functions.py`, `README.md` | Handle `KEYDOWN`/`KEYUP` events; check the bullet limit on `Space`; update bullets in a `Group` and remove off-screen ones. | Refactoring, working with collections (`Sprite` `Group`), memory management |

---

## 3. Interface Contract (Key to Parallel Work)

A common team bottleneck is a Ship Engineer waiting for the System Architect to finish `settings.py` before testing their class. To work in parallel without waiting, every team member must follow the exact class, function, and method signatures below:

```python
# 1. settings.py — Settings class
class Settings:
    def __init__(self) -> None:
        # Screen: screen_width, screen_height, bg_color
        # Ship: ship_speed_factor
        # Bullet: bullet_speed_factor, bullet_width, bullet_height, bullet_color, bullets_allowed


# 2. ship.py — Ship class
class Ship:
    def __init__(self, ai_settings: Settings, screen) -> None: ...
    def update(self) -> None: ...      # Move based on moving_right and moving_left flags
    def blitme(self) -> None: ...      # Draw the ship at its current coordinates


# 3. bullet.py — Bullet class (inherits from Sprite)
class Bullet(Sprite):
    def __init__(self, ai_settings: Settings, screen, ship: Ship) -> None:
        super().__init__()
    def update(self) -> None: ...      # Update bullet y-coordinate upward
    def draw_bullet(self) -> None: ... # Draw the bullet as a rectangle on screen


# 4. game_functions.py — Core control functions
def check_events(ai_settings, screen, ship, bullets) -> None: ...
def update_bullets(bullets) -> None: ...
def update_screen(ai_settings, screen, ship, bullets) -> None: ...
```

> **Practical Tip — How to Test Your File Alone:** Each team member can add an `if __name__ == '__main__':` block at the bottom of their module to open a small test window and verify their class (e.g., `Ship` or `Bullet`) even before teammates' files are finished. Remember to remove or keep that test block clean when merging into the main project.

---

## 4. Step-by-Step Execution Plan and Checkpoints

Do not try to write the entire project at once. Move in small, working steps like the book, and run/verify the game at the end of each phase:

- **Phase 1 (Days 1–2): Environment Setup and Empty Game Screen**
  - Create the project folder, set up a virtual environment (`venv`), and install `pygame`.
  - Write `Settings` and start the main `while True` loop in `alien_invasion.py`.
  - **Checkpoint:** Running the program opens a game window with your chosen background color and closes cleanly when clicking `X` or pressing `Q`.
- **Phase 2 (Days 3–4): Spaceship and Smooth Movement Physics**
  - Write `Ship` and position it at the bottom-center (`midbottom`) of the screen.
  - Use `moving_right` and `moving_left` boolean flags for continuous movement while arrow keys are held.
  - **Checkpoint:** The ship moves smoothly left and right without exceeding the left (`rect.left > 0`) or right (`rect.right < screen_rect.right`) screen edges.
- **Phase 3 (Days 5–6): Firing and Memory Cleanup**
  - Create `Bullet` inheriting from `pygame.sprite.Sprite` and store active bullets in a `pygame.sprite.Group()`.
  - Enforce the maximum concurrent bullet limit (`bullets_allowed = 3`) when `Space` is pressed.
  - **Checkpoint:** Bullets fly upward from the center of the ship and are removed from the group once they pass the top edge (`bullet.rect.bottom <= 0`).
- **Phase 4 (Day 7): Refactoring, PEP 8, and Custom Theme**
  - Clean up `alien_invasion.py` by moving all event and screen update logic into `game_functions.py`.
  - Merge all team members' branches into `main` on GitHub and run final tests together.

### 3 Golden Rules from the Author

1. **Why `self.center` is needed:** In Pygame, `rect.centerx` only stores integers. Setting speed to `1.5` truncates the fractional part. Compute with `self.center = float(self.rect.centerx)` and assign `self.rect.centerx = self.center`.
2. **Removing items while iterating:** Removing elements directly from `bullets` inside a `for` loop causes bugs/errors in Python. Iterate over a copy instead: `for bullet in bullets.copy():`.
3. **PEP 8 and clean code:** Use `CamelCase` for classes (`Ship`, `Bullet`), `snake_case` for variables and methods (`update_bullets`), and include short docstrings under every class and method.

---

## 5. Creativity Requirement and Bonus Tasks ("Try It Yourself")

Instead of merely copying the book's code, demonstrate engineering initiative through the following requirements:

- **Mandatory Customization (Unique Theme):** Choose a distinct theme for your game (e.g., Submarine Defense, Cyber-Network Defender, Meteor Shower). Adapt the background color, window title, ship graphic, and bullet dimensions to match.
- **Bonus Task 1 — "Sideways Shooter" Mode (+5 Points):** Add a second mode or separate file where the ship sits on the left edge, moves up and down, and fires bullets rightward (`bullet.rect.x` increasing) that are removed past the right edge.
- **Bonus Task 2 — Turbo Speed or Sound Effects (+5 Points):** Add a "Turbo" mode doubling ship speed while `Shift` is held, or add sound effects on firing using `pygame.mixer`.

---

## 6. Git / GitHub Team Workflow and Submission Rules

Submit the project via a GitHub repository link. To ensure fair individual grading, follow these rules:

- Each team member must open a separate branch for their task (e.g., `feature/settings`, `feature/ship`, `feature/bullet`, `feature/game-functions`).
- Save each completed feature with small, meaningful commit messages (e.g., `Add Ship boundary checks` — avoid vague messages like `update` or `fix`).
- The repository must include `requirements.txt`, `.gitignore`, and a `README.md` explaining how to run the game.

---

## 7. Grading Rubric (100 Points)

Your project will be evaluated both as a team effort and by each student's individual contribution:

| Evaluation Criterion | Max Points | Expected Outcome & Verification Conditions |
| :--- | :---: | :--- |
| 1. Functional Completeness & Game Mechanics | 30 | Game runs without errors; smooth float-based left/right movement within bounds; limited firing with `Space`; off-screen bullets removed from memory; custom theme applied. |
| 2. Proper Application of OOP Principles | 25 | `Settings`, `Ship`, and `Bullet` built as separate classes; `Bullet` inherits properly from `Sprite` (`super().__init__()`); `ai_settings` and `screen` passed via composition. |
| 3. Code Quality, Refactoring & PEP 8 | 15 | Entry file stays clean with event/screen logic moved to `game_functions.py`; PEP 8 naming and docstrings followed. |
| 4. Teamwork & Git/GitHub Discipline | 15 | Real commit history on each member's branch; complete `requirements.txt`, `.gitignore`, and `README.md`. |
| 5. Individual Code Defense (Q&A) | 15 | Each student can explain their class and module interactions during review (e.g., *Why `self.center`?*, *Why `bullets.copy()`?*). |

Good luck! Remember: the best code is not only code that works, but code your teammates can easily read and understand.
````[cite: 6]
