# Gallery

Screenshots of the front end driving a real Arduino Due, captured by
[`tools/gallery.py`](https://github.com/jerryrt/due_oscilloscope/blob/main/tools/gallery.py)
against a live board. The script is committed, so the gallery can be
**re-taken when the interface changes** rather than curated by hand and
left to go stale.

Organised along the signal path, because that is what the instrument is:

| | |
|---|---|
| **[Generator (AWG)](Gallery-Generator)** | Build a waveform on the host, play it out of DAC0 |
| **[Scope](Gallery-Scope)** | Read it back on A0: rates, timebases, triggering |
| **[Analysis views](Gallery-Analysis)** | Time, spectrum, XY |
| **[Integrity and measurement](Gallery-Integrity)** | Decide whether to believe any of it |

## Why some of these pictures look wrong

Four of them are at or past a limit **on purpose**, and each says why on
its own page:

- **A generator request that is refused**, not clipped — 3.0 Vpp against
  a DAC that spans 2.193 V. The panel names the limit in red and leaves
  the previous trace alone. A silently clipped sine would have looked
  like a signal.
- **A square at the front end's own ceiling** — the frequency box stops
  at 20 kHz, so the interesting ceilings in
  [`docs/awg.md`](https://github.com/jerryrt/due_oscilloscope/blob/main/docs/awg.md)
  are not reachable from this panel at all. That is a gap in the front
  end rather than in the board, and it is better shown than described.
- **A spectrum with the wrong window** — rectangular, on a tone that does
  not fit a whole number of cycles into the analysis window, smearing
  across the whole plot.
- **Health counters that are not zero** — discontinuities and device
  overruns, in red, during an ordinary run.

That last one deserves saying plainly. **Overruns are counted and
flagged, never silently spliced**; that is invariant 5, and it is the
reason the panel exists. A trace with no way to tell whether it is
continuous is a trace that will eventually be believed when it should
not be. Most instruments simply do not show you this. Here it is on
screen, in red, while the picture still looks fine — which is exactly
the situation the counter was built for.

## An honest note about this gallery

The first capture run was **wrong**, and the fix is recorded in the
script. Changing the Shape control does not re-upload the waveform — the
panel only sends when Play is toggled — so the first run produced four
"shapes" that were all the same sine, under four confident captions. A
figure that says something the data does not is the one failure this
project treats as serious, and it took reading the images rather than
trusting the script to catch it.

`tools/gallery.py` now re-applies the waveform after any change, and
prints a warning when a control clamps a value it was given.
