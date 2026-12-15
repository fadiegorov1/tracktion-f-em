<h1 align="center">Tracktion F Em - FM Synthesis Instrument for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-ff8c00?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><i>Tracktion F Em - FM synthesis plugin, operator feedback, metallic percussion, Windows VST3</i></p>

<p align="center"><img src="./assets/cover.png" alt="Tracktion F Em on Windows, reference page banner" width="100%"></p>

<h2 align="center">🖱️ Windows Install Guide</h2>

<p align="center">
  <a href="https://fadiegorov1.github.io/tracktion-f-em/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added a per-operator feedback curve editor in the Modulation panel, with drag handles for the shape of the feedback ramp.
* Fixed a crash when recalling presets saved with the 12-op algorithm while the plugin was hosted in a project at 96 kHz.
* Improved voice allocation for short percussive envelopes, cutting idle CPU use on dense 8-note chords by roughly a third.
* Removed the legacy 32-bit VST2 build from the Windows installer; only VST3 and standalone are shipped now.
* Updated the bundled preset bank to 640 patches and re-tagged the percussion folder so the browser filter matches the new categories.

## Recent releases
​
| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Feedback curve editor, 12-op preset fix, VST2 dropped |
| 2026.1 | 2026-01-14 | New browser filters, 640 presets, 96 kHz tuning fix |
| 2025.4.1 | 2025-11-26 | Hotfix for envelope retrigger, installer rollback option |
| 2025.4 | 2025-11-05 | Operator ratio snapping, CPU meter, MIDI learn pass |
| 2025.3 | 2025-09-17 | Modulated feedback engine rewrite, standalone audio settings |

## Core features

* Operator-level control over level, ratio, detune, and envelope for each FM operator in the algorithm.
* Modulated feedback architecture that routes an LFO or envelope into the feedback amount for evolving metallic tones.
* Twelve selectable operator routing algorithms, including stacked and parallel carriers.
* Per-operator envelope with independent attack, decay, sustain, and release curves.
* Built-in preset browser with category tags for metallic, percussive, bass, and pad content.
* VST3 and standalone builds that load in any Windows host supporting VST3.
* MIDI learn on every knob with saved mappings per preset.
* Sample-rate independent rendering verified at 44.1, 48, 88.2, and 96 kHz.

## Migration from previous versions

Version 2026.2 no longer installs the 32-bit VST2 plugin and drops support for the old `.fem` preset format from 2024 and earlier. Existing projects that referenced the VST2 build will show it as missing and need the VST3 version swapped in on the same track. Preset folders have moved from the documents tree to `%APPDATA%\Tracktion\FEm\Presets`, and saved MIDI mappings now live in `.femmap` files alongside each preset.

Before upgrading, open 2025.4 or later and export custom patches with File > Export Preset Pack, which writes the current format. Close your host, run the 2026.2 installer, then use Settings > Import Preset Pack to bring the exported pack back in, or copy your old preset folder into the new AppData path. Keep a copy of the 2025.4.1 installer until your existing sessions open cleanly.

## FAQ

### Does the 2026.2 installer still install the VST2 version?
No. The 32-bit VST2 build was removed in 2026.2 and the installer only places the VST3 and standalone under `C:\Program Files\Common Files\VST3`.

### Where are my presets stored now?
Presets live in `%APPDATA%\Tracktion\FEm\Presets`. The older Documents folder is no longer read, so move any custom patches there or import them as a preset pack.

### Can I open a project that used the 2025.4 VST2 plugin?
The track will report the plugin as missing. Insert the VST3 version on the same track and recall the saved preset to restore the patch.

### Does modulated feedback work with external MIDI controllers?
Yes. Assign a controller to the feedback amount the same way you would assign any knob, and save the mapping with the preset to keep it.
​
## Notes

Tracktion F Em is a product of Tracktion Corporation. Windows, VST3, and VST are trademarks of their respective owners. Refer to the bundled license file for third-party component terms.

<!-- m:f199a8f503 -->

