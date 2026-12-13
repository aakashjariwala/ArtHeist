<div align="center">

<img src="AHLogo.png" alt="ArtHeist logo" width="110">

# ArtHeist

**A 2D platformer where a ninja sneaks through three levels of a museum and steals a painting from each. Four of us built it in one weekend at DemonHacks 2020.**

[Play it](#play-it) · [How it works](#how-it-works) · [Team](#team)

![Python 3](https://img.shields.io/badge/Python_3-3776AB?logo=python&logoColor=white)
![Pygame 2](https://img.shields.io/badge/Pygame-2-1a7f37)
![DemonHacks 2020](https://img.shields.io/badge/DemonHacks-2020-8b5cf6)

<img src="docs/readme/hero.png" alt="Level one: a green ninja jumps over a guard on a city street at night, with a painting on the ledge ahead" width="100%">

</div>

## Why

The hackathon's theme was art, so we made a game about stealing it. We drew the ninjas, the guards and the menu by hand on a tablet. Only the level backgrounds aren't ours.

## Demo

<picture>
  <source type="image/avif" srcset="docs/readme/demo.avif">
  <img src="docs/readme/demo.webp" alt="A full playthrough: the ninja walks into a guard and starts over, then jumps past the guards on all three levels, takes each painting and reaches the Congrats screen" width="100%">
</picture>

<sub>The real game, played by a script that found the key presses for each level. Our own recording from the hackathon is in <a href="Gameplay.mkv"><code>Gameplay.mkv</code></a>.</sub>

## What's in it

**Three levels.** A street at night, the museum entrance, then a hall with three guards and ten platforms. One painting to take in each.

<img src="docs/readme/feature-level.png" alt="Level three: the ninja jumps toward a ledge with a painting and a guard. Labels: 'Grab this to finish the level' and 'Guards pace back and forth'" width="100%">

**One touch and you're back at the start.** The screen counts paintings stolen and attempts, and the last screen shows your time.

**Pick your ninja.** Five colors, plus a tutorial and credits, all from a paint palette menu.

<p align="center">
  <img src="docs/readme/picker.png" alt="The ninja picker: red, light blue, green, pink and blue ninjas on a picture frame" width="55%">
</p>

## Play it

You need Python 3.6 to 3.13. The version of Pygame it uses has no ready-made build for 3.14.

```bash
git clone https://github.com/aakashjariwala/ArtHeist.git
cd ArtHeist
python3 -m pip install -r requirements.txt
python3 main.py
```

Click **Play!** to start. No accounts or setup.

| Key | Does |
|---|---|
| Left / Right arrows | Move |
| Space | Jump |

To get back to the menu from the tutorial or credits, close that window. In the ninja picker, click a ninja.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/architecture-dark.svg">
  <img src="docs/readme/architecture-light.svg" alt="How the parts connect: the game loop in main.py runs the menu screens, the ninja, the level and the guards. The ninja lands on and bumps into the level's platforms. Touching a guard sends the ninja back and adds an attempt; taking the painting adds to the score and opens the next level.">
</picture>

There's one loop in `main.py` and a class for each kind of thing on screen. The platforms you see are part of the background picture. What you stand on is an invisible box lined up with it:

<img src="docs/readme/feature-boxes.png" alt="Level two with the game's collision boxes drawn in: blue on platforms, green on the ninja, red on the guard. Labels: 'Boxes touch: start over' and 'Platforms are invisible boxes'" width="100%">

| File | What it does |
|---|---|
| `main.py` | Places every platform, painting and guard, then runs the loop: menu, levels, Congrats screen |
| `player.py` | The ninja: arrow keys, jump, gravity, and hitting a platform's top, bottom or sides |
| `enemy.py` | Guards that walk between two points, each at its own speed |
| `level.py`, `painting.py` | A level's background, ground and platforms, and the painting that ends it |
| `score.py` | Paintings stolen and attempts |
| `menu.py`, `instructions.py`, `customization.py`, `credits.py` | The menu screens |

## What was hard

- **Collisions.** Landing on a platform, bumping your head on it and being stopped by its side are three different checks, and they can all be true near a corner. The commits show three of us on it from about 7 to 11 that Saturday night.
- **Four people, one game.** We split the work into art, movement, menus and how things touch, then merged. When something blocked us, we put the code on one screen and walked through it as a group.
- **Making it beatable.** We asked someone who hadn't worked on it to play, and fixed what they ran into.

## Limits and what we'd do next

It's a finished hackathon project, and the game code is as we left it apart from one crash fix on the last screen.

- The loop has no speed limit, so the game runs faster on a faster computer.
- There's no restart: after the Congrats screen, close the window and run it again.
- It has no automated tests.

Our list at the end of the weekend: more levels, smoother gravity, a star rating from time and attempts, walking animations, and two players.

## Team

Built at DemonHacks 2020 by four students. Who did what, from the commit history:

- **[Gideon Thomas](https://github.com/gthomas31):** the level system, all three finished levels, final collisions, paintings, score and timer.
- **[Aakash Jariwala](https://github.com/aakashjariwala):** the first game loop, and the first version of the ninja and guards: movement, gravity and platform collisions.
- **[Ramiz Arif](https://github.com/ramizarif):** menu, tutorial, ninja picker and the first hitboxes.
- **Sujal Timilsina:** part of the team at the hackathon.

This is my fork. The original is [gthomas31/ArtHeist](https://github.com/gthomas31/ArtHeist), and I've since added this README and the crash fix.
