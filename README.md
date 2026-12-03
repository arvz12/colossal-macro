# Colossal Macro - v1.3 (beta)

Grind macro for **Attack on Titan Revolution** (Roblox), built for Colossal users. Windows app (one `.exe`, nothing to install).

**Download:** the exe is on the [Releases](../../releases) page. How to use it: [HOW TO USE.txt](HOW%20TO%20USE.txt) (also inside the app: Guide).

**Discord:** [join the Colossal Macro server](https://discord.gg/j2C5R3QBXk) for updates, help and support tickets.

## What it does
- **Build optimiser:** pick Shifter, Thunder Spear or ODM - it reads your perks and memories off the game's menus and shows the best build you can equip, slot by slot, plus the 3 upgrades that would make it strongest.
- Routines: Blood Awakening (Colossal), Shiki, Universal (thunder spears), Female Raid - and **Custom**: record one mission of your own and the macro plays it back every mission (with retry, loot, Discord, failsafe and reconnect).
- Smart waits: sees when you're shifted and when the shifted ability 4 has gone off, instead of fixed waits.
- Speed finder: tests shorter dash / strafe times and keeps only what is really faster.
- Reads the result and loot on every end screen; stats, run history, per-step times and an analytics page.
- Reads the gold and EXP each run gives - per hour on the Loot page and in Discord.
- Discord webhook / bot (messages, stats graph, remote commands), auto-reconnect (to your private server if you like; also when the game freezes or too many runs fail in a row), session limits.
- Tells you when a new version (or a fixed exe) is out.
- Works fullscreen or windowed; themes and accent colour.
- **Feedback** button: report a bug or an idea - it opens a filled-in [issue](../../issues) here (optionally with your activity log, Windows name and links taken out).

## Builds and skill layouts
Put your skills on these keys (or change the keys in the app: Settings > Keybinds). Each picture shows the human bar (killing titans) and the bar once you've shifted. For every routine avoid the perks **Adaptation**, **Tatsujin** and **Wings of Freedom**, and the **Flashsteps** memory.

No **Feathered Bicorn**? Turn on **Settings > Timings > Shared > No Feathered Bicorn** (off unless you turn it on): Blood Awakening, Shiki and Universal then look up right before the opening dash so it still reaches the titans. Look up amount on the same page sets how far.

### Blood Awakening
![Blood Awakening skill layout](assets/layouts/blood.png)
- **Family:** any (Shiki for luck, Fritz for extra gems)
- **Perks:** Warchief or Stormwrath, Immortal, Founder's Blessing or Avatar of Ymir, Munition Masters
- **Artifacts:** Colossal Scars and Cloak, both with Shifter Dmg%
- **Memories:** Blood Awakening (required); optional: any legendary memory or memories that add damage

### Shiki
![Shiki skill layout](assets/layouts/shiki.png)
- **Family:** Shiki - skill tree right, right, left
- **Perks:** Kengo or Godforged, Immortal, Founder's Blessing or Avatar of Ymir, Munition Masters - you need **Godforged or Avatar of Ymir**
- **Artifacts:** Colossal Scars and Cloak, both with TS Dmg%
- **Memories:** **Apotheosis** and **Afterimages** (both required); optional: any legendary memory or memories that add damage

### Universal (thunder spears)
![Universal skill layout](assets/layouts/universal.png)
- **Family:** Fritz, or Reiss, or any other - skill tree right, right, left (don't unlock the skill tree for the Fritz family)
- **Perks:** Kengo or Godforged, Immortal, Founder's Blessing or Avatar of Ymir, Munition Masters - you need **Godforged or Avatar of Ymir**
- **Artifacts:** Colossal Scars and Cloak, both with TS Dmg%
- **Memories:** **Apotheosis** and **Afterimages** (both required); optional: any legendary memory or memories that add damage

### Universal - Rage preset (more damage, no Avatar of Ymir needed)
![Universal Rage skill layout](assets/layouts/universal_rage.png)
- **Turn it on:** in the app, Settings > Timings > Universal > **Rage preset** (Normal preset switches back)
- **Key 2:** Order: Rage instead of Order: Advance; the rest of the sequence is the same
- **Perks:** Kengo or Godforged, Immortal, Founder's Blessing, Munition Masters - Avatar of Ymir not needed
- **Memories:** **Apotheosis** (required); optional: Afterimages, any legendary memory or memories that add damage
- The Order: Rage icon is built in - nothing to capture

### Female Raid
![Female Raid skill layout](assets/layouts/female.png)
- **Family:** Fritz - skill tree right, right, left; capstone, capstone, no capstone
- **Perks (all required):** Stormwrath, Avatar of Ymir, 15th Commander, Immortal, Font of Inspiration - don't take Adaptation (the failsafe needs it off)
- **Artifacts:** Colossal Scars and Scorched Cloak, both with Shifter Dmg%
- **Memories (all required):** Blood Awakening, Divine Decree, Sparks of Black, Shatterpoint, Elementalist or Tactician

## Build it yourself
Needs Python 3 on Windows:

```
python -m pip install pyinstaller opencv-python numpy pillow winrt-runtime winrt-Windows.Media.Ocr winrt-Windows.Graphics.Imaging winrt-Windows.Storage.Streams winrt-Windows.Foundation winrt-Windows.Foundation.Collections winrt-Windows.Globalization
build.bat
```

The exe ends up in `dist\`.

## Note
The macro only presses keys and clicks; it doesn't touch game files. Macros may still be against a game's rules - use it at your own risk.
