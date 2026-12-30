# Match Logger

## Program Description

Read your opponent's team on the team preview screen, then log the whole battle: every message, every Ability and item popup, every HP and status change, and the state of both teams at the start of each turn.

It works in Singles and Doubles. The program only watches the video feed. It does not press any buttons, so you can play while it runs. It stays on after a battle, and logs the next one from its team preview screen. Stop it when you are done playing.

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

The Pokémon with a `>` are on the field. The state also has, when they are known: conditions like confusion, the moves, items and Abilities that each Pokémon showed so far, the weather, the terrain, and effects like Trick Room, Tailwind or Stealth Rock.

An effect can have a number after it, like `Weather: snow 4/5`: it lasts 5 turns, and 4 are left with this one. The program reads it at the top left of the screen while you choose a move. The game shows the effects one after the other, about 3 seconds each. So if you play faster than that, some of them have no number.

`You have to choose the next Pokemon.` means that the game is waiting for you to send out another Pokémon in the middle of a turn: yours fainted, or it left the field, for example with U-turn or Emergency Exit. It isn't in the log when you switch from the menu instead of using a move.

## Settings

**Switch Settings:**

1. Screen size: Must be 100% within the Switch settings
2. [Switch 2: All HDR options must be disabled.](../NintendoSwitch/Switch2Notes.md#switch-2-hdr-may-be-problematic)

**Game Settings:**

1. In `Submenu` -> `Settings` -> `Battle`:
    - Display Battle Names: Off
    - Display Trainer Name: Off
2. In `Submenu` -> `Settings` -> `Account`: It is better to play in English, or in any other language with the Latin alphabet.

The program doesn't know nicknames. If Battle Names are on, it misses the messages about the Pokémon that have one.

**Program Settings:**

1. Video Resolution: 1080p or higher

## Instructions

1. Choose the language of your game in the program's options.
2. Start the program before you validate your team on the team preview screen.
3. To prepare for the battle, click the link in the program's options panel. It opens the [RotomLabs 6v6 Damage Calculator](https://rotomlabs.net/champions/damage-calculator/teams) against the opponent's team, like the [Opponent Team Reader](OpponentTeamReader.md) does.
4. Play your battle.
5. Start your next battle. The program is still running, so you only have to do steps 3 and 4 again.

A battle is only logged from its team preview screen. If you start the program after that, it waits for the next battle.

The log is in the program's log window. It is also saved in the `PokemonChampions-MatchLogs` folder, next to your `UserSettings` folder. There is one file per battle, and it is up to date even if you stop the program early.

## Options

### RotomLabs:

The link to the damage calculator, filled in when the program has read the opponent's team. It is empty before that. After the battle, it stays there until the next team preview screen.

### Game Language:

The language of the game. The program needs it to read the battle messages.

### Notifications:

- **Opponent Team:** Sent when the opponent's team is read, before the battle. It lists the team and has the link, with a screenshot of the team preview screen.
- **Match Log:** Sent when the battle is over. It has the opponent's team, the result, the number of turns, and the log file.
- **Program Error (Fatal):** Sent if the program fails.

## Notes

- **What it can know:** The program only knows what the game shows. Abilities and items are in the log once a battle message or a popup shows them. It doesn't apply the rules of the game: the state doesn't add up stat changes or layers of Spikes, and doesn't say if an item is gone or if an Ability was replaced. The messages about these are in the log.
- **Missed messages:** If something covers the text, like a Switch notification, that message is missing. HP, status and the Pokémon on the field are read again at the start of each turn.
- **Illusion:** The program doesn't handle it. A Zoroark is logged as the Pokémon that it looks like. When the illusion ends, the moves, HP, item and everything else that it showed until then stay on that Pokémon, and aren't moved to Zoroark.
- **HP when a Pokémon is sent out:** The game only shows its HP right before it changes. So until then, the log has the HP from when it was last seen, or 100% the first time. If it was healed in the meantime, for example by Regenerator, the log shows that as soon as the game does.
- **Rare effects:** These messages are in the log, but the state doesn't follow what they do: Baton Pass, Shed Tail, Ally Switch and Perish Song. A move that is called by another one, like Copycat or Metronome, or that is used after Transform, is listed as a move of that Pokémon.
- **Trapped Pokémon:** A Pokémon that is trapped or in love stays so in the state until it leaves the field or a message says that it ended, even if the Pokémon that did it is gone.

## Credits

- **Authors:** pifopi


<hr>

**Discord Server:** 

[<img src="https://canary.discordapp.com/api/guilds/695809740428673034/widget.png?style=banner2">](https://discord.gg/cQ4gWxN)
