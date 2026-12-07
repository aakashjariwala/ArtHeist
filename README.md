<div align="center">

<img src="AHLogo.png" alt="ArtHeist logo" width="120">

# ArtHeist

**A 2D platformer where a ninja sneaks through three levels of a museum, dodging guards to steal a painting from each. Built by a team of four in one weekend at DemonHacks 2020, in Python and Pygame.**

[Play it](#play-it) · [How it works](#how-it-works) · [Team](#team)

![Python](https://img.shields.io/badge/Python_3-3776AB?logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-2-1a7f37)
![DemonHacks 2020](https://img.shields.io/badge/DemonHacks-2020-8b5cf6)

<img src="docs/readme/hero.jpg" alt="Level three: a museum hall with floating platforms, three guards on patrol and the painting on the top right ledge" width="100%">

</div>

## What it is

You play a ninja breaking into a museum. Each level has one painting to grab, a few platforms to climb to reach it, and guards who pace back and forth. Touch a guard and you're sent back to the start, and the attempt counter goes up. Grab all three paintings and the game shows your time.

- **Three levels:** the street outside at night, the museum entrance, and a main hall with three guards.
- **Platforming:** gravity, jumping, and collision with every side of a platform, so you can land on one, bump your head under it or get stopped by its edge.
- **Score:** paintings stolen and attempts, always on screen, plus a finish time on the last screen.
- **Menu, tutorial, credits and a ninja picker** with five colors.

<p align="center">
  <img src="docs/readme/night.jpg" alt="Level one: the street at night, with a guard by a food cart and the painting on a rooftop ledge" width="49%">
  <img src="docs/readme/museum.jpg" alt="Level two: the museum entrance, with stepping platforms up to a guard on a long ledge" width="49%">
</p>

## Demo

<img src="docs/readme/demo.gif" alt="Gameplay at 3x speed: clearing the night level, the museum entrance and the main hall, ending on the Congrats screen" width="100%">

<sub>Cut from the team's own gameplay recording (<code>Gameplay.mkv</code>), sped up 3x.</sub>

## Play it

Needs Python 3 and Pygame.

```bash
pip install pygame
python main.py
```

| Key | Does |
|---|---|
| Left / Right arrows | Move |
| Space | Jump |

Click **Play!** on the menu to start. **Customization** lets you pick the ninja's color first.

<img src="docs/readme/menu.png" alt="The main menu: a paint palette with Play, Tutorial, Customization and Credits" width="60%">

## How it works

The game is one Pygame loop in `main.py`, with a class per kind of thing on screen.

| File | What it does |
|---|---|
| `main.py` | Builds the three levels (background, platforms, painting, guards), then runs the loop: menu, then whichever level the ninja is on, then the Congrats screen. |
| `player.py` | The ninja: arrow-key movement, jump and gravity, and collision against each platform's top, bottom and sides. |
| `enemy.py` | Guards that patrol between two x-positions at their own speed. Touching one resets the ninja and adds an attempt. |
| `level.py` | A level's background, ground height, platforms and painting. Platforms are invisible hitboxes lined up with the artwork. |
| `painting.py`, `score.py` | The painting you grab to finish a level, and the on-screen counters. |
| `menu.py`, `instructions.py`, `customization.py`, `credits.py` | The menu screens. |

The ninjas, guards, menu and logo were drawn by the team during the hackathon.

## Team

Built at DemonHacks 2020 by [Gideon Thomas](https://github.com/gthomas31), [Ramiz Arif](https://github.com/ramizarif), Sujal Timilsina and Aakash Jariwala. The original repo is [gthomas31/ArtHeist](https://github.com/gthomas31/ArtHeist).

I wrote the player and guard classes (movement, gravity, collision) and set up the levels in `main.py`.
