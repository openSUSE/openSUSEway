# openSUSEway
dotfiles for Sway on openSUSE

## Screenshots
![Example screenshot](screenshot.png)

## Installation instructions

To install openSUSEway, please follow the instructions in the Install section of
the [openSUSEway Portal](https://en.opensuse.org/Portal:OpenSUSEway).

## Desktop features

The shortcuts below use the default configuration. `Super` is the logo
(Windows) key by default (`$mod` in the Sway configuration).

### Navigation and windows

| Shortcut | Action |
| --- | --- |
| Super+Enter | Open a terminal |
| Super+D | Open the Wofi application and command launcher |
| Super+Tab / Super+Shift+Tab | Switch to the next / previous workspace on the current output |
| Alt+Tab / Alt+Shift+Tab | Focus the next / previous window |
| Super+Shift+Space | Toggle the focused window between tiled and floating |
| Super+Shift+Minus | Move the focused window to the scratchpad |
| Super+Minus | Show or hide a scratchpad window |
| Super+Shift+C | Reload the Sway configuration |

On a touchpad, swipe left with three fingers for the next workspace and right
for the previous workspace on the current output. Tap-to-click, natural
scrolling, middle-button emulation and drag lock are enabled by default.

### System menu

Press Super+Shift+E to enter the system menu, then press one of these keys:

| Key | Action |
| --- | --- |
| `l` | Lock the session |
| `e` | Log out of Sway |
| `r` | Reboot |
| `s` | Suspend |
| `Shift+s` | Shut down |

Save your work before logging out, rebooting or shutting down. Press Enter or
Esc to leave the menu without performing an action.

The default idle settings lock the session after 15 minutes and turn off the
displays after 16 minutes of inactivity. Activity restores display power. The
session is also locked before sleep.

### Screenshots

The Print key captures the full desktop. For more options, press Super+Print
to enter screenshot mode and choose a key:

| Key | Capture |
| --- | --- |
| `f` | Full desktop |
| `s` | Select a visible window |
| `a` | Select an area |
| `w` | Focused window |
| `o` | Focused output (monitor) |

Use Ctrl with any of these keys to copy the image to the clipboard instead of
saving a file. Window and area selection use Slurp, and capture uses Grim.
Press Esc, Enter or Super+Print to leave screenshot mode without capturing.

### Notifications and status bar

- Press Super+Shift+N or click the notification icon in Waybar to toggle the
  SwayNotificationCenter panel. Right-click the icon to toggle Do Not Disturb.
- Click the volume icon to toggle mute, scroll over it to change the volume,
  or right-click it to open the audio mixer.
- Hover over the clock for the calendar; right-click to switch calendar modes
  and scroll over the clock to move through the calendar.
- Click the scratchpad indicator, when shown, to show or hide a scratchpad
  window. Right-click it to move the focused window to the scratchpad.
- The volume up/down and brightness up/down keys provide on-screen feedback
  through Wob.

For the full list of bindings and ways to customize these features, see the
[base Sway configuration](.config/sway/config),
[openSUSE Sway defaults](.config/sway/config.d/50-openSUSE.conf) and
[Waybar configuration](.config/waybar/config.jsonc).

## More resources
Social channels for support and project discussion (bridged together):

- [openSUSEway Telegram channel](https://t.me/openSUSEway)

- [#opensuseway:opensuse.org Matrix channel](https://matrix.to/#/#opensuseway:opensuse.org)

[openSUSEway Portal](https://en.opensuse.org/Portal:OpenSUSEway) for more details on the openSUSEway desktop environment for openSUSE.

[Sway openSUSE wiki page](https://en.opensuse.org/Sway) for more details about Sway on openSUSE.

Please check [Manage-dotfiles-with-Git](https://news.opensuse.org/2020/03/27/Manage-dotfiles-with-Git/) on how to use dotfiles.

## Other openSUSE sway customisation projects

  - https://sr.ht/~mcepl/moldavite/
  - https://github.com/ProjectGreybeard/Info
