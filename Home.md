# Welcome to the Ambiantica Wiki!

> 🇫🇷 **Version française disponible ici :** [Guide d'Utilisation Complet (Français)](Guide-Utilisation-FR)

**Ambiantica** is an in-game visual node-based shader studio for **Minecraft Java 1.21.1** (**Fabric + Iris Shaders**). Build custom Iris shaderpacks visually from **117 nodes** and **10 presets**, preview changes live in your Minecraft world, expose configurable **Iris Shader Options**, and export standalone `.zip` shaderpacks ready to share—no manual GLSL coding required.

---

## Table of Contents
1. [Installation & Requirements](#1-installation--requirements)
2. [Opening Ambiantica & Studio Tour](#2-opening-ambiantica--studio-tour)
3. [Quick Start: Your First Custom Shader in 2 Minutes](#3-quick-start-your-first-custom-shader-in-2-minutes)
4. [Working with Nodes & Wires (Sockets, Colors, Cutting, Bypass)](#4-working-with-nodes--wires)
5. [Exposing Parameters to Iris Shader Options](#5-exposing-parameters-to-iris-shader-options)
6. [Using Presets & Managing Projects](#6-using-presets--managing-projects)
7. [Exporting a Standalone `.zip` Shaderpack](#7-exporting-a-standalone-zip-shaderpack)
8. [The 11 Node Categories (117 Nodes Overview)](#8-the-11-node-categories-117-nodes-overview)
9. [Personalizing the Studio UI (Themes, Accents, Animations)](#9-personalizing-the-studio-ui)
10. [Debugging, GLSL Inspector & Bug Reporter (`F8`)](#10-debugging-glsl-inspector--bug-reporter-f8)
11. [Full Keyboard & Mouse Controls](#11-full-keyboard--mouse-controls)
12. [Troubleshooting & FAQ](#12-troubleshooting--faq)

---

## 1. Installation & Requirements

### Required Mods & Versions
Make sure your Minecraft client profile has ALL of the following:
- **Minecraft Java Edition**: `1.21.1`
- **Mod Loader**: **Fabric Loader** (`>= 0.16.0`)
- **Java**: `21` or newer
- **Required Dependencies**:
  1. **Fabric API**
  2. **Iris Shaders** (`>= 1.7.0`) *(mandatory — declared as a required dependency)*
  3. **Sodium** *(required by Iris Shaders)*
- **Recommended Optional Mod**: **Mod Menu**

> ⚠️ Ambiantica is a **client-side mod only**. Do not install it on a dedicated server.

### Install Steps
1. Install **Fabric Loader** for Minecraft **1.21.1** in your launcher (Modrinth App, Prism Launcher, CurseForge App, or Official Launcher).
2. Drop **Fabric API**, **Sodium**, **Iris Shaders**, and **`ambiantica-1.0.0.jar`** into your `.minecraft/mods` folder.
3. Launch the game and join any singleplayer world or multiplayer server.

---

## 2. Opening Ambiantica & Studio Tour

Once inside a world:
- Press **`O`** (default keybind, customizable under *Options → Controls → Key Binds → Ambiantica*) to open **Ambiantica Studio**.
- Press **`Esc`** (or **`O`**) to return to the game while keeping your shader active in Iris.

### Workspace Layout

![Ambiantica Studio Overview](images/studio-overview.png)
*Ambiantica Studio open in-game with `Glass (25%)` see-through backdrop, live world shaders, node inspector, and minimap.*

```
+-----------------------------------------------------------------------+
| [T] Projects Presets Backdrop | - % + Fit Arrange || Bugs Export GLSL Settings ON/OFF LiveReload [N] |
+-----------------+-----------------------------------+-----------------+
|  NODE LIBRARY   |                                   |   PROPERTIES    |
|  Search...      |          NODE CANVAS              |   Selected Node |
|  > Input        |   (Nodes, Wires, Minimap)         |   - Sliders     |
|  > Color        |                                   |   - Dropdowns   |
|  > Post-Process |   RMB Drag (canvas): 3D Look      |   - Iris Option |
|  ...            |   Shift+A / Short RMB: Quick Add  |   - HOW IT WORKS|
+-----------------+-----------------------------------+-----------------+
```

1. **Top Toolbar**:
   - **`[T]` / `[N]`**: Toggle the left Node Library and right Properties Inspector panels cleanly.
   - **`Projects`**: Save/load named `.ambiantica` projects, save custom user presets, or start an empty graph.
   - **`Presets`**: Load one of the 10 built-in presets or any of your saved user presets.
   - **Backdrop (`Clear 5%` / `Glass 25%` / `Dark 85%`)**: Adjust how transparent the editor background is so you can see the 3D world behind the nodes while editing!
   - **Camera Controls (`-`, `%`, `+`, `Fit`, `Arrange`)**: Zoom, frame the whole graph (`F`), or auto-layout messy graphs cleanly (`L`).
   - **`Bugs`**: Open the Bug & Diagnostic Tracker (`F8`).
   - **`Export Zip`**: Package your shaderpack into `.minecraft/shaderpacks/<Name>.zip`.
   - **`GLSL`**: Inspect all generated `.vsh`/`.fsh`/`.properties` files and live Iris OpenGL errors.
   - **`Settings`**: Customize themes, accents, corners, wire look, UI animations, language (`EN`/`FR`/`Auto`), and live reload.
   - **`ON / OFF` & `Live Reload`**: Toggle automatic Iris compilation on every edit, or trigger a manual reload (`F5`).
2. **Left Panel (`T`)**: Searchable library of all 117 nodes grouped by category, plus drag-edge resizing.
3. **Center Canvas**: Interactive node workspace with minimap (bottom-right), zoom-scaled node cards, inline sliders/dropdowns, and live 3D camera rotation when dragging with the right mouse button.
4. **Right Panel (`N`)**: Detailed inspector for the selected node: `Mute [M]`, `Preview` (isolate node), `Duplicate`, `Disconnect`, `Delete`, full parameter controls, **Expose in Iris Options**, and the beginner-friendly **"HOW IT WORKS"** guide box.

---

## 3. Quick Start: Your First Custom Shader in 2 Minutes

1. Join a Minecraft world and press **`O`**. On first launch, Ambiantica automatically loads the *Realistic Cinematic ACES* starter graph.
2. Make sure **`ON`** (green bolt) is active next to `Live Reload` in the top-right bar, or press **`F5`** once so Iris activates the live `Ambiantica-Live` shaderpack.
3. Click **`Backdrop`** (`Clear 5%` or `Glass 25%`) to clearly see your world behind the graph. **Right-click and drag** anywhere on the empty canvas to look around the 3D world while staying in the editor!
4. Add an effect:
   - Press **`Shift + A`** (or do a short **Right-Click** without dragging), type **`Bloom`** (or **`Vignette`**, **`Blur`**, **`Cel Shading`**), and click it.
   - Or search in the left Node Library and click/drag a node onto the canvas.
5. **Wire it in**:
   - Look at the wire entering **`Master Output → Screen Color`**.
   - Hold **`Ctrl + Left-Drag`** across that wire to cut it with the knife tool (or connect straight from the previous node's output into your new node's **`Color`** input, then wire your new node's **`Out`** into **`Master Output → Screen Color`**).
6. Tweak the sliders directly on the node card (or click a slider's number to type an exact value!) or in the right Inspector. Within ~0.5 seconds, Iris reloads your live world preview!

![Quick-Add Node Menu and Neon Shader Graph](images/quickadd-cyberpunk.png)
*Opening Quick-Add (`Shift + A` / short right-click) directly over a wired shader graph.*

---

## 4. Working with Nodes & Wires

### Pin (Socket) Colors & Compatibility
Each circle on the left (inputs) or right (outputs) of a node is color-coded by data type:
- **Yellow (`Color` / `vec4`)**: RGBA image/color data
- **Gray (`Float`)**: Decimal number (e.g. intensity, threshold, time)
- **Sage Green (`Int`)**: Whole integer
- **Indigo / Blue-Purple / Violet (`vec2` / `vec3` / `vec4`)**: 2D/3D/4D coordinates, normals, or vectors
- **Lavender (`Boolean`)**: True / False condition for Logic/If nodes
- **Green (`Sampler2D`)**: Raw texture sampler (`colortex0`, depth, etc.) — *can only connect to another `Sampler2D` pin!*

> **Tip:** Numeric, Vector, Color, and Boolean pins automatically cast when connected (for example, plugging a `Float` into a `Color` converts brightness to grayscale), **except `Sampler2D`**, which strictly requires `Sampler2D`. Cycles (feedback loops back into the same node) are automatically blocked.

### Useful Node Actions
- **Mute (`M` or `Mute` button)**: Bypass a node while keeping its wires attached! Color passes straight through muted nodes so you can A/B test effects instantly.
- **Isolate Preview (`Ctrl + Shift + Click` on a node, or Inspector `Preview`)**: Temporarily sends that single node's output straight to the screen (`PREVIEW` cyan border) so you can inspect masks, depth buffers, noise patterns, or intermediate passes. Click again to restore full graph preview.
- **Collapse (`H` or node header chevron)**: Fold a node to save canvas space.
- **Inline Editing**: Drag sliders horizontally on the card, OR **click the numeric readout** to type an exact number (`Enter` to confirm, `Esc` to cancel).

---

## 5. Exposing Parameters to Iris Shader Options

Want players who download your exported `.zip` shaderpack to tweak settings in **Iris → Shader Pack Settings** without opening Ambiantica?

1. Add a **`Float Value`** (`const_float`) or **`Color Constant`** (`const_color`) node and wire it into any effect parameter (e.g. Bloom Intensity, Fog Density, Sun Tint).
2. Select that constant node and check **`Expose in Iris Options`** in the right Inspector (`[N]`).
3. Configure:
   - **Iris Option Label**: Name shown in Iris's menu (e.g., `Bloom Strength`).
   - **Control Type**: `Slider` (continuous range) or `Click Values` (stepped choices).
   - **Min / Max / Step** (or space-separated values).
4. When you click **Live Reload** or **Export `.zip`**, Ambiantica automatically generates `shaders/shaders.properties` plus `shaders/lang/en_us.lang` and `fr_fr.lang`!

---

## 6. Using Presets & Managing Projects

### 10 Built-in Presets (`Presets` menu)
Use presets to learn node wiring patterns or jump-start your shader:
1. **Realistic Cinematic ACES** *(Realistic)* — Volumetric depth fog, ACES filmic tone curve, subtle vignette.
2. **Anime / Toon Shading** *(Stylized / Cartoon)* — Banded cel-shading with stylized shadows and warm highlights.
3. **Manga / Comic Blocks** *(Stylized / Comic)* — Bold geometric block outlines with cel-shading.
4. **Dreamy Fantasy Atmosphere** *(Fantasy)* — Soft glowing atmosphere and golden color grading.
5. **Cyberpunk Neon & Bloom** *(Sci-Fi)* — Optical bloom halos, Fresnel rim lighting, high contrast.
6. **Retro Arcade & PS1** *(Retro)* — Pixel mosaic, CRT scanlines, chromatic dispersion, film grain.
7. **Tropical Ocean & Caustics** *(Nature)* — Animated water caustics and aquatic color grading.
8. **Vibrant 3D Shadows & Water** *(Realistic)* — Realtime shadow map, waving foliage, reflective 3D water, ACES + Bloom.
9. **Glowing Ores & Torchlight** *(Fantasy)* — Material mask isolating emissive ores/lava/torches with soft bloom.
10. **Adaptive Night, Biome & Water** *(Conditions)* — Switches shader look automatically based on time of day, biome, and swimming underwater.

| Vibrant 3D Shadows & Water (Daytime) | Cyberpunk Neon & Bloom (Twilight) |
|---|---|
| ![Vibrant 3D Shadows & Water In-Game](images/world-vibrant-shaders.png) | ![Cyberpunk Neon & Bloom In-Game](images/world-cyberpunk-bloom.png) |

### Projects & Autosave Locations
Ambiantica continuously auto-saves your work inside your `.minecraft` folder:
- Active graph autosave: `.minecraft/ambiantica/autosave.json`
- UI state & preferences: `.minecraft/ambiantica/studio-state.json`
- Named projects: `.minecraft/ambiantica/projects/<Name>.ambiantica` *(save/load/delete via `Projects`)*
- Custom user presets: `.minecraft/ambiantica/user-presets/<Name>.ambiantica` *(click `Preset` in `Projects` to save, then load anytime from `Presets`)*

---

## 7. Exporting a Standalone `.zip` Shaderpack

When your shader is finished:
1. Click **`Export Zip`** in the top toolbar.
2. Enter your desired shaderpack name.
3. Click **`Export .zip`**.
4. Find your ready-to-share shaderpack at **`.minecraft/shaderpacks/<Name>.zip`**.

Anyone using **Iris Shaders** (or compatible shader loaders) can install your exported `.zip` normally—they **do not** need Ambiantica installed just to run the exported `.zip` shaderpack!

---

## 8. The 11 Node Categories (117 Nodes Overview)

Ambiantica automatically optimizes your graph when compiling:
- **Unconnected nodes emit zero GLSL** (zero performance cost).
- **2D post-processing chains** automatically split into multi-pass `composite*.fsh` + `final.fsh` stages with auxiliary buffers (`colortex3`–`colortex6`).
- **3D world shaders** (`gbuffers_terrain`, `gbuffers_water`, `gbuffers_entities`, `gbuffers_hand`, `gbuffers_weather`, `shadow`, `block.properties`) are generated automatically on demand only when your graph uses 3D lighting, shadow, PBR, water, weather, or waving foliage nodes.

Categories:
1. **Input**: Screen image/depth (`Texture Sampler`), `Time & Animation`, `Screen & UV`, `Depth & Distance`, `Sun & Moon Cycle`, `World Position`, `Camera Info`, `World Dynamics`.
2. **Math**: `Math Operator`, `Mix / Lerp`, `Float Lerp`, `Clamp`, `Step / Smoothstep`, `Trig Math`, `Extended Math`, `Map Range`, `Random`, `Vector Math`, `Vector Split`, `Vector Combine`, `Float Value`, `Color Constant`.
3. **Conditions & Logic**: `Biome & Climate Condition`, `World Env Condition`, `Player State Condition`, `Compare`, `Logic Gate`, `If / Else Branch`, `Multi Switch`.
4. **Color**: `Color Grading`, `HSV & Vibrance`, `White Balance & Split Tone`, `Lift/Gamma/Gain`, `Channel Mixer`, `Cinematic Look`, `Gradient Map`, `Bayer Dither`, `Tone Mapping`, `Posterize`, `Color Blend`, `Color Ramp`.
5. **Lighting & PBR**: `Toon / Cel Shading`, `Fresnel Rim`, `Blinn-Phong Specular`, `Shadow Map Light`, `Colored Glass Shadows`, `SSAO`, `Torch & Emissive Light`, `Subsurface Scattering`, `Ambient Darkness`, `Player Flashlight`, `PBR Texture Reader`, `Parallax POM`, `PBR Surface Lighting`, `RT Global Illumination`, `RT Colored Emissive Light`, `RT SSR Reflections`, `RT Contact Shadows`, `Block Outlines`, `Block Surface Direction`.
6. **Atmosphere & Sky**: `Custom Sun`, `Custom Sky Gradient`, `Procedural Clouds`, `Stars & Aurora`, `Milky Way & Nebula`, `Rainbow`, `Ground Mist`, `Dimension Sky`, `Volumetric Fog`, `Waving Foliage`, `Rain Style`, `Ambient Particles`, `World Curvature`.
7. **Water & Fluids**: `3D Water Surface`, `Water Absorption`, `Water Shoreline Foam`, `Water Caustics`, `Lava Surface`, `Underwater Distortion`, `Godrays`, `Rain Puddles`.
8. **Post-Processing**: `Vignette`, `Optical Bloom`, `Halation`, `Sun Lens Flare`, `Auto Exposure`, `Anti-Aliasing`, `CAS Sharpen`, `Motion Blur`, `Action Feedback`, `Chromatic Aberration`, `Glitch / VHS`, `Kuwahara Paint`, `Sketch / Blueprint`, `Tilt-Shift`, `Retro Palette`, `Film Grain`, `Pixelate`, `Depth of Field`, `Blur`, `Distortion`, `Screen Droplets`, `CRT Scanlines`.
9. **Noise & Procedural**: `Simplex Noise`, `Voronoi Noise`, `FBM Noise`, `World Noise 3D`, `Block Detail Overlay`.
10. **Utility**: `Surface Mask`, `Block Material Mask`, `Depth Range Mask`, `Terrain Zone Mask`, `Procedural Shapes 2D`, `Surface Geometry`, `UV Transform`, `Custom GLSL`.
11. **Output / Master**: `Master Output` (every final shader needs at least one output wired to `Master Output`).

> 💡 Every single node includes built-in documentation in the right Inspector (**HOW IT WORKS** + **Tip**) in both English and French!

---

## 9. Personalizing the Studio UI

Open **`Settings`** from the top toolbar:
- **Appearance tab**:
  - **Interface Language**: `Auto (MC)`, `English`, or `Français` (switches live without restarting!).
  - **6 Themes**: `Blender Dark`, `Obsidian Cyan`, `Nord Slate`, `Amber Graphite`, `Midnight Violet`, `Emerald Noir`.
  - **8 Accent Color Overrides**: `Default`, `Blue`, `Orange`, `Emerald`, `Violet`, `Rose`, `Gold`, `Cyan`.
  - **3 Corner Styles**: `Sharp`, `Balanced`, `Soft`.
  - **Opacities**: Independent sliders for **Side Panel Opacity** (`55%–100%`) and **Canvas Background Opacity**.
- **Editor & Motion tab**:
  - **UI Animations**: `Snappy`, `Smooth`, or `Off`.
  - **Wire Style & Thickness**: `Blender Curves` / `Straight` / `Circuit (90°)` + `Thin` / `Normal` / `Bold` + **Animated Wire Data Flow** pulse toggle.
  - **Grid & Aids**: `Blender Grid (2-Level)`, `Dots Grid`, or `None`, `Snap Nodes to Grid (10px)`, `Show Canvas Minimap`.
- **Compiler & Keys tab**:
  - **Auto-Reload Iris on Edit**, **Hover Node Descriptions**, **Show Guide in Node Inspector**, plus an in-app Keyboard Shortcuts reference and **Reset Defaults**.

![Studio Preferences and 6 UI Themes](images/settings-themes.png)
*The Appearance settings tab showcasing the 6 studio themes, 8 accent overrides, corner styles, and opacity sliders.*

---

## 10. Debugging, GLSL Inspector & Bug Reporter (`F8`)

### GLSL Inspector (`GLSL` button)
If a node setup produces unexpected output or an OpenGL warning:
- Click **`GLSL`** (turns red **`! GLSL`** if a compilation or Iris pipeline error occurs).
- Inspect the generated shaders pass by pass (`final.fsh`, `composite*.fsh`, `gbuffers_*`, `shaders.properties`) and check the **`Diagnostics`** tab for Iris error logs.

![Shader GLSL & Iris Diagnostics Modal](images/glsl-diagnostics.png)
*Inspecting compiler status, generated shader files, and Iris OpenGL diagnostics.*

### Bug Reporter (`F8` or `Bugs` button)
Found a bug in Ambiantica?
1. Press **`F8`** (in-game or inside the Studio) or click **`Bugs`**.
2. Describe what happened and pick a category/severity. Ambiantica automatically attaches your Minecraft/Iris/Sodium/GPU environment, current node graph snapshot, compiler status, and recent Iris log errors.
3. Click **`Export .json`** or **`Export .txt`** (saved to `.minecraft/ambiantica/bug-reports/` and path copied to clipboard) or **`Copy Text`** and attach it when opening a **[GitHub Issue](https://github.com/CameleonGamer/Ambiantica/issues)**.

---

## 11. Full Keyboard & Mouse Controls

| Action | Control |
|---|---|
| Open / Close Ambiantica Studio | `O` / `Esc` |
| Open Bug Reporter / Debug Modal | `F8` |
| Compile & Live Reload Iris | `F5` |
| Quick-Add Node Menu | `Shift + A` or short `Right-Click` on canvas |
| Pan Canvas | `Left-Drag` empty area, `Middle-Drag`, or `Space + Left-Drag` |
| Zoom In / Out | `Mouse Scroll` |
| Rotate 3D World Behind Canvas | `Right-Drag` on canvas (`>= 4 px`) |
| Frame Entire Graph / Auto-Arrange | `F` / `L` |
| Select / Box Select | `Click` / `Shift + Click` / `Shift + Left-Drag` |
| Knife Cut Wires | `Ctrl + Left-Drag` across wires |
| Duplicate / Delete Selected | `Ctrl + D` / `Delete` or `Backspace` |
| Collapse / Mute Selected Nodes | `H` / `M` |
| Isolate Node Preview | `Ctrl + Shift + Click` on node |
| Toggle Left / Right Panels | `T` / `N` |
| Undo / Redo | `Ctrl + Z` / `Ctrl + Y` |
| Type Exact Slider Number | Click the number on any node or inspector slider |

---

## 12. Troubleshooting & FAQ

- **Shaders don't appear after editing nodes:**
  Check that the **`ON`** bolt next to `Live Reload` is active (or press **`F5`**), that your nodes ultimately connect into **`Master Output → Screen Color`**, and that **Shaders are Enabled** in Minecraft's Iris Video Settings (`Shader Packs` menu shows `Ambiantica-Live` selected).
- **`Live Reload` shows `! GLSL` or Iris reports an error:**
  Click **`GLSL` → `Diagnostics`** to see the exact OpenGL error line, or press **`F8`** to capture a diagnostic snapshot for a bug report.
- **I want to reset my graph or start clean:**
  Open **`Projects` → `New Empty Project`**, or load any built-in preset from **`Presets`**.
- **Do players need Ambiantica to play with my exported shaderpack?**
  No! Shaderpacks exported via **`Export Zip`** (`.minecraft/shaderpacks/<Name>.zip`) are standard Iris shaderpacks and only require Iris Shaders (or another compatible shader loader).
