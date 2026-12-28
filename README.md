# Rain 🌧️

**Rain sounds for focus and sleep, played from a hand-drawn cloud.**

[**▶ Try it live**](https://brunosilva808.github.io/rain/?utm_source=github&utm_medium=readme)

![Rain: a hand-drawn blue cloud with pink rain squiggles](og.png)

## What it is

A single-page web app that plays endless rain. There are **no audio files**: the rain, the drips and the thunder are all synthesised live in your browser with the Web Audio API, so the sound never loops.

The cloud is my own marker drawing, scanned and traced into SVG, and the controls live inside its bumps.

- **Volume, rain intensity and drips** sliders
- **Thunder** on/off: rolling thunder every 20–60 seconds, and the cloud shakes and flashes
- **Sleep timer** (15 min to 2 h) with a slow fade-out
- **Works offline** and can be **installed** on your phone or desktop (PWA)
- English and Portuguese, depending on your browser language
- Plays on iPhone even with the silent switch on

## How the sound works

Everything is built from noise and filters, all in [`index.html`](index.html):

| Layer | How it's made |
|---|---|
| Rain hiss | White noise → high-pass (500 Hz) → low-pass that opens up as the rain gets heavier |
| Body / roof rumble | Brown noise → low-pass (900 Hz) |
| Drips | Short noise bursts through random resonant band-pass filters (1.8–6.8 kHz), panned left/right |
| Thunder | Brown noise with a falling low-pass cutoff and a two-stage "roll" envelope |

The rain intensity slider changes the filter cutoffs, the layer levels and how often drips fall.

## Run it locally

No build step and no dependencies:

```bash
git clone https://github.com/brunosilva808/rain.git
cd rain
python3 -m http.server 8000   # then open http://localhost:8000
```

(Opening `index.html` directly works too, but install/offline mode needs a local server.)

## Files

- `index.html`: the whole app (markup, styles, sound engine, drawing)
- `sw.js` + `manifest.webmanifest`: offline support and "install as app"
- `og.png`, `favicon.svg`, `icon-*.png`: share image and icons

## Privacy

- [GoatCounter](https://www.goatcounter.com/) counts visits anonymously, with no cookies.
- Google Analytics only loads if you tap **Sure** on the banner. Tap **No thanks** and it never loads.

## How it was made

Built as a holiday side project with the help of AI (Claude) for the code. The cloud and rain squiggles are drawn by hand.

---

Ideas for new sounds (café, fireplace, waves…)? [Open an issue](https://github.com/brunosilva808/rain/issues). 🌊☕🔥
