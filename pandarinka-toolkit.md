# Pandarinka Toolkit

**Latest version: 3.9.8.4**

[**Pandarinka Toolkit**](pandarinka-toolkit.md) is the main Studio plugin for Pandarinka tools.

It includes **Soft Body**, **Jiggle Dynamics**, **Pose Match**, **SliceWorks**, **Characters**, **Transform**, **Environment**, **Clothing Lab**, and **Options** in one window.

The Toolkit package also includes **PoseMatch Program**, the desktop program used to create pose drafts from reference images.

Pose Match is built into Pandarinka Toolkit now. Do not keep the old standalone `PoseMatch.dll` together with `PandarinkaToolkit.dll`.

[Pandarinka Toolkit on Patreon](https://www.patreon.com/Pandarinka/posts/pandarinka-and-154581882) · [Pandarinka Toolkit Lite](https://www.patreon.com/Pandarinka/posts/pandarinka-lite-176092304)

Install:

1. Put `PandarinkaToolkit.dll` into `BepInEx\Plugins`.
2. Put **PoseMatch Program** anywhere on your PC.
3. Keep the whole PoseMatch Program folder together.

Default shortcuts:

```text
T: Toolkit window
V: Show / hide Soft Body painted selection
V: RigFlow Recalibrate IKs
B: Paint Soft Body selection in the viewport
N: Soft Body erase mode
Shift + P: Pose Match
Keypad1: Pose Match IK
Keypad3: Pose Match FK
U: Drop to Surface
Snow Field Footprint: set in Options
```

## Latest Update Highlights

- **[Background Loading](toolkit-options.md#background-loading)** now includes **Always run Studio in the background**, which stays in sync with **Run in background** in Graphics Settings.
- **[RigFlow](rigflow.md#copy-poses-with-hs2pe)** supports the copy and **Swap Pose** buttons in HS2PE’s IK menu, with Undo and Redo.
- **[Bake to Mesh](bake-to-mesh.md#saving-and-sharing-a-scene)** now reuses meshes and textures from installed mods and preserves custom edits in the scene.
- **[Character Baker](character-baker.md)** turns posed characters into Studio objects for crowds and background shots, with optional FK and IK controls and a way to restore each original character.
- **[Scale Ring](fk-scale-animator.md):** smoothly narrow dick objects in sex scenes to reduce clipping, with optional disappearance inside the ring. Also works with tentacles, tails and cables.
- **[Navigator for Objects — Path Mode](navigator-for-objects.md#path):** guide connected FK bones along a curved path with Entry, Bend, and End controls. Move the object forwards and backwards, or animate its Progress in Timeline.
- **[Neck Seam](neck-seam.md):** blend the join between head and body skin, with a separate Shadow Softener for harsh shadows under the chin. Find it under **Characters**.
- **[RigFlow joint correction fix](rigflow.md#fix-built-in-joint-correction-glitches):** an optional fix for sudden flips in the game's built-in shoulder, hip, arm, and leg correction. It also works without enabling RigFlow controls.
- **[Soft Body Objects](soft-body.md#objects):** combine different page effects automatically, set shape controls before painting, and use a brush radius up to **100**. Includes faster painting on larger meshes and fixes for snow-field deformations disappearing after scene loading.
- **3.9.5 — [RigFlow](rigflow.md):** pose and animate characters with linked IK/FK controls, extra spine and limb controls, motion damping, joint correction, and separate saved poses.
- **3.9.4 — [SliceWorks](sliceworks.md):** cut characters and objects with Straight, Jagged, Hole, Jagged Hole, and Fist shapes. Includes a see-through cut preview, batch cuts, surface refitting after posing, and animated blood effects with Material Editor controls.
- Improved performance with Toolkit windows open and when editing cut parts with **Soft Body**.
- **[Navigator for Objects](navigator-for-objects.md):** use Dick Navigator with connected FK bone chains, with optional [IK for Objects](ik-for-objects.md) integration.
- **3.9.2 — [IK for Objects: Tail / Tentacles](ik-for-objects.md#tail-tentacles):** pose tails with multiple IK points, choose how many points you need, and use separate tail Joint Follow. Presets save body and tail settings together.
- **3.9.1 — [IK for Objects](ik-for-objects.md):** manual bone assignment for complete IK chains, adjustable spine chains, and separate settings blocks for each body part.
- **Clothing Lab** was added for using female clothing on male characters, with Surface Fit, Top Surface Mask Editor, and Grid Warp controls.
- **Environment** was added as a large new Toolkit section for snow and rain scenes.
- **Soft Body** can now edit simple object meshes, including snow fields.
- **Soft Body** now has manual gizmo mode, Mirror Brush, more pages, mouse-wheel brush radius control, and clearer layer highlighting.
- **Jiggle Dynamics** can use the same character as both source and receiver, and Character Sources are much faster now.
- **Uncensor Search** now shows the zipmod name, the current uncensor, and can open the related source folder.
- **Transform** now includes folder scale support.
- **Performance Monitor** now shows more accurate FPS and timing information.
- Unnecessary log spam was reduced.
- Tooltips were added throughout the plugin. Hover over a setting to see a quick explanation.

Notes:

- Pandarinka Toolkit is made for **StudioNEOV2**.
- PoseMatch Program and the Toolkit plugin work locally on your PC.
- Pandarinka Toolkit is translated into **Japanese** and **Chinese**.
- Requires **BepInEx 5.4.23**. Slightly earlier versions may also work, but I have not tested them.
- Requires **HS2API 1.43+**.
- Supported OS: **Windows 10/11 64-bit**.
