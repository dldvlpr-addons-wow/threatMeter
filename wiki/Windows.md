# Windows

[Home](README.md) · [Getting Started](Getting-Started.md) · [Windows](Windows.md) · [Modes and Sessions](Modes-and-Sessions.md) · [Commands](Commands.md) · [FAQ](FAQ.md)

## Several windows
You can open up to 4 windows. Each one keeps its own mode, session, position and size,
so you can show damage and healing side by side.

- Menu → **New window** / **Close this window**
- Or `/fm windows <1-4>`

A new window takes the size and lock state of the window it comes from. It attaches to the first free side
of that window (below, right, above, left), without going off screen or covering another window.
When there is no room, it opens near the center of the screen.

## DPS display and display options
- Menu → Display → **DPS**: damage with the per second value only. Choosing another display gives the window back the shared bar text.
- Bar text: the **Bar text** entries of a window menu (total, per second, percent) apply to that window only.
  The options panel sets the shared value, used by windows without their own (the DPS display sets its own).
- **My bar only**: one row, your own bar with your rank. The bottom grips then change the width only.
- **No title bar**: the window has no title. Right-click the window or a bar to open its menu.
  To move the window, turn the title bar back on first.
- **Big number**: your own value in large text, without bars (threat mode: your threat percent).
  Combine it with **DPS** and **No title bar** for a plain DPS counter.
- **Minimize**: only the title bar stays. Also the button left of the gear in the title bar. No effect without a title bar.
- In combat, totals are abbreviated by the game (`12K`).

## Hide a window by context
- Window menu → **Hide this window**: tick one or more contexts. The window hides as soon as one of them applies, and comes back when none does.
  The other windows do not change.
- Contexts: in combat, out of combat, out of combat in an instance, not in a group, in a group, outside instances,
  in dungeons (scenarios included), in raids, in battlegrounds, in arenas.
- To show a window in one place only, tick all the other places. Example for raids only: outside instances, dungeons, battlegrounds, arenas.
- **Hide completely** or **Fade to 25, 50 or 75%**: a faded window stays readable and clickable.
- The out of combat rules wait 10 seconds after a fight, so you can read the result.
- When its rules hide the window you are setting up, the chat gives the command that removes them: `/fm hidewhen clear <N>`.
- `/fm toggle` shows windows hidden by their rules when no other window can be shown. They stay until you leave that context.
- The **Visibility** options of the panel apply to all windows, on top of these rules, and always hide completely.

## Send to chat
- Window menu → **Send to chat**: sends the lines of this window to the chat you pick, with 3, 5 or 10 lines.
  To whisper a player, use `/fm report [N] whisper <name>` (first window only).

## Bar colour
- Window menu → **Bar colour**: class colour (default) or a colour from the colour picker. Each window keeps its own.

## Enemy damage taken filter
- In an **Enemy damage taken** window, the window menu filters the enemies: all enemies, **Elites and bosses**, or **Bosses only**.

## Snapping
- Drop a window against the edge of another one to snap it. It then follows that window's moves and size.
- Drag it away to detach it.

## Size
- Drag the grip in the bottom-right or bottom-left corner to change the width and the number of rows of that window.
  With the left grip, the right edge stays in place.
- `/fm rows <n>` (1 to 40) and `/fm width <px>` (150 to 600) set a shared size for all windows and clear per-window sizes.
- `/fm scale <x>` (0.5 to 2) scales every window.
- When you rank below the visible rows, your bar takes the last row with your real rank. Not on a 1-row window.

## Breakdown panel
- Click a bar to open the per-spell breakdown of that player. It is a separate panel, drawn above the meter windows.
- Drag its title to move it. Its position is kept for the next time.
- Until you move it, it opens on a free side of its window.
- Shift-click another bar of the same window to compare both players spell by spell
  (`12.3k | 9.8k (+26%)`). Shift-click it again to stop. Out of combat only.
- Right-click its title to send that player's top 5 spells to the group chat: instance chat, raid, party, or say inside an instance (the compared lines when a comparison is open). Out of combat only.

## Locking
- Click the padlock in the title bar to lock the position and size of that window only.
- `/fm lock` and `/fm unlock` apply to all windows.
