# Multiband Frequency Shifter with Keytracking

<p align="center">
  <img src="assets/device-ui.png" alt="Frequency Shifter + Key Tracking v2 device interface" width="100%">
</p>

A **Max for Live** audio effect that combines a **multiband frequency shifter** with **MIDI key tracking**: incoming MIDI notes scale the shift amount, so the effect follows the pitch being played.

Inspired by *Anomaly*, an effect plugin by iFeature in collaboration with Virtual Riot [[1]](#references). This device also migrates a preset originally prototyped in FL Studio's Patcher, rebuilding the same workflow and logic as an integrated Max for Live device.

## Table of Contents

- [Features](#features)
- [Overview](#overview)
- [Interface and Operation](#interface-and-operation)
- [Architecture and Signal Flow](#architecture-and-signal-flow)
- [Technical Challenges and Solutions](#technical-challenges-and-solutions)
- [Known Limitations and Future Work](#known-limitations-and-future-work)
- [References](#references)

## Features

- **Real-time frequency shifting** of up to ±20 kHz, built on `freqshift~`
- **Multiband mode**: click and drag on the spectroscope to choose which frequency band gets processed
- **MIDI key tracking**: the shift scales with the played note, with adjustable amount and tonal center
- **Key Attack**: glide (portamento) between shift values as notes change, up to 2 s
- **Feedback** from 0% to 99% for metallic textures
- **True stereo**: separate processing chains for left and right channels
- **Live spectroscope** showing the dry input against the processed output

## Overview

The device shifts the frequencies of incoming audio in real time, while incoming **monophonic MIDI notes** scale the amount of shift. A fixed offset in hertz sounds very different on a low note than on a high one. Scaling the shift according to the incoming MIDI note maintains a consistent relationship between the offset and the note's fundamental frequency.

> [!NOTE]
> Unlike conventional pitch shifting, this operation does **not** preserve the harmonic ratios of the processed signal.

The original prototype was built in FL Studio's Patcher:

<p align="center">
  <img src="assets/fl-studio-patcher.jpg" alt="Original FL Studio Patcher prototype" width="70%">
</p>

## Interface and Operation

To use key tracking, the device **must receive MIDI input from the DAW**.

The interface is built around a central spectroscope overlaid with a translucent teal region that marks the active frequency band. When the **Multiband** toggle is off, the effect processes the entire signal.

<p align="center">
  <img src="assets/spectroscope.png" alt="Spectroscope with the active band highlighted in teal" width="80%">
</p>

| Action | Result |
| --- | --- |
| Click and drag across the spectrum | Defines the range processed in multiband mode |
| Hold `Ctrl` while dragging | Moves the entire selection without changing its bandwidth |
| Hold `Shift` while dragging | Adjusts one boundary independently |

The exact band boundaries are displayed in Hz to the right of the spectroscope. In the display, the **light blue** spectrum is the dry input signal and the **green** spectrum is the processed output.

### Parameters and visual information

<p align="center">
  <img src="assets/parameters.jpg" alt="Annotated parameter panel, numbered 1 to 9" width="70%">
</p>

| # | Parameter | Description |
| :-: | --- | --- |
| 1 | **Multiband** | Toggles the multiband processing mode on or off. |
| 2 | **L Band / H Band** | Read-only boxes that display the lower (L) and upper (H) boundaries of the selection band. |
| 3 | **Shift** | Offsets the incoming frequencies up or down by a fixed amount in Hz, within ±20 kHz. |
| 4 | **Key Tracking** | Sets how strongly incoming MIDI notes modulate the Shift value. At the default of `1.00`, the shift is scaled naturally (playing an octave above the tonal center doubles the shift value). `0` disables modulation, while `2.00` makes the scaling twice as steep (the shift is multiplied by four per octave). Intermediate values follow the same logic. |
| 5 | **Freq Monitor (Hz)** | Read-only box that shows the final, modulated shift value being applied in real time. |
| 6 | **Feedback** | Sets the percentage of the processed signal that is fed back into the frequency shifter, from 0% to 99%. |
| 7 | **Tonal Center** | Sets the root note for key tracking (`C4` by default). When this note is played, the base Shift value is applied unchanged. |
| 8 | **Key Attack** | Adds a glide (portamento) between shift values as notes change, up to a maximum of 2 seconds. |
| 9 | **Gain** | Controls the final output amplitude of the device. |

## Architecture and Signal Flow

### Overview

The signal flow is relatively straightforward. The device is built from three modules:

- **Multiband Division** and **Frequency Shifter** process audio.
- **MIDI Modulation** processes only control data and drives the shifter's Shift value.

Audio enters from the host through `plugin~`, passes through the first two modules, and returns to Ableton Live through `plugout~`.

```mermaid
flowchart LR
    IN["plugin~<br/>audio from Live"] --> MB["Multiband Division<br/>Filter L / Filter R"]
    MB --> FS["Frequency Shifter<br/>L / R"]
    FS --> OUT["plugout~<br/>audio to Live"]
    MIDI["MIDI Modulation<br/>notein, expr, line~"] -. shift value .-> FS
```

The core idea is to shift the frequencies of the incoming audio by an amount that scales with the note being played, so the shift keeps a constant ratio to the pitch as the music moves across the keyboard. Without key tracking, the same result would require manually automating the shift value for every note. Here the scaling happens automatically, in real time.

<p align="center">
  <img src="assets/architecture-overview.png" alt="Full Max patch showing the three modules" width="100%">
</p>

### Multiband Division

The first stage splits the signal into three bands: low, mid, and high. When multiband mode is active, **only the midband is routed for processing**.

Audio from the DAW enters through `plugin~` and is routed into a subpatch named `Filter`, with one instance per channel (see [Stereo Field](#stereo-field)). Inside it:

- a `gate~` object toggles the multiband state
- two `cross~` objects split the audio at the two crossover points, yielding the three bands
- a `selector~` object is part of the solution to the [phase problem](#phase-cancelation)

<p align="center">
  <img src="assets/multiband-filter-subpatch.png" alt="Filter subpatch containing gate~, two cross~ objects and selector~" width="60%">
</p>

The crossover points are the band edges drawn on the spectroscope. The `rslider` outputs normalized values that do not map linearly to the frequencies `cross~` expects, so an `expr` object converts them to a logarithmic frequency scale spanning roughly 2 Hz to 22 kHz:

```
expr 2.175 * pow(10137.93, $f1)
```

This keeps the audible crossover points faithful to the band shown on screen. Default values, triggered by a `loadbang` outside the subpatch, set the band edges (about 300 Hz and 5 kHz) when the device loads. The `pack` and `line~` objects smooth out changes to the band edges and are part of the solution described in [Zipper Noise](#zipper-noise).

<p align="center">
  <img src="assets/band-edge-subpatch.png" alt="Band-edge subpatch with expr, pack and line~" width="80%">
</p>

### Frequency Shifter

When the shift value is non-zero, the midband (or the whole signal, if multiband mode is off) is routed to the `Frequency Shifter` subpatch. This is the heart of the device. It is built around `freqshift~`, a time-domain frequency shifter, also known as a single-sideband ring modulator [[2]](#references), which adds a constant offset in hertz to every frequency component of the signal. A feedback chain returns the processed audio to the shifter, creating, if intended, metallic textures.

Feeding a signal back into its own chain requires a delay, because MSP cannot calculate a loop whose output depends on itself within the same signal vector. The loop therefore passes through `tapin~` and `tapout~`, whose minimum delay is one signal vector [[3]](#references). The 1 ms set in the patch is raised to that minimum if necessary, and a 64-sample vector is about 1.5 ms at 44.1 kHz.

The delayed signal is multiplied by a float between 0 and 0.99 to set the feedback level. Keeping it below 1 stops the loop from building up indefinitely (high feedback settings may still produce substantial signal accumulation or clipping). A `/ 100` object converts the interface range (0-99) into the 0.0-0.99 range that the multiplier expects.

<p align="center">
  <img src="assets/frequency-shifter-subpatch.png" alt="Frequency Shifter subpatch with freqshift~, tapin~, tapout~ and feedback multiplier" width="50%">
</p>

### Modulation

The modulation module is what makes the device musically useful. It scales the shift value of `freqshift~` using the equal-tempered interval relationship as its reference, where $n$ is the interval in semitones:

$$f_n = f_0 \cdot 2^{n/12}$$

Audio does not pass through this module. Instead, MIDI note data (monophonic) enters through a `notein` object and passes through a chain of subtraction objects that apply the Tonal Center set in the interface, offsetting the incoming note number so that intervals are measured from the chosen root note. The result feeds an `expr` object that scales the base shift in the same way, with the key tracking value acting as a multiplier on the exponent:

$$S = S_0 \cdot 2^{k \cdot n / 12}$$

where:

- $S$ is the modulated shift value (shown in **Freq Monitor**)
- $S_0$ is the base shift value
- $n$ is the interval in semitones between the incoming note and the tonal center
- $k$ is the key tracking value

In the patch, the expression is written as:

```
expr $f1 * pow(2., (($f2 - 60.) / 12.) * $f3)
```

| Variable | Meaning |
| --- | --- |
| `$f1` | Base shift value |
| `$f2` | Incoming note number (so `$f2 - 60` is the interval in semitones) |
| `$f3` | Key tracking value |

The calculated target value then passes through a `pack 0. 150.` and `line~` chain, which interpolates between the current and new shift values. This sets the speed (**Key Attack**) at which `freqshift~` glides to the new value. The `t b f` trigger objects are explained in [Formula update](#formula-update). The keyboard object in the image is only a visual aid used while building this module.

<p align="center">
  <img src="assets/modulation-module.png" alt="Modulation module with notein, expr, pack and line~" width="80%">
</p>

## Technical Challenges and Solutions

Problems that appeared and were resolved during development.

### Phase Cancelation

**Issue:** A noticeable phaser-like or filtering artifact occurred when multiband mode was active and the Shift knob was set to 0 Hz. The `cross~` object splits the signal with gradual, third-order (18 dB/octave) filter slopes rather than a brick-wall cut [[4]](#references), so neighboring bands overlap around each crossover frequency. Split and summed untouched, the bands recombine in a generally transparent way. However, `freqshift~` alters the phase of the signal passing through it even at 0 Hz, which is consistent with it being a time-domain single-sideband modulator. When the phase-altered midband was combined with the untouched low and high bands, phase cancellation occurred around the crossover points.

**Solution:** A dynamic bypass using a `selector~` object. When the shift value is exactly 0 Hz, `selector~` reroutes the audio around `freqshift~` entirely and sends the dry signal directly to the output, so the bands keep their original phase relationship.

### Stereo Field

**Issue:** In the initial prototype, a stereo signal entering the patch left it as mono.

**Solution:** The entire filtering and frequency-shifting architecture is duplicated, one chain per channel (the `Filter L`, `Filter R`, `Frequency shifter L` and `Frequency shifter R` subpatches in the [architecture overview](#architecture-and-signal-flow)). This resolved the mono summing and the amplitude clipping that came with it.

### Zipper Noise

**Issue:** Moving the band edges in multiband mode while audio was passing through caused harsh digital clicks ("zipper noise") and occasionally triggered aggressive low-frequency resonant spikes.

**Solution:** The same approach used for the Key Attack parameter. Control data from the interface is routed through a `pack` and `line~` chain (a 100 ms ramp in the band-edge subpatch), which turns abrupt parameter jumps into smooth signal-rate ramps. This lets `cross~` move between cutoff frequencies without clicks or spikes.

### Formula update

**Issue:** Changing the Key Tracking or MIDI note values (the 2nd and 3rd variables of the `expr` object) did not update the output immediately. In Max, only the leftmost (hot) inlet of an arithmetic object triggers a calculation. Values arriving at the other (cold) inlets are stored and used only the next time the hot inlet receives input.

**Solution:** A `t b f` (Trigger Bang Float) object for each of these two inputs. Trigger objects fire from right to left: each one first sends the float to the cold inlet to update the variable silently, and then sends a bang to the hot inlet, which forces `expr` to recalculate and output the updated result immediately.

## Known Limitations and Future Work

This patch was a first deep dive into the Max/MSP ecosystem. These are the areas to refine next.

### Aliasing

The primary limitation of the device. A frequency shifter adds a constant offset to every component of the signal, so upward shifts can push content past the Nyquist frequency, where it folds back into the audible range. The native `freqshift~` object offers no oversampling option, and attempts to simulate oversampling have not yet satisfactorily reduced aliasing. Resolving this is a priority for the next version.

### Spectroscope quality

The native spectroscope's rendering lacks the precision expected of modern commercial plugins. Its frequency axis is logarithmic but starts at about 2 Hz, so roughly a quarter of the display is spent on inaudible content below 20 Hz. That leaves less detail for the mid and high frequencies that carry most of a sound. A custom spectroscope in Max/Jitter is planned, to provide higher resolution and more accurate visual feedback.

## References

1. Rekkerd. "iFeature releases Anomaly selective band frequency shifter plugin." <https://rekkerd.org/ifeature-releases-anomaly-selective-band-frequency-shifter-plugin/>
2. Cycling '74. "freqshift~ — Time-domain frequency shifter." Max documentation. <https://docs.cycling74.com/max8/refpages/freqshift~>
3. Cycling '74. "tapout~ — Output from a delay line." Max documentation. <https://docs.cycling74.com/legacy/max8/refpages/tapout~>
4. Cycling '74. "cross~ — Third-Order Crossover filter." Max documentation. <https://docs.cycling74.com/legacy/max5/refpages/msp-ref/cross~.html>
