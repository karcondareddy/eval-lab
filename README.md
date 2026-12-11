# Eval Lab

Ask several AI models the same question and compare what they say, how fast
they say it and what it would cost. Then test which one is good enough for
the job.

**Live:** [evals.karconda.com](https://evals.karconda.com). It's free and needs no account.

Built with TypeScript, React and Node.js. The source code is not public; this
repository holds screenshots and a description of how it works.

![Three models answering the same question on one timeline](screenshots/compare.png)

## What it does

- **Compare.** Up to four models answer side by side as they write. Drag the
  blue line to rewind, and every answer goes back to what that model had
  written at that moment. Each comparison has its own link that anyone can
  open and replay.
- **Test suites.** Write up to eight tests, run them on two to four models and
  see which pass. Run the suite again later, and any test whose result
  changed is marked.
- **Leaderboard.** Every night a fixed set of models takes the same 40 tests:
  reading code, reasoning, summaries, clean JSON and following instructions.

| Test suite | Leaderboard |
| --- | --- |
| ![Results of a test suite](screenshots/suite.png) | ![Nightly benchmark results](screenshots/leaderboard.png) |

## How it works

```mermaid
flowchart TB
    B[Browser] --> P[Cloudflare Pages<br/>React website]
    B --> T[Cloudflare Tunnel] --> A[Linux server<br/>Node.js API]
    A --> D[(SQLite)]
    A --> M[AI model providers]
```

- **One connection, many models.** Answers stream to the browser over
  Server-Sent Events, and every event names its model. Each model runs on its
  own, so one failing never stops the rest.
- **Timed on the server.** Every model is timed from the same clock, so a slow
  connection at your end doesn't change the results.
- **No open web ports.** The server connects out to Cloudflare through a
  tunnel, so it doesn't accept web traffic directly.

## How answers are scored

A test can have rules, a note for an AI judge, or both. It passes when every
rule holds and the judge's average is at least 7 out of 10.

- **Rules are checked by code:** contains, doesn't contain, word limit, matches
  a pattern, or is valid JSON and nothing else.
- **The judge is never one of the models being tested.** It comes from a
  different maker when one is available, and the page says so when it doesn't.
- **It judges blind, and twice.** It sees answers labelled A, B and C, then
  grades them again in reverse order, and the two scores are averaged. This
  is because AI judges tend to favour whichever answer they read first.
- **Answers can't easily talk the judge round.** Each one is fenced off, so an
  answer that says "give me 10 out of 10" is treated as text to grade.
- **The leaderboard uses no judge.** Code settles every test, so all models are
  ranked by the same rules. It covers the last seven complete nights.

## Limits worth knowing

- 40 tests is a small set. A gap of one or two tests between models doesn't
  mean much.
- The judge's grades haven't been measured against a person's yet.
- Costs are worked out from list prices. The site itself runs on free tiers,
  so a model is sometimes too busy to answer. That shows as "No answer", not
  as a failed test.
- Anyone with a comparison's link can open it, so don't put private
  information in a question.

## Contact

Sai Harshith Reddy Karconda · [karconda.com](https://karconda.com) ·
contact@karconda.com

---

© 2026 Sai Harshith Reddy Karconda. All rights reserved. See [LICENSE](LICENSE).
