# Parks n Peaks — Spot Monitor

**For the hunter!** Free Windows amateur-radio software for following parks and peaks activations, with optional dual-radio CAT control, rain radar and private Hunter Chat.

Developed by **VK3FS** · [3fs.net.au](https://3fs.net.au/)

[**Download v1.3.86 with CAT Sharing (recommended)**](https://github.com/AM3FS/Parks-n-Peaks-Spot-Monitor/releases/download/v1.3.86/ParksPeaksSpotMonitor_Setup_v1.3.86_Combined.exe) · [Spot Monitor only](https://github.com/AM3FS/Parks-n-Peaks-Spot-Monitor/releases/download/v1.3.86/ParksPeaksSpotMonitor_Setup_v1.3.86.exe) · [All releases](https://github.com/AM3FS/Parks-n-Peaks-Spot-Monitor/releases) · [Android tablet release](https://github.com/AM3FS/Parks-n-Peaks-Spot-Monitor/releases/tag/android-v1.0.22) · [Android installation guide](docs/android-installation.md)

> **Windows v1.3.86 is the latest published release.** It fixes the update checker so GitHub `.exe` installer assets are recognised as well as ZIP distributions. The installer is published, but a complete installation test has **not been confirmed**. The v1.3.85 and v1.3.71 releases remain available. The **combined installer includes Icom CAT Sharing v0.8.36** as an optional component; the smaller Spot Monitor-only installer excludes it. The combined installer has compiled and reached its component-selection screen, but a complete installation test has **not been confirmed**.

![Parks n Peaks Spot Monitor v1.3.86 main window in Day Mode](docs/images/v1.3.86%20Main%20DAY.JPG)

*Parks n Peaks Spot Monitor v1.3.86 — Day Mode with compact Country and Program filters, P1/P2 presets, HF Conditions, RainViewer and optional dual-radio CAT controls.*

## What Spot Monitor does

Spot Monitor displays live **POTA, WWFF, SOTA, SiOTA, ZLOTA, LLOTA and AUSParks** activation spots from the Parks n Peaks feed. A hunter can filter by mode, location and program, then view callsigns, frequency, park reference, spot age, park details, distance and bearing where available.

### Windows v1.3.86 features

- **Live spot filters:** one-click All/SSB/AM/FM/FT8/FT4/CW mode buttons; Country and Program dropdowns. Country includes **All, VK only, ZL only, VK + ZL, Japan, United States and Europe**. International selections use the Worldwide feed as needed.
- **P1/P2 snapshots:** save and recall Mode, Country and Program. Optionally capture the **actual CAT frequency and radio mode** for a specific HF or VHF/UHF slot; restoring radio state can be switched off under Display Options.
- **Worked marks and Park History:** Worked identity is **callsign + park reference + amateur band + mode**. A 40 m SSB contact does not automatically mark 40 m CW or 20 m SSB. History resets at 00:00 UTC.
- **Dual-radio CAT:** separate HF and VHF/UHF slots, spot click-to-tune, editable mode-aware frequency presets and supported direct Icom/Yaesu, HRD and Icom CAT Server integrations. Spot Monitor does not initiate transmission.
- **Icom CAT Sharing compatibility:** an optional separate server lets WSJT-X, Ham2K and Spot Monitor share a compatible Icom transceiver; Spot Monitor typically connects using raw CI-V TCP at `127.0.0.1:7820`.
- **RainViewer:** animated Local Rain Radar and location-based Activator Rain Radar from the spot context menu.
- **HF Conditions:** SFI, A and K, estimated HF band conditions and Bureau of Meteorology ionospheric maps.
- **Wanted Stations:** visual and optional sound alerts, with optional Android watchlist synchronisation.
- **Hunter Chat:** private, one-to-one callsign invitations, email verification, administrator approval, key recovery and Do Not Disturb. No public callsign directory.
- **Ham2K bridge:** optional integration and prefill after verified CAT tuning; **this does not automatically save a QSO**.
- **QRZ first names:** optional callsign lookup using your own QRZ credentials.
- **Display options:** Day/Night/Auto themes, full/compact modes, optional CAT panel visibility and independent receiver AF-gain mute controls where supported.

### v1.3.86 update-checker hotfix

The update checker now recognises Windows `.exe` installer assets alongside ZIP distributions and offers a clear download option or release-page fallback. Downloads remain operator-controlled; installation is not started automatically. Users on older versions with ZIP-only checking may need to download this installer once from GitHub.

## Windows installation

Two Windows installers are available on the [v1.3.86 release page](https://github.com/AM3FS/Parks-n-Peaks-Spot-Monitor/releases/tag/v1.3.86):

| Installer | Contents |
| --- | --- |
| [**Combined installer — recommended**](https://github.com/AM3FS/Parks-n-Peaks-Spot-Monitor/releases/download/v1.3.86/ParksPeaksSpotMonitor_Setup_v1.3.86_Combined.exe) | Spot Monitor v1.3.86 and optional Icom CAT Sharing v0.8.36; includes documentation. CAT Sharing can be deselected during setup. |
| [**Spot Monitor only**](https://github.com/AM3FS/Parks-n-Peaks-Spot-Monitor/releases/download/v1.3.86/ParksPeaksSpotMonitor_Setup_v1.3.86.exe) | Spot Monitor v1.3.86 and its documentation, without the CAT Sharing application. |

1. Select the installer that suits your station and run it on Windows.
2. With the combined installer, choose whether to include **Icom CAT Sharing Server v0.8.36**.
3. Complete Settings → Setup Wizard, select optional radio connections, and set your callsign and Maidenhead locator under Station Details.
4. Check the radio frequency and mode before transmitting. The application can monitor spots without any CAT connection.

**Testing note:** The combined setup has been compiled and its application-component selection screen verified, but a full install/uninstall test has not been confirmed. Back up your configurations before upgrading. The supplied com0com virtual serial-port driver is **not** bundled and must be installed separately if needed.

For a **source-and-EXE-builder ZIP**, use its included Windows build scripts. A source archive is not itself a compiled installer.

Virtual COM pairs, Icom USB drivers, radio CI-V configuration and third-party logging programs may require separate installation or configuration.

## Documentation and version history

- [Windows v1.3.85 feature and release notes](docs/windows-v1.3.85-release-notes.md)
- [Android installation guide](docs/android-installation.md)
- [Android v1.0.22 release notes](docs/android-release-notes-v1.0.22.md)

- [Windows v1.3.85 Operations Manual (PDF)](docs/Parks_n_Peaks_v1.3.85_Operations_Manual.pdf)
- [Windows v1.3.85 Quick Start (PDF)](docs/Parks_n_Peaks_v1.3.85_Quick_Start_Guide.pdf)
- [Icom CAT Sharing v0.8.36 Technical User Manual (PDF)](docs/Icom_CAT_Sharing_v0.8.36_Technical_User_Manual_com0com.pdf) — detailed CI-V architecture, virtual COM setup, Logging Clients, LAN/tablet connectivity and troubleshooting.
- [Icom CAT Sharing v0.8.36 Quick Start (PDF)](docs/Icom_CAT_Sharing_v0.8.36_Quick_Start_com0com.pdf) — updated com0com port-pair setup and client configuration.

These are the **latest CAT Sharing manuals**, included in the combined installer. The [earlier CAT Sharing Quick Start](docs/Icom_CAT_Sharing_v0.8.36_Quick_Start.pdf) remains available for reference.

## Android tablet edition

The Android tablet application is developed and released separately from Windows. See the [Android release](https://github.com/AM3FS/Parks-n-Peaks-Spot-Monitor/releases/tag/android-v1.0.22) and [installation guide](docs/android-installation.md).

![Parks n Peaks Spot Monitor Android tablet in Day mode](screenshots/android-tablet-worldwide-day-v1.0.22.png)

## Safety and support

Use the correct radio model, COM port, baud rate and CI-V address; verify receive frequency/mode and do not recall radio presets during transmission. Receiver mute adjusts AF gain only on supported CAT paths. External spot feeds, map data and propagation services can be delayed or unavailable. Keep Hunter Chat keys and other credentials private.

**Provided as-is, without warranty. Install and operate at your own risk.**

Project: [github.com/AM3FS/Parks-n-Peaks-Spot-Monitor](https://github.com/AM3FS/Parks-n-Peaks-Spot-Monitor) · Website: [3fs.net.au](https://3fs.net.au/)
