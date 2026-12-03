# MonoSlide

**Twisted Cable — Twin Slide**

Version 2.1.8 | 03-12-2026

<svg class="module-panel" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="MonoSlide panel" viewBox="2461 0 763 1488" width="195" height="380"><image href="img/Twin_Slide.png" width="3224" height="1488"></image></svg>

MonoSlide is a standalone 13HP 303 synth voice designed for external sequencing.

## Overview

MonoSlide provides the complete Twin Slide synthesis engine in a compact format, accepting external CV/Gate/Slide signals. It includes all synthesis parameters with full CV control.

## Panel Layout

**Top Section (Large Knobs):**
- **VCF** - Filter cutoff frequency
- **ENV** - Envelope modulation depth
- **DEC** - Envelope decay time

**Display Area:**
- Waveform switch (Saw/Square)
- Waveform symbol indicator
- Parameter display (shows last touched knob)
- Connection status indicators

**Middle Section (Small Knobs):**
- **DRV** - Filter drive/saturation
- **ACC** - Accent intensity
- **RES** - Filter resonance
- **FINE** - Fine tune (±700 cents)
- **LEVEL** - Output level

## Inputs

**Parameter CV Inputs:**

| Input | Function |
|-------|----------|
| VCF | Cutoff CV modulation |
| ENV | Envelope mod CV |
| DEC | Decay CV modulation |
| DRV | Drive CV modulation |
| ACC | Accent CV modulation |
| FINE | Fine tune CV (±1V = ±700 cents) |
| LEVEL | Level CV modulation |

**Main Inputs:**

| Input | Function |
|-------|----------|
| CV | Pitch CV (1V/oct) |
| GATE | Gate signal (triggers envelope) |
| SLIDE | Slide trigger (enables portamento) |

## Output

| Output | Function |
|--------|----------|
| OUT | Audio output |

## Expert Mode

Access via context menu → **Expert Mode**

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| VCF Range | -1 to 0 | 0 | Filter frequency range shift |
| Decay Speed | -1 to +1 | 0 | Decay multiplier (6x to 2x) |
| Sustain | 0-100% | 0% | Envelope sustain level |
| Release | 0-100% | 0% | Release time (21-500 ms) |
| Blend | 0-100% | 0% | Saw/square crossfade |
| Slide Time | 0-100 ms | 37.5 ms | Portamento duration |

## Visual Feedback

**Parameter Display:**<br />
Shows the name and value of the last touched knob.

**Waveform Symbol:**<br />
Animated indicator showing current oscillator waveform with smooth crossfade.

**Connection Indicators:**<br />
Shows "√ CV" and "√ GATE" when respective inputs are connected (hidden when Slide is connected to reduce visual clutter).

---

See the [Twin Slide manual](TwinSlide_manual.md) for the sequencer, shared synthesis controls and patching techniques.

Licensed under GPL-3.0-or-later. See [licence](../LICENSE.md) and [attribution](../ATTRIBUTION.md).
