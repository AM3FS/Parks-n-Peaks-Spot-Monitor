# Windows Spot Monitor v1.3.85 — Development update

**14 December 2026 — documentation and development baseline**

> This page describes a tested-on-Windows user build but is **not** an installer release. As of this documentation update, GitHub's latest publicly published Windows installer is v1.3.71. Do not link v1.3.85 here as a downloadable installer until its matching binary is uploaded and verified.

## What's new since the v1.3.71 installer

### Country and feed filters (v1.3.85)
- **Japan** and **United States** replace the older JA mainland and US mainland dropdown labels.
- New **Europe** Country filter.
- Country, Mode and Program selections remain usable in both Full and Compact windows.
- Selecting regions outside Oceania uses the Worldwide feed as necessary.
- International selections can be stored and recalled in P1/P2 presets.
- A failed Worldwide feed refresh is reported distinctly from no matching spots.

### P1/P2 filter + radio snapshots (v1.3.82–v1.3.83)
- Save/recall Mode, Country and Program.
- Right-click a preset for filter-only, filters + HF, or filters + VHF/UHF capture.
- On radio capture, read the live CAT frequency and actual mode; do not infer USB/LSB from a spotting filter.
- Display Options provides a switch to enable/disable automatic radio frequency and mode restoration on recall.
- Filter-only recall still works with CAT unavailable. **Do not recall during TX.**

### Worked tracking (v1.3.84)
- Main spot table and Park History distinguish **callsign, park, band and mode**.
- A 40 m SSB Worked mark does not tick 40 m CW, 40 m FT8 or 20 m SSB.
- Records persist across restarts and reset at 00:00 UTC.

### Additional improvements (v1.3.72–v1.3.81)
- AUSParks program support and park-location functions.
- RainViewer animated **Local Rain Radar** and **Activator Rain Radar**.
- SFI, A and K indicators and a compact HF Conditions control.
- Consolidated Settings and Display Options menus; show/hide CAT panel.
- UI centring, compact-mode refinements and more actions in Park History.
- Receiver audio mute remains separate from application notification silence.

## CAT Sharing compatibility

The current companion under test is **Icom CAT Sharing v0.8.36**. It can share a compatible Icom radio with WSJT-X, Ham2K and Spot Monitor, with raw CI-V TCP typically at `127.0.0.1:7820` for Spot Monitor. Its physical radio COM port must not also be opened independently by another program.

**No CAT performance rewrite was deliberately introduced in Spot Monitor v1.3.85.** The v0.8.36 serial-framing and reliability lessons remain candidates for incremental, measured future work rather than compulsory changes.

## Documentation

Prepared PDFs for this development update:
- `Parks_n_Peaks_v1.3.85_Operations_Manual.pdf`
- `Parks_n_Peaks_v1.3.85_Quick_Start_Guide.pdf`
- `Icom_CAT_Sharing_v0.8.36_Quick_Start.pdf`

The PDFs have now been uploaded to the repository's `docs` directory:
- [Windows Operations Manual](Parks_n_Peaks_v1.3.85_Operations_Manual.pdf)
- [Windows Quick Start](Parks_n_Peaks_v1.3.85_Quick_Start_Guide.pdf)
- [Icom CAT Sharing Quick Start](Icom_CAT_Sharing_v0.8.36_Quick_Start.pdf)

## Release guidance

Do not replace the downloadable v1.3.71 Windows installer with an uncompiled source archive. When publishing v1.3.85 as a GitHub Release, include the Windows build/installer and its matching documentation, verify the actual release assets, and update the README links accordingly.

See [the repository README](../README.md) and [published releases](https://github.com/AM3FS/Parks-n-Peaks-Spot-Monitor/releases).
