<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/wordmark-dark.png">
  <img alt="NextRole" src="docs/images/wordmark-light.png" width="220" align="left">
</picture>
<br clear="left">

**An AI job search, from CV to offer.**

Upload a CV, get open roles from company job boards ranked for you, and track every application in one place.

Claude judges each match; code checks every judgement before you see it.

**Live at [nextrole.cloud](https://nextrole.cloud)**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/pipeline-scene-dark.svg">
    <img src="docs/images/pipeline-scene-light.svg" width="760" alt="How NextRole works: ATS boards feed a shared pool every day; AI matching scores that pool against each candidate's résumé; replies arrive in each application's own inbox, and matches go on to interview prep.">
  </picture>
</p>

## The problem

Job postings are spread across hundreds of company sites, and keyword alerts match words, not people, so you still read every posting to judge the fit. After you apply, progress hides in email threads and a spreadsheet you stop updating. NextRole finds the roles that fit you and tracks them until the offer.

## What a user does

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/journey-dark.svg">
    <img src="docs/images/journey-light.svg" width="900" alt="What a user does. Find: 1 upload a CV, read into a profile by Claude, then sign in with Google; 2 Matches, ranked for you with the reasons. Apply and track, one board kept current by your inbox: 3 a tailored, fact-checked résumé pack; 4 apply, sent for you where NextRole can, or on the company's own site; 5 the employer's replies arrive in the application's own inbox; 6 track, as those replies move its status; 7 interview prep.">
  </picture>
</p>

## Architecture

NextRole is five parts on one server: the **web** app, the **API**, a daily **ingest**, and two helpers, the **applier** and the **scraper**. They work in three flows: the ingest fills a shared job pool, **matching** scores that pool for each user when they look, and **apply and track** sends applications and reads the replies.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/architecture-dark.svg">
    <img src="docs/images/architecture-light.svg" width="900" alt="NextRole architecture: five parts on one Hetzner VPS, in three flows. 1, ingest, daily for everyone: the ingest fetches each company job board, through the scraper for LinkedIn, embeds its postings and stores them in the shared pool in MongoDB Atlas, asking the API for Claude's read of each new posting; it records its progress per board, so a crash resumes where it stopped. 2, match, per user on demand: the browser reaches the API through Caddy and the React web app; the API retrieves with vector search, scores with Claude, checks the score in code and stores it. 3, apply and track: the applier submits Greenhouse forms for the API, and employers' replies to each application's own careermail.me address come back through a Cloudflare Email Worker. The API is the only service that calls Claude.">
  </picture>
</p>

**1. Ingest: once a day, for everyone.** Every morning the **ingest** works through 264 company job boards (Comeet, Greenhouse, Workday, Ashby, Lever and SmartRecruiters), one at a time. It fetches the whole board, skips postings whose text hasn't changed, embeds the new ones with Voyage and stores them in the shared pool in MongoDB Atlas. LinkedIn is read through the **scraper**, the one Python piece. The ingest also asks the API to have Claude read each new posting once (location, seniority, required technologies), so no user pays for that read again. It records each board's progress in a table in MongoDB, so after a crash or a deploy it picks up where it stopped.

**2. Match: per user, when they open Matches.** The CV was read into a structured profile at upload. The API runs a vector search over the pool inside Atlas, narrowed to the user's countries and kinds of work. Only postings this user has never had scored go to Claude. The score is stored per user; the shared pool holds nothing that belongs to one person.

**3. Apply and track.** For a chosen job, the API writes a tailored résumé and checks it against the CV. The **applier** (Playwright) fills and submits Greenhouse forms on the server. Comeet and Lever forms are filled by a Chrome extension in the user's own browser, and the user clicks Submit. Each application gets its own `careermail.me` address. Employers' replies reach the API through a Cloudflare Email Worker and move the application's status.

**How the parts talk:** everything goes through the API over HTTP, and the API is the only service with a Claude key. The ingest calls it for Claude's reads, so there is one key, one prompt config and one set of rate limits. The applier and the scraper are called by the API and the ingest, never by the browser.

**Stack:** .NET 10 · React 19 · MongoDB Atlas with vector search · Claude Haiku 4.5, Haiku 5.5 and Sonnet 5 · Voyage embeddings · Playwright · Docker Compose on Hetzner · Caddy

## How a score is made: the model judges, code checks

AI is confident even when it's wrong, and a wrong match looks exactly like a right one. So Claude judges, and code checks the judgement against the CV and the posting before anyone sees it.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/pipeline-dark.svg">
    <img src="docs/images/pipeline-light.svg" width="900" alt="The path a posting takes, in five stages. Shared, once per posting: 01 Fetch (code): one call per board, unchanged postings skipped by SHA-256, never deletes, a failed fetch throws. 02 Filter (code): age, location and function before any paid call; 0 of 116 checked wanted roles hidden. 03 Extract (model): Claude Haiku, batched, closed vocabularies, once per posting for everyone. Per user, on demand: 04 Retrieve (code): vector search on your CV plus filters on the facts; only unscored postings reach a paid call. 05 Score and verify (model and code): Claude judges against a fixed rubric, then Correct() overrides it with 7 checks; checked against a hand-labelled golden set.">
  </picture>
</p>

1. **Retrieve (code).** Vector search shortlists postings that could plausibly fit. Similarity is never shown as a score.
2. **Judge (Claude Haiku 4.5).** Up to five postings per call, each scored on its own against a fixed rubric: technical fit (35) and engineering execution (30), out of 100. Pace is described but not scored, since whether a pace suits someone is personal. Each part comes with a one-sentence reason. Scoring stays on Haiku 4.5 because, replayed on the same stored prompts, Haiku 5.5 scored lower and less consistently.
3. **Check (code, `Correct()`).** The server works out which of the posting's required technologies the CV lacks, and caps the core-stack score when many are missing. It flags any skill the reasons credit to the candidate that the CV doesn't support. It drops a part the posting gives no evidence for, and it sets the verdict from the score's band, never from the model's own verdict.

The same rule covers résumés: one that states a figure the CV never stated is blocked before it reaches an employer. An eval harness runs hand-labelled roles through the real API and checks each part of the score, with the same answers on every run. A test suite proves one user can never read another's data, enforced by the type system rather than by care.

## Decisions and trade-offs

| Decision | Why | Trade-off accepted |
|---|---|---|
| **Score on demand**, not at ingest | a score is about one person, so only what someone looks at costs anything | a new user's first matches take a moment to score |
| **One API is the only Claude caller** | one key, one prompt config, one set of rate limits; the ingest asks the API instead of holding a key | the ingest depends on the API being up for its Claude reads |
| **A separate service only with a reason** | a different runtime (the scraper is Python), a different rhythm (the daily ingest), or a failure that must not spread (the applier's browser); everything else is a module in the API | the API is a large service, kept in order by its own layers and tests |
| **The ingest's queue is a table, not a broker** | one row per board per day, claimed atomically with a lease that runs out if the ingest dies, so a crash or deploy resumes where it stopped; that is all a queue would add at 264 boards a day | it suits one worker and hundreds of jobs a day, not thousands a second; RabbitMQ did this job until 2026-11-12 |
| **Vector search inside MongoDB Atlas**, not a separate vector database | one database to run; it shortlists, it never scores | tied to Atlas |

## Running in production

- **Host:** one Hetzner VPS, Docker Compose, Caddy with automatic TLS
- **Deploy:** merging to `main` rebuilds and redeploys only the service that changed
- **Checks:** backend and frontend tests on every pull request
- **Watch:** logs in Grafana and Loki, health alerts on Telegram

## Status

**Next:** more job-board sources, paid tiers, and email and passkey sign-in.

**Source:** the code is private. This repository describes how NextRole is built; the product runs at [nextrole.cloud](https://nextrole.cloud), and [How it's built](https://nextrole.cloud/about) goes deeper.
