# Scope

Capture rates, timebases and triggering.

Every rate this hardware has is 39 MHz divided by an integer, so the rate on screen is the one the frame header reports rather than the one that was asked for. Asking for a round number gets the nearest divider, and the display trusts the header.

*Every image below was captured on 2026-08-30 00:51:27, bench `windows-desk`, Track B, by [`tools/gallery.py`](https://github.com/jerryrt/due_oscilloscope/blob/main/tools/gallery.py). The gallery is re-runnable rather than hand-curated, so it can be re-taken when the interface changes instead of quietly going stale.*

## Capture preset: 50 kHz

[![Capture preset: 50 kHz](img/10-rate-1.png)](img/10-rate-1.png)

The rate shown in Health is the one the frame header reports, not the one that was asked for. Every rate this hardware has is 39 MHz divided by an integer, so asking for a round number gets the nearest divider.

## Capture preset: 200 kHz

[![Capture preset: 200 kHz](img/10-rate-3.png)](img/10-rate-3.png)

The rate shown in Health is the one the frame header reports, not the one that was asked for. Every rate this hardware has is 39 MHz divided by an integer, so asking for a round number gets the nearest divider.

## Capture preset: max in-spec

[![Capture preset: max in-spec](img/10-rate-5.png)](img/10-rate-5.png)

The rate shown in Health is the one the frame header reports, not the one that was asked for. Every rate this hardware has is 39 MHz divided by an integer, so asking for a round number gets the nearest divider.

## Timebase: 100 ms

[![Timebase: 100 ms](img/11-timebase-100ms.png)](img/11-timebase-100ms.png)

The display keeps a ring in seconds, so the timebase chooses how much of it to draw.

## Timebase: 1 ms

[![Timebase: 1 ms](img/11-timebase-1ms.png)](img/11-timebase-1ms.png)

The display keeps a ring in seconds, so the timebase chooses how much of it to draw.

## Timebase: 2 s

[![Timebase: 2 s](img/11-timebase-2s.png)](img/11-timebase-2s.png)

The display keeps a ring in seconds, so the timebase chooses how much of it to draw.

## Trigger mode: auto

[![Trigger mode: auto](img/12-trigger-auto.png)](img/12-trigger-auto.png)

Triggers when it can and free-runs when it cannot. The usable default.

## Trigger mode: normal

[![Trigger mode: normal](img/12-trigger-normal.png)](img/12-trigger-normal.png)

Holds the last trace rather than drawing an untriggered one, so a lost trigger is visible as a frozen screen instead of a rolling mess.

## Trigger mode: off

[![Trigger mode: off](img/12-trigger-off.png)](img/12-trigger-off.png)

Free-runs. The trace holds still only when the rate divides evenly into the frame - which is a missing front-end feature, not a signal defect.
