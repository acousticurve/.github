# AcoustiCurve

AcoustiCurve finds the fan speeds that make your PC hum, and creates quieter fan curves for
[FanControl](https://github.com/Rem0o/FanControl.Releases).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/acousticurve/acousticurve/main/docs/pictures/results-page-dark.webp">
  <img src="https://raw.githubusercontent.com/acousticurve/acousticurve/main/docs/pictures/results-page-light.webp" alt="The Results page of AcoustiCurve. Each fan has a bar chart of its loudness from 20 to 100%, and the speeds at which the rear exhaust fan hums are striped.">
</picture>

- **Sound test:** it runs each fan from slow to fast, listens with your webcam, headset or any other microphone, and shows
  which speeds hum and how loud each fan is.
- **Cooling test:** it puts the PC under load and measures which parts each fan cools.
- **New curves:** it calculates the quietest speeds that keep each part below the limit you set, skips the speeds that
  hum, and saves the curves as a separate FanControl config. Your own config is never changed.

Which speeds hum depends on the fan, the case and how the fan is mounted, so it has to be measured on your PC.

**[Download](https://github.com/acousticurve/acousticurve/releases/latest)** ·
**[Docs](https://acousticurve.github.io/acousticurve/)** ·
**[Get started](https://acousticurve.github.io/acousticurve/getting-started.html)** ·
**[Report a problem](https://github.com/acousticurve/acousticurve/issues/new/choose)**

It is a free, portable app for Windows 10 and 11: unzip it and start it. This is an early version that has only been
tested on one real PC, so please read [Try an early
version](https://acousticurve.github.io/acousticurve/testing-0.0.1.html) first.
