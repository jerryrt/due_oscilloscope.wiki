# Analysis views

One capture, read three ways - and one of them read wrongly on purpose.

*Every image below was captured on 2026-08-30 00:51:27, bench `windows-desk`, Track B, by [`tools/gallery.py`](https://github.com/jerryrt/due_oscilloscope/blob/main/tools/gallery.py). The gallery is re-runnable rather than hand-curated, so it can be re-taken when the interface changes instead of quietly going stale.*

## Time view

[![Time view](img/06-view-time.png)](img/06-view-time.png)

The default.

## Spectrum, Hann window

[![Spectrum, Hann window](img/07-view-spectrum-hann.png)](img/07-view-spectrum-hann.png)

The same tone as a spectrum. Hann is the safe default.

## Spectrum, rectangular window: the tone smeared

[![Spectrum, rectangular window: the tone smeared](img/08-view-spectrum-rect.png)](img/08-view-spectrum-rect.png)

**Deliberately the wrong window.** Rectangular is exact only when the analysis window holds a whole number of cycles and smears the tone everywhere else. The window control has that in its tooltip; this is what it looks like when ignored, and why a spectrum without its window named is not a measurement.

## XY view

[![XY view](img/09-view-xy.png)](img/09-view-xy.png)

A0 against A1. With DAC1 carrying the bench sync, this draws the loop rather than plotting it against time.
