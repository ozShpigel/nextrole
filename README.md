<div align="center">
  <a href="https://nextrole.cloud">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/images/logo-dark.png">
      <img alt="NextRole" src="docs/images/logo-light.png" width="300">
    </picture>
  </a>
</div>

<div align="center">
  <h3>Your job search, run by AI and checked by code.</h3>
</div>

<p align="center">
  Built and run solo by <b>Oz Shpigel</b>, Backend &amp; DevOps developer · <a href="https://www.linkedin.com/in/ozshpigel">LinkedIn</a>
</p>

<p align="center">
  <a href="https://nextrole.cloud"><img src="https://img.shields.io/badge/Live-nextrole.cloud-000000?style=for-the-badge&labelColor=000000&color=1f2328" alt="Live: nextrole.cloud"></a>
  <a href="https://nextrole.cloud/about"><img src="https://img.shields.io/badge/How_it%27s_built-1f2328?style=for-the-badge" alt="How it's built"></a>
  <a href="https://www.linkedin.com/in/ozshpigel"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/.NET_10-1f2328?style=flat-square&logo=dotnet&logoColor=white" alt=".NET 10">
  <img src="https://img.shields.io/badge/React_19-1f2328?style=flat-square&logo=react&logoColor=61DAFB" alt="React 19">
  <img src="https://img.shields.io/badge/MongoDB_Atlas-1f2328?style=flat-square&logo=mongodb&logoColor=47A248" alt="MongoDB Atlas">
  <img src="https://img.shields.io/badge/Claude-1f2328?style=flat-square&logo=claude&logoColor=D97757" alt="Claude">
  <img src="https://img.shields.io/badge/MCP-1f2328?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP">
  <img src="https://img.shields.io/badge/Docker-1f2328?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker">
</p>

<p align="center">
  <a href="#what-it-does">What it does</a> ·
  <a href="#use-nextrole-from-claude">Claude connector</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#how-a-score-is-made">How a score is made</a> ·
  <a href="#decisions-and-trade-offs">Decisions</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/demo-dark.svg">
    <img src="docs/images/demo-light.svg" width="860" alt="NextRole demo: a candidate's Matches, ranked with scores; a tailored résumé is written and every claim checked against her CV; Apply moves through Preparing, Waiting, Applying and Applied; the employer replies to the application's own inbox and the status moves to Interview.">
  </picture>
</p>

## What it does

- **Get matches.** Jobs from 600+ company boards, ranked for your CV, each with its reasons.
- **Get a résumé per job.** Tailored, and blocked if it claims anything your CV can't back.
- **Apply in one click.** Sent in the background; Cancel until it starts.
- **Track replies.** Each application has its own inbox, and replies move its status.
- **Use it from Claude.** Paste a job link in Claude, get your résumé back.
- **Prepare.** Interview questions and mock interviews for each role.

## Use NextRole from Claude

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/claude-dark.svg">
    <img src="docs/images/claude-light.svg" width="680" alt="NextRole in a Claude chat: the user asks Claude to tailor their resume for a job link; Claude uses NextRole's tailor_resume tool and answers with the match score, a PDF link to the checked résumé, and the job on the NextRole Dashboard.">
  </picture>
</p>

1. In Claude, add the connector `https://nextrole.cloud/mcp` and sign in once.
2. Ask: *"Tailor my resume for this job"*, with a link or the job's text.
3. Get the match score, the résumé and a PDF link. The job also lands on your Dashboard.

**How it's built:**

- **MCP server:** inside the API, on the official C# SDK.
- **Own OAuth 2.1:** PKCE, 1-hour tokens, rotating refresh tokens, a 90-day cap.
- **Same rules as the app:** same résumé checks, same daily allowance.

## Architecture

Five services on one Hetzner server. Only the API calls Claude.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/flow-architecture-dark.svg">
    <img src="docs/images/flow-architecture-light.svg" width="900" alt="NextRole architecture as a workflow. Every morning the ingest reads 600+ company job boards, LinkedIn through the scraper, and stores the postings in MongoDB Atlas, sending each new one to the API for Claude to read. You reach the API through the web app; a Claude chat reaches it through /mcp with NextRole's own OAuth. The API is the only Claude caller, and uses Voyage for embeddings; it stores scores in Atlas and has the applier fill an employer's application form. Employers' replies to each application's own address come back through an Email Worker on Cloudflare. The ingest, scraper, web app, API and applier run on one Hetzner server.">
  </picture>
</p>

- **Every morning:** read 600+ job boards and LinkedIn into one shared pool. Claude reads each new posting once.
- **When you open Matches:** vector search, then Claude scores only the jobs you've never had scored.
- **When you apply:** a checked résumé, sent by the server (Greenhouse) or filled by the Chrome extension (Comeet, Lever). Replies come to the job's own address.

<details>
<summary><b>More on each part</b></summary>
<br>

**The ingest** works through the boards one at a time. It fetches the whole board, skips postings whose text hasn't changed, embeds the new ones and stores them. It records each board's progress in a table in MongoDB, so after a crash or a deploy it picks up where it stopped. LinkedIn is read through the **scraper**, the one Python piece.

**Matching** starts from the structured profile Claude read from the CV at upload. The vector search is narrowed to the user's countries and kinds of work before anything is scored.

**The applier** (Playwright) fills and submits Greenhouse forms. Comeet's and Lever's forms carry captchas a server browser can't pass, so the extension fills them and the user clicks Submit. Employers' replies reach the API through a Cloudflare Email Worker.

**How the parts talk:** over HTTP, through the API. The applier and the scraper are called by the API and the ingest, never by the browser. Claude reaches NextRole the same way, through the API's `/mcp`, with a token from NextRole's own sign-in.

**Stack:** .NET 10 · React 19 · MongoDB Atlas with vector search · Claude Haiku 4.5, Haiku 5.5 and Sonnet 5 · Voyage embeddings · MCP and OAuth 2.1 · Playwright · Docker Compose on Hetzner · Caddy

</details>

## How a score is made

Claude judges. Code checks it before you see it.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/flow-score-dark.svg">
    <img src="docs/images/flow-score-light.svg" width="900" alt="How a score is made, as a workflow. Once per posting, for everyone: fetch the board, filter by age, location and function in code, and have Claude Haiku extract the posting's facts. Per user, when they open Matches: retrieve with vector search in MongoDB Atlas, have Claude Haiku 4.5 judge against a fixed rubric, then check it in code. The check sets the verdict from the score band, caps the score when core technologies are missing, and flags any skill the reasons claim that the CV doesn't back.">
  </picture>
</p>

- **Judge:** Claude Haiku 4.5 scores your technical fit, 0–100, with a reason for each part.
- **Check:** code (`Correct()`) caps the score when core skills are missing, flags any skill your CV doesn't back, and sets the verdict from the number.
- **Résumés:** blocked if they state a figure your CV never stated.
- **Tested:** hand-labelled evals, and a test suite proving one user can't read another's data.

<details>
<summary><b>Why these choices</b></summary>
<br>

AI is confident even when it's wrong, and a wrong match looks exactly like a right one, so the model's answer is never shown as it came back.

Scoring stays on Haiku 4.5 because, replayed on the same stored prompts, Haiku 5.5 scored lower and less consistently. Each posting is scored on its own call: five in one call took about 45 seconds, one takes about 10, and scored alone they came out no less consistent.

How the team works and its pace are described but not scored, since whether they suit someone is personal.

</details>

## Decisions and trade-offs

| Decision | Why | Trade-off |
|---|---|---|
| **Score on demand**, not at ingest | you pay only for what someone looks at | first matches take a moment |
| **Only the API calls Claude** | one key, one config, one set of limits | the ingest needs the API up |
| **A new service only with a reason** | a different language, schedule, or a risk that must stay contained | the API is big |
| **A table as the queue, not a broker** | resumes after a crash; enough for 600+ boards a day | one worker, not thousands per second |
| **Vector search inside Atlas** | one database to run | tied to Atlas |

## Running in production

- **Host:** one Hetzner VPS, Docker Compose, Caddy with automatic TLS
- **Deploy:** merging to `main` rebuilds and redeploys only the service that changed
- **Checks:** backend and frontend tests on every pull request
- **Watch:** logs in Grafana and Loki, health alerts on Telegram

## Status

**Next:** more job-board sources, and email and passkey sign-in.

**Source:** the code is private. This repository describes how NextRole is built; the product runs at [nextrole.cloud](https://nextrole.cloud), and [How it's built](https://nextrole.cloud/about) goes deeper.

<br>

<div align="center">
  <a href="https://nextrole.cloud">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/images/logo-dark.png">
      <img alt="NextRole" src="docs/images/logo-light.png" width="140">
    </picture>
  </a>
  <p>Built and run by Oz Shpigel · <a href="https://nextrole.cloud">nextrole.cloud</a> · <a href="https://www.linkedin.com/in/ozshpigel">LinkedIn</a></p>
</div>
