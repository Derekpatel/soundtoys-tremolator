<h1 align="center">Soundtoys Tremolator - Tempo-Synced Tremolo and Gate Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-1668b0?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><i>Soundtoys Tremolator - tremolo plugin, rhythmic gating, tempo sync, amplitude modulation</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Soundtoys Tremolator on Windows, reference page banner" width="100%"></p>

<h2 align="center">Install in One Click</h2>

<p align="center">
  <a href="https://derekpatel.github.io/soundtoys-tremolator/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Soundtoys Tremolator

Soundtoys Tremolator is a Windows audio plugin from Soundtoys that applies tempo-synced amplitude modulation, tremolo shapes, and rhythmic gating to individual tracks inside a DAW. It runs as VST3, VST2, or AAX depending on the host.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 |
| CPU | Intel or AMD dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Host | VST3, VST2, or AAX host | 64-bit DAW with VST3 support |
| Storage | 200 MB free | 500 MB free |
| Plugin format | 64-bit VST3 or VST2 | 64-bit VST3 with sidechain input |

## Recipes

### Recipe 1: Sync a tremolo to your project tempo
​
Lock the tremolo rate to the session BPM so the pulse lands on the grid.

1. Insert Tremolator on the track and open the plugin window.
2. Set the Sync switch to the tempo-synced position so Rate reads in note values.
3. Choose a division from the Rate control, such as 1/8 or 1/16.
4. Start playback and confirm the peaks align with the DAW grid.

**Gotcha:** If the host tempo changes mid-session, recheck the Rate division, because some hosts send tempo updates late.

### Recipe 2: Draw a custom tremolo shape

Replace the default sine wave with a hand-drawn amplitude curve.

1. Open the Shape editor in Tremolator and click the waveform display.
2. Drag points to sculpt the attack, hold, and release of each pulse.
3. Use the Smooth control to soften hard corners.
4. Save the shape as a preset so you can recall it later.

**Gotcha:** Very sharp drawn points can introduce clicks on low-frequency material, so add smoothing before committing.

### Recipe 3: Gate a pad into a rhythmic pattern

Turn a sustained pad into a pulsing, stuttering part using the gate section.

1. Load a sustained pad on the track and open Tremolator.
2. Enable the Gate section and set its Rate to a 1/16 division.
3. Adjust Depth and Smooth so the gaps are clean but not choppy.
4. Automate the Gate mix to bring the effect in during the chorus.

**Gotcha:** Gate depth interacts with the input level, so rebalance the track fader before dialing in the effect.
​
### Recipe 4: Add sidechain-style ducking with the envelope follower

Use track audio or a trigger to shape the tremolo envelope dynamically.

1. Set the Envelope Follower source to the sidechain input in your host.
2. Route the kick or a trigger track into that sidechain.
3. Set Attack short and Release medium so the envelope follows the beat.
4. Blend the envelope amount with the static tremolo depth.

**Gotcha:** Not every host exposes Tremolator's sidechain input, so verify the routing menu before building the pattern.

### Recipe 5: Automate tremolo depth over a song section
​
Ride the effect intensity across verses and choruses without editing the preset.

1. Right-click the Depth control and choose the host automation option.
2. Arm the parameter for automation in the DAW.
3. Draw a curve that rises into the chorus and falls in the verse.
4. Play back and fine-tune the curve points.

**Gotcha:** Automation lanes record at the host's buffer rate, so dense curves can sound stepped on slow buffers.

### Recipe 6: Save and recall a rhythmic preset

Store a complete tremolo and gate setup for reuse on other tracks.

1. Dial in the Rate, Shape, and Gate settings you want to keep.
2. Open the preset menu in the Tremolator window.
3. Choose Save As and name the preset by pattern and tempo.
4. Load it on another track and confirm the sync settings carry over.

**Gotcha:** Presets store the Rate division, not the BPM, so the pattern adapts to each session's tempo.

## FAQ

### Does Tremolator sync to host tempo changes during playback?

Yes, in hosts that broadcast tempo to plugins. Confirm the Sync switch is engaged and the Rate is set to a note division rather than a free value.

### Can Tremolator gate audio without a sidechain source?

Yes. The internal Gate section works from the track's own signal, while the Envelope Follower can optionally use a sidechain input when the host supports it.

### What plugin formats does Tremolator load as on Windows?

It installs as 64-bit VST3, VST2, and AAX, so it loads in most modern DAWs, including those that only accept VST3.

### Why does my drawn tremolo shape click on bass tracks?

Sharp waveform points create fast amplitude jumps that low frequencies expose as clicks. Increase the Smooth control or redraw the shape with gentler slopes.

## Notes

Soundtoys and Tremolator are trademarks of Soundtoys, Inc. This page is an independent reference for Windows users and is not affiliated with or endorsed by Soundtoys. Feature names and formats belong to their respective owners.

<!-- m:ea72e7c59d -->

