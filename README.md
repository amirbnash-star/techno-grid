# Techno Grid

A drum-machine style beat maker that plays in your browser and writes the [Strudel](https://strudel.cc) live-coding code for you.

![Stage: prototype](https://img.shields.io/badge/stage-prototype-orange)
![Version 0.2.0](https://img.shields.io/badge/version-0.2.0-blue)
![Built with Claude artifacts](https://img.shields.io/badge/built%20with-Claude%20artifacts-d97757)

**Try it:** [live artifact on Claude](https://claude.ai/artifact/BjP4XbpDvpVVQ7HSTq6KLE) · or open `index.html` in any modern browser.

![Techno Grid on a desktop, playing a beat made from a typed vibe](docs/screenshots/home-desktop.png)

<p>
  <img src="docs/screenshots/mobile-grid.png" width="250" alt="Grid on a phone">
  <img src="docs/screenshots/mobile-code.png" width="250" alt="Sound controls and Strudel code on a phone">
  <img src="docs/screenshots/mobile-dark.png" width="250" alt="Dark theme on a phone">
</p>

## Why

Strudel (the browser version of TidalCycles) makes great techno, but you have to learn its pattern language before you hear anything. Techno Grid flips that: you tap keys like on a hardware drum machine, hear the beat straight away, and watch the Strudel code that would play it. When you want to go further, one click opens your beat in Strudel itself.

## How it works

- **Grid.** Six drum tracks (kick, snare, clap, rim, hat, open hat) and an 8-note bass roll in C minor, 16 steps each. Click a track name to mute it.
- **Vibe randomizer.** Type a vibe, for example *daft punk style 60s synth with tiesto drops and james hype energy*, and press Randomize. In the Claude artifact, Claude turns it into a beat and says why. Anywhere else, a built-in style reader maps words like *filter house*, *trance drop*, *energy*, *hard*, *minimal*, *acid*, *60s* or *140 bpm* to patterns and sound settings. Leave the box empty for a fully random beat. Artist names are only a reference for feel: the patterns are generated, never copied from real songs.
- **Sound.** Drums and the bass are synthesized with the Web Audio API, so nothing needs to download. A lookahead scheduler keeps timing tight; swing, drive, delay and reverb are on the master.
- **Code.** Every change rewrites the Strudel code, for example:
  ```js
  setcpm(132/4)
  stack(
    s("[bd ~ ~ ~] [bd ~ ~ ~] [bd ~ ~ ~] [bd ~ ~ ~]").bank("RolandTR909").gain(1),
    note("[~ ~ c2 ~] [~ ~ c2 ~] [~ ~ c2 ~] [~ ~ c2 ~]")
      .s("sawtooth").lpf(520).lpq(6).decay(0.22).sustain(0).gain(0.7)
  ).shape(0.21).delay(0.2).room(0.25)
  ```
  **Open in Strudel** loads it at strudel.cc, where it plays with real 909 samples.
- **Save.** Save beats to your library, export an MP3 (4, 8 or 16 bars, rendered offline), or save and reopen a `.json` project file.
- **Shortcuts.** Space plays and stops, Ctrl+Z undoes.

## Tech

- One self-contained `index.html`: plain HTML, CSS and JavaScript, no build step.
- Web Audio API (`AudioContext` for playback, `OfflineAudioContext` for export).
- [lamejs 1.2.1](https://cdnjs.com/libraries/lamejs) for MP3 encoding, loaded on demand from cdnjs with a pinned SRI hash.
- Saves go to `localStorage` in a normal browser, and to the viewer's private storage when run as a Claude artifact.

## Run it

```bash
git clone https://github.com/amirbnash-star/techno-grid.git
cd techno-grid
python3 -m http.server 8000   # or just double-click index.html
```

Then open http://localhost:8000. Click **Play** first: browsers only start audio after a click.

## Roadmap

- [x] Artifact prototype: grid, synth engine, Strudel code, saves, MP3 export
- [x] Vibe randomizer: Claude in the artifact, offline style reader everywhere else
- [ ] Standalone web app on GitHub Pages
- [ ] Accounts and saves across devices
- [ ] Sharing a beat by link
- [ ] Mobile app

## Author

Amirreza Nadimi Shahraki

Licensed under the MIT License. Strudel is a separate open-source project; Techno Grid is not affiliated with it.
