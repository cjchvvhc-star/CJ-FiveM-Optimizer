# CJ's FiveM Optimizer

A simple Windows app for FiveM / GTA V RP. It turns your ENB and ReShade looks on and off, keeps a Mod Library with its own On/Off switch for every mod, and can run the usual performance tweaks (Optimize / Undo / RZ Mode / RP Mode).

Made by CJ (FALLRNR).

## Install (easiest)

1. Download **FiveM-Optimizer-Setup-v1.8.1.exe** from the latest [Release](https://github.com/cjchvvhc-star/CJ-FiveM-Optimizer/releases/latest).
2. Double-click it.
3. If Windows SmartScreen says "Windows protected your PC", click **More info** → **Run anyway**.
4. The setup installs to your user folder (no admin), puts shortcuts on the Desktop and Start Menu, and opens the app.

That is all. No Extract All. No manual ReShade download. Turn ReShade **On** in the app — it installs ReShade, the official effects pack, the FiveM line, and a starter look by itself.

To remove it: Windows Settings → Apps → CJ's FiveM Optimizer → Uninstall (puts FiveM plugins back to stock).

## Zip install (optional)

You can still download **FiveM-Optimizer-v1.8.1.zip**, Extract All, and run `FiveM-Optimizer.exe`.

## Updates

The app checks this GitHub page for a newer version when it opens. Updates are checked with SHA-256; your old version is backed up first; Library / Looks / backups are never touched.

## ENB

ENB is made by Boris Vorontsov and is **not** included. Get it yourself from [enbdev.com](http://enbdev.com/).

## ReShade

ReShade 6.8.0 is built into the app. Effects come from the official [crosire/reshade-shaders](https://github.com/crosire/reshade-shaders) GitHub pack. See `bundled/reshade/LICENSE-ReShade.txt` (BSD 3-Clause, © crosire).

## Safety

Never touches MSI Afterburner, Medal, the NVIDIA driver, the BIOS, Windows Defender or Windows Update. No overclocking.
