# How to get started with HeavyM 1.11: projection mapping tutorial (study notes)

| | |
|---|---|
| **Video** | [HeavyM Tutorial] - How to get started with HeavyM 1.11 - Projection mapping tutorial |
| **Channel** | HeavyM Software (the company that makes HeavyM) |
| **URL** | https://www.youtube.com/watch?v=S6k-Q5am5nc |
| **Length** | 5:41 (341 s) · published 2019-07-18 |
| **Software shown** | HeavyM Live, version `1.11.Test_Layers_10` (Windows 10). Project title bar: `HeavyM Live - v1.11.Test_Layers_10 - Untitled.hm` |
| **Files here** | `frames/`: 114 frames, one every **3 s** from 0:00 to 5:39, named `NNNN_MMmSSs_stepNN-what-is-happening.png` (frame number, time, and the README step it belongs to), 1278×720, player controls not included · `transcript.md`: full captions with timestamps |

> **Note from the channel's own description:** "Warning: this is an HeavyM 1.11 tutorial." Newer HeavyM versions have a different interface, so expect menus to have moved. The *concepts* below still apply.

---

## The idea in one paragraph

**Projection mapping** means pointing an ordinary projector at a 3‑D object and drawing, in software, the outline of every flat face of the object exactly where it lands in the projector's image. Once the software knows those shapes, it can light each face on its own: glowing edges, colour fills, stripes, video. Seen from the front, the object looks like it is glowing or animated. In this video the object is a white, faceted, diamond‑like sculpture on a stand (a pointed‑top hexagon outline built from a central rhombus and triangular side faces). A small projector sits on the table in front of it, and a Windows laptop running HeavyM drives it. The tutorial goes from an empty project to a finished, timed light show in about 5 minutes.

**What you need (from 0:12):** "a computer with HeavyM, a projector and any kind of volume to project on."

---

## Scene by scene

### 1. Intro: the finished result (0:00–0:18)

![Finished mapping](frames/0003_00m09s_step01-intro-the-finished-result.png)
![Setup with laptop](frames/0005_00m15s_step01-intro-the-finished-result.png)

- **Said:** "Hello and welcome to this HeavyM introduction tutorial… To create a mapping, we simply need a computer with HeavyM, a projector and any kind of volume to project on."
- **Shown:** The HeavyM logo, then the result: the white sculpture lit with a blue–green gradient rhombus in the middle and white "repeated outline" patterns on the side faces. At 0:15 the camera pulls back to show the laptop beside it with the HeavyM interface on screen. The projector is not in shot until the end (5:24).

### 2. Interface overview (0:19–1:13)

![Splash screen](frames/0007_00m21s_step02-interface-overview.png)
![Welcome window](frames/0008_00m24s_step02-interface-overview.png)
![Toolbar labelled](frames/0014_00m42s_step02-interface-overview.png)
![Properties panels labelled](frames/0019_00m57s_step02-interface-overview.png)

- **Said:** The welcome window gives access to help and learning resources. The work area is the artboard, and "the darker rectangle is the projection zone." The toolbar holds the main features. The layers panel manages groups and shapes. The properties panels add and set effects and media. A project is divided into sequences, organised in the sequencer. The tempo and audio modules match sound and visuals.
- **Shown (exact labels):**
  - **Welcome window** tabs: `Recent` / `Examples` / `Learn`. Example projects: *Hawkins, Neon, Phase, Restructure, Spirograph, Zen, Trygos*. Learn tab: *User manual (PDF guide), Tutorials (Online articles)*, Facebook groups `HeavyM [EN]` / `HeavyM [FR]`, *Forum*. Buttons: `Create New Project`, `Open Existing Project…`.
  - **Toolbar**, three labelled clusters:
    - **Controls** (left): keyboard icon, sliders/mixer icon, projector icon (Projection setup).
    - **Predefined shapes** (middle): triangle, square, two other face shapes, and a picture icon that adds a **player** (media) shape.
    - **Creative tools** (right): crosshair, pen (**Draw mode**), `+` (projection cursor), grid, magnet (**Magnet mode**, snapping).
  - **Above the work area:** `0/500` (number of faces used out of the 500‑face limit), selection count, zoom `100%` (later `120%`).
  - **Layers panel:** `Masks (0)` and `Group 1 (0)` at the start. Each row has a count, `+`, an eye (hide) and a lock.
  - **Properties panels** (right column of icons): **Group effects** (Outline, Filling, Transformation), **Player settings**, **Output effects** (Post Shaders, Transitions).
  - **Sequencer** (bottom): one card per sequence, with a number, a name, an on/off toggle, play, loop and a duration (`4 beats`). The global transport reads `00:00:00` and the default duration is `Default: 4 beats`.
  - **Tempo:** `BPM 120`, `TAP`, `Resync`. **Audio Analysis:** `Gain`, `Bass`, `Mid`, `High`.

### 3. Opening the projection (1:14–1:37)

![Projection setup](frames/0026_01m18s_step03-opening-the-projection.png)
![Choosing display 1](frames/0030_01m30s_step03-opening-the-projection.png)

- **Said:** There are two options. **Windowed** gives a preview on your computer. **Fullscreen** launches the projection on one or more screens ("your displays have to be in 'extend' mode"). Here: fullscreen on display 1, the projector. The same options are in the **Projection** menu. "You can activate the cursor to see the pointer in the projection."
- **Shown:** The `Projection setup` dialog: `Choose your display` · `Windowed` (Width `800`, Height `600`) · `Fullscreen`: "Select the screens you want to use." The screen tiles are `Desk` and `1`, and `1` is selected. In the inset camera view, the sculpture goes from a Windows desktop image to plain grey projector light.

### 4. Drawing faces and mapping the structure (1:38–2:20)

![First face](frames/0036_01m48s_step04-drawing-faces-and-mapping-the-structure.png)
![Faces growing](frames/0040_02m00s_step04-drawing-faces-and-mapping-the-structure.png)
![All faces placed](frames/0044_02m12s_step04-drawing-faces-and-mapping-the-structure.png)
![Fine-tuning](frames/0047_02m21s_step05-group-effects-outline-filling-transformation.png)

- **Said:** "Drag & drop shapes from the toolbar and place their points to map your volume." Turn on **Magnet mode** to snap points together. Faces appear in the layer list, where you can rename, hide or lock them. You can also draw faces point by point with **Draw mode**. Finish by "adjusting points with the arrow keys."
- **Shown:** Triangles are dragged onto the canvas one at a time (`Face 3`, `Face 4`, … `Face 9`). Each corner is dragged until, in the camera inset, the projected outline sits on the real edge of the sculpture. The face counter climbs `1/500` → `7/500`. The pen tool (Draw mode) is used for the last faces (≈2:06). The result is 7 faces: one central rhombus plus 6 triangles around it, all in `Group 1`.
- **Key insight:** You are not modelling in 3‑D. You trace 2‑D polygons over what the projector physically hits, and you check against the real object, not the screen.

### 5. Group effects: Outline, Filling, Transformation (2:21–2:37)

![Outline Border](frames/0048_02m24s_step05-group-effects-outline-filling-transformation.png)
![Outline Line thickness](frames/0050_02m30s_step05-group-effects-outline-filling-transformation.png)
![Outline Repeat](frames/0052_02m36s_step05-group-effects-outline-filling-transformation.png)

- **Said:** Remove the default white **Border**, switch other effects on with the ON/OFF toggles above the tabs, then vary parameters and combine effects. "These effects are applied to all faces in Group 1."
- **Settings visible (Outline panel, Group 1):** tabs `Border` / `Line` / `Repeat`, each with its own toggle.
  - *Border:* style `Basic`, Color `Fixed` white, Thickness `1`.
  - *Line:* style `Normal`, Color white, Thickness `5`, Line Length `50`, Dashes `1`, Speed `50`, Phase Offset `0` → `0.02`, Path Direction.
  - *Repeat:* `Outline Duplications` Number `1` → `9`, Depth `80`, Path Origin `Default center` / `Custom` (Custom selected).
- **Result:** White lines run around every face and are echoed inward 9 times. That gives the "concentric chevrons" look from the intro.
- **Pattern:** Almost every parameter has a `Fixed` dropdown next to it. That dropdown probably chooses what drives the value (a fixed value or something like tempo or audio). This is a guess: the video only uses `Fixed` and never opens it.

### 6. Creating groups of shapes (2:38–3:15)

![New group](frames/0055_02m45s_step06-creating-groups-of-shapes.png)
![Gradient fill](frames/0059_02m57s_step06-creating-groups-of-shapes.png)
![Transformation Structure](frames/0064_03m12s_step06-creating-groups-of-shapes.png)

- **Said:** Create a new group to apply different effects. Add a **Filling** effect and combine it with a **Transformation** effect.
- **Shown:** `Group 2` is created and the central rhombus (`Face 9`) is moved into it. Group 1 now has only the 6 triangles.
  - *Filling* tabs `Color` / `Special` / `Snake`. Under Color: `Plain Color` → `Gradient`. Colors: two stops, picked with a colour picker showing HEX `#6d4eff` (purple) then `#f9d423` (yellow), finally blue → green. Motion `None`, Direction `0 deg`, Phase Offset `0`.
  - *Transformation* tabs `Rotation` / `Structure`. Under Structure: style `Radial Glow`, Color `Fixed` black, Thickness `6`, Speed `50`, Phase Offset `0`, Instances Number `15 × 1` → `5`, Inner Offset `0`, Path Origin `Custom`, Segments for ellipses Number `6`.
- **Result:** The rhombus glows with a blue‑to‑green gradient and dark concentric diamonds moving outward, while the triangles keep their white repeated outlines. **Groups are the unit of styling:** the faces in a group all share that group's effects.

### 7. Adding sequences (3:13–3:22)

![Second sequence](frames/0067_03m21s_step07-adding-sequences.png)

- **Said:** "In the timeline, we can then create a new sequence. In it, we can add different effects or content."
- **Shown:** The `+` in the sequencer adds card `1` next to card `0`. In sequence 1 the effects are back to defaults (thin white borders), so each sequence is a separate "scene" with its own settings on the same mapped faces.

### 8. Projecting media in player shapes (3:23–3:58)

![Player shape](frames/0071_03m33s_step08-projecting-media-in-player-shapes.png)
![Display mode menu](frames/0074_03m42s_step08-projecting-media-in-player-shapes.png)
![Solo group display](frames/0077_03m51s_step08-projecting-media-in-player-shapes.png)

- **Said:** Besides effects, there are **multimedia sources**, held in **player** shapes. A video is added. Resize with `[Alt] + drag`. The three display modes are **Background** (the player in its entirety), **All Groups** (media shown in all faces) and **Solo Group** (media shown in one group only).
- **Shown:** A `Player 1` layer (a rectangle with a grid) appears. In `Selected Players` (`Sequence 1`), media `HMLoop_Mercury.m…` (≈6 s loop) is loaded with play/pause/stop and a scrubber. `Change Content` icons: file/camera, webcam (tooltip `Live Cam`), and three more (not named on screen), plus a `T` for text. The player is stretched over the whole projection zone. The right‑click menu on the player layer offers `Solo Group Display ▸ (Group 2 / Group 1)`, `All Groups Display`, `Background Display`. The camera shows the purple/teal blob video covering the wall (Background), only the faces (All Groups), or one group (Solo).

### 9. Combining media with built‑in effects (3:59–4:19)

![Stripes over video](frames/0082_04m06s_step09-combining-media-with-built-in-effects.png)
![Group 1 outside fill](frames/0086_04m18s_step09-combining-media-with-built-in-effects.png)

- **Said:** "Players can also be combined with effects from the library… Here, the Stripes effect is applied on top of the video."
- **Shown:** Group 2 → Filling → `Special` → `Stripes`: Color black, Speed `50`, Stripes Width `20`, Path Direction `42 deg`. The video shows through between black stripes. For Group 1, `Special` → `Swipe (solo)` and `Outside` are tried (Fill Percentage `50`, Path Origin `Custom`), and the Outline `Line` effect is switched on.

### 10. Output effects: Post Shaders (4:20–4:36)

![Post shaders strobe](frames/0091_04m33s_step10-output-effects-post-shaders.png)

- **Said:** Output effects "are applied on a whole sequence and not contained in groups." Turn on a **Post Shader**. They are organised in a list. "Here, the Strobe effect affects the whole sequence 1."
- **Shown:** Panel `Post Shaders` (`All groups`) → `Add shaders +` → `Strobe`, `Fixed` value `0` → `46`.
- **Layering model:** media → group effects (per group) → post shaders (whole frame) → transitions (between sequences).

### 11. Preparing a performance: durations and transitions (4:37–5:21)

![Durations](frames/0095_04m45s_step11-preparing-a-performance-durations-and-transitions.png)
![Transitions](frames/0098_04m54s_step11-preparing-a-performance-durations-and-transitions.png)
![Playback](frames/0105_05m15s_step11-preparing-a-performance-durations-and-transitions.png)

- **Said:** Before a show, set durations and transitions between sequences. A **Transition** effect can run at the start and end of a selected sequence. The video is hidden in sequence 0, then the sequencer is played to show the transitions.
- **Shown:** Sequence durations are changed from `4 beats` to time values `00:00:05` (seq 0) and `00:00:10` (seq 1). Panel `Transitions` (`All groups`) has toggles for `Start animation` and `End animation`. Families tried: `Swipe`, `Stars`, `Fade`, with Path Direction `0 deg`. The global play button runs the show: seq 0 (gradient rhombus) for 5 s, a transition, then seq 1 (stripes + video + strobe) for 10 s. The timer counts `00:00:03 … 00:00:14`.

### 12. Outro (5:22–5:41)

![Final result](frames/0110_05m30s_step12-outro.png)

- **Said:** "That's it for the basics of video mapping with HeavyM! You are now ready to create your first project." Check out other tutorials.
- **Shown:** Wide shots of the finished show. The **projector is visible on the table, a short distance in front of and below the sculpture**, pointing up at it. Ends on the HeavyM logo.

---

## How it works

### Concept

1. **Calibrate geometry by eye, in 2‑D.** The projector's image is a flat rectangle (the projection zone). For each physical face of the object, you draw a polygon whose corners sit where that face's corners land in the projector image. No 3‑D scan, no camera calibration. You look at the object and drag points.
2. **Use the polygons as masks and canvases.** Each face (polygon) is a region the software can fill or outline independently. Effects are generated *in the shape's own coordinates* (edges, centre, path), so outlines follow the real edges and patterns radiate from the face centre.
3. **Group faces into roles.** Groups decide which faces share an effect (e.g. centre vs. sides). Changing the group's effect restyles all its faces at once.
4. **Stack content in layers:** group effects (Outline / Filling / Transformation) → media players (video, webcam, text…) shown in background, all groups, or one group → post shaders on the whole output → transitions between sequences.
5. **Time it with sequences.** A sequence is a full scene (its own effect settings and content on the same mapped faces). The sequencer plays them in order with durations in beats or seconds, synced to a BPM/tap tempo or audio analysis.
6. **Output fullscreen to the projector** as a second display (Windows "Extend" mode), so the laptop keeps the editor and the projector gets only the output.

### Components

| Component | Role | Where in the video |
|---|---|---|
| Physical object | White, matte, faceted surface. Flat faces make mapping easy | Whole video |
| Projector | Second display. Placed in front of and below the object | 5:24–5:33 |
| Computer + HeavyM | Editor + realtime renderer | 0:21 onward |
| Projection setup | Windowed preview or fullscreen on chosen display | 1:14 |
| Shapes / faces | Polygons traced over each physical face (limit shown: 500) | 1:38 |
| Layers: Masks, Groups, Faces, Players | Hierarchy. Effects attach to groups | 0:49, 2:38 |
| Group effects | Outline (Border/Line/Repeat), Filling (Color/Special/Snake), Transformation (Rotation/Structure) | 2:21–3:15 |
| Player shapes | Media containers: video file, live cam, text, … with 3 display modes | 3:23 |
| Output effects | Post Shaders (e.g. Strobe), Transitions (Swipe/Stars/Fade, start/end) | 4:20–5:21 |
| Sequencer | Scenes with durations, play/loop, global transport | 1:01, 3:13, 4:37 |
| Tempo & Audio | BPM, TAP, Resync. Audio Analysis Gain/Bass/Mid/High | 1:07 |

### Workflow (the order the video uses)

```
Set up hardware (object + projector + PC, displays in "Extend")
  → New project
  → Projection setup: Fullscreen on the projector display (turn the projection cursor on)
  → Drag predefined shapes / Draw mode → place points on the real object (Magnet to snap, arrow keys to nudge)
  → Group faces by role (Group 1 = sides, Group 2 = centre)
  → Per group: turn effects on and tune them (Outline / Filling / Transformation)
  → Add sequence(s); per sequence: different effects, players (media), post shaders
  → Set sequence durations; add start/end transitions
  → Press play on the sequencer = the show
```

### Settings visible on screen (transcribed)

- Projection setup: `Windowed` Width `800` Height `600` | `Fullscreen` screens `Desk`, `1` (1 = projector).
- Outline / Border: `Basic`, Color Fixed white, Thickness `1`.
- Outline / Line: `Normal`, Color white, Thickness `5`, Line Length `50`, Dashes `1`, Speed `50`, Phase Offset `0.02`.
- Outline / Repeat: Outline Duplications `9`, Depth `80`, Path Origin `Custom`.
- Filling / Color / Gradient: colours `#6d4eff` → `#f9d423` (tried), final blue → green. Motion `None`, Direction `0 deg`, Phase Offset `0`.
- Transformation / Structure / Radial Glow: Color black, Thickness `6`, Speed `50`, Instances `5 × 1` (from 15), Inner Offset `0`, Origin `Custom`, Segments for ellipses `6`.
- Filling / Special / Stripes (Group 2 over the video): Color black, Speed `50`, Stripes Width `20`, Direction `42 deg`.
- Filling / Special / Outside (Group 1): Color white, Fill Percentage `50`, Origin `Custom`.
- Player: media `HMLoop_Mercury.m…` (~6 s), display mode Background → All Groups → Solo Group (Group 2 / Group 1).
- Post Shaders: `Strobe` = `46`.
- Sequences: `0` = `00:00:05`, `1` = `00:00:10`. Transitions: Start/End animation, families Swipe / Stars / Fade.
- Tempo: `BPM 120`.
- Shortcuts mentioned: `Alt + drag` = resize a player. Arrow keys = nudge selected points.

No code is shown in the video. Everything is done in the GUI.

---

## How to build your own version

### A. Your own mapped piece using HeavyM (closest to the video)

**You need:**
1. **An object with flat faces, matte and light‑coloured** (white is best). Folded card, foam board, plywood panels or boxes all work. Projection mapping is easiest when each face is a flat polygon.
2. **A projector.** Any projector works for a small object in a dark room. Brighter (more lumens) is better in ambient light. Mount it so its whole beam covers the object, and **never move it after mapping** (any move shifts every face).
3. **A PC/Mac with a spare video output** (HDMI) and **HeavyM**. A free trial is advertised in the video description (heavym.net). Licensing and trial limits for the current version were not checked.
4. **Windows display mode: "Extend"** (Win+P → Extend). This is required for fullscreen output to the projector.

**Steps:**
1. Place the object and projector. Point the projector so the object sits inside the image with some margin. Focus it.
2. HeavyM → `Create New Project` → Projection setup (projector icon or **Projection** menu) → `Fullscreen` → select the projector's screen tile → `Ok`.
3. Turn on the projection cursor (`+` in Creative tools) so you can see the mouse on the object.
4. For each face: drag a triangle/square from **Predefined shapes** (or use the pen **Draw mode** for odd shapes), then drag its corners onto the real corners. Use **Magnet** so neighbouring faces share corners exactly. Zoom in and nudge with the **arrow keys**. **Look at the object, not the screen.**
5. Rename faces in the Layers panel. Make groups by role (e.g. "centre", "sides", "top"). The `+` adds a group, and you move faces into it.
6. Select a group → Outline: turn off the default Border, turn on `Line` and `Repeat` (try Duplications 9, Depth 80). For a second group use Filling → Gradient and Transformation → Structure → Radial Glow.
7. Add a sequence (`+` in the sequencer) and build a contrasting look: a Player (picture icon in Predefined shapes) with a video loop, a display mode (right‑click the player layer), Stripes on top, and a `Strobe` post shader.
8. Set each sequence's duration (beats or seconds), turn on Start/End transitions, set BPM or turn on Audio Analysis if you want it to react to music.
9. Press play on the sequencer. Save the `.hm` project.

**Tips the video implies:** hide or lock faces you're done with, so you don't knock them out of place. Keep effects on groups, not single faces, so restyling is fast. Use separate sequences instead of piling every effect into one scene.

### B. If you want to build your *own mapping software* (what HeavyM does under the hood)

The video doesn't show code. Based on the UI, the software needs these parts:
- **Output window:** a borderless fullscreen window on the second monitor that renders at the projector's native resolution (e.g. using OpenGL/WebGL, TouchDesigner, openFrameworks, Processing, Unity, or a browser canvas).
- **Shape editor:** a list of polygons (in output‑pixel coordinates) with draggable vertices, snapping (magnet), and arrow‑key nudging. Save and load them as JSON.
- **Groups:** each polygon belongs to a group. Each group holds an effect stack with parameters (thickness, speed, phase offset, colours, instances…).
- **Per‑face rendering:** for each polygon, clip (mask) to the polygon and run a fragment shader for the effect. Edge/outline effects use distance‑to‑edge. "Repeat"/"Radial glow" scale the polygon toward its centre/origin N times. Stripes/gradients use a direction angle. Animate with `time * speed + phase`.
- **Media:** decode video/webcam into a texture. Draw it full‑screen (background), or masked by all polygons or by one group's polygons (the 3 display modes).
- **Post pass:** render everything to an offscreen buffer, then apply whole‑frame shaders (strobe = flash the frame at a rate).
- **Sequencer:** a list of scenes (each a full parameter snapshot) with durations in seconds or beats (from BPM / tap tempo), and cross‑fade or wipe transitions between scenes.
- **Audio reactivity (optional):** FFT of the mic/line input into Bass/Mid/High levels that can drive any parameter instead of `Fixed`.

Ready‑made alternatives if you don't want to code everything: MadMapper, Resolume Arena (Advanced Output), TouchDesigner (Kantan Mapper), MapMapper/LPMT (free), or HeavyM itself.

### Unknowns / gaps the video doesn't show

- **Sculpture build:** size, material and construction are not explained. It looks like white folded panels on a black pole stand.
- **Projector:** model, brightness, resolution and distance are not stated. It is only seen briefly on the table (5:24).
- **PC requirements**, and current HeavyM pricing, trial limits and licensing: not covered.
- **What the other `Fixed` modulation modes do** (e.g. tempo/audio‑driven), how **Masks** are used, the **Rotation** transformation, the **Snake** fill, and the other `Change Content` sources (only `Live Cam` is named on screen).
- **Audio:** the tempo/audio modules are shown but not used (BPM stays 120, Audio Analysis is off).
- **Some steps are skipped:** edits between cuts (e.g. sequence 1's exact final settings, Group 1's last fill type) are partly off screen. The settings above are what is readable in the frames.
- **Version:** this is HeavyM 1.11 (2019). Current versions have a different interface. Use the channel's newer playlist linked in the video description: https://www.youtube.com/playlist?list=PLwsgogx5aiUIjWYGSk0GCD1gDGgfgY4CU

---

## Video chapters (from the description)

`00:00` Intro · `00:19` Interface overview · `01:14` Opening the projection · `01:38` Drawing faces and mapping a structure · `02:21` Adding Group effects: Outline, Filling, Transformation · `02:38` Creating groups of shapes · `03:16` Adding sequences · `03:23` Projecting multimedia sources in player shapes · `03:59` Combining external content & built-in effects · `04:20` Adding Output effects: Post Shaders · `04:37` Preparing a performance: setting durations & transitions for sequences

## How these files were made

Captured on 2026-12-02 in a separate Chrome profile without signing in. Each frame was seeked to (paused) and copied straight from the video element at native 720p, so no YouTube controls or overlays appear. Captions came from YouTube's "Show transcript" panel (English (United States) track). No downloader was installed.
