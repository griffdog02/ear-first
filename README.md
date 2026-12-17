# Ear First

A music editor for people with good taste and no music training. You bring the ear, the app brings the music knowledge: start from a loop that already sounds good, reshape it by listening and comparing, and stay in key and on the grid by default.

Everything lives in one self-contained HTML file (`index.html`). Sounds are synthesized with the Web Audio API, so there are no samples or installs.

## Run it

Download `index.html` and open it in **Chrome**. Click Play to start the sound.

- MIDI controllers (built around the Akai MPK Mini) and mic recording need Chrome. Safari doesn't support Web MIDI.
- Loops you save are kept in that browser (IndexedDB). Use "loop code" to copy a loop between browsers or devices.
- MP3 export loads one encoder (lamejs) from jsDelivr, so it needs an internet connection.

## What it does

- **Start from a vibe:** late-night R&B, psychedelic trap, funk/pop-soul, melodic bounce. Get a full loop, or build it up one part at a time.
- **Pick by ear:** several options per part (drums, bass, chords, melody), plus "More like this" for in-key variations.
- **Plain-language controls:** darker/brighter, laid back/bouncy, with the real term beside them.
- **Swap sounds and drum kits** per part, and add tracks (counter-melody, pad layer, percussion).
- **Edit notes** with guardrails: drum step grid, bass and chord pickers, a scale-only melody grid.
- **Song structure:** intro, verse, hook, outro, with lifts (risers, impacts, drop-outs) and per-section variations.
- **Flip a sample:** load an MP3/WAV/M4A or record from the mic, then pitch, stretch, reverse, chop to pads, and send it into the song.
- **Play live:** an on-screen MPK Mini with 42 instruments and 7 kits, playable by MIDI, mouse or computer keyboard. Record takes into the song.
- **Undo everything.** Save and load loops, export the song as MP3.

## Status

Early and in active development. Built with Claude.

No license has been chosen yet, so all rights are reserved for now: you can view and fork the code on GitHub, but not reuse it elsewhere.
