# Generator (AWG)

The host builds every sample, streams it over USB, and the DAC plays it. An arbitrary waveform and a sine are therefore the same code path - there is no special case for the shapes below.

The last two pictures on this page are deliberately at or past a limit. They are here because an instrument you can only see succeeding is one whose limits you will meet by accident.

*Every image below was captured on 2026-08-30 00:51:27, bench `windows-desk`, Track B, by [`tools/gallery.py`](https://github.com/jerryrt/due_oscilloscope/blob/main/tools/gallery.py). The gallery is re-runnable rather than hand-curated, so it can be re-taken when the interface changes instead of quietly going stale.*

## The closed loop: HOST -> DAC0 -> A0 -> HOST

[![The closed loop: HOST -> DAC0 -> A0 -> HOST](img/01-loop-sine.png)](img/01-loop-sine.png)

A sine asked for in the Generator panel and captured back on A0 in the same window. Nothing else here is a simulation: the host builds the samples, the DAC plays them, the ADC reads the pin, and the trace is what came back over USB.

## Generator: ramp

[![Generator: ramp](img/02-shape-ramp.png)](img/02-shape-ramp.png)

A ramp at 1 kHz, 1.5 Vpp, captured through the loop. The shape is built on the host and streamed to the DAC, so an arbitrary waveform is the same path.

## Generator: sine

[![Generator: sine](img/02-shape-sine.png)](img/02-shape-sine.png)

A sine at 1 kHz, 1.5 Vpp, captured through the loop. The shape is built on the host and streamed to the DAC, so an arbitrary waveform is the same path.

## Generator: square

[![Generator: square](img/02-shape-square.png)](img/02-shape-square.png)

A square at 1 kHz, 1.5 Vpp, captured through the loop. The shape is built on the host and streamed to the DAC, so an arbitrary waveform is the same path.

## Generator: triangle

[![Generator: triangle](img/02-shape-triangle.png)](img/02-shape-triangle.png)

A triangle at 1 kHz, 1.5 Vpp, captured through the loop. The shape is built on the host and streamed to the DAC, so an arbitrary waveform is the same path.

## Asking for more swing than the DAC has: refused, with the number

[![Asking for more swing than the DAC has: refused, with the number](img/03-clip-rail.png)](img/03-clip-rail.png)

**Deliberately impossible, and the front end says so rather than clipping.** The Due's DAC is not rail-to-rail - it spans 578-2771 mV, measured on this bench and printed in the panel - so 3.0 Vpp cannot be produced. The generator refuses in red, naming the limit it would have broken: *3.000 V peak-to-peak is more than the DAC's 2.193 V span*, and the previous trace stays on screen untouched. A silently clipped sine would have looked like a signal.

## Square at 1 kHz: a square

[![Square at 1 kHz: a square](img/04-square-clean.png)](img/04-square-clean.png)

Well inside the DAC's step rate, so the edges are edges. Compare with the next image.

## Square at 20 kHz, which is as fast as this panel will ask

[![Square at 20 kHz, which is as fast as this panel will ask](img/05-square-fast.png)](img/05-square-fast.png)

**The front end clamps before the hardware does.** The frequency box stops at 20 kHz, so the interesting ceilings are not reachable from here at all: docs/awg.md records four of them and they disagree - full amplitude survives to ~400-450 kHz while a *recognisable* square only reaches ~100-200 kHz, and at 407 kHz Vpp is still 100% with no flat top left. 'Amplitude fell to 68%' and 'the square became a triangle' are the same number and different findings. Reaching them needs the console, which is a gap in this panel rather than in the board.
