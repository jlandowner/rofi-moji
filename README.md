# rofi-moji

**rofi-moji** - Emoji selector using rofi

A simple, fast emoji picker using rofi for Wayland/X11.

## Features

- 🚀 Quick emoji search and selection
- 📋 Clipboard integration (Wayland)
- 🔔 Desktop notifications
- 🎨 Customizable theme
- 📝 Over 3700 emojis included

## Requirements

- `rofi` - Application launcher
- `wl-clipboard` - Wayland clipboard utility (wl-copy)
- `libnotify` - Desktop notifications (notify-send)

## Installation

```bash
sudo cp rofi-moji /usr/local/bin/
```

Make sure the script is executable:
```bash
chmod +x /usr/local/bin/rofi-moji
```

## Usage

Run the script:
```bash
rofi-moji
```

1. Type to search for an emoji by name
2. Select the emoji you want
3. The emoji is automatically copied to your clipboard
4. A notification confirms the copy

### Keyboard Shortcuts

You can bind rofi-moji to a keyboard shortcut in your window manager configuration for quick access.

```
# e.g. for Niri
Super+Period hotkey-overlay-title="Emoji Picker: rofi-moji" { spawn-sh "rofi-moji"; }
```
```
```

## Configuration

The script uses a custom rofi theme from `config.rasi`. You can modify the theme by editing this file to match your preferences.

The theme file defines colors, spacing, and layout. Copy `config.rasi` to your rofi config directory if you want to customize it:
```bash
cp config.rasi ~/.config/rofi/
```

## How it works

- On first run, rofi-moji creates an emoji list at `/tmp/emoji.txt`
- The list is cached for faster subsequent launches
- Selected emoji is copied to clipboard using `wl-copy`
- A notification is shown with the copied emoji

## License

MIT
