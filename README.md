# Tibetan OCR

This is BDRC Yigzin benchmark challenge to recognize Tibetan text in image.

- Category: OCR
- Scorer: Character Error Rate (CER) (`cer`), lower is better
- Scorer parameters: `{"language": "bo"}`
- Scored with buddhist-eval 0.2.0

The Scorer and its parameters are fixed in `challenge.json`. Scorers live in
[buddhist-eval](https://github.com/BuddhistAI/buddhist-eval).

## How to take part

1. Download `data/inputs.jsonl`: one JSON object per line, `{"id", "input"}`. Also download the Media Archive from https://pecha-tool-evaluation.s3.us-east-1.amazonaws.com/evalai/public/challenges/4d75b09c-92f6-4e68-87d5-6d324b3106e0/2243ddf5c1114497a3703f16cab8d138/media.zip; each Input's `media` field is a path inside it.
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
