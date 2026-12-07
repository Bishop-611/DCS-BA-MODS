# F4E Modern Avionics

[All projects](../README.md)

**Current version: 1.4.4** for the Heatblur F-4E. Reference build: **DCS 2.9.32.30490**.

- [Windows installer](F4E-Modern-Avionics-1.4.4.exe)
- [Pure manual ZIP](F4E-Modern-Avionics-1.4.4-Pure-Manual.zip)
- [Manual installation guide](MANUAL-INSTALLATION.txt)
- [SHA-256 checksums](SHA256-1.4.4.txt)

## Changes in 1.4.4

- Fixed installation and restoration when switching between symbolic links, directory junctions and their actual locations. Existing linked-path installation records and component choices are recognized.
- Path resolution uses a precompiled installer helper. No runtime compilation is needed, and game runtime files are unchanged.

- Fixed Export.lua restore and upgrade failures caused by harmless formatting changes. Recognized duplicate installer hooks are removed while preserving unrelated export code.

- Addressed a HARM initialization issue that could cause crashes.
- Added separate installation options for Radar + AMRAAM and HUD + CCIP/CCRP. RWR and HARM remain included by default.
- Added pilot CW/CCW bindings for the WSO radar power knob.
- Updated the installer build to help reduce antivirus false positives. Some antivirus software may still flag it.

## Retained from 1.4.3

- Corrected DLZ limit-marker alignment by using the same optical scale as the vertical rail. The fix adds no display objects or update work.

- Reduced duplicate HUD display objects from 936 to 624 while preserving the current layout, symbology and 60 Hz updates.
- Removed an unsupported HUD controller call without changing the fixed-reference crosshair position.
- Verified fresh installation, replacement of the earlier 1.4.3 build, and restoration in isolated offline tests. Actual mission-loading time depends on DCS and has not been measured for this revision.
- Removed the separate heading number above the magnetic heading tape.
- Refined the position of the heading tape, numbers and caret, and narrowed the visible span from +/-27 to +/-24 degrees. Font size and tick spacing are unchanged.
- Moved the AOA, Mach, G, weapon-code and vertical-speed readouts slightly lower. These positions remain consistent across HUD modes.
- Retained the calibrated flight-path vector and pitch ladder, 60 Hz HUD updates and existing radar and weapon behavior.

## Retained from 1.4.2

- Added short, unlabeled pitch-ladder marks at 2.5-degree intervals, retaining the calibrated horizon and major pitch marks.
- Confirmed hostile A/A contacts use a diamond; friendly and unknown contacts use a square. Removed the FRIEND/FOE/UKN text above the contact.
- Target range remains below the contact as a number in nautical miles, without an NM suffix.
- Added compact selected-weapon codes such as 9M, 7M, AB, HARM, MAVD, MK82 and GB12. The lower-left window shows only the weapon code; CCIP/CCRP remains centered at the bottom.
- Replaced dynamic weapon-text formatting with fixed labels selected by a numeric parameter, addressing a cockpit text-renderer crash in the earlier local 1.4.2 build.
- Retained 60 Hz HUD updates, cached parameter writes, magnetic heading and 10-unit altitude and vertical-speed readouts. Weapon labels reuse the existing ownship data feed.

## Installation compatibility

Both the linked Saved Games folder and its actual location can now be selected. The installer resolves them to the same directory and locates earlier installation records. Conflicting records are preserved rather than guessed or overwritten.

The refreshed 1.4.4 installer can replace the earlier 1.4.4 build directly. Export.lua restoration tolerates line-ending and whitespace changes and removes duplicate hooks that match the installation receipt. Other plugins are preserved; unrecognized hooks are not silently deleted.

Existing installer-managed installations can upgrade by selecting the same folders and choosing **Apply selection**. Version 1.4.4 also checks installed runtime files and repairs missing or changed files instead of treating every repeated installation as already complete. Documented manual Export entries are adopted without adding duplicate loaders; unrelated hooks and restoration backups are preserved.

Exterior-model changes no longer block avionics installation or upgrades.
Recognized compatible models keep their existing AIM-120B connectors. Unknown
models are left untouched and use native station connectors; only the optional
15 cm AIM-120B placement correction is skipped. Restoration also preserves
later exterior replacements and does not recreate removed legacy LOD files.
No other mod is required.

Offline validation covers clean installation, upgrades from 1.3.4 and the
earlier 1.4.0 build, repeated installation, exact restoration, and generic
unknown-model cases without other mods. Unrelated cockpit conflicts remain
protected.

## Radar improvements retained from 1.4.0

- Added separate radar elevation up/down bindings and an optional elevation axis in the pilot and WSO controls.
- Normal search covers 80 degrees horizontally and 40 degrees vertically. The adjustable elevation center is limited to -20 to +20 degrees, keeping the complete scan inside the -40 to +40 degree vertical envelope.
- ACM search is centered on the nose, covers 40 by 40 degrees and acquires targets within 10 NM. Manual elevation adjustment is disabled in ACM; leaving ACM restores the previous search center.
- Added separate commanded-elevation and measured-antenna cues, fixed angle scales, a bottom azimuth indication and stacked RNG/VC readouts.
- Improved radar line and cursor visibility. Antenna indications and cursor update at 120 Hz; contact display updates at 60 Hz, subject to the game's frame rate.
- Fixed ramp-start display initialization and radar power control. BRT/CONTR now adjust all digital radar symbols together; zero auxiliary brightness settings no longer hide text, grid lines or the cursor.
- Preserved existing WSO radar-power key and axis assignments during installer upgrades.
- The installer now recognizes and backs up a known leftover RWR resource entry instead of blocking installation. Unrecognized modifications are left untouched.
- Removed temporary diagnostic traces and retained cached parameter writes and inactive-mode checks.

The calibrated HUD, CCIP/CCRP, AIM-120B, AGM-88 and RWR features are retained. AIM-120B and AIM-7 must not be carried together.

## Windows installer

Exit DCS. Run the installer and select your DCS World folder and active Saved Games profile. Choose either or both upgrades, then click **Apply selection**:

- **Radar improvement + AMRAAM** includes the upgraded radar, AIM-120B and its radar bindings, including pilot radar-power CW/CCW. Turning this option off restores native radar controls.
- **HUD improvement + CCIP / CCRP** includes the modern HUD and its ground-attack calculations.
- **Modern RWR and AGM-88 HARM** are included with every selection.

Changing the selection restores disabled components and installs enabled ones. **Check status** verifies installed files; **Restore all** removes all managed components. Keep the installer-managed backups.

The modern HUD without the radar upgrade retains flight and ground-attack features, but does not display upgraded-radar air-to-air target cues. HARM HUD cues require the HUD option; HARM screen and weapon support remain included.

Restore manually modified cockpit files before switching to the installer. Known leftover resource entries and the documented manual Export block are recognized and backed up; unrelated modifications remain protected.

Compatibility checks apply to the F-4E files used by the mod; the DCS version number alone does not block installation.

## Manual installation

The manual ZIP installs the complete feature set; it has no component-selection step. Extract the ZIP and follow the included guide. Keep backups outside the game directory. Use the supplied input-binding maps when updating existing custom controls.

For the HARM page, select **A/G**, **AGM-88**, and the **RADAR** display source. Multiple stations may be preselected; the page follows the active store. **NWS** cycles emitters. TV retains the original video pages and controls.

The original HUD glass limits the visible flight-path direction. **ON SPEED** appears only with HUD **STBY** and the landing gear fully down.

## Validation

Offline checks cover all four component combinations, selection changes, upgrade from the published 1.4.3 package, damaged-runtime repair, manual Export migration and exact restoration. UI interaction, Lua syntax, package hashes and privacy checks passed. The game files are not modified by these isolated checks.

The HARM startup change addresses an initialization path found in a crash dump; in-game confirmation is still pending. Offline tests do not guarantee mission-loading time or establish multiplayer guidance behavior.

The final EXE was built with the standard Microsoft C# compiler, without executable packing or code obfuscation. A local Windows Defender scan found no detections. The installer is unsigned, and other antivirus engines may still flag it. It does not disable antivirus protection or add exclusions.

[Report an issue](https://github.com/Bishop-611/DCS-BA-MODS/issues) · [License](../LICENSE)
