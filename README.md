<img src="assets/header.svg" alt="Alien Invasion. An arcade shooter built with Pygame." width="100%">

An arcade shooter where you defend the bottom of the screen from a descending alien fleet. Each level is faster than the last. It follows the Alien Invasion project from the book *Python Crash Course*.

## Play it

```bash
git clone https://github.com/Jaideep0/ALienInvasion.git
cd ALienInvasion
pip install pygame
python3 alien_invasion.py
```

The game opens in full screen. Click **Play** to start.

| Key | Action |
| :-- | :-- |
| `←` `→` | Move the ship |
| `Space` | Fire, with up to three bullets on screen |
| `Q` | Quit |

## How it works

| File | What it does |
| :-- | :-- |
| `alien_invasion.py` | The main game: input, levels and collisions |
| `ship.py`, `alien.py`, `bullet.py` | The things that move |
| `settings.py` | Speeds, limits and points in one place |
| `game_stats.py`, `scoreboard.py` | Score, level and lives |
| `button.py` | The Play button |

Clearing a fleet makes everything 10% faster and raises the points for each alien by half.

## What I practised

* Working with Pygame sprites and groups
* Keeping settings in one place so the game is easy to tune
