# MIDI to Black MIDI Converter

A minimal, browser-based MIDI-to-Black-MIDI converter. Open `index.html` in a modern browser or deploy the repository with GitHub Pages.

## Features

- Load `.mid` and `.midi` files using the file picker or drag and drop.
- Set intensity with the 1–100 slider or enter a value from 1 to 10,000.
- Generate pitch, timing, duration, and velocity variations from the original notes.
- Download the converted result as a new MIDI file.
- All processing happens locally in the browser; the MIDI file is not uploaded.

## Usage

1. Open `index.html` in a modern browser with an internet connection (the MIDI parser is loaded from jsDelivr).
2. Select or drop a MIDI file.
3. Choose an intensity and click **Convert to Black MIDI**.
4. Save the downloaded `*-black.mid` file.

The converter enforces a one-million-note output limit to avoid exhausting browser memory on very large conversions.

## License

See repository history or add a license before redistributing.
