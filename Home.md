# due_oscilloscope

A 12-bit oscilloscope and signal generator on an Arduino Due
(SAM3X8E, Cortex-M3). **The board acquires and generates; the host does
all the DSP and drawing.** There is no on-target FFT, because a
Cortex-M3 has no FPU and pretending otherwise would cost the sample
path.

The instrument closes a loop you can see in one picture — a waveform
built on the host, played out of DAC0, read back on A0, and drawn in the
same window:

[![The closed loop](img/01-loop-sine.png)](img/01-loop-sine.png)

*Asked for 1.500 Vpp at 1 kHz. Measured 1.5001 V at 1,000.0 Hz.*

## Start here

| | |
|---|---|
| **[Gallery](Gallery)** | Screenshots from a live board — including the ones where it refuses, clamps, or smears |
| **[Generator (AWG)](Gallery-Generator)** | Shapes, and the two limits worth meeting deliberately |
| **[Scope](Gallery-Scope)** | Rates, timebases, trigger modes |
| **[Analysis views](Gallery-Analysis)** | Time, spectrum, XY — and one window used wrongly on purpose |
| **[Integrity](Gallery-Integrity)** | The panels that say whether the trace can be believed |

## The short version of the capabilities

- **~907 ksps aggregate**, 12-bit — and that is *one* ADC behind a 16:1
  multiplexer, so channel count **divides** the aggregate rather than
  multiplying it. Twelve channels is ~75 ksps each, not 12 Msps.
- **~1.81 MB/s** of sample data, regardless of channel count. More
  channels cost per-channel rate, not USB bandwidth.
- **Not simultaneous sampling.** Consecutive conversions are ~0.95 µs
  apart; the skew is real and is corrected on the host.
- **The DAC is not rail-to-rail** — 578–2771 mV on this board, measured.
  Writing zero does not give ground.
- **Nothing is 5 V tolerant.** No clamps, no series resistors, no
  protection of any kind. Do not connect unknown signals.

## Where the real documentation is

This wiki is a front door, not a reference. Everything authoritative
lives in the repository, versioned with the code it describes:

- [`docs/scope.md`](https://github.com/jerryrt/due_oscilloscope/blob/main/docs/scope.md) — what the project is for
- [`docs/architecture.md`](https://github.com/jerryrt/due_oscilloscope/blob/main/docs/architecture.md) — how the pieces fit
- [`docs/awg.md`](https://github.com/jerryrt/due_oscilloscope/blob/main/docs/awg.md) — the generator, and its four different ceilings
- [`docs/status.md`](https://github.com/jerryrt/due_oscilloscope/blob/main/docs/status.md) — measured figures, each with its bench
- [`docs/daemon-api.md`](https://github.com/jerryrt/due_oscilloscope/blob/main/docs/daemon-api.md) — the wire protocol
- [`CLAUDE.md`](https://github.com/jerryrt/due_oscilloscope/blob/main/CLAUDE.md) — the invariants, and the facts that are easy to get wrong

**Deliberately not duplicated here.** A wiki page restating a reference
drifts from it, and this project has been bitten by exactly that:
`FW_VERSION_STR` once read `0.1.0` while `FW_VERSION_MAJOR/MINOR/PATCH`
read `0.2.0` — identically on both firmware tracks, so one board
answered "which firmware are you" two different ways.

## A note on every number here

A figure carries **its bench and its date**, or it is not quotable.
There is more than one bench, they differ in wiring, and a figure
without its provenance is not comparable with anything. The screenshots
were taken on `windows-desk`, Track B, and say so.
