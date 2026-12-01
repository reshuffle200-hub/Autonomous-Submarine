# Modular UUV — Steel Pressure Hull · Team 14

Project-showcase website for our **Auburn University Senior Design** capstone (**Team 14**).

An **8–10 ft class unmanned underwater vehicle (UUV)** built around a
**steel pressure hull** and a **3D-printed end cap**, designed for
autonomous missions with acoustic communication.

> All specifications on the site are preliminary and are **subject to change**.

## Site

A plain static site — no build step, no dependencies.

| File | Purpose |
|------|---------|
| `index.html` | Page markup and content (nav, hero, concept, specs, architecture, power, control, modular design, comms, schedule, team) |
| `styles.css` | Dark naval theme and responsive layout |
| `script.js`  | Mobile nav toggle and reveal-on-scroll effects |
| `images/`    | Headshots, Gantt chart, architecture, power, control and comms diagrams (see `images/README.md`) |
| `README.md`  | This file |

## Team headshots

Add each member's photo to `images/` using the exact filenames listed in
`images/README.md` (`Nathan.jpg`, `Ryley.jpg`, `Kyle.jpg`, `Reid.jpg`,
`Ethan.jpg`). Until a photo is present, that card shows the member's initials,
so the launch page always renders cleanly.

## Run locally

Just open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy — GitHub Pages

The site is served by GitHub Pages from `main` / root:
https://reshuffle200-hub.github.io/Autonomous-Submarine/

## Key specs (subject to change)

- **Length:** ~9 ft (8–10 ft class)
- **Propulsion:** 24 V battery, four thrusters
- **Comms:** Acoustic (subsea) + RF (surface)
- **Control:** Autonomous with remote override

## Team — Auburn University

- Nathan Dechachutinan
- Ryley Dubose
- Kyle Hakel
- Reid Humphrey
- Ethan Zecher
