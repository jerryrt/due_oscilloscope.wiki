# The generator

Everything here is DAC0 to A0 over a jumper, which is the only signal path this front end offers. `docs/frontend.md`'s safety section is why: nothing on this board is 5 V tolerant and there is no protection of any kind, so the panel has no external output and no control that reads as *connect your signal here*.

## The closed loop: HOST -> DAC0 -> A0 -> HOST

![The closed loop: HOST -> DAC0 -> A0 -> HOST](img/01-loop-sine.png)

A sine asked for in the Generator panel and captured back on A0 in the same window. Nothing else here is a simulation: the host builds the samples, the DAC plays them, the ADC reads the pin, and the trace is what came back over USB.

*Captured on `windows-desk`, 2026-08-30 09:00:28.* Status bar read `sine 1,000.0 Hz, 1.500 Vpp at 1.675 V (codes 648-3449)`. Health alarm counters all zero, checked immediately before the grab.

## Generator: sine

![Generator: sine](img/02-shape-sine.png)

A sine at 1 kHz, 1.5 Vpp, captured through the loop. The shape is built on the host and streamed to the DAC, so an arbitrary waveform is the same path.

*Captured on `windows-desk`, 2026-08-30 09:00:29.* Status bar read `sine 1,000.0 Hz, 1.500 Vpp at 1.675 V (codes 648-3449)`. Health alarm counters all zero, checked immediately before the grab.

## Generator: square

![Generator: square](img/02-shape-square.png)

A square at 1 kHz, 1.5 Vpp, captured through the loop. The shape is built on the host and streamed to the DAC, so an arbitrary waveform is the same path.

*Captured on `windows-desk`, 2026-08-30 09:00:34.* Status bar read `square 1,000.0 Hz, 1.500 Vpp at 1.675 V (codes 648-3449)`. Health alarm counters all zero, checked immediately before the grab.

## Generator: triangle

![Generator: triangle](img/02-shape-triangle.png)

A triangle at 1 kHz, 1.5 Vpp, captured through the loop. The shape is built on the host and streamed to the DAC, so an arbitrary waveform is the same path.

*Captured on `windows-desk`, 2026-08-30 09:00:46.* Status bar read `triangle 1,000.0 Hz, 1.500 Vpp at 1.675 V (codes 648-3449)`. Health alarm counters all zero, checked immediately before the grab.

## Generator: ramp

![Generator: ramp](img/02-shape-ramp.png)

A ramp at 1 kHz, 1.5 Vpp, captured through the loop. The shape is built on the host and streamed to the DAC, so an arbitrary waveform is the same path.

*Captured on `windows-desk`, 2026-08-30 09:00:57.* Status bar read `ramp 1,000.0 Hz, 1.500 Vpp at 1.675 V (codes 648-3449)`. Health alarm counters all zero, checked immediately before the grab.

## Asking for more swing than the DAC has: refused, with the number

![Asking for more swing than the DAC has: refused, with the number](img/03-clip-rail.png)

**Deliberately impossible, and the front end says so rather than clipping.** The Due's DAC is not rail-to-rail - it spans 578-2771 mV, measured on this bench and printed in the panel - so 3.0 Vpp cannot be produced. The generator refuses in red, naming the limit it would have broken: *3.000 V peak-to-peak is more than the DAC's 2.193 V span*, and the previous trace stays on screen untouched. A silently clipped sine would have looked like a signal.

*Captured on `windows-desk`, 2026-08-30 09:01:00.* Health alarm counters all zero, checked immediately before the grab.

## Square at 1 kHz: a square

![Square at 1 kHz: a square](img/04-square-clean.png)

Well inside the DAC's step rate, so the edges are edges. Compare with the next image.

*Captured on `windows-desk`, 2026-08-30 09:01:04.* Status bar read `square 1,000.0 Hz, 1.500 Vpp at 1.675 V (codes 648-3449)`. Health alarm counters all zero, checked immediately before the grab.

## Square at 20 kHz, which is as fast as this panel will ask

![Square at 20 kHz, which is as fast as this panel will ask](img/05-square-fast.png)

**The front end clamps before the hardware does.** The frequency box stops at 20 kHz, so the interesting ceilings are not reachable from here at all: docs/awg.md records four of them and they disagree - full amplitude survives to ~400-450 kHz while a *recognisable* square only reaches ~100-200 kHz, and at 407 kHz Vpp is still 100% with no flat top left. 'Amplitude fell to 68%' and 'the square became a triangle' are the same number and different findings. Reaching them needs the console, which is a gap in this panel rather than in the board. Note the timebase: 1 ms rather than the 20 ms used everywhere else, because at 20 ms this is 400 cycles and draws as a solid block.

*Captured on `windows-desk`, 2026-08-30 09:01:15.* Health alarm counters all zero, checked immediately before the grab.
