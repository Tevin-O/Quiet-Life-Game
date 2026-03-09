# A Quiet Life

> *A browser-based interactive fiction game about finding your place in a small town.*

---

## Overview

**A Quiet Life** is a single-page interactive story set in the fictional town of Millbrook. The player takes on the role of someone who has just moved there, and must navigate first impressions, new friendships, and the gentle rhythms of small-town living — entirely through the choices they make.

The game tracks three underlying stats — **Connections**, **Warmth**, and **Solitude** — which accumulate silently across playthroughs and determine which of three distinct endings the player receives. No UI noise, no tutorial. Just choices and consequences.

---

## Features

- **Deep branching narrative** — over 50 scenes with meaningful decision points that alter subsequent scenes and dialogue
- **Persistent flags** — characters remember how you met them; scenes adapt to your history
- **Three unique endings** — *The Woven Life*, *The Still Life*, and *The Just-Right Life* — each reflecting a genuinely different playstyle
- **Fully self-contained** — single HTML file, no dependencies, no build step, no server required
- **Handcrafted UI** — custom typography, warm paper aesthetics, smooth transitions; designed to feel like reading, not playing

---

## Characters

| Character | Role |
|-----------|------|
| **Hazel** | Runs the bakery on Main Street. The town's connective tissue. |
| **Emile** | Your next-door neighbour. Brings soup. Talks to his tomatoes. |
| **Petra** | A painter on Birch Lane. Private, perceptive, worth knowing. |
| **Leo** | Works at The Nook (café + antique shop). Stuck on crosswords. |
| **Agnes** | The librarian. Keeper of local history and two opinionated cats. |
| **Maya** | Emile's granddaughter. Nine years old. Dispensing unsolicited advice. |
| **Mr. Cheung** | Sells honey at the Saturday market. Will talk about bees for as long as you let him. |

---

## How to Play

No installation required.

```bash
# Option 1 — open directly in any browser
open index.html

# Option 2 — serve locally
npx serve .
# or
python3 -m http.server 8080
```

Then visit `http://localhost:8080` (if serving) or just open the file.

The game autosaves nothing intentionally — each playthrough is fresh. To see different endings, replay and make different kinds of choices: lean into community, or into solitude, or find a balance.

---

## Project Structure

```
quiet-life-game/
├── index.html       # Complete game — HTML, CSS, and JS in one file
└── README.md
```

The entire game engine, story content, and UI live in `index.html`. The architecture is intentionally minimal:

- **Scene graph** — all scenes defined as a plain JS object; each scene holds text, dialogue, choices, and optional `getText()` / `getNext()` functions for dynamic content
- **State machine** — a lightweight `state` object tracks current scene, stat values, visited flags, and history
- **Renderer** — a single `renderScene()` function handles all UI updates; no framework, no virtual DOM

---

## Design Notes

The aesthetic draws on the idea of a handwritten journal: warm cream backgrounds, serif typography (Lora + Caveat), muted earth tones, and deliberate restraint in animation. The goal was a UI that recedes — where the writing, not the interface, holds the player's attention.

Stat tracking is intentionally invisible during play. Players make choices based on what feels right for their character, not on optimising a number. The ending emerges from who you became, not what you chose to maximise.

---

## License

MIT — free to use, adapt, and build on.

---

*Built with plain HTML, CSS, and vanilla JavaScript. No frameworks were harmed.*
