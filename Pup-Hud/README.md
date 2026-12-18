# Pup-Hud (Debuff Fix)

Download: [Pup-Hud.rar](../Pup-Hud.rar)

This package includes a Pup-Hud addon build with **working pet debuff icons**.

![Pup-Hud](images/preview.jpg)

New in 1.03: the Overdrive look, its timer bar, and the pictures of the automaton's head and frame.

![Overdrive](images/overdrive.png)

## It displays
- Your automaton's HP, MP and TP bars, with the numbers on them
- TP per second (the average of the last 10 seconds)
- The automaton's last action, and its distance from you
- Its head and frame in short (ve/ss), with your Automat. Oil count
- Debuff icons on the automaton, with their timers, under the bars
- While Overdrive is up: gold words, bright edges, and a bar that counts down its time left
- A small picture of the automaton's head and frame, over the TP bar

## Commands
`//phud`, `//ph` and `//puphud` all work.

- `//phud test on|off|toggle|<count>` - shows sample bars and debuff icons (the text line stays hidden until an automaton is out)
- `//phud test overdrive` - shows the Overdrive look without an automaton
- `//phud icon both|head|frame|off` - picks which picture shows over the TP bar
- `//phud mode info on|off|toggle` - prints the head, the frame and their maneuver influence when you call the automaton
- `//phud info up|down` - moves the info text up or down

## Moving the HUD
Call your automaton, then drag the text line (name, HP and distance) with the mouse; the bars follow it.

## Install
Copy the folder `Pup-Hud` into:
`Windower4/addons/`

Then in-game:
`//lua load Pup-Hud`

## Debuff icons
Put your icons in:
`Windower4/addons/Pup-Hud/images/icons/`

The addon will look for icons in this order:
1) `BUFF_ID.png`  (example: `2.png`)
2) `ICON_ID.png`  (fallback using the resource icon_id)

## Settings
Edit:
`Windower4/addons/Pup-Hud/settings.lua`

- `pos.x / pos.y` HUD position
- `debuff.max_icons` number of icons shown

## Notes
- Chat output is not used (no spam).
- Update loop is throttled (default 0.20s).
