# VYBASS

**Maximum Bass. No Limits.**

An Android bass booster and equalizer built with React Native, TypeScript and Kotlin.

## Features

- Bass intensity with adjustable frequency
- Sub-bass and mid-bass controls
- 10-band equalizer
- Built-in and custom presets
- Output profiles with automatic switching
- Background engine with a Stop button
- Always-on safety limiter

## Requirements

Android 9 or newer.

## Install

Download `vybass.apk` from the Releases page, open it on your phone and allow installation if Android asks.

## Build from source

You need Node.js LTS, JDK 17 and the Android SDK command-line tools.

```bash
npm install
npx expo run:android
```

## How it works

The React Native interface sends your settings to a Kotlin module, which applies a 32-band `DynamicsProcessing` effect to the phone's audio output.

## Limitations

- System-wide processing is not guaranteed on every phone or app.
- Bluetooth headphones and speakers can't always be told apart.
- There is no live visualizer or custom C++ DSP yet.

## Safety

Loud audio can damage hearing and speakers, even with a limiter. Start at a low volume.

## Credits

Made by Vynix. Gifted to Moka Destino.
