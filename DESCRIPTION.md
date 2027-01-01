![ForeverMeter — Threat, damage and healing that keep updating in combat](https://raw.githubusercontent.com/dldvlpr-addons-wow/threatMeter/main/images/banner.png)

**10 modes · up to 4 windows · 8 themes · 11 languages**

### Pull the boss. Watch the bars move.

**ForeverMeter** shows who deals the damage, who keeps the group alive and who is about to pull aggro, while the fight is still going on.

WoW Forever looks like Classic, but it runs on the modern game engine, which forbids the combat log to addons. ForeverMeter reads Blizzard's own server-side meter and the game's threat API instead.

![Damage, healing and threat windows during a boss fight](https://raw.githubusercontent.com/dldvlpr-addons-wow/threatMeter/main/images/boss-fight.png)

[![Wiki](https://img.shields.io/badge/Wiki-2ea44f?style=for-the-badge&logo=readthedocs&logoColor=white)](https://github.com/dldvlpr-addons-wow/threatMeter/tree/main/wiki) [![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/EyYpyMq2km) [![MuscaLab](https://img.shields.io/badge/MuscaLab-1f6feb?style=for-the-badge&logo=googlechrome&logoColor=white)](https://muscalab.com/addons/forever-meter) [![Buy me a coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/dldvlpr)

## Know before you pull aggro

![The threat window: the tank's bar in red, the other players below](https://raw.githubusercontent.com/dldvlpr-addons-wow/threatMeter/main/images/threat.png)

Your bar glows and a sound plays when your threat passes the threshold you choose. When the game hides a boss's threat numbers, each bar shows your status instead: aggro, insecure aggro or above the tank.

| Your role | Modes to try |
| :--- | :--- |
| **Tank** | Threat, damage taken, avoidable damage taken |
| **Healer** | Healing, absorbs, dispels, deaths |
| **Damage dealer** | Damage, threat, interrupts, enemy damage taken |

## After the fight, see what happened

Choose **Table** in a window's menu, then click a player's bar.

![The breakdown table: each spell with its total, per second value and share](https://raw.githubusercontent.com/dldvlpr-addons-wow/threatMeter/main/images/table-spells.png)

- **Spells** — Total, per second, share and overkill. For your own spells: casts, average per cast and casts per minute.
- **Damage taken** — Who hit the player, with which spells, and which ones are avoidable or deadly.
- **Death** — The last hits before a death, one by one.
- **Timeline** — Your casts, the encounter and group deaths on one time axis.
- **Compare** — This fight against an earlier one, spell by spell, with the change in %.

![The timeline: casts, channels and deaths along the fight](https://raw.githubusercontent.com/dldvlpr-addons-wow/threatMeter/main/images/table-timeline.png)

*At the end of each fight, ForeverMeter sends your casts to your group. Select another player who uses ForeverMeter to see theirs.*

![The death recap, hit by hit](https://raw.githubusercontent.com/dldvlpr-addons-wow/threatMeter/main/images/table-death.png)

## Make it yours

![The same window in the eight themes](https://raw.githubusercontent.com/dldvlpr-addons-wow/threatMeter/main/images/themes.png)

Start with one of eight themes, then change the bar texture, font, colours, border, spacing and opacity. Each window keeps its own mode, fight, size and bar colour, and windows snap to each other.

> **Try it without a fight**
> Type `/fm test` to fill your windows with sample bars, then `/fm options` to change the look.

Prefer something smaller? Show only your own bar, or a single big number as a plain DPS counter.

## There when you need it

**New in 1.19: each window can have its own hiding rules.** Keep threat for dungeons, or clear the screen in battlegrounds.

![The Hide this window menu and its contexts](https://raw.githubusercontent.com/dldvlpr-addons-wow/threatMeter/main/images/hide-this-window.png)

- **Choose when** — In combat, out of combat, alone, in a group, outside instances, in dungeons, raids, battlegrounds or arenas.
- **Choose how** — Hide the window completely, or fade it to 25, 50 or 75%.
- **Battlegrounds in one click** — One option hides every window there and brings them back when you leave.

The out of combat rules wait 10 seconds after a fight, so you have time to read the result.

**Share the result.** Send the top lines or a death recap to party, raid, instance, guild, say or a whisper, or copy them as text for Discord.

## Your first steps

1. Install ForeverMeter, then **restart the game**. New textures and fonts load only at startup.
2. A window opens when you log in. Click **Menu** or right-click the title to pick a mode and a fight.
3. Click the gear or type **`/fm options`** to change the look. **`/fm`** lists every command.

### A few things worth knowing

- **In combat**, the game lets addons show names and amounts, not compare or add them. Bars keep the game's order. Percentages, the breakdown and the table fill in once combat ends.
- **Hits and critical hits per spell** are not available: the game gives addons one total per spell.
- **The timeline** shows casts, not damage, because the game gives no timestamps for damage.
- **Some bosses** hide the threat status too. The window then says "unavailable" instead of showing a wrong number.
- **A report** that contains a name hidden by the game stays in your own chat window.
- **The options panel** cannot open during combat. It opens as soon as combat ends.
- **Updating?** Type `/reload`. Your windows and settings are kept. If a texture or font is missing, restart the game.

## Tell us about your best pull

**Beat your record, or found a bug?** [Join us on Discord](https://discord.gg/EyYpyMq2km). Your ideas help decide what comes next.

[Wiki](https://github.com/dldvlpr-addons-wow/threatMeter/tree/main/wiki) · [Changelog](https://github.com/dldvlpr-addons-wow/threatMeter/blob/main/CHANGELOG.md) · [Report a bug](https://github.com/dldvlpr-addons-wow/threatMeter/issues) · [Buy me a coffee](https://buymeacoffee.com/dldvlpr)

---

ForeverMeter © 2026 dldvlpr. Licensed under the GNU GPL v3 or later, without warranty. The license is included in the download. Bundled fonts are under the SIL Open Font License 1.1.

ForeverMeter is not affiliated with or endorsed by Blizzard Entertainment. World of Warcraft and WoW Forever are trademarks of Blizzard Entertainment, Inc.
