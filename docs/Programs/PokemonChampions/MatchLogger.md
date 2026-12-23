# Match Logger

## Program Description

Read your opponent's team on the team preview screen, then log the whole battle: every message, every Ability and item popup, every HP and status change, and the state of both teams at the start of each turn.

It works in Singles and Doubles. The program only watches the video feed. It does not press any buttons, so you can play while it runs. It stops by itself when the battle is over.

Here is what a log looks like:

```
Your Chesnaught: 147/195 (75%), paralysis
Opponent's Wash Rotom: 100%
===== Turn 1 =====
Weather: none | Terrain: none
Your side:
  > Chesnaught: 147/195 (75%), paralysis
Opponent's side:
  > Wash Rotom: 100%
    Garchomp: not seen yet
```

The Pokémon with a `>` are on the field. The state also has, when they are known: stat changes, conditions like confusion, the moves that were used, the item, the Ability, the weather, the terrain, and effects like Trick Room, Tailwind or Stealth Rock.

An effect can have a number after it, like `Weather: snow 4/5`: it lasts 5 turns, and 4 are left with this one. The program reads it at the top left of the screen while you choose a move. The game shows the effects one after the other, about 3 seconds each. So if you play faster than that, some of them have no number.

## Settings

**Switch Settings:**

1. Screen size: Must be 100% within the Switch settings
2. [Switch 2: All HDR options must be disabled.](../NintendoSwitch/Switch2Notes.md#switch-2-hdr-may-be-problematic)

**Program Settings:**

1. Video Resolution: 1080p or higher

## Instructions

1. Choose the language of your game in the program's options.
2. Start the program before the team preview screen, or while it is on the screen.
3. To prepare for the battle, click the link in the program's options panel. It opens the [RotomLabs 6v6 Damage Calculator](https://rotomlabs.net/champions/damage-calculator/teams) against the opponent's team, like the [Opponent Team Reader](OpponentTeamReader.md) does.
4. Play your battle.

Run the program again for each battle. If you start it after the team preview, the log doesn't have the opponent's team. If you start it during the battle, it logs the rest of the battle and counts the turns from there. It doesn't know what happened before, like a stat change. It only knows about the weather, the terrain and the other effects on the field or on your side once the game shows them at the top left of the screen.

The log is in the program's log window. It is also saved in the `PokemonChampions-MatchLogs` folder, next to your `UserSettings` folder. There is one file per battle, and it is up to date even if you stop the program early.

## Options

### RotomLabs:

The link to the damage calculator, filled in when the program has read the opponent's team. It is empty before that, or if you started the program during the battle.

### Game Language:

The language of the game. The program needs it to read the battle messages.

### Notifications:

- **Opponent Team:** Sent when the opponent's team is read, before the battle. It lists the team and has the link, with a screenshot of the team preview screen.
- **Match Log:** Sent when the battle is over. It has the opponent's team, the result, the number of turns, and the log file.
- **Program Error (Fatal):** Sent if the program fails.

## Notes

- **What it can know:** The program only knows what the game shows. Abilities and items are in the log once a battle message or a popup shows them.
- **Nicknames:** A Pokémon with a nickname is linked to its species when its HP bar is on the screen. Until then, the log only has the nickname.
- **Missed messages:** If something covers the text, like a Switch notification, that message is missing. HP, status and the Pokémon on the field are read again at the start of each turn. Stat changes can't be, so they can be wrong after a missed message.
- **Illusion:** A Zoroark is logged as the Pokémon that it looks like.
- **Doubles:** Some messages don't say which Pokémon is the target, like the ones of Trick, Power Swap and Guard Swap. The state is not updated for that target.

## Credits

- **Authors:** pifopi


<hr>

**Discord Server:** 

[<img src="https://canary.discordapp.com/api/guilds/695809740428673034/widget.png?style=banner2">](https://discord.gg/cQ4gWxN)
