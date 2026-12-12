# SpeakerBassEngine

A pure Java audio processing library designed for subwoofer-style low-end shaping, clean signal limiting, and amplifier stage modeling for portable speakers.

## Main Classes
- `SpeakerBassEngine`: Main public entry point for audio buffer processing and presets.
- `FullAmplifierEngine`: Models input gain/noise gate, low-frequency branch, tone shaping, and output ceiling limiting.
- `SubwooferFilter`: Low-pass and sub-sonic crossover filtering with controlled low-end shaping.

## Usage Example (Java)
```java
SpeakerBassEngine engine = SpeakerBassEngine.createDefault();
engine.enablePortableSpeakerMode();
engine.processFloatPcm(pcmBuffer, pcmBuffer.length);
