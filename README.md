# sysline

Lightweight, real-time terminal hardware monitor for Linux written in Python.

![sysline preview](preview.png)

Tracks CPU load, frequency, temperature, GPU utilization/VRAM, RAM/Swap usage, and identifies the exact user-space applications consuming the most CPU, GPU, and memory—filtering out background kernel and system daemons.

## Features

- **Real-time monitoring** with adjustable refresh intervals (`200ms` – `3000ms`)
- **CPU, GPU & RAM metrics** with live `btop`-style Braille and block waveform graphs
- **Culprit detection** showing which user application loads the CPU, GPU, and RAM the most
- **Interactive appearance menu** with 6 built-in color themes (`cyberpunk`, `dracula`, `catppuccin`, `matrix`, `nord`, `gruvbox`) and 6 progress bar styles
- **Bilingual UI** with instant English / Russian switching
- **Zero TUI framework overhead** — depends only on `python` and `python-psutil`

## Installation

### Arch Linux / CachyOS (AUR)

```bash
yay -S sysline
# or
paru -S sysline
```

### Manual

```bash
git clone https://github.com/Nukways/sysline.git
cd sysline
sudo install -Dm755 sysline /usr/bin/sysline
```

## Keybindings

| Key | Action |
| :--- | :--- |
| `T` / `Tab` | Open theme, bar style, and graph settings |
| `←` / `→` | Switch tabs inside settings |
| `↑` / `↓` | Preview themes or bar styles |
| `G` | Cycle live graph mode (`braille` / `blocks` / `off`) |
| `+` / `-` | Increase or decrease live graph height |
| `[` / `]` | Decrease or increase refresh interval |
| `L` | Toggle language (`EN` / `RU`) |
| `Space` | Pause / resume updates |
| `Q` / `Esc` / `Ctrl+C` | Exit cleanly |

## CLI Options

```text
sysline [-t THEME] [-b BAR] [-g GRAPH] [-i MS] [-l {en,ru}]
```

Settings changed inside the UI are automatically saved to `~/.config/sysline/config.json`.

## License

[MIT](LICENSE)
