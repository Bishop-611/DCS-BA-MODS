# F4E Modern Avionics

[All projects](../README.md)

**Current version: 1.4.8** for the Heatblur F-4E. Reference build: **DCS 2.9.33.31054.1**.

- [Windows installer](F4E-Modern-Avionics-1.4.8.exe)
- [Pure manual ZIP](F4E-Modern-Avionics-1.4.8-Pure-Manual.zip)
- [Manual installation guide](MANUAL-INSTALLATION.txt)
- [SHA-256 checksums](SHA256-1.4.8.txt)

## Changes in 1.4.8

- Excluded known aircraft, helicopter and weapon sources from the HARM display and NWS selection. Ground, naval and unknown-category emitter contacts remain visible and selectable.
- Retained eligible emitter memory when transmission stops. RWR display and reception are unchanged.
- Prevented the radar search foreground and cursor from overlapping the HARM page during page transitions.
- Simplified static radar-grid drawing without changing symbol positions, text size, update rates or brightness controls. Filtering reuses the existing object lookup and adds no world scan.

## Retained from 1.4.7

- Corrected the manual package aircraft-registration loader: it no longer calls unavailable `require` / `lfs` APIs. Existing manual users can apply the targeted update in the [manual guide](MANUAL-INSTALLATION.txt); the 1.4.7 EXE did not require that correction.
- Matched HARM emitter identifiers to the RWR, including SA-22.
- Improved selected HARM readability with a local opaque backing behind the identifier, box and status cues. Overlapping contacts remain rendered and available for NWS cycling.
- Made **Restore all** restore every installer-managed file to its verified pre-install contents and existence, including recorded bindings, Export.lua and modified binary files. Later edits are backed up separately before replacement.
- Removed recorded installer-created empty directories during restoration while preserving unrelated files.
- Retained the existing RWR priority-diamond behavior. HARM labels are cached, and this revision does not increase radar scanning or data-update rates.

## Retained from 1.4.6

- Added cockpit SHOOT cues for AIM-120B and AIM-7 using the upgraded radar and a fresh, target-matched range solution. Interlock remains OUT and is not a cue condition.
- Removed the 7M / 120B weapon labels beneath the HUD DLZ, retaining its range and time information.
- Reduced inactive SHOOT processing and deferred missile-model loading until the first valid radar lock. No additional native cockpit device or DLL is introduced.
- Retained the Export.lua upgrade/restore fixes from 1.4.5, preserving other plugins and user comments.

## In-game controls and operation

Use the **F-4E Pilot** controls menu. Most functions reuse the original F-4 bindings; bind the named actions below to your keyboard or HOTAS. A hold means approximately **0.6 seconds or longer**. Radar controls require the Radar + AMRAAM option; CCIP/CCRP controls require the HUD option.

### Bindings

| Control name / search term | Action |
| --- | --- |
| **Cage Button** | In normal A/A search, tap to cycle **5 / 10 / 25 / 50 NM**. Hold to enter or leave **ACM**. |
| **Nose Gear Steering / Auto Acquisition Button** (**NWS**) | In A/A search, lock the return under the cursor; press again to unlock. In ACM, unlock and reacquire the nearest eligible return within **10 NM**. In A/G, hold to switch **CCIP / CCRP**; tap in CCRP to designate or cancel the ground point. On the active HARM page, press to cycle emitters instead. |
| **[WSO] Antenna Hand Control Slew - Left / Right / Up / Down** | Move the radar cursor. In CCRP with a designated point, move that ground point. The existing fast/slow variants are retained. |
| **[WSO] Antenna Hand Control Slew X / Y** | The same cursor/CCRP-point control using the original axis bindings under **Axis Commands**. |
| **Radar Antenna Elevation Up / Down** | Adjust the search elevation center. Find these under **F4E Modern Avionics**. |
| **Radar Antenna Elevation** | Optional elevation axis under **Axis Commands**. |
| **Radar Power - [CW] / [CCW]** | Move the WSO radar power knob from the pilot seat. Find these under **Radar Power (WSO)**. |
| **Flight Stick Trigger (Gun, Missiles)** | Original A/A gun/missile trigger; AIM-120B uses the full trigger stage, as with AIM-7. |
| **Bomb Release Button** | Original A/G release control. Hold through the release cue in CCRP; also used to launch AGM-88. |

The elevation center is adjustable from **-20 to +20 degrees** in normal search. ACM fixes the center at **0 degrees** and disables manual elevation adjustment. Leaving ACM restores the previous search elevation.

### Radar and A/A weapons

1. After a cold start, power the aircraft, set the radar power knob to **OPR/OPER** using the WSO knob or the pilot CW/CCW bindings, select HUD **A/A**, and select the **RADAR** display source.
2. Adjust screen **BRT/CONTR** as needed. Move the cursor with the original HCU controls. Tap **Cage** for range; use the elevation bindings to move the search volume.
3. Press **NWS** over a contact to enter **STT**. IFF interrogation is automatic after lock. Press NWS again to return to search.
4. Hold **Cage** for ACM: automatic acquisition within **10 NM**, with a scan extending **20 degrees left/right and up/down**. Press NWS to break lock and reacquire the nearest eligible contact. Hold Cage again to leave ACM.
5. For AIM-120B, use the normal **RADAR missile selection**, arm the aircraft and fire with the **full trigger stage**. **Do not carry AIM-120B and AIM-7 together.**

Radar readouts: **RNG** is target range in NM; **VC** is closure rate in knots. The left cues show commanded and measured antenna elevation; the bottom cue shows azimuth. The HUD uses a diamond for an identified hostile A/A contact and a square for other contacts. The number below it is range in NM.

### CCIP and CCRP

1. Select HUD **A/G**, the desired A/G weapon and armed station(s). For bombs, use **DIRECT + BOMBS**, with the normal Master Arm, fuze, quantity and interval settings.
2. Hold **NWS** to switch between **CCIP** and **CCRP**. The current mode is shown at the bottom center of the HUD. TV-guided and anti-radiation weapons do not use this CCIP/CCRP workflow.
3. In **CCIP**, place the computed impact marker on the intended point and use the normal weapon-release control. When no eligible non-gun store is selected, the A/G fallback is the gun solution. CCIP calculations are limited to **12,000 ft AGL**.
4. In **CCRP**, aim the fixed reference at the ground point and tap **NWS** to designate it. The HUD keeps a ground-point marker; use the original HCU buttons or axes to adjust it. Tap NWS again to cancel. Switching CCIP/CCRP clears the point; switching A/A/A/G retains the selected mode and point.
5. Follow the steering cue and **hold Bomb Release before reaching the release point**. Keep holding as the moving release cue reaches the reference cue. The release countdown is time to the calculated release point. The normal Quantity/Interval controls govern a ripple; keep holding to let it complete.
6. If you move the target point while holding release, release the button and press/hold it again. CCRP calculations are limited to **50,000 ft AGL**; initial ground designation is limited to **30 NM**.

Laser-guided bombs use a ballistic release solution before laser guidance. Correct laser code, illumination and a suitable delivery remain necessary; CCIP/CCRP does not command the laser or replace the bomb seeker.

### AGM-88 HARM

1. Select HUD **A/G**, select **ARM / AGM-88** with the appropriate active station, and use the **RADAR** display source. The RWR must be powered for emitter selection.
2. Press **NWS** to cycle the displayed emitter targets. Known aircraft, helicopter and weapon sources are excluded; unknown-category contacts remain selectable. Multiple stations may be preselected; the page follows the currently active weapon/station.
3. The selected target has a box and draws over overlapping contacts with a local opaque backing. Other eligible contacts are not hidden. **IN RNG** above it is the calculated range cue; **H-OFF** below it indicates handoff readiness. The HUD repeats the target cue when the modern HUD is enabled and target data is available.
4. With Master Arm on, use **Bomb Release** to launch. **TV** retains the original Maverick/Pave Spike video pages and controls.

Target-aware features require the relevant DCS export data. Multiplayer server export restrictions can limit them.

### SHOOT cue

With the Radar + AMRAAM option installed, select a radar-guided missile in A/A and enable Master Arm. The existing cockpit SHOOT lamps indicate a fresh STT solution within the calculated minimum/maximum range. AIM-120 additionally requires a valid handoff; unassigned launches have no target-based SHOOT cue. AIM-7 uses its existing Sparrow range model. The cue also works with the modern HUD option disabled.

The cue is based on the mod's approximate envelope, not a guarantee of guidance or a hit. Weapon release and the forced-OUT Interlock behavior are unchanged.

### HUD, landing and RWR controls

- The original HUD **OFF** and brightness controls operate the modern HUD. Weapon codes appear at lower left; CCIP/CCRP remains at bottom center in A/G.
- Select HUD **STBY** for the landing presentation. **ON SPEED** is shown only in STBY with the landing gear fully down and the on-speed condition met. The glass still limits the visible flight-path direction.
- Use the original RWR **DIM** control for brightness and **AUDIO** for alert volume.

## Retained from 1.4.4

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

The current installer can upgrade earlier installer-managed installations directly. Export.lua recovery recognizes supported formatting changes and equivalent linked paths. Old loaders are removed only when intact installation records prove ownership. During upgrades, other plugins and comments are preserved; unrecognized hooks are not silently deleted. Explicit **Restore all** follows the original-backup policy below.

Existing installer-managed installations can upgrade by selecting the same folders and choosing **Apply selection**. Version 1.4.4 also checks installed runtime files and repairs missing or changed files instead of treating every repeated installation as already complete. Documented manual Export entries are adopted without adding duplicate loaders; unrelated hooks and restoration backups are preserved.

Exterior-model changes no longer block avionics installation or upgrades.
Recognized compatible models keep their existing AIM-120B connectors. Unknown
models are left untouched and use native station connectors; only the optional
15 cm AIM-120B placement correction is skipped. During upgrades, later exterior
replacements are preserved and removed legacy LOD files are not recreated.
Explicit **Restore all** instead restores the original files recorded by the installer.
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

Changing the selection restores disabled components and installs enabled ones. **Check status** verifies installed files. Keep the installer-managed backups.

**Restore all** returns every installer-managed file to the contents and existence recorded before installation. Original files are copied from verified backups byte-for-byte; installer-added files are removed. This includes recorded input bindings, shared Lua files, shaders, sound resources and modified models. Later changes to these files are saved separately before replacement, with the recovery location shown in the installer output. They are not merged into the active files during explicit restoration.

Unrelated files are preserved. New, unrecorded binding files are translated back to native command IDs rather than deleted. Only recorded installer-created directories are removed, and only when empty. Old installation records cannot prove whether an empty directory already existed. Missing or damaged original backups stop restoration before file changes. Recovery backups remain outside the game directory.

This restores the recorded installation baseline; it is not a DCS repair to the latest game version. Upgrade installation remains separate and preserves supported unrelated edits.

The modern HUD without the radar upgrade retains flight and ground-attack features, but does not display upgraded-radar air-to-air target cues. HARM HUD cues require the HUD option; HARM screen and weapon support remain included.

Restore manually modified cockpit files before switching to the installer. Known leftover resource entries and the documented manual Export block are recognized and backed up; unrelated modifications remain protected.

Compatibility checks apply to the F-4E files used by the mod; the DCS version number alone does not block installation.

## Manual installation

The manual ZIP installs the complete feature set; it has no component-selection step. Extract the ZIP and follow the included guide. Keep backups outside the game directory. Use the supplied input-binding maps when updating existing custom controls.

For the HARM page, select **A/G**, **AGM-88**, and the **RADAR** display source. Multiple stations may be preselected; the page follows the active store. **NWS** cycles emitters. TV retains the original video pages and controls.

The original HUD glass limits the visible flight-path direction. **ON SPEED** appears only with HUD **STBY** and the landing gear fully down.

## Validation

For 1.4.8, 15 export-classification cases cover ground, naval, airborne, weapon, unknown and malformed-category data. Offline checks verify that displayed contacts, NWS cycling and handoff use the same filter, while eligible emitter memory remains available after transmission stops. The existing RWR identifier and selected-contact overlay checks pass.

Radar foreground visibility was checked through 56 transition states across four aspect ratios. Static grid batching retains the same geometry, text, transforms and brightness behavior while reducing the combined radar/cursor display from 133 to 117 elements.

All 119 manual-package Lua files pass syntax checks. Aircraft registration passes with `require` and `lfs` absent, using either supported model-connector setting. Package manifest, embedded-payload hash and privacy checks pass. Installer logic is unchanged from 1.4.7; its earlier installation and restoration checks remain documented in project history.

The 1.4.8 changes have not yet been confirmed in game. No mission-loading or frame-rate improvement is claimed from offline checks, and those checks do not establish multiplayer guidance behavior.

The EXE uses the standard Microsoft C# compiler without executable packing or code obfuscation. It is unsigned, and antivirus software may still flag it. It does not disable antivirus protection or add exclusions.

[Report an issue](https://github.com/Bishop-611/DCS-BA-MODS/issues) · [License](../LICENSE)
