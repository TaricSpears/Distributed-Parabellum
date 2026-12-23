# Distributed Parabellum — Documentation (`docs`)

This branch contains only the Distributed Systems final report (a.y. 2025–2026, University of Bologna — Campus of Cesena).  
The application source code, tests, and Docker Compose deployment live on the **`Parabellum-Light`** branch.

## Files

- `distributed-systems-final-report.tex` — Formal English final report (ready for submission).
- `distributed-systems-final-report-it.tex` — Italian companion version for study and oral exam preparation.
- `figures/` — Folder for GUI and live-demo screenshots.

## Compiling to PDF

Upload the files (and `figures/`) to Overleaf, or compile locally with TeX Live (run twice—or three times if `Label(s) may have changed` appears—for the table of contents and cross-references):

```bash
pdflatex distributed-systems-final-report.tex
pdflatex distributed-systems-final-report.tex
pdflatex distributed-systems-final-report-it.tex
pdflatex distributed-systems-final-report-it.tex
```

### Compiling with Docker (TeX Live)

No local TeX installation is required. The `texlive/texlive:latest-medium` image only lacks `cleveref` (while `babel-italian` and `hyphen-italian` are already included).

**PowerShell (Windows):**

```powershell
docker run --rm -v "${PWD}:/workdir" -w /workdir texlive/texlive:latest-medium sh -c "tlmgr update --self && tlmgr install cleveref && pdflatex -interaction=nonstopmode -halt-on-error distributed-systems-final-report.tex && pdflatex -interaction=nonstopmode -halt-on-error distributed-systems-final-report.tex && pdflatex -interaction=nonstopmode -halt-on-error distributed-systems-final-report-it.tex && pdflatex -interaction=nonstopmode -halt-on-error distributed-systems-final-report-it.tex"
```

**Linux / macOS / Git Bash:**

```bash
docker run --rm -v "$PWD:/workdir" -w /workdir texlive/texlive:latest-medium sh -c "tlmgr update --self && tlmgr install cleveref && pdflatex -interaction=nonstopmode -halt-on-error distributed-systems-final-report.tex && pdflatex -interaction=nonstopmode -halt-on-error distributed-systems-final-report.tex && pdflatex -interaction=nonstopmode -halt-on-error distributed-systems-final-report-it.tex && pdflatex -interaction=nonstopmode -halt-on-error distributed-systems-final-report-it.tex"
```

## Screenshot Slots (`figures/`)

Both `.tex` files compile out of the box with styled placeholder boxes and automatically display your screenshots once saved into `figures/` with these filenames:

- `figures/ui-menu.png` — Home screen with authenticated Friends / DM / Invite panel.
- `figures/ui-lobby.png` — Online match lobby (`OnlineView`).
- `figures/ui-game.png` — Live multiplayer match (`GameView`) with active trajectory and control bar.
- `figures/ui-gamechat.png` — Live multiplayer match (`GameView`) with the collapsible in-game chat overlay open.
- `figures/demo-scaleout.png` — Live 3→4 node cluster scale-out (`docker compose --profile scaleout up -d node4`).
- `figures/demo-crash.png` — Live node crash (`docker kill`) and Turn 2 recovery from PostgreSQL.
- `figures/demo-partition.png` — Live network partition (`docker network disconnect`) and `keep-majority` SBR logs.
