# Distributed Parabellum — Documentation (`docs`)

This branch contains only the Distributed Systems final report (a.y. 2025–2026, University of Bologna — Campus of Cesena).  
The application source code, tests, and Docker Compose deployment live on the **`Parabellum-Light`** branch.

## Files

- `distributed-systems-final-report.tex` — Formal English final report (ready for submission).
- `distributed-systems-final-report-it.tex` — Italian companion version for study and oral exam preparation.
- `figures/` — Folder for GUI and live-demo screenshots.

## Compiling to PDF

Upload the files (and `figures/`) to Overleaf, or compile locally with TeX Live (run twice for the table of contents and cross-references):

```bash
pdflatex distributed-systems-final-report.tex
pdflatex distributed-systems-final-report.tex
```

## Screenshot Slots (`figures/`)

Both `.tex` files compile out of the box with styled placeholder boxes and automatically display your screenshots once saved into `figures/` with these filenames:

- `figures/ui-menu.png` — Home screen with authenticated Friends / DM / Invite panel.
- `figures/ui-lobby.png` — Online match lobby (`OnlineView`).
- `figures/ui-game.png` — Live multiplayer match (`GameView`) with trajectory/craters and in-game chat.
- `figures/demo-scaleout.png` — Live 3→4 node cluster scale-out (`docker compose --profile scaleout up -d node4`).
- `figures/demo-crash.png` — Live node crash (`docker kill`) and Turn 2 recovery from PostgreSQL.
- `figures/demo-partition.png` — Live network partition (`docker network disconnect`) and `keep-majority` SBR logs.
