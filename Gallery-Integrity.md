# Integrity and measurement

The panels that exist to tell you whether to believe the trace, shown healthy and then shown doing their job on a board that has been stalled on purpose.

## Health: every counter that can contradict the trace

![Health: every counter that can contradict the trace](img/13-health.png)

Built first, not last. Sequence gaps, discontinuities, device overruns, frames dropped to this client, and the read/feed/fan-out gap maxima. Every one exists because something once looked right on screen while the data was wrong - a clean `seq_gaps=0 crc_bad=0 under=0` has coexisted with a badly degraded signal more than once here. Invariant 5: overruns are counted and flagged, never silently spliced. This is the panel healthy - every alarm at zero, and every other picture in this gallery was verified against these four counters before it was saved. Compare it with the stalled board further down, which is the same panel doing its job.

*Captured on `windows-desk`, 2026-08-30 09:02:15.* Health alarm counters all zero, checked immediately before the grab.

## Measure, with its reference stated

![Measure, with its reference stated](img/14-measure.png)

Vpp, mean, RMS, frequency, period and duty. The panel prints 'ADVREF 3270 mV, measured' because every volt on screen came from an ADC code and the reference was measured rather than assumed - 3300 was an assumption until a scope settled it.

*Captured on `windows-desk`, 2026-08-30 09:02:17.* Health alarm counters all zero, checked immediately before the grab.

## The same panel, with the board deliberately stalled

![The same panel, with the board deliberately stalled](img/15-health-stalled.png)

**This is what the counters are for, and it is the reason to believe the other pictures.** The board's main loop was stalled for 900 ms on purpose with `=900S`, the command the timer-driven heartbeat was validated against, sent over the daemon's console op. The ADC went on converting into a ring nobody was draining.

Read it against the healthy panel above. **Device overruns** and **discontinuities** have both gone red: the frames either side of the gap are not continuous with each other, and the panel says so instead of splicing them - invariant 5, photographed. **Read gap max** is close to the 900 ms that was asked for, because the reader genuinely was blocked for as long as the board was stopped; that figure is only readable as a measurement because of issue #40, which until it was fixed had this counter measuring across deliberate stops and publishing idle time as a stall. And **sequence gaps** and **dropped to us** stay at zero, which matters as much: the loss was the device's, and the panel does not smear it across the host's counters.

*Captured on `windows-desk`, 2026-08-30 09:02:20.* **Health alarms standing: breaks 3, overruns 179** - on purpose; see above.

## Measure, on a pin that is no longer carrying a signal

![Measure, on a pin that is no longer carrying a signal](img/16-measure-stalled.png)

The same stall, one panel to the left. A stalled loop feeds the DAC nothing, and playback abandons itself after 500 ms without a byte rather than holding a buffer for ever - so by 900 ms the DAC has stopped being driven and holds its last code. What is left on A0 is that level plus the bench's own noise. Mean and RMS agree with each other exactly, which is what a DC level looks like measured honestly.

**The timing fields refuse, and there are now two ways for them to do it - the panel names which.** *signal too flat to time* is a last-resort floor on peak-to-peak; *no periodic component* is the guard that actually rejects noise. Which one you see here depends on how much noise this particular run drew, and that is not a fixed quantity: measured on this bench, the same configuration eight times gave a quiet window of about 12 codes in six runs and about 46 in two.

**That drift is why the second guard exists.** The floor used to be the only one, at ten codes - about 8 mV here, against roughly 15 mV of noise sitting on an undriven DAC pin. It did not reject noise, it rejected *quiet* noise, and the same stalled board would refuse at 6 mV and report **9,523.8 Hz at 1.2 % duty** at 24 mV, to five figures, off nothing at all. No amplitude constant could fix that when the amplitude it must clear moves by four times between runs. The replacement is a **ratio** - how peaked the spectrum is, largest bin over median - which carries no amplitude and so cannot sit below a floor that drifts. Issue #43.

*Captured on `windows-desk`, 2026-08-30 09:02:22.* **Health alarms standing: breaks 3, overruns 179** - on purpose; see above.
