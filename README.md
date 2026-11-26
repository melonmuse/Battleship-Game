# Naval Fleet Battle System

**A two-player console Battleship game in Java, with rocks that block shots, ship types with special abilities, and per-player statistics.**



https://github.com/user-attachments/assets/256bdbc1-d410-43b5-a6fb-7e7b2540e000




## Overview
This team project for CSC301 builds a Battleship game around clean object-oriented design. Each ship type is a subclass with its own special ability, and the arena validates every placement and shot. Rocks on the grid block shots, which adds strategy that classic Battleship doesn't have.

## Highlights
- **10×10 arena** that shows water, rocks, ships, hits, and misses.
- **Preset or randomly generated arenas**, with rocks placed so they never overlap.
- **Placement validation:** ships can't go off the grid, on rocks, or on top of other ships.
- **Clear shot results:** `HIT`, `MISS`, `SUNK`, `BLOCKED`, `ALREADY SHOT`, or `INVALID`.
- **Ship hierarchy:** an abstract `Ship` with subclasses that override what happens when they are hit.
- **Player statistics:** shots fired, hits, misses, ships sunk, ships remaining, wins and losses, and accuracy.

## My Role
I was responsible for the `Player` and `Game` classes:
- `Player` manages a player's fleet, records every shot (rejecting duplicates), tracks all statistics, works out accuracy, and checks whether the fleet has been destroyed.
- `Game` handles player registration, arena selection, building each fleet, and the final statistics report.

## Skills Demonstrated
- Abstraction and polymorphism through an abstract `Ship` with abstract special-ability hooks
- Encapsulation: ships return defensive copies of their positions
- Input and state validation for grid-based games
- Dividing class responsibilities across a three-person team

## Tech Stack
Java · console I/O

## Getting Started
**Prerequisites:** a Java Development Kit (JDK)

```bash
git clone https://github.com/melonmuse/Battleship-Game.git
cd Battleship-Game
javac *.java
java Main
```
Enter both players' names, choose a preset (`1`) or random (`2`) arena, then take turns firing at a row and column (0–9).

## Testing
- [ ] Place a ship off the grid, on a rock, or on top of another ship. Each placement should be rejected.
- [ ] Fire outside the grid (`INVALID`), at the same cell twice (`ALREADY SHOT`), and at a rock (`BLOCKED`).
- [ ] Sink a ship. The shot should return `SUNK`, and the "ships remaining" count should go down.
- [ ] Accuracy should equal hits ÷ shots fired × 100.

## Team
- **Abeer Abu Shiekah**: Player and Game classes
- **Qmasha Almansoori**
- **[Team member 3]**
