# Minesweeper

Minesweeper in Python, made as the final project for the Elementary Programming course at the University of Oulu (2024). You use the menu in the terminal and play the game in a graphics window drawn with the course's `sweeperlib` library.

![Screenshot of a game](docs/screenshot.png)

## Features

- Menu in the terminal: new game, view statistics, quit
- Default 10 × 10 field with 15 mines, or choose your own size (2–60 per side) and mine count
- Left click to open a tile, right click to place or remove a flag
- Opening an empty tile automatically opens the empty area around it (flood fill)
- Detects wins and losses
- Saves statistics for the last game to `statistics.txt`: date, result, mines left, number of turns and how long the game took

## How to run

Files necessary are Python 3 and `pyglet` (used by `sweeperlib`).

```
pip install pyglet
python minesweeper.py
```

`sweeperlib.py` and the `sprites` folder need to be in the same folder as the game.

## Known limitations

- You have to close the game window yourself after each game to get back to the menu.
- Statistics are overwritten every game, so only the latest game is saved.
- The first click can hit a mine.
