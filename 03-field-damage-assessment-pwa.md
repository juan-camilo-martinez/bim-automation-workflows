# 03 · Post-earthquake rapid damage assessment: an offline field app for building safety evaluation

## Context

After an earthquake, architects and structural engineers walk from building to building and classify each one as habitable, restricted use or unsafe. In Colombia they fill a 16-section national form for rapid damage evaluation. Whether a family can go home depends on it.

A field evaluator told me the digital tool they had kept crashing, so they went back to paper. I built an offline-first progressive web app for the same official form. It had to survive patchy signal, never lose a field, and print the official PDF.

## Workflow

```mermaid
flowchart LR
  E["Evaluator opens the PWA on a phone"] --> F["16 sections, autosave per field"]
  E --> V["Voice notes recorded offline"]
  V --> Q["Processed when signal returns"]
  Q --> X["Transcription, then LLM extraction"]
  X --> M["Values marked machine-written"]
  M --> R["Evaluator reviews every machine value"]
  F --> R
  R --> S["Seal, blocked until review is done"]
  S --> P["Official PDF generated on the phone"]
  S --> O["Idempotent outbox"]
  O --> A["FastAPI and PostgreSQL with point-in-time recovery"]
```

## Key decisions and why

- **Local first.** Every field saves on the device as it is typed. Sync runs through an idempotent outbox, so a retry never creates a duplicate.
- **The PDF is built on the phone.** An evaluator in a damaged neighbourhood may have no signal. pdf-lib draws the official letter-size form from a rebuilt template.
- **Voice fills fields, the person decides.** Each value the model writes is marked as machine-written and goes to a review list. The form cannot be sealed until those are reviewed. Signatures are never extracted.
- **Location without a server.** GPS resolves municipality and department on the device against a pre-cached map. The street address is never guessed.
- **Delete never loses.** A removed photo leaves the phone only after the server confirmed it.

## Numbers (verified)

| Check | Result |
|---|---|
| Unit tests, last recorded run | 815 passed, 0 skipped |
| API tests | 57 |
| Field scenarios in the browser | 49 of 49 |
| Specs and decision records | 29 specs, 14 ADRs |
| Load test, 500 concurrent evaluators, one photo each | 500/500 evaluations and 500/500 attachments in 27.9 s |
| Point-in-time restore drill | 637 of 637 rows back, 137 of them only in the write-ahead log |
| Offline municipality map | 1,122 municipalities in 723 KB, 98.5% agreement with the source layer |
| Commits | 132, from 2026-08-19 to 2026-08-26 |

## What broke and what I changed

- **The server confirmed forms it never saved.** The first end-to-end test against real containers found 0 rows while the client got "200, already exists". A required foreign key fought the spec, the ORM inserted rows in the wrong order, and the `IntegrityError` handler read both as a duplicate request. It now checks the fact before confirming. Tests had passed because in-memory SQLite ignores foreign keys, so the test setup now enables them.
- **Five deployment defects** showed up in the same pass: a 2 MB proxy body cap that blocked every phone photo, attachments written to the container's throwaway layer, a backup tool missing from the database image, an empty API base URL that returned the app's HTML with a 200, and migrations nobody ran.
- **First trial with real data, 2026-08-24.** An architect recorded 9 voice notes on site and only 2 got processed. Each one cost a tap, signal at that moment and about two minutes of waiting. Pending notes now process on their own when the app opens, when signal returns or when a recording ends.
- **The same trial caught an extraction error.** A resident said "eight counting the two basements, six from ground level" and the model wrote 8 floors. The review before sealing caught it.
- **A faster speech model failed in silence.** Perfect on synthetic audio, it returned empty text for 4 of 8 real phone notes, with HTTP 200. I reverted production the same day. Only field audio qualifies a model.
- **iPhone GPS hung** because WebKit called no callback. A 13-second watchdog and a low-accuracy retry fixed it, confirmed in the field on 2026-08-26.

## Tools

Vite, React, TypeScript, Dexie, Workbox, Zod, pdf-lib, FastAPI, PostgreSQL 16, Alembic, pgBackRest, Caddy, Docker, Whisper-family transcription, Playwright, Claude Code.

## Status and dates

Field pilot. Built from 2026-08-19 to 2026-08-26, trialled with a working evaluator on 2026-08-24. Open: legal review of the data-protection notice, authentication policy, and measurements on a real low-end Android phone.
