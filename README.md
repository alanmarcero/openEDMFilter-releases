# openEDMFilter

Dual multimode filter effect plugin running at 2x oversampling. Pairs two 12 to 96 dB/oct filters with tempo-synced LFOs, sidechain-capable envelope followers, step and Euclidean modulators, four multi-bar Auto Sweep slots, and pre/post filter effects.

[Download latest release](https://github.com/alanmarcero/openEDMFilter-releases/releases/latest) | [Install with OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) | [All plugins](https://alanmarcero.com/plugins)

![openEDMFilter](docs/screenshots/preview.png)

## Features

openEDMFilter runs its filter, modulation, effects, and primary limiter chain at 2x oversampling with a host-rate true-peak guard (173 samples total latency) and supports mono and stereo main and sidechain inputs.

| Feature | Details |
| --- | --- |
| Dual multimode filters | Serial or Parallel routing with A/B Blend; 8 response modes (Low Pass, High Pass, Band Pass, Notch, All Pass, Low Shelf, High Shelf, Bell Cut); 12, 24, 48, or 96 dB/oct slopes; Filter Inertia; interactive response curve with live freezable spectrum |
| Multi-bar Auto Sweep | 4 independent slots (A to D) across 1 to 64 bars in Bar Window, Every Bar, Up & Down, or Bar + Macro modes targeting Filter A, B, Both, or Mirrored filters, with sweep-triggered bitcrush and beat-repeat glitch |
| Tempo-synced modulation | Per-filter LFO (5 shapes, 1/32 to 8 Bars with triplets), Main or Sidechain envelope follower, audio-rate cutoff FM (up to 2 kHz), 16-step and Euclidean modulators, MIDI modulation (Velocity, Aftertouch, CC), and Linked, Left/Right, or Mid/Side channel processing |
| Effects and output | Input gain, Sub Preserve (20 to 250 Hz), Pre/Post Drive with Analog Drift, Pre/Post BitCrusher with Link A, Hilbert Ring Modulator, Stereo Spread, Dry/Wet mix, Output gain, and stereo-linked true-peak Limiter |
| Presets and workflow | 96 factory presets and 32 sweep-curve presets across 7 dance styles, searchable user presets with favorites, Undo/Redo, A/B compare, right-click MIDI CC (0-127), Value menu, and Lock Param |

## Screenshots

Modulation view (routing, FM, stereo channels, step/Euclidean sequencers, and MIDI modulation):

![openEDMFilter Modulation view](assets/native-advanced.png)

## Installation

Recommended: install and keep the plugin updated with [OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest).

Manual install (Windows x64):

1. Download `openEDMFilter-Windows.zip` from the [latest release](https://github.com/alanmarcero/openEDMFilter-releases/releases/latest).
2. Extract the formats you use:
   - VST3: copy `openEDMFilter.vst3` to `C:\Program Files\Common Files\VST3`.
   - LV2: copy `openEDMFilter.lv2` to `C:\Program Files\Common Files\LV2`.
   - Standalone: run `openEDMFilter.exe` from any folder.
3. Rescan plugins in your DAW. Route a sidechain track in your host when setting either filter's envelope follower to Sidechain.

Standard plugin folders on other platforms (when using custom builds):

- macOS VST3: `~/Library/Audio/Plug-Ins/VST3` or `/Library/Audio/Plug-Ins/VST3`
- macOS AU: `~/Library/Audio/Plug-Ins/Components` or `/Library/Audio/Plug-Ins/Components`
- macOS LV2: `~/Library/Audio/Plug-Ins/LV2` or `/Library/Audio/Plug-Ins/LV2`
- Linux VST3 / LV2: `~/.vst3` and `~/.lv2`

## Platform status

All plugins in this collection are in beta and can change significantly between releases. Windows x64 is the current prebuilt release target. Prebuilt macOS and Linux binaries are not kept up to date in GitHub releases yet. Source code is available at [alanmarcero/openEDMFilter](https://github.com/alanmarcero/openEDMFilter).

## License

GNU Affero General Public License v3.0 (AGPL-3.0). JUCE remains under its own license.
