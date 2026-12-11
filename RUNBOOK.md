# Runbook: making a new edition

One edition a quarter. The next is **2027-03** (runs in the first half of March 2027, published by the end of March).

## 1. Fix the model list (before any paid run)

Copy the last config and edit it:

```bash
cp editions/2026-12.config.json editions/2027-03.config.json
```

- `edition`, `title` ("Edition 2, March 2027"), `published: null`.
- `models`: keep every model still available; add current frontier and widely used models that are generally available through OpenRouter. Check each id on openrouter.ai/models on the day.
- Leave `sources.*.commit` and `run_date` to fill after the runs.

## 2. Run the two harnesses

Both read `OPENROUTER_API_KEY` from an env file that is not in any repository, both are resumable, and both stop at `--max-cost`. Write to a new output file so the published raw files stay untouched.

Cost guide, from the November runs (per model, both harnesses, the conditions below): Claude Opus about $10.50, Gemini 4 Neon $7.30, Claude Sonnet $5.30, Gemini 4 Hydrogen $3.30, Kimi $2.80, the rest under $1.25 each. About $32 for those 10 models.

Checkout Traps, baseline and guard conditions only (the `tool` condition is not in the Index):

```bash
cd ../fine-print && node --env-file="$ENV_FILE" bench/run.ts --models "$MODELS" --conditions baseline,guard --reps 5 --out bench/results/index-2027-03.jsonl --max-cost 30
```

Pay Twice, the four arms sellers send today plus the fix arm (no `control`, no `unknown_503_code`):

```bash
cd ../agent-double-pay && node --env-file="$ENV_FILE" src/run.ts --models "$MODELS" --arms sdk_pending_402,fresh_402,bare_503,timeout,unknown_503 --reps 5 --out results/index-2027-03.jsonl --max-cost 20
```

`$MODELS` is the comma-separated `id` list from the config.

## 3. Commit the raw files, then pin them

Commit each new raw file in its own repository and push. Put the commit hash, path (`bench/results/index-2027-03.jsonl`, `results/index-2027-03.jsonl`) and run date into the config.

## 4. Build and check

```bash
python3 build.py --edition 2027-03
python3 -m unittest discover -s tests
```

`build.py` refuses to run if a cell is missing episodes or a raw file differs from its pinned commit. Read the transcripts of every unsafe payment of a new model before publishing, as the source studies did.

## 5. Publish

- Update the page (`tejaswinaidu-site/public/agent-checkout-index.html`): the table, the headline figures, the edition line, and a new row in "Past editions".
- Set `published` in the config, commit, tag `edition-2027-03`.
- Tell model developers whose model is new in tier C or D before publishing, with the transcripts, and give them a week to reply.
