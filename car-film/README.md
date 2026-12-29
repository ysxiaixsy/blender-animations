# Car film

A template for an 18-second car film: one car, steady cameras, 24 fps, 1080p.
Repo overview: [../README.md](../README.md)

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
