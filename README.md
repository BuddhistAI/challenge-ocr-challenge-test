# Challenge template

Every BuddhistAI challenge repo is generated from this template by the sync
worker (a GitHub App). The worker then overwrites `challenge.json` and this
README with the challenge's own details, and commits the input data.

Sync is one way, from the BuddhistAI database to GitHub. Edits made directly in
a challenge repo are not read back and may be overwritten.

## Layout

```
challenge.json                    challenge definition (written by the worker)
README.md                         generated from challenge.json
data/
  inputs.jsonl                    what participants run inference on
  sample_submission.jsonl         the expected predictions format ({"id", "prediction"})
models/<slug>-<id>/
  submission.json                 metadata and a link to the model
prompts/<slug>-<id>/
  prompt.md                       the prompt
  submission.json                 metadata, preferred model, generation settings
skills/<slug>-<id>/
  SKILL.md, scripts/...           the extracted skill files
  submission.json                 metadata, preferred model, generation settings
```

Each folder has its own README describing its files.

## What is never in this repo

- Ground truth. It stays in private storage and is read only by the scoring
  backend.
- Participants' predictions files.
- Media files (images, audio). When a challenge has them, they are in one
  archive linked at `data.media_url` in `challenge.json`.
- Scorer code. Scorers live in
  [buddhist-eval](https://github.com/BuddhistAI/buddhist-eval);
  `challenge.json` records which scorer and parameters this challenge is
  locked to.

## How to take part

1. Download `data/inputs.jsonl`, or the file at `data.inputs_url` in
   `challenge.json` when the inputs are too large for GitHub. If
   `data.media_url` is set, also download the media archive; each input's
   `media` field is a path inside it.
2. Produce one prediction per input id, in the format of
   `data/sample_submission.jsonl`.
3. Submit on the BuddhistAI arena as a Model, Prompt or Skill. The score and
   leaderboard are on the arena; this repo holds the public artifacts.
