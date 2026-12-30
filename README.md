# blender-animations

Short cinematic films made with Claude Code and Blender, and the templates behind them.
This repo has setup files and two process pictures. You bring your own models, images and textures.

![One moment of the car film in six versions: sketch, blockout, detailed car, lighting, first effects and final render](car-film/docs/process/shot_12.gif)

*One moment of the [car film](car-film/README.md), from the first sketch to the final render.*
*Car model by Ddiaz Design, modified ([full credit and license](car-film/README.md#credits)).*

**[Watch the finished film](https://www.facebook.com/share/v/1A5eH5Wwpb/)** (33 seconds, warning: flashing lights)

## Films

| Folder | Description |
|---|---|
| [car-film](car-film/README.md) | A 33-second fan film of the BMW M3 GTR from Need for Speed: Most Wanted |

## Find your way around

```text
README.md        you are here
.gitignore       keeps assets, renders and third-party code out of Git
<film>/          one self-contained folder per film
  README.md      setup and skill links for this film. Start here
  CLAUDE.md      rules that Claude Code follows
  .mcp.json      connects Claude Code to Blender
  *.template.md  blank forms to copy and fill in
  docs/process/  sample pictures of the process
  refs/          your design images
  models/        your 3D models
  audio/         your music and sound effects
  scripts/       Blender Python
  renders/       output
.vendor/         third-party repos that you clone (not in Git)
```

## Use a film
1. Clone this repo.
2. Open the film's folder and follow its README.
3. Start Claude Code **inside the film's folder**, not here. Each film has its own skills and settings.

## Preview before you render
Final renders are slow and expensive. Approve every shot while it is still cheap to change:

1. **Previs**: flat 2D sketches of all shots, playing at real timing in a browser. No Blender needed.
2. **Animatic**: grey boxes and the real cameras in Blender, at preview quality.
3. **Stills**: one final-quality frame per shot.
4. **Final render**: one folder per shot, so that you can redo one shot without the others.

The same moment of the car film at each step. v1 is the previs and v2 is the animatic. v3 to v5 add the detailed car, the light and the first effects, and v6 is the final render:

![A police car chasing the BMW in six versions, from flat shapes to the final rainy night street](car-film/docs/process/shot_15.jpg)

If you want to change a shot, go back to the earliest step that shows the problem.

## Add a film
1. Copy the folder structure of an existing film and give it a new name.
2. Change its `README.md`, `CLAUDE.md` and templates to fit the new film. Choose 24, 30 or 60 fps (60 is the maximum). More frames per second means a longer render.
3. Add it to the Films table above.

## What is not in this repo
Models, images, textures, audio, `.blend` files, renders and third-party skills stay on your computer. Git does not back them up, so keep your own copy.

The only exception is `docs/process/`: a few small pictures that show what to expect.
