# Twin Slide Expander

**Twisted Cable — Twin Slide**

Version 2.1.8 | 03-12-2026

<svg class="module-panel" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Twin Slide Expander panel" viewBox="1934 0 468 1488" width="120" height="380"><image href="img/Twin_Slide.png" width="3224" height="1488"></image></svg>

The 8HP expander provides CV/Gate I/O for external sequencer integration.

## Inputs (Override Internal Sequencer)

| Input | Track | Function |
|-------|-------|----------|
| CV In | A/B | Pitch CV (1V/oct) |
| Gate In | A/B | Gate signal |
| Slide In | A/B | Slide trigger |
| Fine In | A/B | Adds modulation to the corresponding FINE knob |
| TRANS | Both voices | Transposes both internal synth voices at 1V/oct |

Connected CV and Gate inputs replace the internal pitch and gate signals for that track. Slide In supplies the track slide signal. Fine In adds to the FINE knob; the combined fine-tune setting is clamped to its range.

TRANS adds the same pitch offset to both internal synth voices, whether pitch comes from the internal sequencer or external CV. It does not transpose the expander CV outputs.

## Outputs (From Internal Sequencer)

| Output | Track | Function |
|--------|-------|----------|
| CV Out | A/B | Pitch CV from sequencer |
| Gate Out | A/B | Gate from sequencer |
| Slide Out | A/B | Slide signal from sequencer |
| ACC A / ACC B | A/B | 10V when the current step is accented, otherwise 0V |

## Connection Indicator

The "LINK" indicator fades from white to amber when connected to the main module.

## Placement

The expander must be placed immediately to the **right** of the main Twin Slide module.

---

See the [Twin Slide manual](TwinSlide_manual.md) for the sequencer, shared synthesis controls and patching techniques.

Licensed under GPL-3.0-or-later. See [licence](../LICENSE.md) and [attribution](../ATTRIBUTION.md).
