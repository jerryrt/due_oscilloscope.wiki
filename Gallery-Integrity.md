# Integrity and measurement

The panels that exist to tell you whether to believe the trace, shown healthy and then shown doing their job on a board that has been stalled on purpose.

## Health: every counter that can contradict the trace

![Health: every counter that can contradict the trace](img/13-health.png)

Built first, not last. Sequence gaps, discontinuities, device overruns, frames dropped to this client, and the read/feed/fan-out gap maxima. Every one exists because something once looked right on screen while the data was wrong - a clean `seq_gaps=0 crc_bad=0 under=0` has coexisted with a badly degraded signal more than once here. Invariant 5: overruns are counted and flagged, never silently spliced. This is the panel healthy - every alarm at zero, and every other picture in this gallery was verified against these four counters before it was saved. Compare it with the stalled board further down, which is the same panel doing its job.

*Captured on `windows-desk`, 2026-08-30 02:30:04.* Health alarm counters all zero, checked immediately before the grab.

## Measure, with its reference stated

![Measure, with its reference stated](img/14-measure.png)

Vpp, mean, RMS, frequency, period and duty. The panel prints 'ADVREF 3270 mV, measured' because every volt on screen came from an ADC code and the reference was measured rather than assumed - 3300 was an assumption until a scope settled it.

*Captured on `windows-desk`, 2026-08-30 02:30:05.* Health alarm counters all zero, checked immediately before the grab.

## The same panel, with the board deliberately stalled

![The same panel, with the board deliberately stalled](img/15-health-stalled.png)

**This is what the counters are for, and it is the reason to believe the other pictures.** The board's main loop was stalled for 900 ms on purpose with `=900S`, the command the timer-driven heartbeat was validated against, sent over the daemon's console op. The ADC went on converting into a ring nobody was draining.

Read it against the healthy panel above. **Device overruns** and **discontinuities** have both gone red: the frames either side of the gap are not continuous with each other, and the panel says so instead of splicing them - invariant 5, photographed. **Read gap max** is close to the 900 ms that was asked for, because the reader genuinely was blocked for as long as the board was stopped; that figure is only readable as a measurement because of issue #40, which until it was fixed had this counter measuring across deliberate stops and publishing idle time as a stall. And **sequence gaps** and **dropped to us** stay at zero, which matters as much: the loss was the device's, and the panel does not smear it across the host's counters.

*Captured on `windows-desk`, 2026-08-30 02:30:09.* **Health alarms standing: breaks 3, overruns 179** - on purpose; see above.

## Measure, on a pin that is no longer carrying a signal

![Measure, on a pin that is no longer carrying a signal](img/16-measure-stalled.png)

The same stall, one panel to the left, and this is the one picture in the gallery that shows the front end getting something wrong.

A stalled loop feeds the DAC nothing, and playback abandons itself after 500 ms without a byte rather than holding a buffer for ever - so by 900 ms the DAC has stopped being driven and holds its last code. What is left on A0 is that level plus the bench's own noise, which `CLAUDE.md` records as about 15 mV with the DAC not driven at all. Mean and RMS agree with each other exactly, which is what a DC level looks like measured honestly, and Vpp is tens of millivolts.

**The timing fields should refuse, and they do not always.** The guard is a minimum swing of 10 codes, about 8 mV at this reference - set below the noise it exists to reject. Below it the panel says *signal too flat to time*; above it, it reports a frequency to five figures, a period, and a duty cycle, all computed from noise. The duty is the tell: measured against the window's own midpoint, a real periodic signal cannot come out at one per cent. Filed as issue #43, and left visible here rather than captured around, because an instrument that can manufacture a confident number is worth showing doing it.

*Captured on `windows-desk`, 2026-08-30 02:30:10.* **Health alarms standing: breaks 3, overruns 179** - on purpose; see above.
