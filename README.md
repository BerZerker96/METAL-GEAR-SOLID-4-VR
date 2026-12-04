<div align="center">

```
 ███╗   ███╗ ██████╗ ███████╗██╗  ██╗    ██╗   ██╗██████╗
 ████╗ ████║██╔════╝ ██╔════╝██║  ██║    ██║   ██║██╔══██╗
 ██╔████╔██║██║  ███╗███████╗███████║    ██║   ██║██████╔╝
 ██║╚██╔╝██║██║   ██║╚════██║╚════██║    ╚██╗ ██╔╝██╔══██╗
 ██║ ╚═╝ ██║╚██████╔╝███████║     ██║     ╚████╔╝ ██║  ██║
 ╚═╝     ╚═╝ ╚═════╝ ╚══════╝     ╚═╝      ╚═══╝  ╚═╝  ╚═╝
```

### METAL GEAR SOLID 4: Guns of the Patriots — Master Collection (PC) — in VR

![version](https://img.shields.io/badge/version-2.0.1-c9d1b9?style=flat-square)
![stereo](https://img.shields.io/badge/3D-native%20stereo-707c5c?style=flat-square)
![xr](https://img.shields.io/badge/OpenXR-any%20headset-8a9a6e?style=flat-square)
![builds](https://img.shields.io/badge/game-any%20store%20%C2%B7%20any%20patch-5c6650?style=flat-square)

*Real 3D. Your head is the camera. The game draws both eyes itself.*

**[🚀 Install](#-install)** · **[🎮 Features](#-features)** · **[🥽 Headsets](#-headsets)** · **[⌨️ Controls](#%EF%B8%8F-controls)** · **[🛠️ Help](#%EF%B8%8F-help)** · **[🙏 Credits](#-credits)**

</div>

<br>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🚀 Install

| Step | |
|:-:|---|
| **1** | Copy `version.dll` and `mgs4vr_config.txt` into the game folder, next to `mgs4.exe` |
| **2** | Start your VR software |
| **3** | Start the game — it goes windowed, DirectX 11 and full headset resolution by itself |

> 💡 **VR panel:** `Insert` on the keyboard or hold **`L3 + R3`** on the pad. The game ignores the pad while the panel is open.

> ⚠️ Coming from an older MGS4VR? Delete its `dxgi.dll`. Another mod uses `version.dll`? Remove it — the two can't share the name.
>
> 🗑️ **Uninstall:** delete `version.dll`, `mgs4vr_config.txt` and the `MGS4VR` folder.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🎮 Features

### 🌍 In the world

| | |
|---|---|
| 👁️ **Native stereo** | The game renders both eyes in the same frame — true 3D at full frame rate. No alternate-eye, no reconstruction. |
| 🧭 **6DoF tracking** | Look, lean and crouch — in gameplay and in realtime cutscenes. |
| 🎯 **Head aim** | Snake and his weapon turn to where you look — the view stays put. Off · while `L2` · always, speed up to 5. |
| 🧍 **First person** | `End` puts you in Snake's eyes, fixed to his head bone — also while aiming, optionally in cutscenes too. |
| 🧘 **Decoupled pitch** | The game camera's tilt never tilts your view: the horizon stays level. |
| 🪟 **HUD in each eye** | In its own shape, sized and placed for VR, with width / height scale. |
| 🚫 **No pop-in** | The game culls with both eyes' view plus a margin — nothing vanishes at the edges or on quick turns. |

### 🖥️ On screens

| | |
|---|---|
| 🎬 **Theater** | Pre-rendered cutscenes on a big screen in the dark, black bars cut off. |
| 🎒 **Item & weapon menus** | Stay in 3D around you. |
| 📋 **Pause menu & Options** | Shown whole and flat in both eyes. The title menu stays in VR. |

### 🎨 Picture

| | |
|---|---|
| ✂️ **Game's forced FXAA off** | Replaced by the mod's own lighter FXAA. |
| 🔍 **Depth of field off** · 💨 **Motion blur off** | Your eyes do the focusing. Comfort first. |
| 🌈 **Game tint / old-film filter** | On or off — both eyes always alike (tint off by default). |
| 🎚️ **Post process** | Saturation, sharpness, colour tone, contrast, gamma, yellow-tint removal, Dehaze. |
| 🚀 **Frame rate** | The game's 60 fps cap raised to your headset's refresh rate. |
| ⚡ **Foveated rendering** | Full detail ahead, fewer shaded pixels at the edges (NVIDIA GTX 16 / RTX). |
| 🌫️ **Edge fill** | No black void around the view, even at low fps. |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🥽 Headsets

Every eye is taken exactly as the headset reports it.

| Display | What happens |
|---|---|
| 📐 **Canted** (Pimax …) | Each eye renders along its own direction; the HUD sits on one spot for both eyes. |
| ↔️ **Asymmetric** | Each eye's own off-centre frustum — nothing stretched or cropped. |
| ⬆️ **Tall or wide eyes** | Each eye's own shape at full resolution; the HUD stays 16:9. |
| 🌐 **Very wide FOV** | The HUD stays inside a readable field. |
| 🔌 **Any runtime** | SteamVR, Meta / Link, Virtual Desktop, Pimax, WMR, Varjo — OpenXR layers keep working. |

> 📏 **Resolution:** at least your headset's full recommended resolution per eye, independent of your monitor.
> **VR resolution scale** (View tab) goes up or down from there, at the next start.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## ⌨️ Controls

| Action | Key | Pad |
|---|:-:|:-:|
| 🎛️ VR panel | `Insert` | hold `L3 + R3` |
| 🎯 Recenter | `Home` | |
| 🧍 First person | `End` | |
| 👁️ Stereo → mono → screen | `F8` | |
| 🖥️ Flat screen hold | `F6` | |
| 🪟 HUD on / off | `F9` | |
| 📸 Screenshot (left eye, PNG next to the game exe) | `Delete` | |

**Panel:** `LB` `RB` tabs · D-pad select / change · `A` toggle · `Y` default · `B` close · rebind anything on **Hotkeys**.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🛠️ Help

- 🔄 Turn **motion smoothing off** (ASW / SteamVR Motion Smoothing / SSW) — it halves the frame rate.
- 🧩 Test **without other mods** that touch the game's rendering or camera.
- 📄 Send **`MGS4VR\mgs4vr.log`** and **`MGS4VR\xrhost.log`** from the same run.

> 🔒 **Any store, any patch:** everything the mod touches is found in the game's code by pattern at start-up, most
> things with a second route. Anything not found switches off only that one feature — the log names it.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 🙏 Credits

| | |
|---|---|
| 🥽 **[MGS4-PCVR](https://github.com/Shiffo0/MGS4-PCVR)** by **Shiffo0** (MIT) | Used as a guide to set this mod up in VR — the engine layout, the second world view, the render size, game menus, Snake's skeleton and camera controller came from its work. |
| 🧱 **mark-mon's VR framework** | XrBridge, vrkit, GOTGVR. |
| 🛠️ **MGSPatriotFix** | Motion blur pattern. |
| 🌫️ **Clarity** by Ioxa | Dehaze base. |
| 📦 **MinHook · Dear ImGui · Khronos OpenXR loader** | Libraries. |
| 🔤 **Barlow Condensed · Michroma** | Fonts (OFL). |

Licences in `THIRD_PARTY_NOTICES.md` and `licenses/`.

<div align="center">

<sub>Unofficial fan mod. No game code or assets included. METAL GEAR SOLID is a trademark of Konami.</sub>

</div>
