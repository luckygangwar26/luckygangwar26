# Skill Progress Graph — Setup & Daily Use

A game-style XP/level bar for each skill, rendered as an SVG and embedded
in your README. It updates automatically through GitHub Actions whenever
you log what you learned.

## 1. One-time setup

1. Copy these into your `luckygangwar26/luckygangwar26` profile repo,
   keeping the folder structure:
   ```
   data/log.json
   data/config.json
   scripts/generate_graph.py
   .github/workflows/update-skills.yml
   assets/skills-graph.svg   (already generated once, as a starting point)
   ```
2. Paste the block from `README-snippet.md` into your `README.md`
   (already styled to match your tokyonight theme).
3. Commit and push. Go to the **Actions** tab on GitHub once to confirm
   the workflow ran (it also auto-runs whenever `data/log.json` changes).
4. Make sure Actions has write permission: **Settings → Actions →
   General → Workflow permissions → "Read and write permissions"**.
   (Needed so the workflow can commit the updated graph back.)

## 2. Logging daily progress

Open `data/log.json` and add one line per thing you learned that day:

```json
{ "date": "2026-09-13", "skill": "DSA", "xp": 15, "note": "Solved 5 graph problems" }
```

- `skill` — must match a name in `data/config.json` → `skills` list
  (or just add a new skill name — it'll show up automatically).
- `xp` — how much you want that entry worth. Suggested scale:
  - Quick revision / reading → 5 XP
  - Solved problems / built something small → 10–15 XP
  - Finished a project milestone / hard topic → 20–25 XP
- Commit + push. The Action regenerates the graph within ~30 seconds.

You can log from your phone too — just edit `log.json` directly on
github.com and commit.

## 3. Levels & thresholds

Defined in `data/config.json`, fully editable:

| Level        | XP needed |
|--------------|-----------|
| Beginner     | 0         |
| Intermediate | 100       |
| Advanced     | 300       |
| Expert       | 600       |

Change the numbers, add a level, add/remove skills — the script picks it
up automatically, no code changes needed.

## 4. Adding a new skill

Just add its name to `"skills"` in `data/config.json` (or simply start
using it as a `skill` value in `log.json` — either works, unlisted
skills that appear in the log get picked up too).

## 5. Running it locally (optional)

```bash
pip install matplotlib
python3 scripts/generate_graph.py
```
This regenerates `assets/skills-graph.svg` and `data/skills_state.json`
without needing to push — handy for previewing before committing.
