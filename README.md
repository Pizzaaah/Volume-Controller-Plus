# Continuation of Volume Control Plus for StreamController
<img width="1000" height="360" alt="g31" src="https://raw.githubusercontent.com/Pizzaaah/Volume-Controller-Plus/refs/heads/main/assets/thumbnail.png" />

## THIS IS NOT MY CREATION. THIS IS ONLY A CONTINUATION OF oparada1988's PROJECT, WHICH HAS BEEN DISCONTINUED. 

Volume Control plugin inspired by the official Elgato Volumen Mixer plugin. Mimics the visual UI for a clean look. Allows volume adjustment via dials, mute toggle via dial push, and touchscreen drag gestures to mute/unmute the audio.

## Features
* **Dial Adjustment**: Smoothly turn dials to raise or lower PipeWire volume.
* **Mute Toggle**: Press the dial to quickly mute/unmute.
* **Four-Device Switching**: Connect up to four PipeWire targets (any combination of inputs/sources, outputs/sinks, or application streams) to one dial control. Tap the touchscreen to cycle forward or drag horizontally to cycle backward.
* **Per-Application VU Meters**: Application meters show only that application's playback level. Multiple browser streams are monitored independently and the highest peak is displayed, while a default-output meter retains the combined device level.
* **Touchscreen Controls**: Touchscreen tap and horizontal drag transition between configured targets, with smart input lockouts when switching is disabled.
* **Resilient Live Meter**: The peak recorder and event listener automatically recover after PipeWire restarts, application stream recreation, or device removal. Removed devices are shown as offline.
* **VU Meter**: Real-time peak monitor with smooth 40 FPS animations, a professional VU peak-hold floating marker, and a visual red warning when the audio peak reaches 100%.
* **Custom Presentation**: Clean layout with separate name entries, configurable fonts, custom device icons, active/inactive device status indicators in the corner, and automated text truncation to prevent layout overlaps.

## Privacy & Desktop Indicators
* **GNOME Microphone Icon Bypass**: The Live Peak Meter measures playback audio levels in real-time by starting a background `parecord` helper stream. To prevent GNOME Shell from displaying a persistent orange recording indicator (microphone icon) on your desktop panel, the stream's application ID is spoofed as `org.PulseAudio.pavucontrol`. Since this ID is on GNOME's hardcoded recording exclusion list, the Live Peak Meter can run cleanly without triggering system-wide privacy notifications.

---
Notice: Plugin was written/updated with assistance of Google Antigravity and Cline.
