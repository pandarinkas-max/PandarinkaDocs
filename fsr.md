# FSR 3.1 Frame Generation

**Studio FrameGen 1.0.0** adds one generated frame between rendered frames to make camera movement smoother. Studio still updates the scene and responds to input at its own render rate.

**FSR 3 in Graphics** upscales frames from a lower render resolution. **Studio FrameGen** uses FSR 3.1 to generate intermediate frames. Both can be used together.

<div class="video-preview">
  <video controls playsinline preload="metadata" poster="assets/images/fsr-3-1-comparison-6s.jpg" width="1280" height="720" aria-label="Room flythrough with FSR 3.1 frame generation off and on">
    <source src="assets/videos/fsr-3-1-comparison-6s.mp4" type="video/mp4">
    <a href="assets/videos/fsr-3-1-comparison-6s.mp4">Open the room flythrough</a>
  </video>
</div>

The same camera movement twice. **0:00–0:03:** FG off, **58 FPS captured**. **0:03–0:06:** FG on, **100 FPS captured**.

## Requirements

- Studio (StudioNEOV2) running in **DX11** on Windows 10 or 11 (64-bit), with **BepInEx 5**.
- **HS2API 1.43 or newer** for the toolbar button.
- Frame generation starts off and pauses during **F11** captures or when Studio loses focus.

## Display modes

| Mode | Frame generation |
| --- | --- |
| Windowed | Works. |
| Borderless | Works and usually gives the best fullscreen result. |
| Fullscreen | Works. The gain is typically a little smaller than in Borderless. |
| Exclusive Fullscreen | Works. The gain is usually small. |

## Compatible graphics cards

| Brand | Older supported cards | Recommended starting point |
| --- | --- | --- |
| AMD Radeon | RX 5000 series | RX 6000 series or newer |
| NVIDIA GeForce | RTX 20 series | RTX 30 series or newer |

The table follows AMD's FSR 3.1 guidance. The videos on this page were recorded on a **Radeon RX 7600S**. Compatibility with older series, Intel Arc and integrated graphics is unverified for Studio FrameGen. [AMD FSR 3.1 hardware guidance](https://gpuopen.com/learn/amd_fsr_3_1_release/)

## Getting smoother motion

**40–60 FPS before frame generation** is a practical range to try in a heavy scene. Aim for a steady **60 FPS** when possible. At around 40 FPS, check how sharp turns and moving particles look. Below 30 FPS, improve the base frame rate first.

## Install and use

1. Close Studio and extract the ZIP into the folder containing `StudioNEOV2.exe`.
2. Launch Studio. Left-click **FSR** or press **Ctrl+F10** to toggle frame generation. Right-click **FSR** or press **Ctrl+Shift+F10** to toggle the FPS panel.

The panel shows **Studio FPS before enabling FG → output FPS with FG on**. A tilde (**~**) marks an estimate. A dash means the measurement is unavailable.
