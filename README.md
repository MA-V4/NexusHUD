# ⬡ NEXUS HUD

> A high-tech, terminal-inspired Rainmeter skin suite for Windows — featuring a live clock, real-time weather, and media controls with a dark HUD aesthetic.

![preview](preview.png)

---

## Features

| Panel | Description |
|---|---|
| `Clock` | Live time and date in monospace HUD style |
| `Weather` | Real-time conditions via OpenWeatherMap API |
| `Music` | Now Playing — works with Spotify, foobar2000, AIMP, WMP |

- ⚡ Animated equalizer bars on the music panel  
- 🎨 Fully themeable via a single `Variables.inc` file  
- 🧩 Modular — use any combination of panels independently  
- 🪟 Drag-and-snap desktop positioning  

---

## Requirements

- [Rainmeter 4.5+](https://www.rainmeter.net/) (free, open source)
- A free [OpenWeatherMap API key](https://openweathermap.org/api) (for weather)
- [Share Tech Mono](https://fonts.google.com/specimen/Share+Tech+Mono) + [Rajdhani](https://fonts.google.com/specimen/Rajdhani) fonts installed

---

## Installation

### Option A — Easy install (`.rmskin`)
1. Download `NexusHUD.rmskin` from [Releases](../../releases)
2. Double-click to install via the Rainmeter Skin Installer
3. Right-click the Rainmeter tray icon → **Layouts → NexusHUD**

### Option B — Manual
1. Clone or download this repo
2. Copy the `NexusHUD/` folder to your Rainmeter skins directory:
   ```
   %APPDATA%\Rainmeter\Skins\
   ```
3. In Rainmeter, click **Refresh All** (tray icon → Refresh All)
4. Load each panel via the Manage window or the tray context menu

---

## Configuration

All settings live in one file:

```
NexusHUD/@Resources/Variables.inc
```

Open it in any text editor and set:

```ini
; Your OpenWeatherMap API key
WeatherKey=YOUR_API_KEY_HERE

; Your city name
WeatherCity=London

; Units: metric (°C) or imperial (°F)
WeatherUnit=metric
```

To change accent colour, modify:
```ini
AccentColor=FF00FFB4   ; ARGB — default is cyan-green
```

---

## Customisation

### Changing the player
The Music panel defaults to Spotify. To use another player, edit `Music/Music.ini` and change the `PlayerName` value:

```ini
; Options: Spotify | iTunes | AIMP | foobar2000 | WMP | CAD
PlayerName=foobar2000
```

### Panel positions
Drag any panel on your desktop while Rainmeter is running — positions auto-save. Or edit `NexusHUD.layout` directly.

---

## Folder Structure

```
NexusHUD/
├── @Resources/
│   └── Variables.inc       ← all user config here
├── Clock/
│   └── Clock.ini
├── Weather/
│   └── Weather.ini
├── Music/
│   └── Music.ini
├── NexusHUD.layout
└── README.md
```

---

## Roadmap

- [ ] `.rmskin` packaged installer  
- [ ] CPU / RAM system stats panel  
- [ ] Light theme variant  
- [ ] Font size scaling options  
- [ ] Animated weather icons  

---

## Contributing

Pull requests are welcome! If you make a cool colour variant or new panel, open a PR.

1. Fork the repo
2. Create a branch: `git checkout -b feature/my-panel`
3. Commit your changes
4. Push and open a Pull Request

---

## License

MIT © [YourGitHubName](https://github.com/YourGitHubName)

---

## Credits

- Weather data: [OpenWeatherMap](https://openweathermap.org/)
- Fonts: [Google Fonts](https://fonts.google.com/)
- Built with [Rainmeter](https://www.rainmeter.net/)
