<div align="center">

<img src="docs/images/banner.svg" alt="HideVolumeOSD: silence the Windows volume bar and read the volume right from your tray" width="100%">

<br>

![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?style=for-the-badge)
![.NET Framework 4.7.2](https://img.shields.io/badge/.NET%20Framework-4.7.2-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C# WinForms](https://img.shields.io/badge/C%23-WinForms-239120?style=for-the-badge)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-AEC6F0?style=for-the-badge)](License.txt)

**A tiny tray app that hides the Windows volume pop-over and shows the volume as a live number instead.**

[Features](#-features) • [The tray icon](#-the-tray-icon) • [Settings](#%EF%B8%8F-settings) • [Install](#-build-and-install) • [How it works](#-how-it-works)

</div>

---

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 🙈 Hide the volume bar
No more box covering your video, game or slides when you change the volume.

</td>
<td width="50%" valign="top">

### 🔢 Volume at a glance
The tray icon **is** the volume: `0` to `100`, or `M` when muted.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🖱️ One-click toggle
Left-click the icon to hide or show the Windows volume bar.

</td>
<td width="50%" valign="top">

### 🎨 Make it yours
Three digit sizes, light or dark style, and four font weights.

</td>
</tr>
</table>

## 🔊 The tray icon

<div align="center">

<img src="docs/images/tray-states.png" alt="Tray icon at 0, 25, 50, 75, 100 and muted, in light and dark styles, with blue for a hidden volume bar and green for a shown one" width="100%">

<sub>Enlarged. Drawn by the app's own icon renderer.</sub>

</div>

| You see | It means |
|:---:|---|
| 🟦 **Blue** | The Windows volume bar is **hidden** |
| 🟩 **Green** | The Windows volume bar is **shown** |
| `45` | Current volume |
| `M` | Sound is muted |
| `-` | No audio device |

> [!TIP]
> Windows may tuck new icons behind the `^` arrow. Drag the icon onto the taskbar to keep it in view.

## ⚙️ Settings

Right-click the tray icon and choose **Settings...**. Changes show on the icon immediately.

<div align="center">

<img src="docs/images/settings.png" alt="Settings window with digit size, style, font weight, start with Windows and a live preview" width="432">

</div>

| Option | Choices |
|---|---|
| **Digit size** | Small · Medium · Big |
| **Style** | Light (pastel, dark digits) · Dark (deep colour, white digits) |
| **Font weight** | Light · Regular · Semibold · Bold |
| **Start with Windows** | Launch when you sign in |

## 🚀 Build and install

You need Visual Studio 2022 (or its Build Tools) and the [.NET Framework 4.7.2 Developer Pack](https://dotnet.microsoft.com/download/dotnet-framework/net472).

**1. Get the code**

```powershell
git clone https://github.com/schmev91/HideVolumeOSD.git
cd HideVolumeOSD
```

**2. Build**

```powershell
& "${env:ProgramFiles(x86)}\Microsoft Visual Studio\2022\BuildTools\MSBuild\Current\Bin\MSBuild.exe" HideVolumeOSD\HideVolumeOSDApp.csproj /p:Configuration=Release /p:Platform=x86
```

With the full Visual Studio, you can open `HideVolumeOSD.sln` and build there instead.

**3. Install**

```powershell
$dest = "$env:LOCALAPPDATA\Programs\HideVolumeOSD"
New-Item -ItemType Directory -Force $dest
Copy-Item x86\Release\HideVolumeOSD.exe, x86\Release\HideVolumeOSD.exe.config $dest
& "$dest\HideVolumeOSD.exe"
```

**4.** Open **Settings...** and tick **Start with Windows**.

<details>
<summary><b>Command-line switches</b></summary>

<br>

With the tray app not running, these act once and exit:

```powershell
HideVolumeOSD.exe -hide
HideVolumeOSD.exe -show
```

</details>

## 🧠 How it works

```mermaid
flowchart LR
    A([Tray app]) -->|finds and minimizes| B[Windows volume bar window]
    A -->|reads every 100 ms| C[(Core Audio<br>volume and mute)]
    C --> D[[Tray icon number]]
```

Windows only creates its volume bar window once the volume changes, so the app may nudge the volume up and down when it starts, toggles or exits.

## 🙏 Credits and license

This is a fork of [UnlimitedStack/HideVolumeOSD](https://github.com/UnlimitedStack/HideVolumeOSD). The original author's write-ups: [about the app](http://wordpress.venturi.de/?p=1) and [original releases](http://wordpress.venturi.de/?p=379) (these don't include the tray number).

**Changed in this fork:** the live volume number in the tray, a redesigned Settings window, and removal of the floating volume popup.

Released under the [GNU GPL v3](License.txt).
