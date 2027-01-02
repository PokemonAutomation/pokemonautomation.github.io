# Pokémon HOME - Box Sorter

---
## Program Description

Sort a consecutive range of Pokémon HOME boxes using rules such as National Dex number, level, or shininess. The program reads each occupied slot's summary, sorts the Pokémon across the selected boxes, and collects empty slots at the end. The sorter confirms the **Check Summary** selection before opening a summary. It confirms pickup when the hand appears at the source slot and placement when the arrow returns at the destination.

<img src="images/BoxSorter.png" alt="Pokémon HOME Box Sorter">

---
## Instructions

**Switch Settings**

1. Set the screen size to 100% in the Switch settings.
2. [Switch 2 users must disable HDR.](../NintendoSwitch/Switch2Notes.md#switch-2-hdr-may-be-problematic)

**Program Settings**

1. Use a video resolution of 720p or higher.
2. Use a controller with Wired or Wireless performance class.

### Before You Start

1. Open your Pokémon HOME boxes and go to the first box you want to sort.
2. Set **Home Language** to the language used in the app and choose your **Sort Order Rules**.
3. Start with one box and **Dry Run** enabled. Check the scanned and planned layouts in the JSON outputs.
4. Return to your starting box, set the full box count, turn off **Dry Run**, and start the program.

!!! tip "Sorting a living dex"
    Use [Box Sorter Living Dex](BoxSorterLivingDex.md) to place Pokémon into a template with reserved slots for missing species and forms.

---
## Options

### Box Settings

#### Number of Boxes to Sort

Choose 1 to 300 consecutive boxes, starting with the current box and moving to the right. The default is 1. The range must end by the last available box in your HOME account. The sorter can wrap around while traveling between positions.

#### Home Language

Select the language of the Pokémon HOME interface. The program uses this setting to read Nature and Ability on the summary screen. **Language of Origin** in the sort table uses the individual Pokémon's language tag.

### Sorting and Output

#### Sort Order Rules

Add at least one rule. The program applies the rows from top to bottom, using each later rule to break ties. For example, with **Dex Number** above **Shiny**, shiny Bulbasaur come before non-shiny Bulbasaur, and both come before Ivysaur. Check **Reverse** on a row to reverse that rule's order. Any ties left after the last rule are sorted by National Dex number.

| Rule | Default order |
| --- | --- |
| Dex Number | Lowest National Dex number first. |
| Level | Lowest level first. |
| Shiny | Shiny Pokémon first. |
| Gigantamax | Pokémon with the Gigantamax mark first. |
| Alpha | Alpha Pokémon first. |
| Ball Type | Alphabetical by Poké Ball name. |
| Gender (Male, Female, Genderless) | Male, then female, then genderless. |
| Nature | Alphabetical by nature. |
| Ability | Alphabetical by ability. |
| Origin Mark | Groups Pokémon by their origin mark. |
| Language of Origin | Groups Pokémon by their language tag. |

#### Fast Swaps

Leave this off to fill slots in order. This is the default and makes it easy to see how far the sorter got if you stop and resume.

Enable **Fast Swaps** to let the sorter fill slots out of order. It counts travel to each pickup and drop, including Box Spaces shortcuts, plus both Y presses. It uses the ordered route if that takes fewer presses. With **Dry Run** enabled, the log shows the estimated press counts for both methods.

#### Output File

Set the base name for the JSON exports. The default, `box_order`, produces `box_order.json` for the scanned layout and `box_order-sorted.json` for the planned layout.

#### Dry Run

Scan the boxes and write both JSON files while leaving the Pokémon in place.

#### Verify Sort (Developer Mode)

Rescan the selected boxes after sorting and compare each slot with the planned layout. The program logs every mismatch and reports an error after the scan. Dry Run skips verification.

#### Notifications

Configure the notification sent when the program finishes.

---
## Credits

- **Author** Prismillon
- **Maintainer** dolphincurry/Dalton-V

<hr>

**Discord Server**

[<img src="https://canary.discordapp.com/api/guilds/695809740428673034/widget.png?style=banner2">](https://discord.gg/cQ4gWxN)
