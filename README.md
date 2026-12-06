# CJ's FiveM Optimizer

A simple Windows app for FiveM / GTA V RP. It turns your ENB, ReShade and QuantV looks on and off, keeps a Mod Library with its own On/Off switch for every mod, and can run the usual performance tweaks (Optimize / Undo / RZ Mode / RP Mode).

Made by CJ (FALLRNR).

## Install (easiest)

1. Download **FiveM-Optimizer-Setup-v1.8.4.exe** from the latest [Release](https://github.com/cjchvvhc-star/CJ-FiveM-Optimizer/releases/latest).
2. Double-click it.
3. If Windows SmartScreen says "Windows protected your PC", click **More info** → **Run anyway**.
4. The setup installs to your user folder (no admin), puts shortcuts on the Desktop and Start Menu, and opens the app.

That is all. No Extract All. No manual ReShade download. Turn ReShade **On** in the app — it installs ReShade, the official effects pack, the FiveM line, and a starter look by itself.

To remove it: Windows Settings → Apps → CJ's FiveM Optimizer → Uninstall (puts FiveM plugins back to stock).

## Zip install (optional)

You can still download **FiveM-Optimizer-v1.8.4.zip**, Extract All, and run `FiveM-Optimizer.exe`.

## What's new in v1.8.4

- **Revert to Base** button on the Graphics page: one click (and one Yes) turns every mod off and puts FiveM back to clean vanilla. Nothing is deleted, and **Undo revert** puts it all back.
- **Remove** now works for packs that only have mods, and takes out exactly that pack's files.
- **Delete** on a pack that is still in FiveM asks to take its files out first.
- ReShade "missing files" fixed (a saved ReShade copy without dxgi.dll is repaired by itself).
- Turning QuantV/ReShade off, switching ENB, or applying a pack no longer turns the others off.
- Applying a pack again skips files that are already the same (no extra multi-GB backup).
- Blood mods like "capgods bluhd mod" are sorted into Effects.

## Updates

The app checks this GitHub page for a newer version when it opens. Updates are checked with SHA-256; your old version is backed up first; Library / Looks / backups are never touched.

## ENB

ENB is made by Boris Vorontsov and is **not** included. Get it yourself from [enbdev.com](http://enbdev.com/).

## ReShade

ReShade 6.8.0 is built into the app. Effects come from the official [crosire/reshade-shaders](https://github.com/crosire/reshade-shaders) GitHub pack. See `bundled/reshade/LICENSE-ReShade.txt` (BSD 3-Clause, © crosire).

## Big graphics packs

Packs of any size work (tested with a 5 GB pack). Drop the .zip, .rar, .7z or folder on the app. Big files are copied and checked in pieces, so memory stays low. If a .rar or .7z needs it, the app gets the official 7-Zip from [7-zip.org](https://www.7-zip.org/) once by itself (7-Zip © Igor Pavlov, GNU LGPL + unRAR license). If your disk is too full, it tells you how much space it needs.

## QuantV

QuantV is a **paid** mod made by Quant Mods. It is **not** included and the app never downloads it for you. Get it from the official [QuantV Patreon](https://www.patreon.com/c/QuantV/home).

QuantV has a **FiveM edition** (aQuantV.rpf + QuantV.addon). Turn the **QuantV** switch on: it opens the Patreon page once, then when your QuantV download lands in Downloads (or you pick or drop it) the app installs it into FiveM by itself, picks the right ReShade for your GPU, and runs a self-check. If a graphics pack you add already has QuantV inside (QuantV.addon + aQuantV.rpf), the app saves that copy and uses it from then on, so there is no Patreon step. Off puts FiveM back the way it was. The story-mode edition (OpenIV .oiv) does not work in FiveM, and the app tells you so. QuantV needs DirectX 11 with Shader Quality and Post FX maxed; the app warns you but does not change your game settings.

## Safety

Never touches MSI Afterburner, Medal, the NVIDIA driver, the BIOS, Windows Defender or Windows Update. No overclocking.
