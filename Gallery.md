# Gallery

25 screenshots of the front end driving a real Arduino Due,
captured by [`tools/gallery.py`](https://github.com/jerryrt/due_oscilloscope/blob/main/tools/gallery.py)
against a live board and written up by
[`tools/wikigen.py`](https://github.com/jerryrt/due_oscilloscope/blob/main/tools/wikigen.py) from the
index that capture produced.

**There is no fake-device option, deliberately.** The test suite has
board-free tests, because framing, ownership and backpressure are not
properties of the Due. But a gallery is a claim about an *instrument*,
and a picture of a synthetic device making a synthetic sine would be the
most misleading thing this repository could publish. No board, no
gallery.

| | |
|---|---|
| **[The generator](Gallery-Generator)** | 8 images |
| **[Analysis views](Gallery-Analysis)** | 4 images |
| **[The scope](Gallery-Scope)** | 9 images |
| **[Integrity and measurement](Gallery-Integrity)** | 4 images |

## Every caption here is checked against its own picture

This gallery is regenerated rather than maintained, and that is a
reaction to how badly the first one went. It was written by hand
alongside the screenshots, and every interesting caption was wrong in a
different way: four waveform shapes that were all the same sine, a
"clipped" waveform the front end had actually *refused*, a "smeared"
spectrum taken at a frequency that cannot smear, an XY view described as
drawing the loop while the second channel sat undriven, and three
capture-rate presets that all produced one identical rate.

None of those were careless sentences. Each was a reasonable prediction
of what the instrument would do, written next to a picture of it doing
something else, and none survived being looked at.

So the capture script now verifies before it saves:

- **the status bar names the waveform the device is playing**, not the
  one the panel is displaying - which is what the four-identical-sines
  bug was;
- **the measurement window is measurable**, so a shot is never taken
  across a discontinuity by accident;
- **every Health alarm counter is zero**, rechecked immediately before
  the grab, with the run restarted and retried if not.

A shot that cannot satisfy those fails the build instead of being
published. Three images below are exempt, because they are *supposed* to
be alarming, and each says so in its own caption.

## The pictures that look wrong on purpose

3 of these show the instrument at or past a limit, and they
are the reason to trust the rest:

- **A generator request that is refused, not clipped.** 3.0 Vpp against
  a DAC that spans 2.193 V. The panel names the limit in red and leaves
  the previous trace alone. A silently clipped sine would have looked
  like a signal.
- **A square at the front end's own ceiling.** The frequency box stops
  at 20 kHz, so the interesting ceilings in
  [`docs/awg.md`](https://github.com/jerryrt/due_oscilloscope/blob/main/docs/awg.md) are not reachable
  from this panel at all. That is a gap in the front end rather than in
  the board, and it is better shown than described.
- **A spectrum with the wrong window**, on a tone that does not fit a
  whole number of cycles into the analysis window.
- **A capture rate whose counters will not come clean**, because above
  200 kHz the stream loses exactly three frames at start - every time,
  and then runs clean for as long as anyone has watched.
- **A board stalled on purpose**, with the counters going red - and,
  next to it, the one picture here of the front end getting something
  *wrong*. With the DAC no longer driven, the measurement panel will
  sometimes report a frequency, a period and a duty cycle computed
  entirely from the bench's own noise, because the guard meant to stop
  it is set below the noise it has to reject. That is issue #43, and it
  is published rather than captured around.

That last one deserves saying plainly. **Overruns are counted and
flagged, never silently spliced**; that is invariant 5, and it is the
reason the Health panel exists. A trace with no way to tell whether it
is continuous is a trace that will eventually be believed when it should
not be. Most instruments simply do not show you this.
