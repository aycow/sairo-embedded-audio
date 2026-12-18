# Sairo · Embedded audio platform

My first pedal used a Raspberry Pi for the display. In Sairo, a Compute Module 5 running embedded Linux shares audio processing with an STM32-based Daisy Seed on a custom carrier PCB I designed.

## Features

- **TONE3000** — Browse and download amp captures directly on the pedal. Play compatible Neural Amp Modeler (NAM) captures.
- **Cabinet simulation** — Load a speaker cabinet impulse response from a WAV file.
- **Parallel routing** — Split the signal into two paths and blend them back together.
- **Touchscreen controls** — Edit the effects chain, recall presets and bypass effects.

[![Physical touchscreen showing the effects chain on the bench](media/bench.jpg)](media/bench.mp4)

[Watch a touchscreen edit · 8 seconds, silent](media/bench.mp4)

## Hardware and interface

| Physical prototype on the bench | Rev B carrier PCB · Full render |
|:---:|:---:|
| [![Assembled board with the display and controls connected](media/sairo-bench.jpg)](media/sairo-bench.jpg) | [![Full Rev B carrier render](media/sairo-rev-b.jpg)](media/sairo-rev-b.jpg) |

[View the enclosure and tuner concept](media/renders.jpg)

## Touchscreen UI demo

[![Sairo interface on the rendered enclosure](media/sairo-ui.jpg)](media/sairo-ui.mp4)

[Watch the UI render · 48 seconds](media/sairo-ui.mp4) · [Watch Part 1 on YouTube](https://www.youtube.com/watch?v=xfAaOgkC8VU)

## Signal flow

![Daisy and CM5 exchange I²S audio and UART messages. The CM5 sends video over MIPI DSI and reads touch input over I²C.](media/signal-flow.svg)

At 96 kHz, I measured **3.2 ms digital round-trip latency** in one muted hardware test and **3.3 ms** in a second. Analog input-to-output latency remains unmeasured.

[Architecture](docs/architecture.md) · [Validation](docs/validation.md) · [Credits](CREDITS.md)
