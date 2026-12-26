# RatMineSweeper

A desktop Minesweeper game built with **Java Swing**, structured around the **MVC** architectural pattern. Beyond the classic gameplay, it introduces a custom **"Rat" mode** featuring toroidal wrap-around grids, multi-mine cells, and an integrated pathfinding helper.

![Gameplay Screenshot](gameplay.png)

## Features

* **Two Game Modes:**
  * **Classic Mode:** Traditional Minesweeper rules across multiple difficulty levels.
  * **Rat Mode:** Enhanced mechanics with **toroidal grid wrap-around** (opposite edges connect for neighbor calculations) and **multi-mine cells** (single, double, and triple mines).
* **Smart Pathfinding Helper:** Shortest-path helper logic where the rat moves step-by-step toward a selected target cell, automatically revealing safe tiles and flagging detected mines.
* **Persistent Leaderboard:** High scores saved and loaded via Java binary serialization.
* **Automated Testing:** Covered by modular **JUnit** test suites.

## Tech Stack

* **Language:** Java
* **GUI:** Java Swing
* **Testing:** JUnit
* **Persistence:** Java Binary Serialization

## Getting Started

### Prerequisites
* Java Development Kit (**JDK 17+** recommended)
* IDE (IntelliJ IDEA, Eclipse, or VS Code) or terminal

### Run Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/balzs09/RatMinesweeper-prog3-hf.git
   ```
2. Open the project in your IDE and run the `Main` class (`src/main/java/com/example/Main.java`).

## Running Tests
Run the JUnit test suites directly from your IDE's test runner.

## Inspiration
Inspired by the Minesweeper variant featured on https://heptaveegesimal.com/2018/advent-calendar/ on day 18.

