# Game Settings (BDSP)

This is a list of global settings for Pokémon Brilliant Diamond/Shining Pearl. They apply to all the programs of this game.


## Menu Navigation Timings

### Overworld to Menu Delay:

Delay to bring up the menu when pressing X in the overworld.

### Menu to Overworld Delay:

Delay to go from menu back to overworld.

### Game to Home Delay:

Delay from pressing home to entering the Switch home menu.


## Start Game Timings

### Start Game Wait:

Wait this long for the game to load.

### Enter Game Mash:

Mash A for this long to enter the game.

### Enter Game Wait:

Wait this long for the game to enter the overworld.


## Box Timings

These are used by the egg programs.

### Box Scroll Delay:

Delay to move the cursor.

### Box Change Delay:

Delay to change boxes.

### Box Pickup/Drop Delay:

Delay to pickup/drop Pokémon.

### Menu To Pokémon Delay:

Delay to enter Pokémon menu.

### Pokémon to Box Delay:

Delay to enter box system.

### Box to Pokémon Delay:

Delay to exit box system.

### Pokémon to Menu Delay:

Delay to return to menu.


## Advanced Options

You should not need to touch these options.

### Shiny Threshold (overall):

Threshold to detect a shiny encounter.

### Shiny Threshold (left/right):

Threshold to detect a left/right shiny.

### Ball Sparkle Alpha, Star Sparkle Alpha, Shiny Dialog Alpha, Shiny Sound Alpha:

How much each sign of a shiny counts towards the thresholds above.

### Shiny Sound Threshold:

Maximum error coefficient to trigger a shiny detection. A higher value detects more sounds as shiny, including wrong ones.

### Shiny Sound Low Frequency (Hz):

High pass filter frequency for the shiny sound.


## RNG

### Blink tick length (seconds):

How often each character on screen rolls for a blink, used to time RNG presses. Change this only if attempts keep missing in the same direction: a little higher if they land early, a little lower if they land late.

### Press delay:

How long after the middle of a blink tick RNG presses are made. The game's ticks fall a little before the blinks show on screen, by an amount that depends on the capture setup. Change this only if attempts keep landing one tick early (raise it) or one tick late (lower it).


## RNG Debugging

These options are only shown in developer mode. They save files that help to find out why an RNG attempt failed.

### Save eye locator crops:

Save every picture used to find an eye from its blinks, in `DebugDumps/EyeLocator/`. This is about 30 small images per second for each eye, for up to a minute.

### Save blink recovery records:

Save what was measured during each state recovery, in `DebugDumps/BlinkRecovery/`. These files are small.

### Save blink watcher crops:

Also save every frame that was measured. This is about 60 small images per second for each eye, which is several hundred MB over a long attempt.


<hr>

**Discord Server:** 

[<img src="https://canary.discordapp.com/api/guilds/695809740428673034/widget.png?style=banner2">](https://discord.gg/cQ4gWxN)
