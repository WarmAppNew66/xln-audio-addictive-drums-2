<h1 align="center">Xln Audio Addictive Drums 2 - Virtual Drum Production Suite for Windows 10/11</h1>

<p align="center"><i>Addictive Drums 2 is a drum production plugin and standalone host that plays sampled acoustic kits, maps MIDI grooves to kit pieces, and mixes close, overhead, and room microphones. This page documents requirements, configuration paths, plugin behavior, shortcuts, and command-line flags for Windows producers, mixers, and studio admins.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2ea44f?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-0a65c2?style=flat" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Xln Audio Addictive Drums 2 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://warmappnew66.github.io/xln-audio-addictive-drums-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Addictive Drums 2 runs both as a VST3/AU plugin inside a host DAW and as a standalone application that loads kits, edits kit pieces, and sequences MIDI grooves without a host. The same sound engine and kit library are shared across both modes.

### What It Does

Loads multi-sampled acoustic drum kits, each split into close mic, overhead, and room channels with independent level, pan, EQ, and compression. The beat page maps bundled and user MIDI grooves to the active kit so you can audition patterns against the loaded map before exporting.

### Who It Is For

Producers doing rock, pop, hip-hop, and soundtrack work who need finished-sounding drums without tracking a live kit. Also used by composers building groove beds, drummers building practice maps, and engineers editing kit balance per song.

### What Ships in the Build

The installer registers the VST3 plugin, the standalone host, a shared content library under `%PROGRAMDATA%`, and a helper utility used for content installation and plugin rescans. The kit library and preset data are separate from the binary and can be relocated.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (build 1909) 64-bit | Windows 11 23H2 or later |
| CPU | Dual-core 2.0 GHz SSE2 | Quad-core 3.0 GHz+ with AVX2 |
| RAM | 4 GB | 8 GB or more |
| Display | 1280x800, OpenGL 2.0 | 1920x1080, GPU-accelerated |
| Storage | 1 GB free (binary) plus 10 GB for kits | SSD with 40 GB free for full library |
| Host / plugin format | VST3 host or standalone | VST3 with side-chain support for routing |

## Key Features

* **Multi-mic kit mixer** , balances close, overhead, and room channels per kit piece with independent sends.
* **Beat page sequencer** , drags bundled MIDI grooves onto a timeline and re-maps them to the active kit.
* **Kit piece editor** , tunes, damps, and pitch-shifts each drum and cymbal within the loaded map.
* **Per-piece effects** , inserts EQ, transient shaping, and compression on individual hits before the bus.
* **Built-in bus processing** , applies tape, saturation, and master compression to the drum bus without external plugins.
* **Preset browser** , recalls full kit, mix, and groove states from user and factory preset folders.
* **Standalone output routing** , streams kits to independent audio interfaces for latency-managed monitoring.
* **Plugin state recall** , embeds the current kit and mix in the VST3 chunk for per-project recall.

## Configuration

### Configuration files and folders

| Path | Purpose |
|---|---|
| `%PROGRAMDATA%\XLN Audio\Addictive Drums 2\` | Shared kit library, sample cache, and factory data |
| `%APPDATA%\XLN Audio\Addictive Drums 2\` | User presets, groove edits, and kit maps |
| `%LOCALAPPDATA%\XLN Audio\Addictive Drums 2\` | Runtime logs, thumbnail cache, and temp render buffers |
| `%LOCALAPPDATA%\XLN Audio\Addictive Drums 2\Logs\` | Per-session log files for host and standalone |
| `%APPDATA%\XLN Audio\Online Installer\` | Auth tokens and product entitlement cache |
| `%PROGRAMFILES%\XLN Audio\Addictive Drums 2\` | Plugin binaries, VST3 bundle, and standalone host |

### Key settings

| Setting | Default | Notes |
|---|---|---|
| Audio device | System default WASAPI | Set to ASIO inside the standalone for lowest latency |
| Buffer size | 512 samples | Able to drop to 128 on most interfaces; below this risks dropouts |
| MIDI input | All devices | Restrict to one controller to avoid double-triggering notes |
| Multi-core rendering | Enabled | Disable if host exhibits thread contention |
| Sample cache location | `%PROGRAMDATA%` | Moved to a fast disk when library grows past 20 GB |
| Log level | Info | Set to Debug only while reproducing a host crash |
| Update channel | Stable | Beta exposes pre-release kits and UI changes |

## Engine Comparison

Addictive Drums 2 is often used alongside a host's own drum sampler and a sampled vs. modeled engine. The table below frames the practical differences for kit workflows on Windows 10/11.

| Engine | Library type | Typical load time | RAM at kit load | Real-time CPU on 16 samples | Best for |
|---|---|---|---|---|---|
| Addictive Drums 2 | Fully sampled, multi-mic | 2 to 5 s per kit | 350 to 900 MB | 4 to 9% of one core | Finished mixes with room character |
| Host sampler with third-party library | Sampled, user-built | Varies by library | 500 MB to 2 GB | 5 to 15% | Custom articulation mapping |
| Synthesized drum engine | Modeled | Under 1 s | 50 to 150 MB | 1 to 3% | Electronic and processed styles |
| Sampled 1-shot sampler | Single hit per pad | Under 1 s | 100 to 300 MB | 2 to 5% | Lo-fi and hip-hop loops |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Play / stop in standalone host | Space |
| Toggle record arm on selected track | R |
| Open kit page | F1 |
| Open beat page | F2 |
| Open mixer page | F3 |
| Open effects page | F4 |
| Undo last kit piece edit | Ctrl+Z |
| Redo last kit piece edit | Ctrl+Y |
| Save current preset | Ctrl+S |
| Save preset under new name | Ctrl+Shift+S |
| Cycle preset forward | Page Down |
| Cycle preset backward | Page Up |
| Toggle metronome | M |

## Command-Line Options

The standalone host and the content helper accept the flags below. Plugin instances launched inside a DAW inherit host audio settings.

| Flag | Argument | Purpose |
|---|---|---|
| `--standalone` | none | Launch the standalone host instead of loading the plugin |
| `--device` | device name | Select the ASIO or WASAPI device by exact name |
| `--buffer` | samples | Set the audio buffer size (128, 256, 512, 1024) |
| `--kit` | kit ID | Load a specific factory kit at startup |
| `--preset` | path | Load a user preset from an absolute file path |
| `--rescan` | none | Force a plugin rescan and rebuild the VST3 cache |
| `--content-path` | directory | Relocate the kit library for this session only |
| `--log-level` | `info`, `debug`, `warn` | Set runtime log verbosity for troubleshooting |

```bash
"C:\Program Files\XLN Audio\Addictive Drums 2\Addictive Drums 2.exe" --standalone --device "Focusrite USB ASIO" --buffer 256 --log-level debug
```

| Exit Code | Meaning |
|---|---|
| 0 | Clean shutdown, no errors logged |
| 1 | Audio device could not be opened |
| 2 | Kit library missing or content path invalid |
| 3 | Preset failed to parse or schema mismatch |
| 4 | Plugin rescan aborted by a locked VST3 folder |

## Troubleshooting

### Plugin does not appear in the DAW

The host scans VST3 folders at launch and will skip the Addictive Drums 2 bundle if the `.vst3` file is locked or the folder is excluded.

1. Close the DAW completely.
2. Confirm `%PROGRAMFILES%\Common Files\VST3\XLN Audio\Addictive Drums 2.vst3` exists.
3. Launch the standalone host and run the plugin rescan from the settings page.
4. Reopen the DAW and trigger a fresh VST3 scan from the host's plugin manager.
5. If the entry still does not appear, check the host's VST3 folder list and add the Common Files path.

### Kit loads but plays no sound

Silent playback usually means the standalone output device was switched by another application or the MIDI channel does not match the kit map.

1. Open the standalone audio settings and confirm the device is the interface you monitor on.
2. Play a bundled groove from the beat page to confirm kits are loading, not just the UI.
3. Verify the MIDI input channel matches the kit map (default channel 10).
4. Check the master bus is not muted and the room/overhead sends are above zero.
5. Switch to a factory kit preset to rule out a saved mix with all faders down.

### Crackles and dropouts under load

Host and standalone both suffer when buffer size, sample rate, and thread affinity conflict with the DAW session.

1. Increase the buffer to 512 or 1024 in the standalone audio settings.
2. Disable multi-core rendering if the DAW is already spanning many cores.
3. Move the sample cache off any spinning disk to an SSD.
4. Close background applications that claim exclusive audio, such as media players and conferencing tools.
5. If dropouts persist, run with `--log-level debug` and check the log for resampler or disk read warnings.

### Presets fail to load on a project transfer

Projects moved between machines often reference user presets in `%APPDATA%`, which does not travel with the session.

1. Open the source machine and copy the contents of `%APPDATA%\XLN Audio\Addictive Drums 2\Presets\`.
2. Paste the folder into the same path on the destination machine.
3. Confirm the kit library paths in the project point to `%PROGRAMDATA%\XLN Audio\Addictive Drums 2\`.
4. Reload the project and resolve any missing-kit prompts by re-pointing to the factory library.
5. Re-save the project so preset paths are rewritten for the destination.

## FAQ

### Does Addictive Drums 2 load as a VST3 inside Reaper, Cubase, and Studio One?

Yes. The VST3 bundle is registered under the Common Files VST3 folder and is picked up by any host that scans that path. The standalone host is independent and can run while the DAW is closed.

### Can I lock a kit map so a MIDI controller always triggers the same piece?

Yes. On the kit page, right-click a piece and pin it to the current MIDI note. Changes to the map are saved with the preset, so per-project setting is preserved.

### How do I keep a kit library on a secondary drive?

Use the `--content-path` flag on the standalone or move the folder and update the path in the settings. The VST3 plugin inherits the path stored in `%PROGRAMDATA%\XLN Audio\Addictive Drums 2\`.

## Notes

Addictive Drums, XLN Audio, and the Addictive Drums logo are trademarks of XLN Audio AB. Windows 10 and Windows 11 are trademarks of Microsoft Corporation. Version-specific behavior and requirements may differ; consult the vendor release notes for the exact build.