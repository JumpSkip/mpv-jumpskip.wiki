## Features
- OSC by Modernz or usoc (Modified for colored segments).
- Colored segments in seekbar.
- Change quality of internet videos (yt-dlp required).
- Automatically loads matching files from the same directory into a playlist.
- Precise seeking.
- Thumbnails.
- Hold space to speedup video.
- Save video position on exit.
- Filter working directories.
- New inputs:
**left click** to pause/unpause - **Delete** to delete file - Up/Down arrows to change volume...
- ...

> [!Note]
> You can check quarried segments in **Console**.

## Installation

1. Downlaod either [Modernz](https://raw.githubusercontent.com/ElectricArdvark/jumpskip/main/config/ModernZ_v0.3.3/ModernZ_v0.3.3.zip) or [uosc](https://raw.githubusercontent.com/ElectricArdvark/jumpskip/main/config/uosc_v5.13.0/uosc_v5.13.0.zip) 

2. Extract contents into your mpv directory:

  a) For Portable mpv:

  - `mpv/portable_config/`

  b) For Standard System mpv:
- **Windows**:
  - `%APPDATA%\mpv\`
- **Linux / macOS**:
  - `~/.config/mpv/`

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