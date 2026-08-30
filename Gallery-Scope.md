# The scope

Rate, timebase and trigger. The rate is the one worth reading carefully: every rate this hardware has is 39 MHz divided by an integer, so the number that comes back is rarely the number that was asked for, and the panel shows the one the frame headers carry.

## Capture preset: 50 kHz

![Capture preset: 50 kHz](img/10-rate-1.png)

**The rate asked for and the rate reported are different numbers, and the second one is the truth.** Every rate this hardware has is 39 MHz divided by an integer, so a round request gets the nearest divider - which is why the top of this ladder reads 453,488 Hz and not a round number. Health shows what the frame headers carry, never what the control asked for.

There is a signal here even though the generator is stopped, and it is not left over from the last run: a capture start runs the board's *internal* table generator, whose frequency is the trigger rate divided by twice its 256 points. So it tracks the preset exactly - 50,000/512 is 97.7 Hz, about two cycles in this 20 ms window, and 453,488/512 is 885.7 Hz, which is what Measure reads to the digit. The rate control is greyed out in loop mode instead, because there the generator owns both rates.

*Captured on `windows-desk`, 2026-08-30 11:25:14.* Health alarm counters all zero, checked immediately before the grab.

## Capture preset: 200 kHz

![Capture preset: 200 kHz](img/10-rate-3.png)

**The rate asked for and the rate reported are different numbers, and the second one is the truth.** Every rate this hardware has is 39 MHz divided by an integer, so a round request gets the nearest divider - which is why the top of this ladder reads 453,488 Hz and not a round number. Health shows what the frame headers carry, never what the control asked for.

There is a signal here even though the generator is stopped, and it is not left over from the last run: a capture start runs the board's *internal* table generator, whose frequency is the trigger rate divided by twice its 256 points. So it tracks the preset exactly - 50,000/512 is 97.7 Hz, about two cycles in this 20 ms window, and 453,488/512 is 885.7 Hz, which is what Measure reads to the digit. The rate control is greyed out in loop mode instead, because there the generator owns both rates.

*Captured on `windows-desk`, 2026-08-30 11:25:20.* Health alarm counters all zero, checked immediately before the grab.

## Capture preset: max in-spec

![Capture preset: max in-spec](img/10-rate-5.png)

**The rate asked for and the rate reported are different numbers, and the second one is the truth.** Every rate this hardware has is 39 MHz divided by an integer, so a round request gets the nearest divider - which is why the top of this ladder reads 453,488 Hz and not a round number. Health shows what the frame headers carry, never what the control asked for.

There is a signal here even though the generator is stopped, and it is not left over from the last run: a capture start runs the board's *internal* table generator, whose frequency is the trigger rate divided by twice its 256 points. So it tracks the preset exactly - 50,000/512 is 97.7 Hz, about two cycles in this 20 ms window, and 453,488/512 is 885.7 Hz, which is what Measure reads to the digit. The rate control is greyed out in loop mode instead, because there the generator owns both rates.

**This picture used to carry a defect, and the fact that it no longer does is the more useful half.** Above 200 kHz every capture lost exactly three frames before the first one reached the host - on three benches and three hosts, with zero growth afterwards - and this shot was published with red counters and a caption explaining them.

The cause was one line in the wrong order. `cmd_stream` printed its banner *after* starting the capture; a console print costs 13-20 ms of blocked main loop, the ring holds 8.96 ms at this rate, and everything past that runway was gone before the host saw a byte. Moving the print above the start, on both firmware tracks, takes it to zero. Issue #41.

**It was found by photographing this pane.** The number had been on screen for as long as anyone had been looking at it and read as ordinary noise; it surfaced only because the script that takes these screenshots refuses to caption one *clean* while any alarm counter is non-zero. This shot is now held to that check like every other.

*Captured on `windows-desk`, 2026-08-30 11:25:25.* Health alarm counters all zero, checked immediately before the grab.

## Timebase: 1 ms

![Timebase: 1 ms](img/11-timebase-1ms.png)

The display keeps a ring in seconds, so the timebase chooses how much of that ring to draw and asks the device for nothing. Changing it costs no restart and loses no data. At 1 ms a 1 kHz tone is exactly one period, and the timing fields say so - *fewer than two periods in window* - while Vpp, mean and RMS still report. A frequency derived from a single period is a guess with a decimal point on it.

*Captured on `windows-desk`, 2026-08-30 11:25:30.* Health alarm counters all zero, checked immediately before the grab.

## Timebase: 100 ms

![Timebase: 100 ms](img/11-timebase-100ms.png)

The display keeps a ring in seconds, so the timebase chooses how much of that ring to draw and asks the device for nothing. Changing it costs no restart and loses no data.

*Captured on `windows-desk`, 2026-08-30 11:25:31.* Health alarm counters all zero, checked immediately before the grab.

## Timebase: 2 s

![Timebase: 2 s](img/11-timebase-2s.png)

The display keeps a ring in seconds, so the timebase chooses how much of that ring to draw and asks the device for nothing. Changing it costs no restart and loses no data. At 2 s it is 2,000 periods drawn into about 1,600 pixels, so the trace is a solid block. That is an honest picture of what the ring holds rather than a rendering fault, and the counters beside it stay at zero to prove the block is data and not damage.

*Captured on `windows-desk`, 2026-08-30 11:25:33.* Health alarm counters all zero, checked immediately before the grab.

## Trigger mode: off

![Trigger mode: off](img/12-trigger-off.png)

Free-runs. The trace holds still only when the rate divides evenly into the frame - which is a missing front-end feature, not a signal defect.

*Captured on `windows-desk`, 2026-08-30 11:25:41.* Health alarm counters all zero, checked immediately before the grab.

## Trigger mode: auto

![Trigger mode: auto](img/12-trigger-auto.png)

Triggers when it can and free-runs when it cannot. The usable default.

*Captured on `windows-desk`, 2026-08-30 11:25:42.* Health alarm counters all zero, checked immediately before the grab.

## Trigger mode: normal

![Trigger mode: normal](img/12-trigger-normal.png)

Holds the last trace rather than drawing an untriggered one, so a lost trigger is visible as a frozen screen instead of a rolling mess.

*Captured on `windows-desk`, 2026-08-30 11:25:43.* Health alarm counters all zero, checked immediately before the grab.
