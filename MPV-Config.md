## Features
- OSC by Modernz (Custom).
- Colored segments in seekbar.
- Change quality of internet videos (yt-dlp required).
- Automatically loads matching files from the same directory into a playlist.
- Precise seeking.
- Thumbnails.
- Hold space to speedup video.
- Save video position on exit.
- New inputs:
**left click** to pause/unpause - **Delete** to delete file - Up/Down arrows to change volume...
- ...

> [!Note]
> You can check quarried segments in **Console**.

## Installation

1. Downlaod [Here](https://raw.githubusercontent.com/ElectricArdvark/jumpskip/main/config/config.zip)

2. a) For Portable mpv:

Copy `All` into your mpv directory:

   `mpv/portable_config/`

  b) For Standard System mpv:
- **Windows**:
  - Script: `%APPDATA%\mpv\`
  - Config: `%APPDATA%\mpv\`
- **Linux / macOS**:
  - Script: `~/.config/mpv/`
  - Config: `~/.config/mpv/`

## Scripts
 Script | Description |
|--------|-------------|
| **jumpskip.lua** | Detects and skips media segments |
| **modernz.lua** | A sleek and modern OSC |
| **thumbfast.lua** | High-performance on-the-fly thumbnailer |
| **hold-to-speedup.lua** | Speeds up the video when spacebar is held and reverts it to normal speed when released |
| **pip_lite.lua** | Adds a PiP mode when pin (ontop) is enabled (modernz) |
| **delete_current_file.lua** | Instantly deletes the file that is currently playing via keyboard shortcut |
| **selectformat.lua** | Selecting the format of internet videos **`Ctrl+d`**. Change default format in **`mpv.conf`** |
| **jamak.lua** | Interactive OpenSubtitles downloader **`Ctrl+s`**. Requires [setting-up](https://github.com/arrufat/mpv-jamak#configuration)|