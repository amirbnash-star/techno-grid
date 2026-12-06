# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [0.2.0] - 2026-12-06

### Added
- Vibe box for the randomizer: describe a style ("daft punk style 60s synth with tiesto drops") and Randomize builds a beat to match. Each press gives a new take.
- In the Claude artifact, Claude reads the description and writes the pattern and sound settings, with a one-line reason. Stop cancels a take in progress.
- Offline style reader used on GitHub Pages, or when Claude is unavailable: recognises French filter house, trance drops, tech house energy, hard techno, minimal, acid, broken beats, vintage synth tone, faster/slower and an explicit BPM.

### Fixed
- Hidden buttons no longer show up, because the button styles were overriding the `hidden` attribute.

## [0.1.0] - 2026-12-06

### Added
- 16-step grid for six synthesized drum voices (kick, snare, clap, rim, closed and open hat) and an 8-note bass roll in C minor.
- Web Audio engine with a lookahead scheduler, swing, drive, delay and reverb.
- Live Strudel code view, Copy code, and an "Open in Strudel" link that loads the beat at strudel.cc.
- Four presets, Randomize, Clear, Undo (Ctrl+Z), track mutes, and Space to play or stop.
- Save beats to a library (Claude account in the artifact, browser storage on GitHub Pages).
- Export MP3 (4, 8 or 16 bars, rendered offline) and save or open project files (.json).
