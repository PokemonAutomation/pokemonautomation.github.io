# Slot Machine Farmer

## Program Description

Play the Celadon Game Corner slot machines in LeafGreen and win coins. The program reads the reels from video and times each button press so the reels stop on 7-7-7 whenever the spin allows it.

**This program is in beta and only supports LeafGreen.** It is listed under "Untested/Beta/WIP" in the FRLG programs list, which shows in beta builds.

<img src="images/SlotMachineFarmer.jpg">

### Misses are normal

Not every spin is a jackpot. When a spin starts, the game secretly decides whether it can win, and about half of all spins can't be won with any timing. Expect about 40% of spins to be 7-7-7 jackpots (300+ coins each), with losing streaks in between.

It comes out well ahead on average, about +125 coins per spin. From almost no coins to the 9,999 cap takes about 10 minutes (tested on Switch 2).

## Instructions

**Switch Settings:**

1. Screen size: Must be 100% within the Switch settings
2. [Switch 2: All HDR options must be disabled.](../NintendoSwitch/Switch2Notes.md#switch-2-hdr-may-be-problematic)

**Program Settings:**

1. Video Resolution: 1080p or higher
2. [Game Settings](FRLGSettings.md): default borders / Game Box

**Game Settings:**

1. Version: LeafGreen

**Other Setup:**

1. You have the Coin Case and at least 3 coins.
2. Avoid heavy CPU load on your PC while the program runs. It can throw off the press timing.

### Instructions

1. Go to the Celadon Game Corner and sit at any slot machine, so the reels are on screen and the game is waiting for a bet.
2. Start the program.
3. The first ~20 spins calibrate the press timing (Press Offset). A few misses while it settles are expected.

## Options

### Number of Spins:

Stop after this many spins. Zero runs until stopped or until the coin target below is reached.

### Starting Coins:

Your coins when starting. Only used for Stop at Coins (0 = unknown).

### Stop at Coins:

Stop once the estimated coin total reaches this. The Coin Case holds 9,999. Needs Starting Coins.

### Press Offset (ms):

Latency correction added to every press. Auto-calibration updates this and saves the learned value, so later runs start already calibrated.

### Auto-calibrate Press Offset:

Measure the press offset during the first spins, then keep checking it. Leave this on unless the offset is already stable for your setup.

### Fast Payout:

Press START after the win fanfare to pay out all coins at once, instead of waiting for them to count up.

### Save Debug Frames:

Save a screenshot of every reel stop to DebugDumps/. Only useful for troubleshooting; it uses a lot of disk space.

### Go Home when Done:

Go to the Switch Home to idle when finished.

## Credits

- **Author:** RidoKilos

<hr>

**Discord Server:** 

[<img src="https://canary.discordapp.com/api/guilds/695809740428673034/widget.png?style=banner2">](https://discord.gg/cQ4gWxN)
