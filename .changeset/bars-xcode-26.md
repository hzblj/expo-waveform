---
"@hzblj/expo-waveform": patch
---

The iOS module builds with Xcode 26.5, EAS's default iOS image: a bar's height in `Bars.heights` no longer shares its name with `Bars.level`, which Xcode 26.5 read as calling the number being declared.
