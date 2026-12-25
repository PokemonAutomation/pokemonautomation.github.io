# Hyperspace Hunter

**Related Programs:**

- [Fly Spot Reset](ShinyHunt-FlySpotReset.md)
- [Shuttle Run](ShinyHunt-ShuttleRun.md)
- [Hyperspace Legendary](ShinyHunt-HyperspaceLegendary.md)
- [Hyperspace Hunter](ShinyHunt-HyperspaceHunter.md) (this program)

## Program Description

Shiny hunt in a Hyperspace Wild Zone. There are two methods:

- **Fly Spot Reset:** Fast travel to the same spot again and again, to respawn the Pokémon around it. The program stops when it reaches one of the limits below.
- **Shuttle Run:** Run back and forth between two points. When it reaches one of the limits below, the program resets the game and starts again from your save.

> This program is only shown when the Computer Control program runs in developer mode.

## Settings

**Switch Settings:**

1. Screen size: Must be 100% within the Switch settings
2. [Switch 2: All HDR options must be disabled.](../NintendoSwitch/Switch2Notes.md#switch-2-hdr-may-be-problematic)
3. [Switch 2: The profile you are using must be the 1st (left-most) profile.](../NintendoSwitch/Switch2Notes.md#resetting-a-game-moves-the-cursor-to-the-1st-user-profile)

**Program Settings:**

1. Video Resolution: 720p or higher
2. Audio input is properly set up. Shinies are detected by their sound.

## Instructions

1. Use a donut with AT LEAST ONE flavor power. Otherwise the program cannot read the Calorie number correctly.
2. Enter the Hyperspace Wild Zone.
3. Go to your starting position:
    - **Fly Spot Reset:** Fast travel to the fly spot you want to use.
    - **Shuttle Run:** Stand at the start of your path, facing the direction to run. Save the game.
4. Start the program in game.

## Options

### Shiny Detected:

What to do when a shiny is heard.

### Hunt Method:

Fly Spot Reset or Shuttle Run. See above.

### Max Hyperspace Resets:

Stop after this many resets. 0 means no limit. With Shuttle Run, each run back and forth counts as one.

### Minimum Cal. allowed While Resetting in Hyperspace:

Stop when the Calorie number is at or below this value. Leave enough time to catch the shinies you find. The more stars, the faster the Calories burn:

| **Stars** | **Cal. per second** |
| --- | --- |
| 1 | 1 |
| 2 | 1.6 |
| 3 | 3.5 |
| 4 | 7.5 |
| 5 | 10 |

### Forward/Backward Run Time (Shuttle Run):

How long to run in each direction.

### Forward/Backward Run Roll Start (Shuttle Run):

Roll after running for this long, to cross a rooftop slope without losing speed. Set it to 0 if there is no slope. It cannot be longer than the run time.

### Shiny Check Run Time (Shuttle Run):

After reaching a limit, run forward for this much longer to listen for a shiny before resetting the game. 0 disables this.


<hr>

**Discord Server:** 

[<img src="https://canary.discordapp.com/api/guilds/695809740428673034/widget.png?style=banner2">](https://discord.gg/cQ4gWxN)
