# Analysis views

The same capture, read four ways. Two of these are here to show an analysis being wrong in a way that looks right, which is the failure mode a spectrum is most prone to.

## Time view

![Time view](img/06-view-time.png)

The default.

*Captured on `windows-desk`, 2026-08-30 02:29:21.* Health alarm counters all zero, checked immediately before the grab.

## Spectrum, Hann window, on a tone that does not fit

![Spectrum, Hann window, on a tone that does not fit](img/07-view-spectrum-hann.png)

1025 Hz in a 20 ms window is 20.5 cycles - it does not fit a whole number of times. Hann tapers the ends, so the tone stays a line. Compare the next image, which is the same capture read with a different window.

*Captured on `windows-desk`, 2026-08-30 02:29:32.* Health alarm counters all zero, checked immediately before the grab.

## The same tone, rectangular window: smeared

![The same tone, rectangular window: smeared](img/08-view-spectrum-rect.png)

**Deliberately the wrong window, on a tone chosen to expose it.** Rectangular is exact only when the analysis window holds a whole number of cycles; at 20.5 cycles the ends do not match and the discontinuity spreads energy across the whole span. The window control says so in its tooltip. At 1000 Hz - 20 cycles exactly - this picture and the Hann one are indistinguishable, which is the trap: a spectrum without its window named is not a measurement, and a lucky frequency hides the difference.

*Captured on `windows-desk`, 2026-08-30 02:29:34.* Health alarm counters all zero, checked immediately before the grab.

## XY view: A0 against A1

![XY view: A0 against A1](img/09-view-xy.png)

**A step, and the fact that it is a step rather than a rectangle is the measurement.** A0 carries the internal generator's sine, A1 the square it puts on the other DAC. Plotting one against the other, A1 switches exactly as A0 crosses mid-rail and the trace retraces its own path - any phase lag between the two converters would open this into a hysteresis loop whose width is that lag. It does not open, which is what one PDC stream driven by one trigger is supposed to produce. In loop mode the host feeds DAC0 alone, A1 is undriven, and this view is an honest flat line - which is why the shot is taken here.

*Captured on `windows-desk`, 2026-08-30 02:29:39.* Health alarm counters all zero, checked immediately before the grab.
