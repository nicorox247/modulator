# FM Synthesizer Demo

An interactive FM (Frequency Modulation) synthesizer built as a single HTML file — no installation required.

## What is this?

This is an educational audio demo that lets you play and hear FM synthesis in real time. FM synthesis is the technique behind classic digital sounds from the 80s and 90s (think DX7 synthesizers). You can play notes on a virtual piano, tweak knobs to sculpt the sound, and see the waveform update live.

## How to open it

1. Download `fm-demo.html` (click the file above, then the download button)
2. Open it in **Google Chrome** or **Microsoft Edge** — these browsers have the best Web Audio support
3. That's it — no internet connection needed after downloading

> Firefox and Safari will work for basic playback, but some features (audio output routing, recording) require Chrome or Edge.

## How to use it

### Playing notes

- **Click any piano key** at the bottom to play a note
- **Use your keyboard** to play multiple notes at once:

| Key | Note |
|-----|------|
| A   | C    |
| W   | C#   |
| S   | D    |
| E   | D#   |
| D   | E    |
| F   | F    |
| T   | F#   |
| G   | G    |
| Y   | G#   |
| H   | A    |
| U   | A#   |
| J   | B    |
| K   | C (octave up) |

### Adjusting the sound

There are four knobs you can drag up/down, or click the number beneath each knob to type a value directly:

| Knob | What it does |
|------|-------------|
| **RATIO / HZ** | Frequency of the modulator relative to the carrier (or in Hz). Higher values = more complex, metallic tones |
| **DEPTH** | How strongly the modulator affects the carrier. Higher = more dramatic effect |
| **VOLUME** | Output volume |
| **OCTAVE** | Shifts the piano keyboard up or down by octaves |

### HZ / RATIO toggle

The two buttons above the modulator knob switch between:
- **RATIO** — modulator frequency is a multiple of the note you play (keeps the same timbre across all keys)
- **HZ** — modulator is fixed at an absolute frequency (timbre changes as you play different notes)

### Waveform display

The panel on the right shows the live waveform of the sound. The shape changes as you adjust the knobs — a simple sine wave becomes more complex with higher depth or modulator ratios.

### Recording your playing

1. Click **RECORD** (bottom left) to start capturing audio
2. Play some notes
3. Click **STOP** to finish — a `.wav` file will download automatically
4. Open the `.wav` file in any audio editor (Audacity, GarageBand, etc.)

## Tips

- Start with **RATIO 1.0** and slowly increase **DEPTH** to hear FM synthesis kick in
- Try **RATIO 2.0** for bell-like tones, **RATIO 7.0** for metallic/gong sounds
- Low ratios (0.5–1.5) with moderate depth give warmer, organ-like tones
- Play chords with the keyboard keys for a fuller sound

## Requirements

- A modern web browser (Chrome or Edge recommended)
- Speakers or headphones
- No internet connection needed
