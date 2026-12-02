# Parks n Peaks — Spot Monitor

**For the hunter!** Free Windows amateur-radio software for finding and following park and summit activations, with optional dual-radio CAT control and private Hunter Chat.

Developed by **VK3FS** · [3fs.net.au](https://3fs.net.au/)

[**Windows downloads**](https://github.com/AM3FS/Parks-n-Peaks-Spot-Monitor/releases) · [Android tablet release](https://github.com/AM3FS/Parks-n-Peaks-Spot-Monitor/releases/tag/android-v1.0.22) · [Android installation guide](docs/android-installation.md)

![Parks n Peaks Spot Monitor v1.3.71 Windows interface, including independent HF and VHF receiver mute controls](spot-monitor-v1.3.71.webp)

*Parks n Peaks Spot Monitor v1.3.71 — live spots, dual-radio CAT and receiver audio mute controls.*

## What Spot Monitor does

Spot Monitor brings live **POTA, WWFF, SOTA, SiOTA, ZLOTA and LLOTA** activations together in a convenient hunter-focused interface. Choose a regional or worldwide spot source, narrow down stations by mode, country or program, and quickly see callsign, frequency, park reference, spot age, park details, and — where available — distance and bearing.

### Key features

- **Live activation spots:** automatic refresh; filter by SSB, CW, FT8, FT4, AM or FM; choose VK, ZL, VK/ZL or worldwide spots.
- **Dual-radio CAT:** separately configured HF and VHF/UHF radios, with click-to-tune, supported Icom and Yaesu choices, mode-sensitive frequency presets and preferred receive filters. CAT control is for tuning; the program does not initiate transmission.
- **Receiver audio mute (v1.3.71):** independent HF and VHF mute/unmute controls that save and restore supported radios' AF gain. Compatibility depends on radio model and CAT connection.
- **Icom CAT Sharing:** the Windows installer being prepared for v1.3.71 bundles **Icom CAT Sharing v0.8.21**, allowing multiple CAT clients to share a supported Icom radio.
- **Park History & Worked:** review parks seen during the current UTC day, inspect previous spots and mark parks/modes worked, with UTC timestamps.
- **Wanted Stations:** visual and optional audible alerts for selected callsigns, with optional Android watchlist synchronisation.
- **Hunter Chat:** private one-to-one operator invitations using callsigns, registration with email verification and administrator approval, and access-key recovery. No public operator directory.
- **Ham2K integration:** optional prefill/Bridge workflow following verified CAT tuning; works independently of Spot Monitor's live spotting.
- **QRZ first-name lookup:** optional feature using your own QRZ XML access.
- **HF Conditions:** solar flux, A- and K-indices, estimated daytime/night-time HF band conditions, and BoM Australasian T-index and foF2 maps.
- **Flexible operating view:** Day, Night and Auto themes, Compact View, local/UTC clocks, update checks and setup wizard.

## Installing on Windows

1. Open [Releases](https://github.com/AM3FS/Parks-n-Peaks-Spot-Monitor/releases).
2. Download the Windows installer for the version you want, when available.
3. Run the installer, then complete the **four-step First-Run Setup Wizard**.
4. Select your radio connections (or **None** if you only want live spots). Test CAT before enabling click-to-tune.
5. Enter your callsign and Maidenhead locator under **Station Details**. If using Hunter Chat, register/recover an access key from its Connection Settings.

**Release status:** the combined **v1.3.71 Windows installer** (Spot Monitor + Icom CAT Sharing v0.8.21) is being prepared and tested; do not assume it is published yet. Existing releases remain accessible from [Releases](https://github.com/AM3FS/Parks-n-Peaks-Spot-Monitor/releases).

Virtual COM-port pairs, Icom drivers, radio CI-V settings and third-party logging tools may require separate configuration on your PC. The bundled CAT Sharing application does not automatically install or configure COM-port drivers.

## Android tablet edition

A separate landscape tablet version is available. See the [Android release](https://github.com/AM3FS/Parks-n-Peaks-Spot-Monitor/releases/tag/android-v1.0.22) and [installation guide](docs/android-installation.md). Its release and version numbering are independent of the Windows edition.

![Parks n Peaks Spot Monitor Android tablet in Day mode](screenshots/android-tablet-worldwide-day-v1.0.22.png)

## Safety and support

Only enable automatic or click-to-tune control when the correct radio, COM port, baud rate and CI-V address have been selected. Receiver mute changes radio AF gain and should be restored before disconnecting. Spot feeds and propagation estimates are third-party services and may be delayed or unavailable.

**Provided as-is, without warranty. Install and operate at your own risk.**

Project: [github.com/AM3FS/Parks-n-Peaks-Spot-Monitor](https://github.com/AM3FS/Parks-n-Peaks-Spot-Monitor) · Website: [3fs.net.au](https://3fs.net.au/)
