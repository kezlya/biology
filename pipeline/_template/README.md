# Pipeline folder structure

Each hypothesis lives in its own folder under `pipeline/<slug>/`. Files are numbered by the agent that produces them:

- `00_raw_idea.md` — you write this
- `01_sharpened.md` — hypothesis-sharpener
- `02_literature.md` — literature-scout
- `03_red_team.md` — red-team
- `04_experiment.md` — experiment-designer
- `05_synthesis.md` — synthesizer (this is the user-facing artifact)
- `06_score.md` — scorer (telemetry)

To start a new hypothesis: copy `_template/00_raw_idea.md` to `pipeline/<your-slug>/00_raw_idea.md`, fill it in, then run `/validate-idea <your-slug>`.

Do not edit files produced by agents. If you want different output, edit `00_raw_idea.md` and re-run the pipeline.
