# Scene Attendance — Drill Deck

A single-file, installable, **offline** slide deck for drilling **scene attendance** one move at a time.
Built to do two jobs at once: get the run sheet into memory, and keep you **calm** while you do it.

**▶ Live:** https://cameronsinclairplp-del.github.io/scene-attendance/

Open that link on any device. Add it to your home screen (below) and it runs full-screen like an app, with no internet needed.

---

## Install on iPhone / iPad

1. Open the link in **Safari**.
2. Tap the **Share** button (the square with the up-arrow).
3. Scroll down → **Add to Home Screen** → **Add**.
4. Launch it from the new **Scene Attendance** icon. It opens full-screen, works offline, and remembers nothing — every open is a fresh run.

*(On Android/desktop Chrome: the address bar shows an **Install** icon, or use the ⋮ menu → Install.)*

---

## The controls

**On phone/tablet** — use the buttons at the bottom, or **swipe** left/right:

| Button | Does |
|---|---|
| **‹ Back** / **Next ›** | Move one step |
| **◍ Recall** | Self-test — blurs the moves so you recite them; tap the slide to reveal |
| **◎ Breathe** | Calm box-breathing screen — your panic button; tap to close |

**On a keyboard:** `→`/`Space` next · `←` back · `H` self-test · `R`/click reveal · `B` breathe · `0`–`7` jump to a step · `Home`/`End` first/last.

---

## How to drill it (3 passes)

1. **Read pass.** Move through all 23 slides slowly. Don't memorise yet — feel the *shape*: Breathe → arrive → decide → Define · Contain · Control → 5KIS → record → hand over.
2. **Recall pass.** Tap **Recall**. Each slide shows only the **step name** — say the moves out loud, and **name the power** (the `s 46` chips). Tap to reveal and check. It re-hides on the next slide.
3. **Cold pass.** From slide 1, Recall on, run the whole job out loud without revealing unless you're stuck. When you can do it cold, you're ready.

If your chest tightens: tap **Breathe**, follow the circle four times, carry on. That *is* the drill — tomorrow you'll do the same in your head.

---

## The two things to never drop

**Red** is reserved for the only two rules that never bend:
1. **Preservation of life always overrides preservation of evidence.**
2. **A PFA preserves a scene — it does NOT authorise a search.**

And the two most-dropped marks: **photographs in situ** and **the running sheet**. Say them every time.

---

## What's in it (23 slides)

`Cover / Breathe` → `The Spine` → `Two Laws` →
**0** En route · **1** Arrive (secure / read the room) · **2** Decide · **3** Define · **4** Contain ·
**5** Control (the cordon / where can I search) · **6** Work the 5KIS (overview · Witnesses+ADVOKATE · Suspects · Physical material · Intelligence · Public awareness · Liaise & name the power) ·
**7** Subsequent objectives · Record · The five times · Re-check & hand over → `Back yourself`

Every section number (`s 4`, `s 30`, `s 46`, `s 47(1/2/3)`, `s 48`, `s 128`, `s 133`, `s 146/147/150`, `s 52–s 55`…) is taken **verbatim from your run sheet** — nothing changed or invented.

---

## Make it yours

Plain HTML — open `index.html` in any text editor.
- **Recolour:** change `--amber` near the top of the `<style>` block (one line) re-themes everything.
- **Reword a slide:** search for the step (e.g. `Step 4 · Contain`) and edit the text.
- **Update a deploy:** edit, then `git commit -am "..." && git push`. Bump `CACHE` in `sw.js` when you change assets so phones pull the new version.

---

## Files

| File | What |
|---|---|
| `index.html` | The deck (entry point) |
| `manifest.webmanifest` · `sw.js` | Installable + offline (PWA) |
| `assets/` | Self-hosted fonts + icons (no external dependencies) |
| `Scene Attendance — Pocket Card.md` | One-page glance for the morning |
| `README.md` | This file |

*Hosted from this repo's `main` branch via GitHub Pages.*
