# Integrity and measurement

The two panels that decide whether the trace can be believed at all.

*Every image below was captured on 2026-08-30 00:51:27, bench `windows-desk`, Track B, by [`tools/gallery.py`](https://github.com/jerryrt/due_oscilloscope/blob/main/tools/gallery.py). The gallery is re-runnable rather than hand-curated, so it can be re-taken when the interface changes instead of quietly going stale.*

## Health: every counter that can contradict the trace

[![Health: every counter that can contradict the trace](img/13-health.png)](img/13-health.png)

Built first, not last. Sequence gaps, discontinuities, device overruns, frames dropped to this client, and the read/feed/fan-out gap maxima. Every one exists because something once looked right on screen while the data was wrong - a clean `seq_gaps=0 crc_bad=0 under=0` has coexisted with a badly degraded signal more than once here. Invariant 5: overruns are counted and flagged, never silently spliced.

## Measure, with its reference stated

[![Measure, with its reference stated](img/14-measure.png)](img/14-measure.png)

Vpp, mean, RMS, frequency, period and duty. The panel prints 'ADVREF 3270 mV, measured' because every volt on screen came from an ADC code and the reference was measured rather than assumed - 3300 was an assumption until a scope settled it.
