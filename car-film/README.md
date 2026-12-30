# Car film

The setup behind a 33-second fan film of the BMW M3 GTR from Need for Speed: Most Wanted. 18 shots cut to music, 24 fps, 1080p.
Use it as a template for your own car film.

**[Watch the film](https://www.facebook.com/share/v/1A5eH5Wwpb/)** (warning: flashing lights)

Repo overview: [../README.md](../README.md)

## What to expect
Numbers from the finished film, made on a laptop with an RTX 4050 and 8 GB of RAM:

| | |
|---|---|
| Shots | 18 |
| Frames to render | 784, plus 16 black frames at the end |
| Final render | About 8 hours |
| Disk space for the final frames | About 9 GB |
| Rounds of effects before the final render | 3 |

## Requirements
- Windows, and a GPU that Cycles supports (recommended)
- Blender 5.2 LTS or 5.3
- Claude Code, Git, uv, FFmpeg
- Python 3.10+ with `numpy` and `scipy` (`python -m pip install numpy scipy`)

## Third-party tools
These are not included. Get them from their own repos, and read their code and licenses first.

| Tool | Use | Tested version |
|---|---|---|
| [MCP for Blender](https://github.com/ahujasid/mcp-for-blender) | Connects Claude Code to Blender | `2.7.1` |
| [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) | Modeling, lighting and rendering skills | `d26a132` |
| [mromidev/claude-blender-skills](https://github.com/mromidev/claude-blender-skills) | Film workflow skills | `567116b` |

## Setup
Run in PowerShell from the **root** of the repo. Skip a clone if it is already in `.vendor`.

```powershell
New-Item -ItemType Directory -Force .vendor, car-film\.claude\skills | Out-Null
cd .vendor
git clone https://github.com/EL4CTEO/blender-skills
git clone https://github.com/mromidev/claude-blender-skills
Get-ChildItem claude-blender-skills\skills -Directory | ForEach-Object { Copy-Item -Recurse $_.FullName "..\car-film\.claude\skills\film-$($_.Name)" }
$skills = 'blender-core,blender-scene-setup,blender-hardsurface-modeling,blender-retopology-uv,blender-pbr-materials,blender-geometry-nodes,blender-animation,blender-camera-framing,blender-lighting-lookdev,blender-weather-fx,blender-simulation,blender-rendering,blender-compositing,blender-video-editing,blender-asset-qa,blender-environment-kits'
cd blender-skills
powershell -ExecutionPolicy Bypass -File .\install\install.ps1 -Agent claude -Project ..\..\car-film -Skills $skills
uvx mcp-for-blender@2.7.1 install-addon
```

The film skills get a `film-` prefix because both packs have scripts with the same names, and duplicate names stop the `blender-core` launcher. Only the 16 general skills that a car film needs are installed.

In Blender:
1. Enable **MCP for Blender** in Edit > Preferences > Add-ons.
2. Press `N` in the 3D viewport and open the MCP for Blender tab.
3. The server starts by itself. If the tab shows **Connect to MCP server**, click it.

Do not run `tools/bridge.py` from the film skills. It uses the same port as the MCP.

## Start
1. Copy `SPEC.template.md` to `SPEC.md`, and `STORYBOARD.template.md` to `STORYBOARD.md`. Fill them in.
2. Put your design images in `refs/`, any model in `models/`, and your music in `audio/`.
3. Run `claude` in this folder and approve the `blender` server.

Git ignores your filled-in files, images, models and audio.

## Credits
- **Car model:** "2005 BMW M3 E46 GTR - NFS Most Wanted" (https://skfb.ly/p9YLz) by Ddiaz Design is licensed under [CC BY-NC-SA 4.0](http://creativecommons.org/licenses/by-nc-sa/4.0/). Modified: driver, license plate, paint, lights and window tint.
- **Song in the film:** ÉWN & Whogaux - Start That Fire (slowed). Music provided by NoCopyrightSounds. Free Download/Stream: https://ncs.io/startthatfire
- **Engine sound in the film:** Need for Speed: Most Wanted (EA)

The pictures in [docs/process](docs/process) show the car model, so they are shared under the same license (CC BY-NC-SA 4.0).

Non-commercial fan work. Not affiliated with EA or BMW.
