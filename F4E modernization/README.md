# F4E Modern Avionics

[All projects](../README.md)

**Current version: 1.4.3** for the Heatblur F-4E. Reference build: **DCS 2.9.32.30490**.

- [Windows installer](F4E-Modern-Avionics-1.4.3.exe)
- [Pure manual ZIP](F4E-Modern-Avionics-1.4.3-Pure-Manual.zip)
- [Manual installation guide](MANUAL-INSTALLATION.txt)
- [SHA-256 checksums](SHA256-1.4.3.txt)

## Changes in 1.4.3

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

Existing installer-managed 1.4.0, 1.4.1 and 1.4.2 installations can upgrade directly to 1.4.3. Earlier local 1.4.3 builds can also be replaced by choosing Install again.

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

Exit DCS. Run the installer, select your DCS World folder and active Saved Games profile, and choose **Install**. Existing installer-managed installations can use the same folders and choose **Install** to upgrade. Use **Check status** to verify or **Restore** to uninstall. Keep the installer-managed backups.

Restore other manual cockpit modifications before switching to the installer. A recognized leftover F4ModernAvionicsRwrResources entry is handled automatically and backed up.

Compatibility checks apply to the F-4E files used by the mod; the DCS version number alone does not block installation.

## Manual installation

Extract the ZIP and follow the included guide. Keep backups outside the game directory. Use the supplied input-binding maps when updating existing custom controls.

For the HARM page, select **A/G**, **AGM-88**, and the **RADAR** display source. Multiple stations may be preselected; the page follows the active store. **NWS** cycles emitters. TV retains the original video pages and controls.

The original HUD glass limits the visible flight-path direction. **ON SPEED** appears only with HUD **STBY** and the landing gear fully down.

## Validation

The final 1.4.3 package passed offline clean-install, upgrade-from-1.4.2, installed-file parity and restoration checks. HUD regression checks cover weapon-label selectors, safe empty startup, target-shape gates, pitch-ladder geometry and page controllers. Package contents and checksums were verified.

The revised HUD layout was confirmed in local in-game testing before the latest DLZ correction. The DLZ correction passed offline alignment checks across five optical scales; in-game confirmation is pending. The installer retains the previously checked compatibility handling for older installations and changed exterior models. Offline checks do not measure actual rendering performance, establish multiplayer guidance behavior or guarantee mission-loading time.

[Report an issue](https://github.com/Bishop-611/DCS-BA-MODS/issues) · [License](../LICENSE)
