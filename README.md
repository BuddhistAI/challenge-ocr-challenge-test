# ocr challenge test

sda

- Category: ocr challenge
- Scorer: Character Error Rate (CER) (`cer`), lower is better
- Scorer parameters: `{"language": "bo"}`
- Scored with buddhist-eval 0.3.2

The Scorer and its parameters are fixed in `challenge.json`. Scorers live in
[buddhist-eval](https://github.com/BuddhistAI/buddhist-eval).

## How to take part

1. Download `data/inputs.jsonl`: one JSON object per line, `{"id", "input"}`. Also download the Media Archive from https://pecha-tool-evaluation.s3.us-east-1.amazonaws.com/evalai/public/challenges/f91d7a1b-04b4-4ec3-a8ca-209323f3641e/d6fb7f85624d40a1ad1ad8aa8e4db51c/media.zip; each Input's `media` field is a path inside it.
2. Produce one prediction per Input id, in the format of
   `data/sample_submission.jsonl` (one `{"id", "prediction"}` object per line,
   exactly the Input ids, no more and no fewer).
3. Submit on the BuddhistAI arena as a Model, Prompt or Skill. Scores and the
   leaderboard are on the arena; this repo holds the public material.

## Layout

```
challenge.json                    the Challenge definition
README.md                         this file, generated from challenge.json
data/inputs.jsonl                 the Inputs: what you run inference on
data/sample_submission.jsonl      the expected Predictions File format
models/, prompts/, skills/        Submissions (filled by the arena)
```

## What is never in this repo

- The Ground Truth. It stays in private storage and is read only by the
  scoring backend.
- Media files. When the Challenge has them, they are in one archive linked
  at `data.media_url` in `challenge.json`.

This repo is written by the BuddhistAI arena's Sync Worker. Sync is one way:
edits made here directly are not read back and may be overwritten.
