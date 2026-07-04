# ⚡ Build Lab

Six tiny apps, one motion-rich playground — built as a single self-contained `index.html` with **zero dependencies, no build step, and no API keys**. Everything runs right in the browser.

**[▶ Live demo](#)** · pure HTML/CSS/JS · works offline

## Apps

| App | What it does |
| --- | --- |
| 🎯 **To-Do List** | Add, complete, filter and delete tasks — with confetti on completion |
| ⛅ **Weather Card** | Live weather + 6-day forecast for any city (Open-Meteo, no key) |
| 🧮 **Calculator** | Full keyboard support, chained ops, correct float math |
| ⏱️ **Countdown Timer** | Glowing gradient ring, presets, and an alarm chime |
| 🎨 **Color Picker** | HEX / RGB / HSL with copy, auto tints & shades, saved swatches |
| 📝 **Notes App** | Autosaving notes with a two-pane editor |

## Motion & design

- Animated **aurora** background, drifting starfield, film grain
- **Cursor spotlight** + magnetic hover dot
- **Kinetic hero typography** with a live gradient
- **3D-tilt** glass cards with cursor-tracking glow
- **Cinematic circle-wipe** transitions between screens
- Ripples, count-ups, confetti, spring micro-interactions
- Light / dark theme toggle, fully responsive, respects `prefers-reduced-motion`

All state (todos, notes, swatches, last city, theme) persists via `localStorage`.

## Run locally

Just open `index.html` in a browser — that's it. Or serve it:

```bash
python3 -m http.server 4173
# → http://localhost:4173
```

---

Built with ⚡ in Build Lab.
