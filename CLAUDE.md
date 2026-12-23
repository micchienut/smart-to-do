# Smart To-Do (ID/EN)

iOS to-do app that parses code-mixed Indonesian/English task text on-device, and learns each user's time-estimation bias. It doubles as a DS/ML portfolio project: dataset construction, model comparison and evaluation matter as much as the app.

Timeline: 19 Dec 2026 to 31 Jan 2027. App Store submission target: 22 Jan 2027.

## Features

1. **Task parsing (core ML):** text like `kirim laporan ke Bu Rina besok jam 3, urgent` becomes title, date, time, person, location, duration, priority and category.
   - The model only tags spans. A separate rule-based normaliser turns spans into datetimes and durations (`besok jam 3` → tomorrow 15:00, `jam 10-11` → 60 min).
2. **Duration bias:** a per-user, per-category correction (estimate vs. actual), shrunk toward a global prior. Learned on-device from the user's own history, never from a fixed dataset.
3. **Optional:** "Add to Calendar" via EventKit **write-only** access, only when date + time + duration are all known.

## Repo layout

```
data/        datasets + labelling guide
notebooks/   EDA, training, evaluation
models/      exported models (Core ML)
ios/         Xcode project (SwiftUI, SwiftData, Core ML)
```

## Data

- `data/guideline.md`: labelling rules. **Read it before creating or editing labelled data**, and follow it exactly. When a new edge case comes up, add a rule there (and a changelog line) rather than deciding ad hoc. Items marked OPEN are the owner's decision; don't resolve them yourself.
- Seed data is drafted in Google Sheets and downloaded as `data/seed.csv`. Columns: `id, text_marked, priority, category, ref_datetime, gold_due, gold_duration_min, source, split`.
  - Spans are marked inline: `[text]{LABEL}`. Labels: `PERSON, DATE, TIME, LOCATION, DURATION`. Unmarked words are the title.
  - Datetimes are `YYYY-MM-DD HH:MM`, or `YYYY-MM-DD` when only a date is known.
  - `source`: `seed` (human-written), `synthetic` (LLM-generated), `real` (collected from volunteers), `example` (illustrative only; exclude from training and evaluation).
- `data/task_log.csv`: the owner's personal estimate/actual log for feature 2. Columns: `date, task, category, estimate_min, actual_min`.

### Data rules

- **Seed tasks must be human-written.** Never generate seed rows with an LLM. Synthetic data goes in its own file with `source=synthetic`.
- **Real test data (`source=real`) is test only**, never used for training. Never generate or edit its text.
- Check for leakage: no test text may appear in training data.
- `actual_min` is only filled after a task is actually done. Never fill or impute it.

### Privacy

- **Never commit** `data/task_log.csv` or `data/real_test.csv` (both are in `.gitignore`). Don't quote their contents in commits, PRs, issues or public docs.
- Pseudonymise real names in any data that goes into the repo.
- The app processes everything on-device and collects no user data. Don't add analytics or network calls without asking.

## Evaluation

- Spans: entity-level F1 per label.
- Priority and category: macro-F1.
- Normalised datetimes: exact-match accuracy against `gold_due`, given `ref_datetime`.
- On device: latency (ms) and model size (MB).
- Compare: rule-based baseline vs. Create ML vs. fine-tuned small transformer (IndoBERT-lite / multilingual DistilBERT) vs. Apple Foundation Models.

## Git conventions

### Branches

`<type>/<short-description>` in lowercase kebab-case. Never commit directly to `main`; branch first, then merge.

| Type | Use for | Example |
|---|---|---|
| `feat/` | New feature | `feat/quick-add-parser` |
| `fix/` | Bug fix | `fix/besok-date-offset` |
| `data/` | Datasets, labelling guide | `data/seed-batch-2` |
| `model/` | Training, evaluation, export | `model/indobert-finetune` |
| `docs/` | README, write-up, model card | `docs/model-card` |
| `chore/` | Config, tooling, cleanup | `chore/gitignore` |

```bash
git switch main && git pull
git switch -c feat/quick-add-parser
```

### Commits

**The owner commits and pushes themselves.** Don't run `git commit`, `git merge` or `git push`. When changes are ready, suggest a branch name, a commit message and a description (body) in the format below.

[Conventional Commits](https://www.conventionalcommits.org): `<type>(<scope>): <summary>`

- Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `data`, `model`
- Scopes (optional): `ios`, `data`, `model`, `eval`, `notebooks`
- Summary: imperative mood, lowercase, no period, 72 characters or fewer
- Add a body explaining *why* when it isn't obvious

```text
feat(ios): add quick-add field with parsed chips
fix(data): correct gold_due for rows written after 13:00
data: add 50 seed tasks (errands, health)
model: fine-tune indobert-lite for span tagging
docs: add model card draft
```

```bash
git add <files>
git commit -m "feat(ios): add quick-add field with parsed chips"
```

### Merging and pushing

```bash
git switch main
git merge --ff-only feat/quick-add-parser
git push origin main
git branch -d feat/quick-add-parser
```

Pull request titles use the same format as commit messages. Tags for releases: `v0.1.0`, `v1.0.0` (semantic versioning).
