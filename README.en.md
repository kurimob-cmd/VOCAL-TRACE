# VOCAL-TRACE // LOCAL PITCH & RANGE LAB

A vocal tuner that visualizes your pitch, vibrato, and vocal range in real time.
Single HTML file, zero server, 100% local processing. No audio ever leaves your device.

## Features

- **Real-time pitch monitor**: scrolling piano-roll (5–8s window, C2–C6 semitone grid) with a neon pitch trace
- **Cent meter**: note name (A4) plus Japanese karaoke notation (mid2A / hiC), −50 to +50 cents, glows green within ±10 cents
- **Vibrato detection**: detects 4–7Hz periodic pitch wobble, reports rate (Hz) and depth (cents), highlights the segment
- **Long-tone stability score** (0–100%)
- **Range checker**: records only notes held 0.3s+ (with octave-jump suppression) to measure your effective low/high notes and octave span
- **SNS result card**: locally generates a PNG card with your range, voice-type guide, and similar song-range band (save + clipboard copy)
- **Guide-tone keyboard**: Web Audio synth reference tones with octave shift
- **Demo mode**: watch a virtual vibrato voice without a microphone
- Mic sensitivity (noise gate) slider: defaults to −34dB so only a nearby voice is picked up (smoothed level + 90ms sustain check rejects momentary distant sounds and room noise, with hysteresis). Slide left for a quiet voice; the setting is saved
- Japanese/English toggle

## Tech

- `getUserMedia` with echo cancellation / noise suppression / auto gain all disabled for raw waveform
- Pitch detection: autocorrelation + parabolic interpolation (first-strong-peak selection to avoid octave errors from harmonics)
- RMS noise gate, canvas rendering (HiDPI), no external libraries

## Usage

Open `index.html` in a browser, press "Start mic", and sing. Free, no sign-up.

- Range card shown first (sample before measuring, your own card after), with image sharing
- Today's low/high notes saved per date in localStorage, with past records and all-time range (demo voice is not recorded)
