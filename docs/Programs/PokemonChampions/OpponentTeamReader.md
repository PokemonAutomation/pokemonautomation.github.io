# Opponent Team Reader

## Program Description

Read your opponent's team on the team preview screen of a battle, and open a 6v6 damage calculator of your team against it in your browser.

The program reads the 6 Pokémon shown on the right side of the team preview screen, from the video feed. It does not press any buttons, so you can keep picking your Pokémon while it runs. It reads a single frame and finishes right away.

<img src="images/TeamPreview.jpg">

When it is done, it shows a link in the program's options panel. The link opens the [RotomLabs 6v6 Damage Calculator](https://rotomlabs.net/champions/damage-calculator/teams) with the opponent's team and the battle format (Singles or Doubles) already filled in. It guesses each opponent's set from ranked usage, shows who moves first, and warns about Focus Sash.

## Settings

**Switch Settings:**

1. Screen size: Must be 100% within the Switch settings
2. [Switch 2: All HDR options must be disabled.](../NintendoSwitch/Switch2Notes.md#switch-2-hdr-may-be-problematic)

**Program Settings:**

1. Video Resolution: 1080p or higher

## Instructions

1. Start a battle and wait for the team preview screen, where you select the Pokémon to send into battle.
2. Start the program.
3. Click the link in the program's options panel to open the calculator in your browser.
4. The first time, paste your own team into the calculator (Pokémon Showdown format). The site remembers it in your browser.

Run the program again for each battle. It clears the link of the last battle when it starts.

## Options

### RotomLabs:

The link to the damage calculator, filled in when the program finishes. It is empty before the first run.

### Notifications:

- **Opponent Team:** Sent when the program finishes. It lists the opponent's team and has the link, with a screenshot of the team preview screen.
- **Program Error (Fatal):** Sent if the program fails, for example when it is started on the wrong screen.

## Notes

- **Unknown Pokémon:** A Pokémon the program can't recognize is listed as "(unknown)" and left out of the link. If no Pokémon is recognized at all, the program stops with an error: check that you started it on the team preview screen.
- **Singles or Doubles:** The program reads the format from the number of Pokémon to select (3 or 4) on the button below your team. If it can't read it, the link leaves the format out: choose it on the site.
- **Shiny Pokémon** are read as their normal form.
- **Mega Evolution:** The team preview shows the Pokémon before it Mega Evolves. RotomLabs guesses whether it holds a Mega Stone from ranked usage.
- **Forms:** Regional forms and forms that change battles (like Rotom's forms) are read exactly. RotomLabs loads forms that only change the look (like Vivillon's patterns) as one form of the species, which battles the same.
- **New Pokémon:** After a game update adds new Pokémon or forms, the program may not recognize them until it is updated too.

## Credits

- **Authors:** pifopi


<hr>

**Discord Server:** 

[<img src="https://canary.discordapp.com/api/guilds/695809740428673034/widget.png?style=banner2">](https://discord.gg/cQ4gWxN)
