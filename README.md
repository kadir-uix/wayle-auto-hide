# wayle-auto-hide

Hides the [Wayle](https://github.com/wayle-rs/wayle) bar on Hyprland until the mouse touches the left edge of the screen. Works per monitor.

It is a single Python file. It reads the mouse position from Hyprland's socket 10 times per second, which used about 0.2% of one CPU core and 14 MB of RAM on the author's machine.

## Requirements

- Hyprland
- Wayle (written for 0.7.1), with the bar on the left
- Python 3.8 or newer, no extra packages

## Install

1. Copy the script and make it executable:

   ```sh
   mkdir -p ~/.config/wayle/scripts
   cp auto-hide ~/.config/wayle/scripts/
   chmod +x ~/.config/wayle/scripts/auto-hide
   ```

2. In `~/.config/wayle/config.toml`, let the bar draw over windows so that they do not move when it hides. Merge this into your existing `[bar]` section:

   ```toml
   [bar]
   location = "left"
   exclusive = false
   ```

3. Start it:

   ```sh
   setsid -f ~/.config/wayle/scripts/auto-hide
   ```

4. Start it with Hyprland.

   Lua config:

   ```lua
   hl.on("hyprland.start", function()
       hl.exec_cmd(os.getenv("HOME") .. "/.config/wayle/scripts/auto-hide")
   end)
   ```

   `hyprland.conf`:

   ```ini
   exec-once = ~/.config/wayle/scripts/auto-hide
   ```

Only one copy runs at a time.

## Settings

Edit these at the top of `auto-hide`, then restart it:

| Name | Default | Meaning |
|---|---|---|
| `EDGE` | `2` | Pixels from the left edge that reveal the bar |
| `PANEL_ZONE` | `480` | Pixels from the left edge in which a shown bar stays |
| `HIDE_DELAY` | `0.4` | Seconds outside that zone before the bar hides |
| `POLL` | `0.1` | Seconds between mouse checks |
| `RESYNC` | `2.0` | Seconds between checks of the real bar and monitor state |

## Stop

```sh
pkill -f scripts/auto-hide
```

This shows all bars again. To undo the setup, also remove the autostart line and set `exclusive = true`.

## Limitations

- Left-side bars only.
- Wayle does not report whether a panel is open, so the bar stays while the mouse is within `PANEL_ZONE` of the edge. If your panels are wider than that, raise the value.
- While the mouse is in that zone, the bar keeps covering the left of your windows.
- Tested on one machine: revealing and hiding the bar works on the main monitor. Revealing it on a second monitor, use with an open panel, and autostart are untested.
