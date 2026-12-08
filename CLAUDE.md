# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Windows 10/11 tray app (C# WinForms, .NET Framework 4.7.2) that hides the Windows volume bar (OSD) and shows the current volume as a number in its tray icon. It is a fork of `UnlimitedStack/HideVolumeOSD`, licensed GPL v3. `origin` is the fork, so set the base repository explicitly when opening a pull request; GitHub tends to preselect the upstream one.

## Build

Run from the repository root in PowerShell:

```powershell
& "${env:ProgramFiles(x86)}\Microsoft Visual Studio\2022\BuildTools\MSBuild\Current\Bin\MSBuild.exe" HideVolumeOSD\HideVolumeOSDApp.csproj /p:Configuration=Release /p:Platform=x86
```

Output goes to `x86\Release\`. The `.sln` lists only x86; the `.csproj` also has x64 configurations.

If the build fails with `MSB3644`, the 4.7.2 targeting pack is missing. For a local build without installing it, add:

```powershell
$fw = 'C:\Windows\Microsoft.NET\Framework64\v4.0.30319'
# append to the MSBuild command:
"/p:FrameworkPathOverride=$fw" "/p:ReferencePath=$fw\WPF"
```

There are no tests and no linter. A running copy locks the output exe: exit it from the tray menu before rebuilding. `x86\` and `HideVolumeOSD\obj\` are build output and are not covered by a `.gitignore`, so stage files by name.

The project file is old-style: every new `.cs` file needs a `<Compile Include>` entry in `HideVolumeOSDApp.csproj`.

## Architecture

All code is in `HideVolumeOSD\`. There is no main window.

- `Program` enforces a single instance with a mutex. With one argument, `-hide` or `-show`, it acts once and exits; otherwise it runs the tray app.
- `ProcessIcon` owns the `NotifyIcon`. Left-click toggles the OSD; `ContextMenus` builds the right-click menu and holds the toggle logic.
- `HideVolumeOSDLib` does the hiding: it finds the OSD window by window class names (different below and above build 22000) and minimizes or restores it. Windows creates that window lazily, so `Init` and `ShowOSD` **send synthetic volume up/down input**. Launching, toggling or exiting the app can therefore touch the user's volume.
- `TrayVolumeIcon` draws the tray icon. It polls every 100 ms and redraws only when its state string changes, so no events are needed from the toggle or the Settings window. **A new setting that affects appearance must be added to that state string.** The Settings preview calls the same `Render` method.
- `Volume` is hand-written Core Audio COM interop. Interface method order is the COM vtable order and must not change. Methods without `[PreserveSig]` throw on failure instead of returning a meaningful `HRESULT`.
- `DummyForm` is a hidden window that exits the app when it receives message `0x0401`.

## Things to keep in mind

- Settings are defined in three files that must be edited together: `Settings.settings`, `Settings.Designer.cs` and `app.config`. Saved values live under `%LOCALAPPDATA%\Venturi\`, in a folder keyed to the exe's path, so a moved copy starts with defaults.
- "Start with Windows" is not a setting: it is an `HKCU\...\Run` entry pointing at the exe that was running when it was ticked.
- The app is not DPI aware. `TrayVolumeIcon.GetTrayIconSize` reads the real DPI from the registry so the icon is not stretched.
