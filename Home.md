<html><head></head><body><h1>Expore — Map Making Guide</h1>
<p>This guide covers everything needed to build a custom map for the <strong>Expore</strong> engine: setting up TrenchBroom, every entity the engine understands and its editable properties, the texture/material pipeline, compiling with q3map2, configuring the per-map <code>index.html</code>, and playing the finished map.</p>
<p>It assumes basic familiarity with brush-based level editors (TrenchBroom's brush/vertex tools, texture application, etc.) — it does <strong>not</strong> re-teach generic Quake-style mapping, only what is specific to Expore.</p>
<h2>Table of Contents</h2>
<ol>
<li><a href="#1-overview">Overview</a></li>
<li><a href="#2-requirements">Requirements</a></li>
<li><a href="#3-project-and-folder-structure">Project and Folder Structure</a></li>
<li><a href="#4-setting-up-trenchbroom">Setting Up TrenchBroom</a></li>
<li><a href="#5-quick-start-your-first-map">Quick Start: Your First Map</a></li>
<li><a href="#6-core-concept-visibility-vs-solidity">Core Concept: Visibility vs Solidity</a></li>
<li><a href="#7-entity-reference">Entity Reference</a></li>
<li><a href="#8-special-and-utility-textures">Special and Utility Textures</a></li>
<li><a href="#9-textures-and-materials-at-runtime">Textures and Materials at Runtime</a></li>
<li><a href="#10-compiling-the-map">Compiling the Map</a></li>
<li><a href="#11-map-configuration-indexhtml">Map Configuration: index.html</a></li>
<li><a href="#12-audio">Audio</a></li>
<li><a href="#13-playing-the-map-and-controls">Playing the Map and Controls</a></li>
<li><a href="#14-multiplayer-and-chat">Multiplayer and Chat</a></li>
<li><a href="#15-tips-gotchas-and-troubleshooting">Tips, Gotchas and Troubleshooting</a></li>
<li><a href="#16-quick-checklist">Quick Checklist</a></li>
</ol>
<hr>
<h2>1. Overview</h2>
<p>Expore renders compiled <strong>Quake 3 BSP maps</strong> (<code>.bsp</code> / gzip-compressed <code>.expore</code>) in the browser using Three.js. A map is built exactly like a classic Quake 3 level — brushes + entities in TrenchBroom, compiled with <code>q3map2</code> — and then dropped next to a small per-map <code>index.html</code> that boots the shared engine (<code>engine.js</code>, <code>bsp_loader.js</code>, <code>bsp_worker.js</code>, <code>physics.js</code>, <code>multiplayer.js</code>, <code>chat_overlay.js</code>), all hosted centrally and loaded by URL.</p>
<p>Only a <strong>specific, custom subset</strong> of entities is understood by Expore's BSP parser (listed in section 7). Any other stock Quake 3 classname (items, weapons, monsters, <code>trigger_multiple</code>, <code>target_*</code>, <code>misc_model</code>, etc.) will compile without errors but is <strong>silently ignored at runtime</strong> — it simply won't do anything.</p>
<h2>2. Requirements</h2>
<ul>
<li><strong>TrenchBroom</strong> — the map editor.</li>
<li><strong>q3map2</strong> — already bundled in the <code>Map Maker</code> package (see section 10), no separate install needed. On Linux, if the bundled native binary doesn't run, the compile script falls back to the bundled Windows <code>.exe</code> through <strong>Wine</strong>, if installed.</li>
<li>A local web server for testing. The engine uses ES module imports, <code>fetch</code>, and <code>DecompressionStream</code> — it will <strong>not</strong> work opened directly from <code>file://</code>. The <strong>VS Code "Live Preview" extension</strong> is the recommended way to do this — open the deploy folder in VS Code and use it to serve + open the page with one click.</li>
<li>Any modern evergreen browser (Chrome/Edge/Firefox) for testing — <code>DecompressionStream</code> and <code>ImageDecoder</code> (used for animated textures) are required for full functionality.</li>
</ul>
<h2>3. Project and Folder Structure</h2>
<p>There are two distinct folders in play: the <strong>compile workspace</strong> (where you edit and compile the map) and the <strong>deployed map folder</strong> (what you actually upload / serve to players). Textures in each serve a different purpose — see section 9.</p>
<h3>Compile workspace</h3>
<pre><code>Map Maker/
  baseq3/
    maps/
      yourmap.map          &lt;- the file you edit in TrenchBroom
      yourmap.bsp          &lt;- q3map2 output (same folder as the .map)
    scripts/
      shaderlist.txt        &lt;- one shader filename per line, no extension
      common.shader         &lt;- clip / utility surface definitions
      lights.shader         &lt;- light-emitting &amp; sky surface definitions
      yourmap.shader        &lt;- (optional) your own custom shaders — add its
                                name to shaderlist.txt or q3map2 won't load it
    textures/
      common/
        clip.jpg             &lt;- any real image; q3map2 only needs this to
        ...                     read dimensions and bake lighting correctly
      lights/
        light_sky.jpg
      yourmap/
        ...                   &lt;- your compile-time texture stand-ins
</code></pre>
<h3>Deployed map folder (what gets served to players)</h3>
<pre><code>your-deployed-map/
  index.html                 &lt;- copy of Map Maker/index.html, edited
  yourmap.expore              &lt;- compiled map (gzip), or yourmap.bsp
  textures/                   &lt;- RUNTIME textures (can differ from compile-time!)
  background.mp3               (optional — looping background music)
  steps.mp3                    (optional — footstep sound)
</code></pre>
<p>The runtime <code>textures/</code> folder is read independently by the JS engine at load time — it is <strong>not</strong> the same folder q3map2 compiled against, and the files inside it can be completely different formats. See section 9 for why this matters.</p>
<h2>4. Setting Up TrenchBroom</h2>
<ol>
<li>Install TrenchBroom.</li>
<li>File → New Map, and choose <strong>Quake 3: Legacy</strong> as the game. This is a built-in TrenchBroom game configuration, so the standard Quake 3 entities Expore uses — <code>light</code>, <code>light_spot</code>, <code>light_point</code>, <code>info_player_start</code>, <code>func_wall</code>, <code>func_illusionary</code>, <code>func_detail</code>, <code>func_fog</code> — are already defined out of the box. No custom entity definition file is needed for any of these.</li>
<li>The first time you pick this game, TrenchBroom asks for its <strong>Game Path</strong> — point it at your <code>Map Maker</code> folder (the one that <em>contains</em> <code>baseq3</code>). TrenchBroom remembers this per-game for future maps, and uses it to find <code>baseq3/textures/…</code> and <code>baseq3/scripts/…</code> for the in-editor texture browser and compiler.</li>
<li><code>trigger_portal</code> is Anton's own custom entity and is <strong>not</strong> part of the stock Quake 3 definitions, so it won't show up in the entity browser with auto-completed keys. Place it as a generic point entity, type <code>trigger_portal</code> into its classname field, and add its keys (<code>target_url</code>, <code>label</code>, <code>color</code>, <code>angle</code>, <code>billboard</code>, <code>size</code>, <code>width</code>, <code>height</code>, <code>opacity</code> — see section 7.4) one by one with the property table's "+" button.</li>
<li><em>(Optional)</em> File → Compile Profile… — wire in <code>_compilemap.cmd</code> (section 10) as the Run Tool so you can compile from within TrenchBroom.</li>
</ol>
<h2>5. Quick Start: Your First Map</h2>
<ol>
<li>Build a simple room (floor, ceiling, four walls) with the brush tool and apply a real texture to every face.</li>
<li>Place an <code>info_player_start</code> entity above the floor, inside the room.</li>
<li>Place at least one <code>light</code> entity (or set worldspawn's <code>_ambient</code>), or the compiled room will be pitch black once lit.</li>
<li>Optionally place a <code>trigger_portal</code> as a clickable exit.</li>
<li>Save the <code>.map</code> file into <code>Map Maker/baseq3/maps/</code>.</li>
<li>Compile it by running <code>_CompileMap.sh</code>/<code>_CompileMap.cmd</code> (section 10) — pick PREVIEW mode for a fast first test.</li>
<li>Copy the compiled <code>.bsp</code>/<code>.expore</code> file and a copy of <code>Map Maker/index.html</code> (with <code>mapUrl</code> updated) into a deploy folder, together with a <code>textures/</code> folder holding the <em>runtime</em> copies of every texture you used.</li>
<li>Serve that folder locally (VS Code Live Preview is easiest) and open it in a browser (section 13).</li>
</ol>
<h2>6. Core Concept: Visibility vs Solidity</h2>
<p>This is the single most important thing to understand about how Expore differs from a "normal" game engine's editor workflow — <strong>visibility and solidity are two independent switches</strong>:</p>
<ul>
<li><strong>Visibility</strong> is controlled purely by the <strong>texture name</strong> on a face (see section 8's invisible-texture list). It is checked directly by the JS loader against a fixed list — it has nothing to do with any <code>surfaceparm</code> in your compile-time shader.</li>
<li><strong>Solidity</strong> (whether the player collides with it) is controlled purely by the <strong>entity classname</strong> the brush belongs to. A plain worldspawn brush is <em>always</em> solid, no matter what texture is on it. Only <code>func_wall</code> / <code>func_illusionary</code> / <code>func_detail</code> / <code>func_fog</code> (section 7.5) remove solidity.</li>
</ul>
<p>Mix and match as needed:</p>

Texture | Entity | Result
-- | -- | --
common/clip | worldspawn (plain brush) | Invisible wall — classic out-of-bounds barrier
Any normal texture | func_illusionary | Visible, walk-through decoration
common/clip | func_illusionary | Invisible and walk-through — exists in neither sense, rarely useful
Any normal texture | worldspawn (plain brush) | A normal, visible, solid wall


<h2>15. Tips, Gotchas and Troubleshooting</h2>
<ul>
<li>Keep <strong>all texture filenames lowercase</strong> — q3map2 lowercases texture paths in the compiled BSP, and Linux servers are case-sensitive.</li>
<li><code>-vis</code> must always run <strong>between</strong> <code>-bsp</code> and <code>-light</code>.</li>
<li>An <code>lmIdx = -1</code> on a face is normal for small/simple maps — nothing is wrong, it just falls back to lightmap page 0.</li>
<li><strong>Bezier patches</strong> render as their raw control-point grid rather than a smoothly subdivided surface — use a high enough control-point density in TrenchBroom if you need visibly smooth curves.</li>
<li>If the console warns about the lightmap atlas exceeding 4096px, lower q3map2's <code>-lightmapsize</code> (default <code>128</code>) or split the map into smaller pieces.</li>
<li><code>q3map_surfacelight</code> wildcards in <code>shaderlist.txt</code> don't work at the <code>-light</code> pass — every light-emitting texture needs its own explicit shader block.</li>
<li>A <code>.frag</code> shader texture only animates if <code>u_time</code> (or <code>u_mouse</code>/<code>u_date</code>) is referenced <strong>more than once</strong> in its source.</li>
<li>Use <strong>exactly one</strong> <code>info_player_start</code> per map.</li>
<li>Remember section 6: texture name controls visibility, entity classname controls solidity — they're independent.</li>
<li><code>common/skip</code>, <code>common/caulk</code>, and <code>common/trigger</code> must use the <code>common/</code> prefix; <code>clip</code>, <code>nodraw</code>, and <code>hint</code> also work without it.</li>
</ul>
<h2>16. Quick Checklist</h2>
<ol>
<li>Set up TrenchBroom with the "Quake 3: Legacy" game and correct Game Path (section 4).</li>
<li>Build brushes, texture every face.</li>
<li>Add <code>info_player_start</code>, at least one <code>light</code> (or worldspawn <code>_ambient</code>).</li>
<li>Add <code>trigger_portal</code>s as needed for navigation/media/audio.</li>
<li>Use <code>func_wall</code>/<code>func_illusionary</code>/<code>func_detail</code>/<code>func_fog</code> for non-solid decoration; <code>common/clip</code>, <code>common/caulk</code>, etc. for invisible collision/sealing.</li>
<li>Save into <code>Map Maker/baseq3/maps/</code>.</li>
<li>Run <code>_CompileMap.sh</code>/<code>_CompileMap.cmd</code>, pick the map, and choose a quality mode (PREVIEW while iterating).</li>
<li>Copy the compiled file + <code>Map Maker/index.html</code> (edited) + a runtime <code>textures/</code> folder into your deploy folder; add <code>background.*</code>/<code>steps.*</code> if wanted.</li>
<li>Serve over local HTTP (VS Code Live Preview) and playtest; grab in-place teleport coordinates from the URL bar as needed.</li>
<li>For final deploy, run the compiler again in EXTREME mode.</li>
</ol></body></html># Expore — Map Making Guide

This guide covers everything needed to build a custom map for the **Expore** engine: setting up TrenchBroom, every entity the engine understands and its editable properties, the texture/material pipeline, compiling with q3map2, configuring the per-map `index.html`, and playing the finished map.

It assumes basic familiarity with brush-based level editors (TrenchBroom's brush/vertex tools, texture application, etc.) — it does **not** re-teach generic Quake-style mapping, only what is specific to Expore.

## Table of Contents

1. [[Overview](https://github.com/SpelecAnton/Expore/wiki/Home/_edit#1-overview)](#1-overview)
2. [[Requirements](https://github.com/SpelecAnton/Expore/wiki/Home/_edit#2-requirements)](#2-requirements)
3. [[Project and Folder Structure](https://github.com/SpelecAnton/Expore/wiki/Home/_edit#3-project-and-folder-structure)](#3-project-and-folder-structure)
4. [[Setting Up TrenchBroom](https://github.com/SpelecAnton/Expore/wiki/Home/_edit#4-setting-up-trenchbroom)](#4-setting-up-trenchbroom)
5. [[Quick Start: Your First Map](https://github.com/SpelecAnton/Expore/wiki/Home/_edit#5-quick-start-your-first-map)](#5-quick-start-your-first-map)
6. [[Core Concept: Visibility vs Solidity](https://github.com/SpelecAnton/Expore/wiki/Home/_edit#6-core-concept-visibility-vs-solidity)](#6-core-concept-visibility-vs-solidity)
7. [[Entity Reference](https://github.com/SpelecAnton/Expore/wiki/Home/_edit#7-entity-reference)](#7-entity-reference)
8. [[Special and Utility Textures](https://github.com/SpelecAnton/Expore/wiki/Home/_edit#8-special-and-utility-textures)](#8-special-and-utility-textures)
9. [[Textures and Materials at Runtime](https://github.com/SpelecAnton/Expore/wiki/Home/_edit#9-textures-and-materials-at-runtime)](#9-textures-and-materials-at-runtime)
10. [[Compiling the Map](https://github.com/SpelecAnton/Expore/wiki/Home/_edit#10-compiling-the-map)](#10-compiling-the-map)
11. [[Map Configuration: index.html](https://github.com/SpelecAnton/Expore/wiki/Home/_edit#11-map-configuration-indexhtml)](#11-map-configuration-indexhtml)
12. [[Audio](https://github.com/SpelecAnton/Expore/wiki/Home/_edit#12-audio)](#12-audio)
13. [[Playing the Map and Controls](https://github.com/SpelecAnton/Expore/wiki/Home/_edit#13-playing-the-map-and-controls)](#13-playing-the-map-and-controls)
14. [[Multiplayer and Chat](https://github.com/SpelecAnton/Expore/wiki/Home/_edit#14-multiplayer-and-chat)](#14-multiplayer-and-chat)
15. [[Tips, Gotchas and Troubleshooting](https://github.com/SpelecAnton/Expore/wiki/Home/_edit#15-tips-gotchas-and-troubleshooting)](#15-tips-gotchas-and-troubleshooting)
16. [[Quick Checklist](https://github.com/SpelecAnton/Expore/wiki/Home/_edit#16-quick-checklist)](#16-quick-checklist)

---

## 1. Overview

Expore renders compiled **Quake 3 BSP maps** (`.bsp` / gzip-compressed `.expore`) in the browser using Three.js. A map is built exactly like a classic Quake 3 level — brushes + entities in TrenchBroom, compiled with `q3map2` — and then dropped next to a small per-map `index.html` that boots the shared engine (`engine.js`, `bsp_loader.js`, `bsp_worker.js`, `physics.js`, `multiplayer.js`, `chat_overlay.js`), all hosted centrally and loaded by URL.

Only a **specific, custom subset** of entities is understood by Expore's BSP parser (listed in section 7). Any other stock Quake 3 classname (items, weapons, monsters, `trigger_multiple`, `target_*`, `misc_model`, etc.) will compile without errors but is **silently ignored at runtime** — it simply won't do anything.

## 2. Requirements

- **TrenchBroom** — the map editor.
- **q3map2** — already bundled in the `Map Maker` package (see section 10), no separate install needed. On Linux, if the bundled native binary doesn't run, the compile script falls back to the bundled Windows `.exe` through **Wine**, if installed.
- A local web server for testing. The engine uses ES module imports, `fetch`, and `DecompressionStream` — it will **not** work opened directly from `file://`. The **VS Code "Live Preview" extension** is the recommended way to do this — open the deploy folder in VS Code and use it to serve + open the page with one click.
- Any modern evergreen browser (Chrome/Edge/Firefox) for testing — `DecompressionStream` and `ImageDecoder` (used for animated textures) are required for full functionality.

## 3. Project and Folder Structure

There are two distinct folders in play: the **compile workspace** (where you edit and compile the map) and the **deployed map folder** (what you actually upload / serve to players). Textures in each serve a different purpose — see section 9.

### Compile workspace

```
Map Maker/
  baseq3/
    maps/
      yourmap.map          <- the file you edit in TrenchBroom
      yourmap.bsp          <- q3map2 output (same folder as the .map)
    scripts/
      shaderlist.txt        <- one shader filename per line, no extension
      common.shader         <- clip / utility surface definitions
      lights.shader         <- light-emitting & sky surface definitions
      yourmap.shader        <- (optional) your own custom shaders — add its
                                name to shaderlist.txt or q3map2 won't load it
    textures/
      common/
        clip.jpg             <- any real image; q3map2 only needs this to
        ...                     read dimensions and bake lighting correctly
      lights/
        light_sky.jpg
      yourmap/
        ...                   <- your compile-time texture stand-ins
```

### Deployed map folder (what gets served to players)

```
your-deployed-map/
  index.html                 <- copy of Map Maker/index.html, edited
  yourmap.expore              <- compiled map (gzip), or yourmap.bsp
  textures/                   <- RUNTIME textures (can differ from compile-time!)
  background.mp3               (optional — looping background music)
  steps.mp3                    (optional — footstep sound)
```

The runtime `textures/` folder is read independently by the JS engine at load time — it is **not** the same folder q3map2 compiled against, and the files inside it can be completely different formats. See section 9 for why this matters.

## 4. Setting Up TrenchBroom

1. Install TrenchBroom.
2. File → New Map, and choose **Quake 3: Legacy** as the game. This is a built-in TrenchBroom game configuration, so the standard Quake 3 entities Expore uses — `light`, `light_spot`, `light_point`, `info_player_start`, `func_wall`, `func_illusionary`, `func_detail`, `func_fog` — are already defined out of the box. No custom entity definition file is needed for any of these.
3. The first time you pick this game, TrenchBroom asks for its **Game Path** — point it at your `Map Maker` folder (the one that *contains* `baseq3`). TrenchBroom remembers this per-game for future maps, and uses it to find `baseq3/textures/…` and `baseq3/scripts/…` for the in-editor texture browser and compiler.
4. `trigger_portal` is Anton's own custom entity and is **not** part of the stock Quake 3 definitions, so it won't show up in the entity browser with auto-completed keys. Place it as a generic point entity, type `trigger_portal` into its classname field, and add its keys (`target_url`, `label`, `color`, `angle`, `billboard`, `size`, `width`, `height`, `opacity` — see section 7.4) one by one with the property table's "+" button.
5. *(Optional)* File → Compile Profile… — wire in `_compilemap.cmd` (section 10) as the Run Tool so you can compile from within TrenchBroom.

## 5. Quick Start: Your First Map

1. Build a simple room (floor, ceiling, four walls) with the brush tool and apply a real texture to every face.
2. Place an `info_player_start` entity above the floor, inside the room.
3. Place at least one `light` entity (or set worldspawn's `_ambient`), or the compiled room will be pitch black once lit.
4. Optionally place a `trigger_portal` as a clickable exit.
5. Save the `.map` file into `Map Maker/baseq3/maps/`.
6. Compile it by running `_CompileMap.sh`/`_CompileMap.cmd` (section 10) — pick PREVIEW mode for a fast first test.
7. Copy the compiled `.bsp`/`.expore` file and a copy of `Map Maker/index.html` (with `mapUrl` updated) into a deploy folder, together with a `textures/` folder holding the *runtime* copies of every texture you used.
8. Serve that folder locally (VS Code Live Preview is easiest) and open it in a browser (section 13).

## 6. Core Concept: Visibility vs Solidity

This is the single most important thing to understand about how Expore differs from a "normal" game engine's editor workflow — **visibility and solidity are two independent switches**:

- **Visibility** is controlled purely by the **texture name** on a face (see section 8's invisible-texture list). It is checked directly by the JS loader against a fixed list — it has nothing to do with any `surfaceparm` in your compile-time shader.
- **Solidity** (whether the player collides with it) is controlled purely by the **entity classname** the brush belongs to. A plain worldspawn brush is *always* solid, no matter what texture is on it. Only `func_wall` / `func_illusionary` / `func_detail` / `func_fog` (section 7.5) remove solidity.

Mix and match as needed:

| Texture | Entity | Result |
|---|---|---|
| `common/clip` | worldspawn (plain brush) | Invisible wall — classic out-of-bounds barrier |
| Any normal texture | `func_illusionary` | Visible, walk-through decoration |
| `common/clip` | `func_illusionary` | Invisible **and** walk-through — exists in neither sense, rarely useful |
| Any normal texture | worldspawn (plain brush) | A normal, visible, solid wall |

The player's own collision mesh is generated by the JS engine directly from the rendered geometry at load time — it does **not** read q3map2's own collision/clip brush data. This is why the rule above is purely name- and classname-based rather than relying on q3map2 `surfaceparm`s like `playerclip`.

## 7. Entity Reference

Only the entities below are understood by Expore. Everything else compiles but is ignored at runtime.

### 7.1 `worldspawn`

The implicit entity representing the map itself (every brush not assigned to another entity belongs to it). In TrenchBroom, click into empty space to deselect everything — the property editor will show worldspawn's keys.

| Key | Type | Default if unset | Description |
|---|---|---|---|
| `_ambient` | float | engine default (moderate) | Ambient light intensity for the whole scene |
| `_ambient_color` | `"R G B"` (0-255) | white | Ambient light color |

### 7.2 `info_player_start`

The player spawn point.

| Key | Type | Default | Description |
|---|---|---|---|
| `origin` | `"x y z"` | — | Position (set automatically by TrenchBroom) |
| `angle` | float (degrees) | `0` | Initial facing (yaw) |

Only use **one** `info_player_start` per map. If several exist, whichever one appears last in the compiled entity list silently wins.

### 7.3 Light Entities: `light`, `light_spot`, `light_point`

All three classnames are parsed identically by the engine at runtime — there is no distinction in the live JS light behavior between them.

| Key | Type | Default | Description |
|---|---|---|---|
| `origin` | `"x y z"` | — | Position |
| `light` | integer | `200` | Intensity |
| `color` / `_color` | `"R G B"` (0-255) | white | Light color |
| `_light` | `"R G B intensity"` or a single number | — | Combined form; only fills in whichever of color/intensity wasn't already set by the keys above |
| `_sprite` | `"1"` | off | Also renders a visible glow billboard at the light's position (good for visible lamps/candles), in addition to acting as a real-time point light |

**Notes:**

- The live (unbaked) point light's range and brightness are derived from `light` but clamped: range = `clamp(0.05 × light, 2, 20)` meters, intensity = `clamp(0.015 × light, 0.2, 5)`. In practice, `light` values above roughly **1300** don't make the *live* glow any stronger — but they still affect the *baked* lightmap via q3map2, so use them for lightmap tuning independently of the live-glow look.
- `light_spot`'s direction (`target` pointing at an aim entity, `_cone` for the angle) is standard q3map2 behavior that only affects the **baked lightmap**. The live runtime glow is always an ordinary omnidirectional point light, identical to `light`, regardless of these keys.
- If a light source is only meant to shape the baked lighting (no need for a visible in-game glow), leave `_sprite` unset — it costs nothing extra either way, but it is the correct semantic choice.

### 7.4 `trigger_portal`

The primary interactive object in Expore — used for page navigation, in-place teleporting, media display, and audio playback.

| Key | Type | Default | Description |
|---|---|---|---|
| `origin` | `"x y z"` | — | Center of the portal plane |
| `target_url` | string | *(empty)* | See the three modes below. If left empty, the portal is purely decorative (not clickable) |
| `label` | string | *(empty)* | Text rendered on the plane, **or** a URL to an image/video/`.frag` (see below) |
| `color` | `"R G B"` (0-255) or hex | `#ff2200` | Outline and default label glow color. The outline is only drawn if `color` is explicitly set |
| `angle` | float (degrees) | `0` | Rotation around the Y axis |
| `billboard` | `"1"` / `"true"` | off | Continuously rotates to face the camera instead of using a fixed `angle` |
| `size` | float (map units) | `110` | Default width/height, used only when `width`/`height` are not set |
| `width`, `height` | float (map units) | `size` | Explicit plane dimensions |
| `opacity` | float, `0`-`1` | `0.78` | Plane transparency |

**The three `target_url` modes:**

1. **Page navigation (default).** Any normal URL — a fade-out plays, then the browser navigates there.
2. **In-place teleport.** If `target_url` is *exactly* `#x,y,z,yaw` (four comma-separated numbers, nothing else — e.g. `#-0.114,2.9,-38.282,3.138`), clicking the portal instantly moves the player to that position/orientation on the **same** map instead of navigating. **Important:** these coordinates are in *engine* units (already scaled from Quake units) and the yaw is in **radians**, not degrees — they are *not* meant to be typed by hand. The easiest way to get them: playtest the map, walk to the exact spot and orientation you want the portal to lead to, and copy the URL's hash fragment straight from the browser's address bar (the engine continuously writes it there as `#x,y,z,yaw` — see section 13) — then paste it into the new portal's `target_url`.
3. **Audio jukebox.** If `target_url` points at an audio file (`.mp3`, `.ogg`, `.wav`, `.flac`, `.aac`), clicking the portal plays it, and clicking the *same* portal again pauses it, instead of navigating anywhere.

**Media planes:** if `label` itself looks like a media URL (ends in `.jpg`/`.jpeg`/`.png`/`.gif`/`.webp`/`.avif`/`.mp4`/`.webm`/`.frag`, optionally followed by a query string or hash), it is loaded and applied as the plane's texture instead of being rendered as text. This is the quickest way to put an image, video, or GLSL-shader "poster" into a scene without building separate brush geometry for it.

**Examples** (property lists as you'd enter them in TrenchBroom):

```
// A link to another page
classname   trigger_portal
target_url  https://spelec.cz/games/
label       GAMES
color       255 34 0

// An in-place teleport (grabbed from the URL bar while playtesting)
classname   trigger_portal
target_url  #-0.114,2.9,-38.282,3.138
label       Back to the entrance

// A decorative video plane, not clickable (no target_url)
classname   trigger_portal
label       posters/trailer.mp4
billboard   0

// An audio jukebox button
classname   trigger_portal
target_url  music/theme.mp3
label       ♪ PLAY MUSIC
```

### 7.5 Non-Solid Brush Entities: `func_wall`, `func_illusionary`, `func_detail`, `func_fog`

Select one or more brushes in TrenchBroom and convert them into a brush entity with one of these four classnames — no other keys are needed (TrenchBroom/q3map2 assign the brush model reference automatically). At runtime in Expore, **all four are handled identically**: the geometry still renders, but the player passes straight through it — no collision at all.

Use these for fake fog walls, illusionary/decorative geometry, glass, foliage, or anything you want visible but non-blocking.

> **Heads-up if you have prior Quake 3 mapping experience:** in stock Quake 3, `func_detail` normally stays fully solid and only affects compile-time VIS optimization, and `func_wall` typically isn't even a recognized Quake 3 classname. Expore deliberately repurposes both of these (alongside the more traditionally non-solid `func_illusionary` and `func_fog`) to *all* mean "visible, non-solid" — this is an Expore-specific behavior, not standard id Tech 3 behavior.

## 8. Special and Utility Textures

Whether a face is **rendered at all** is decided purely by its texture name (case-insensitive, matched after stripping a leading `textures/`). The following names are recognized directly by the engine:

| Texture name | Also works without `common/` prefix? | Typical use |
|---|---|---|
| `common/clip` | Yes (`clip`) | Invisible, solid barrier — out-of-bounds walls, invisible ceilings, etc. |
| `common/nodraw` | Yes (`nodraw`) | Invisible face, general purpose |
| `common/hint` | Yes (`hint`) | Compile-time BSP-split hint (traditionally stripped before it would ever reach the runtime face list) |
| `common/skip` | **No** — must use the `common/` form | Compile-time patch-mesh helper face |
| `common/caulk` | **No** — must use the `common/` form | Invisible, solid — used to seal brush faces that will never be seen, keeping face/lightmap counts down |
| `common/trigger` | **No** — must use the `common/` form | Invisible, solid by default (combine with one of the classnames in 7.5 if you also want it non-solid) |

A real image file must still exist at each of these paths in your **compile-time** texture folder so q3map2 can read its dimensions — a small solid-color placeholder is enough. The provided `common.shader` gives `textures/common/clip` the standard Quake 3 treatment for a proper compile:

```
textures/common/clip
{
    qer_trans 0.40
    surfaceparm trans
    surfaceparm nolightmap
    surfaceparm nomarks
    surfaceparm playerclip
    surfaceparm monsterclip
}
```

If you use the other names (`nodraw`, `hint`, `skip`, `caulk`, `trigger`) and want the *correct compile-time treatment* (no wasted lightmap space, correct VIS behavior), add similar shader blocks for them following this pattern, and remember to list your shader file's name (without extension) in `scripts/shaderlist.txt`. Note that `shaderlist.txt` wildcards do **not** work for `q3map_surfacelight` at the `-light` pass — every light-emitting texture needs its own explicit shader block (see `lights.shader`'s `textures/light/monitor` example for the required stage: `q3map_surfacelight`, `q3map_lightsubdivide`, `q3map_lightimage`, and a `$lightmap` stage).

None of this shader-level detail is *required* for the engine's own visibility/collision behavior, though — that part is driven purely by the texture-name matching described above, independent of any `surfaceparm`.

## 9. Textures and Materials at Runtime

The **compile-time** texture (in `Map Maker/baseq3/textures/…`) only needs to exist so q3map2 can read its dimensions and bake lighting/UVs correctly. The **runtime** texture — what players actually see — is loaded independently by the JS engine from your deployed map's `textures/` folder (`textureBase` in `index.html`), matched purely by base filename. This means the same texture name can be a plain placeholder `.jpg` at compile time and something completely different at deploy time.

For a texture named e.g. `foo` used in the map, the engine probes for a matching file in this order:

| Priority | Extension(s) | Behavior |
|---|---|---|
| 1 | `.mp4`, `.webm` | Autoplaying, looping video texture (starts muted; unmuted after the player's first keypress/click, per browser autoplay policy) |
| 2 | `.frag` | GLSL fragment shader, rendered offscreen (see below) |
| 3 | `.gif`, `.avif`, `.webp` | Frame-by-frame animated texture via the browser's `ImageDecoder` API; falls back to a static first frame on unsupported browsers or single-frame files |
| 4 | `.png`, `.jpg` | Plain static image |

**Keep all texture filenames lowercase.** q3map2 lowercases texture paths inside the compiled BSP, and servers (Linux in particular) are case-sensitive — the engine does have a lowercase fallback, but don't rely on it.

If a texture isn't found in your map's own `textures/` folder, the engine also checks a shared, site-wide fallback folder (`/expore/textures/`) before giving up — handy for common utility textures you don't want to duplicate in every map.

Only the first 4 unique textures block the loading screen; the rest stream in progressively afterwards, so expect a brief visible pop-in for maps with many textures.

### GLSL shader textures (`.frag`)

A `.frag` file is loaded via GlslCanvas and rendered offscreen to a canvas texture at `shaderTexSize` pixels (see section 11), refreshed up to `shaderFps` times per second (`0` = uncapped), with `shaderFilter` controlling sampling (`0` = pixelated, `1` = smooth).

Available uniforms: `u_time`, `u_resolution`, `u_mouse`, `u_date`, `u_delta`.

> **Gotcha:** a uniform only gets live, continuously-updated values if it's referenced **more than once** in the shader source — once for the `uniform` declaration and at least once more somewhere it's actually used. A shader that only declares `uniform float u_time;` without using it a second time is treated as *static* and rendered exactly once.

`#include "lygia/…";` directives are supported and fetched live from `https://lygia.xyz`.

To feed an auxiliary image/video into a shader as a texture, declare the sampler with a trailing comment naming the file — GlslCanvas parses this automatically:

```glsl
uniform sampler2D u_tex0; // noise.png
```

### Lightmaps

Baked lighting only exists if the map was compiled with `-vis` and `-light` (section 10). The lightmap atlas is capped at 4096×4096 for mipmapping purposes — if the browser console warns about exceeding that, lower q3map2's `-lightmapsize` (default `128`) or split the map into smaller pieces.

## 10. Compiling the Map

Compiling is done with **`_CompileMap.sh`** (Linux/macOS) or **`_CompileMap.cmd`** (Windows) — interactive scripts that run the full `-bsp` → `-vis` → `-light` pipeline and then compress the result, instead of typing `q3map2` commands by hand.

### Setup

Both scripts must sit directly in **`Map Maker/baseq3/maps/`**, next to your `.map` files — they only scan their *own* folder (not subfolders) for `*.map` files. q3map2 itself goes in a `q3map2` subfolder right beside the script:

```
Map Maker/
  baseq3/
    maps/
      yourmap.map
      _CompileMap.sh
      _CompileMap.cmd
      q3map2/
        q3map2          <- native Linux binary (for _CompileMap.sh)
        q3map2.exe       <- Windows binary (for _CompileMap.cmd, and as a Wine fallback on Linux)
```

`_CompileMap.sh` computes `fs_basepath` as two levels up from its own location (`maps/../..`), i.e. your `Map Maker` folder — so as long as the script lives at that exact path, no configuration is needed.

On Linux, if the native `q3map2` binary at `q3map2/q3map2` fails to run (missing shared libraries — common with old 32-bit builds, e.g. `libmhash.so.2` or `libstdc++.so.5`, which modern distros no longer package), the script automatically falls back to running `q3map2/q3map2.exe` through **Wine**, if installed. If neither works, it prints exactly which libraries are missing and what to do about it.

### Running it

1. Run the script for your platform from inside `baseq3/maps/`.
2. It lists every `.map` file it finds there — enter the number of the one you want to compile.
3. Choose a quality mode:

| # | Mode | VIS pass | Light pass | When to use |
|---|---|---|---|---|
| `1` | **PREVIEW** | `-vis -fast` | `-light -fast -samplesize 16 -samples 1 -bounce 0 -dirty -randomsamples -filter` | Fastest — no bounce light. Only looks right if the map is lit purely by worldspawn `_ambient`, per the script's own hint |
| `2` | **MEDIUM** | `-vis -fast` | `-light -samplesize 8 -samples 2 -bounce 2 -bouncescale 0.8 -dirty -randomsamples -filter` | Solid-looking placed lights, still fast to iterate on |
| `3` | **EXTREME** (labeled **FINAL** in the summary banner) | `-vis` (full) | `-light -samplesize 8 -samples 4 -bounce 4 -bouncescale 0.6 -dirty -randomsamples -filter` | Full quality, for the final release build |

All three modes share the same BSP pass (`-meta -patchmeta -np 45 -maxmapdrawsurfs 524288`, plus `-mergemodels` in the `.sh` version only — a discrepancy between the two scripts) and run the light pass across all detected CPU threads.

> **Watch out:** pressing Enter at the mode prompt **without typing a number defaults to mode 3 (EXTREME/FINAL)**, not PREVIEW — type `1` explicitly for a fast test build. (The Windows script's prompt text says "[1-5]", a leftover typo — only `1`, `2`, or `3` are actually valid.)

4. The `.srf` byproduct file is deleted automatically, and the resulting `.bsp` is compressed into a matching `.expore` (gzip, maximum compression) — both files end up sitting next to the `.map`.
5. Finally, the script scans the `.map` file itself and prints every **unique texture name** it references, sorted and numbered, with a reminder to copy matching files into your server's `textures/` folder — a ready-made checklist for section 9's runtime texture step. If it fails at any stage, it prints an error banner and stops (the Windows version also pauses so you can read it before the window closes).

## 11. Map Configuration: index.html

Always start a new map's `index.html` from **`Map Maker/index.html`**, not the main site's template — a map needs a much more permissive `Content-Security-Policy` (to load the engine, Three.js/Rapier from jsDelivr, `lygia.xyz` shader includes, and to talk to the chat/multiplayer APIs across origins) than the strict, same-origin-only policy the main site uses.

Copy the template and edit the `initEngine(...)` call:

| Parameter | Type | Default | Description |
|---|---|---|---|
| `canvas` | Element | — | The `<canvas>` to render into |
| `mapUrl` | string | `"map.bsp"` | Path to the compiled map (`.bsp` or `.expore`) |
| `textureBase` | string | `"textures/"` | Runtime texture folder |
| `mapName` | string | `"MAP"` | Identifier string for the map (logging) |
| `onProgress(pct)` | function | — | Called with `0`-`100` during loading |
| `onReady()` | function | — | Called once loading completes |
| `physicsConfig` | object | — | See table below |
| `bloomStrength` | float | `0.4` | Bloom intensity; `0` disables bloom entirely |
| `bloomRadius` | float | `0.4` | Bloom blur radius |
| `bloomThreshold` | float | `0.2` | Luminance threshold before bloom kicks in |
| `renderDistance` | float (meters) | `180` | Camera far-clip distance; fog runs from 20% of this value up to 100% of it (not independently configurable) |
| `maxPixelRatio` | float | `1` | Caps device pixel ratio — lower on high-DPI displays for performance |
| `fogColor` | hex int | `0x000000` | Also used as the scene background color |
| `msaa` | int | `2` | MSAA sample count; `0` disables the MSAA render target |
| `bobStrength` | float | `0` | Camera view-bob amount while walking; `0` disables it |
| `bobSpeed` | float | `7.0` | View-bob frequency |
| `brightness` | float | `0.0` | Post-process brightness adjustment |
| `contrast` | float | `1.0` | Post-process contrast adjustment |
| `tintRgba` | `[r,g,b,a]` | `[1,1,1,0]` | Post-process color tint; `a = 0` means no tint |
| `shaderTexSize` | int (px) | `512` | Render resolution for `.frag` shader textures |
| `shaderFps` | int | `0` | Cap on shader-texture updates per second; `0` = uncapped |
| `shaderFilter` | `0` or `1` | `1` | `0` = pixelated, `1` = smooth sampling for shader textures |
| `targetFps` | int | `0` | Caps the whole render loop; `0` = uncapped |
| `stepsVolume` | float, `0`-`1` | `0.6` | Footstep sound volume |
| `stepsPitchVariation` | float | `0.15` | Random per-footstep pitch variation; `0` = none |
| `stepsStopMode` | `"pause"` / `"finish"` | `"pause"` | `pause` stops footsteps instantly; `finish` lets the current cycle end first |
| `pvsCulling` | bool | `false` | Opt-in PVS occlusion culling — requires a full `-vis` compile; press `V` in-game for debug info |

### `physicsConfig`

| Key | Default | Description |
|---|---|---|
| `MOVE_SPEED` | `280 * 0.02` (5.6 m/s) | Walking speed |
| `TURN_SPEED` | `2.5` rad/s | Turning speed (A/D) |
| `LOOK_SPEED` | `2.5` rad/s | Look up/down speed (Q/E) |
| `RETURN_SPEED` | `5` rad/s | How fast the look angle recenters when Q/E are released |
| `GRAVITY` | `-28` m/s² | Gravity |
| `JUMP_SPEED` | `3` m/s | Initial jump velocity — **set to `0` to disable jumping entirely** |
| `TERMINAL_VEL` | `-30` m/s | Max fall speed |
| `PLAYER_HEIGHT` | `80 * 0.02` (1.6 m) | Camera/collider height |
| `PLAYER_RADIUS` | `0.28` m | Collider radius |
| `STEP_HEIGHT` | `0.45` m | Max auto-step height (stairs) |
| `SLOPE_MAX_ANGLE` | `50`° | Steepest walkable slope |
| `SKIN_WIDTH` | `0.02` m | Collision tolerance/skin |

The template writes several of these as `<quake units> * 0.02` purely so you can keep thinking in familiar Quake map units while tuning — the value the engine actually receives is always in meters.

## 12. Audio

Drop these files next to your map file (same folder as `mapUrl`, not inside `textures/`) — they're picked up automatically if present, and simply skipped if absent:

| File (any one extension) | Behavior |
|---|---|
| `background.mp3` / `.ogg` / `.wav` | Looping background music, starts on the player's first keypress/click (browser autoplay policy) |
| `steps.mp3` / `.ogg` / `.wav` | Footstep sound, played while walking on the ground; volume/pitch/stop-behavior configured via `stepsVolume`, `stepsPitchVariation`, `stepsStopMode` in `index.html` |

## 13. Playing the Map and Controls

Serve the deployed map folder over local HTTP (it must not be opened via `file://`) — the recommended way is the **VS Code "Live Preview" extension**: open the folder in VS Code and launch it from there. Alternatively, any other local server works too, e.g. `python -m http.server 8000` or `npx serve .`.

Then open it in a browser.

**Controls** (note: this is a tank-control scheme, not mouse-look):

| Key | Action |
|---|---|
| `W` / `↑` | Move forward |
| `S` / `↓` | Move backward |
| `A` / `←` | Turn left |
| `D` / `→` | Turn right |
| `Q` | Look down (up to 45°, auto-recenters on release) |
| `E` | Look up (up to 45°, auto-recenters on release) |
| `Space` | Jump |
| Click | Activate the hovered portal; also unmutes video textures and starts background music on first use |
| `Tab` | Toggle the chat overlay |
| `Escape` | Close the media lightbox, if open |

**Developer/debug keys** (console-only output, safe to leave in a deployed map): `F` dumps a ground raycast to the console, `P` dumps renderer stats, `B` toggles bloom, `V` dumps PVS/cluster debug info.

The current position and yaw are continuously written to the URL as `#x,y,z,yaw` (roughly every 3 seconds), and read back on load so refreshing the page resumes where you left off. This is also the source for `trigger_portal` in-place teleport coordinates (see section 7.4).

## 14. Multiplayer and Chat

The `Map Maker/index.html` template already wires up `createMultiplayer(...)` and `createChatOverlay(...)` pointing at the shared `spelec.cz` backend — a new map generally needs no changes here beyond copying the template block as-is.

| Option (`createMultiplayer`) | Default | Description |
|---|---|---|
| `playersUrl` | `https://spelec.cz/chat/players.php` | Shared position-broadcast backend |
| `mapName` | current page path | Used to group/filter players by map |
| `skinsUrl` | GitHub-hosted `player_skins.txt` | Nickname → custom skin image/video mapping |

| Option (`createChatOverlay`) | Default | Description |
|---|---|---|
| `apiUrl` | `https://spelec.cz/chat/api.php` | Chat backend |
| `onlineUrl` | `https://spelec.cz/chat/online.php` | Online-count backend |
| `getPlayers` | — | Should return the current map's player list (wire it to `mp.getPlayers()`) |
| `onTeleport` | — | Called when the player clicks another player in the panel to teleport to them |
| `onAdminPassChange` | — | Forwards the admin password field to the multiplayer module for the admin skin |

## 15. Tips, Gotchas and Troubleshooting

- Keep **all texture filenames lowercase** — q3map2 lowercases texture paths in the compiled BSP, and Linux servers are case-sensitive.
- `-vis` must always run **between** `-bsp` and `-light`.
- An `lmIdx = -1` on a face is normal for small/simple maps — nothing is wrong, it just falls back to lightmap page 0.
- **Bezier patches** render as their raw control-point grid rather than a smoothly subdivided surface — use a high enough control-point density in TrenchBroom if you need visibly smooth curves.
- If the console warns about the lightmap atlas exceeding 4096px, lower q3map2's `-lightmapsize` (default `128`) or split the map into smaller pieces.
- `q3map_surfacelight` wildcards in `shaderlist.txt` don't work at the `-light` pass — every light-emitting texture needs its own explicit shader block.
- A `.frag` shader texture only animates if `u_time` (or `u_mouse`/`u_date`) is referenced **more than once** in its source.
- Use **exactly one** `info_player_start` per map.
- Remember section 6: texture name controls visibility, entity classname controls solidity — they're independent.
- `common/skip`, `common/caulk`, and `common/trigger` must use the `common/` prefix; `clip`, `nodraw`, and `hint` also work without it.

## 16. Quick Checklist

1. Set up TrenchBroom with the "Quake 3: Legacy" game and correct Game Path (section 4).
2. Build brushes, texture every face.
3. Add `info_player_start`, at least one `light` (or worldspawn `_ambient`).
4. Add `trigger_portal`s as needed for navigation/media/audio.
5. Use `func_wall`/`func_illusionary`/`func_detail`/`func_fog` for non-solid decoration; `common/clip`, `common/caulk`, etc. for invisible collision/sealing.
6. Save into `Map Maker/baseq3/maps/`.
7. Run `_CompileMap.sh`/`_CompileMap.cmd`, pick the map, and choose a quality mode (PREVIEW while iterating).
8. Copy the compiled file + `Map Maker/index.html` (edited) + a runtime `textures/` folder into your deploy folder; add `background.*`/`steps.*` if wanted.
9. Serve over local HTTP (VS Code Live Preview) and playtest; grab in-place teleport coordinates from the URL bar as needed.
10. For final deploy, run the compiler again in EXTREME mode.