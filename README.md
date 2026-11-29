<div align="center">
  <img src="./assets/readme/aaragate-mark.svg" width="64" height="64" alt="AARAGATE arch-and-ascent mark" />
  <h1>AARAGATE</h1>
  <p><strong>Turn what you study into what you can solve.</strong></p>
  <p>An AI-assisted study workspace for GATE aspirants: bring your material, build a practice set, and learn from every attempt.</p>
  <p>
    <a href="https://aaragate.onrender.com/"><strong>Open AARAGATE ↗</strong></a>
    &nbsp;·&nbsp;
    <a href="#how-it-works">How it works</a>
    &nbsp;·&nbsp;
    <a href="#run-it-locally">Run it locally</a>
  </p>
  <p>
    <a href="https://github.com/Crusty-chirayu/AARAGATE/actions/workflows/ci.yml"><img src="https://github.com/Crusty-chirayu/AARAGATE/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI workflow status" /></a>
    <img src="https://img.shields.io/badge/Next.js-16-111315?logo=nextdotjs&logoColor=white" alt="Next.js 16" />
    <img src="https://img.shields.io/badge/React-19-111315?logo=react&logoColor=61DAFB" alt="React 19" />
    <img src="https://img.shields.io/badge/TypeScript-5-111315?logo=typescript&logoColor=3178C6" alt="TypeScript 5" />
    <img src="https://img.shields.io/badge/Supabase-backend-111315?logo=supabase&logoColor=3ECF8E" alt="Supabase backend" />
  </p>
</div>

<p align="center">
  <img src="./assets/readme/study-loop.svg" width="100%" alt="Conceptual illustration of study material moving through text extraction and question validation into a practice set for review; not a product screenshot." />
</p>

<p align="center"><sub>Bring a source. Practise with intent. Review the reasoning. The illustration above is a workflow concept, not a screenshot.</sub></p>

> AARAGATE is an independent study tool. AI-generated practice is a learning aid, not an official GATE question or a guarantee of factual correctness. Verify answers against trusted material.

## Contents

- [What AARAGATE does](#what-aaragate-does)
- [The study loop](#the-study-loop)
- [How it works](#how-it-works)
- [Question quality and scoring](#question-quality-and-scoring)
- [Security and data boundaries](#security-and-data-boundaries)
- [Technology](#technology)
- [Run it locally](#run-it-locally)
- [Checks](#checks)
- [Project map](#project-map)
- [Known boundaries](#known-boundaries)
- [Contributing and license](#contributing-and-license)

## What AARAGATE does

Preparation often spans scattered notes, PDFs, practice questions, and score sheets. AARAGATE brings those parts into one study loop: keep your conversations and material together, turn a topic or your own document into practice, then review the result and the worked explanations.

It is built to support a student's own study process—not to replace course material, claim exam authority, or make decisions about a learner's future.

## The study loop

| 01 · Learn | 02 · Practise | 03 · Review |
|---|---|---|
| Ask the AI study assistant in a private conversation or study room. Upload a PDF and inspect its extracted text. | Generate a topic-based or document-grounded practice set with MCQ, MSQ, and NAT questions. | Submit answers, inspect the score and per-question explanations, then use attempt history and analysis to spot patterns. |

### A closer look

- **Study conversations:** one-to-one chats and shared rooms, with streaming AI replies and support for study attachments.
- **Your PDFs:** upload a private PDF, follow its processing status, and view the text that could be extracted.
- **Practice generation:** choose a branch, subject, topic, difficulty, and question mix; optionally ground generation in a ready document.
- **A real review loop:** continue an attempt, submit it, inspect each verdict and explanation, and revisit previous attempts.

## How it works

### From PDF to practice

PDFs are stored in a private Supabase bucket. The authenticated document processor extracts selectable text into page-labelled chunks. A ready document can be read in the app and selected as context for grounded practice.

```mermaid
flowchart LR
    A["Upload PDF"] --> B["Private storage"]
    B --> C["Authenticated processing"]
    C --> D["Extract selectable text"]
    D --> E["Page-labelled chunks"]
    E --> F["Read or use as practice context"]
```

### Application architecture

```mermaid
flowchart LR
    Student["Student"]
    Browser["Next.js app<br/>React + TypeScript"]
    Auth["Supabase Auth"]
    Data["Postgres<br/>row-level security"]
    Files["Private PDF storage"]
    Edge["Supabase Edge Functions<br/>Deno"]
    Models["Configured AI provider"]

    Student --> Browser
    Browser <-->|"Sign in / session"| Auth
    Browser <-->|"User-scoped data"| Data
    Browser <-->|"Upload / read own PDFs"| Files
    Browser -->|"Authenticated requests"| Edge
    Edge -->|"Verify caller and access data"| Auth
    Edge <-->|"Process documents / persist attempts"| Data
    Edge <-->|"Read owned source files"| Files
    Edge <-->|"Chat and question generation"| Models
```

The browser handles the product UI. Supabase Auth identifies the student; database policies scope access to user-owned data. Edge Functions handle provider-backed work and server-owned quiz operations. Provider credentials belong in Supabase's server-side secret configuration, never in the browser bundle.

## Question quality and scoring

Model output is treated as untrusted input. A generated question must satisfy the application's structured question contract: supported type, valid options and answer keys for MCQ/MSQ, valid numeric ranges for NAT, and mechanical semantic checks such as answer/explanation consistency where the pattern is verifiable. For document-grounded practice, quoted evidence must match the selected source. Invalid output is rejected with reasons rather than silently coerced into a plausible-looking question. Generation permits one corrective retry; it is bounded, not an open-ended loop.

```mermaid
flowchart TD
    Request["Topic or selected document"] --> Generate["AI provider generates candidates"]
    Generate --> Parse["Parse structured response"]
    Parse --> Contract["Check question type, options, key, and numeric range"]
    Contract --> Semantics["Check internal consistency and source evidence"]
    Semantics --> Decision{"Enough usable questions?"}
    Decision -->|"Yes"| Persist["Persist validated candidates"]
    Decision -->|"No, first pass"| Retry["One corrective retry with rejection reasons"]
    Retry --> Generate
    Decision -->|"Still short or unusable"| Outcome["Keep only valid candidates and report a shortfall, or return an error"]
```

These checks establish structure and internal consistency—not that an AI-generated answer is factually correct. Review the explanation and confirm important material against a trusted source.

| Type | Correct | Incorrect | Unanswered |
|---|---:|---:|---:|
| MCQ | Awarded marks | One-third mark penalty | 0 |
| MSQ | Awarded marks for an exact set match | 0 | 0 |
| NAT | Awarded marks when within the inclusive accepted range | 0 | 0 |

In Supabase-backed mode, the answer key is kept server-side while a paper is in progress; submission is evaluated against that stored paper. The no-backend demo mode is an interactive preview and does not provide the same server-side boundary.

## Security and data boundaries

- **Authentication:** application routes require a signed-in profile; AI and document-processing Edge Function requests verify the caller's Supabase session.
- **Private documents:** document rows, extracted chunks, and stored PDFs are owner-scoped. The documents bucket is private.
- **Answer keys:** in Supabase mode, generated papers are persisted server-side, and scoring happens through the database-backed submission flow.
- **Provider secrets:** model API keys are read by server-side Edge Functions. Do not put them in `NEXT_PUBLIC_*` variables or commit them.
- **Moderation:** AI chat checks user input and generated replies; when an external moderation service is configured, its failure is handled fail-closed.

## Technology

| Layer | Technologies |
|---|---|
| Web application | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| Product UI | Framer Motion, Lucide, React Markdown |
| Backend | Supabase Auth, PostgreSQL, Row Level Security, Storage, Realtime, Edge Functions |
| Edge runtime | Deno |
| Model providers | OpenRouter, Groq, Cerebras, and Gemini through an OpenAI-compatible provider layer |
| Quality checks | Vitest, Playwright, ESLint, TypeScript, Deno tests |

## Run it locally

### Prerequisites

- Node.js and npm
- For Edge Function checks: Deno
- A Supabase project and a server-side model provider key only if you want to exercise the live backend

```bash
git clone https://github.com/Crusty-chirayu/AARAGATE.git
cd AARAGATE
npm ci
```

To explore the UI without a backend, start in demo mode:

```bash
npm run dev
```

With no valid Supabase frontend settings, the app uses local demo data, a sample practice bank, and a simulated assistant. For the Supabase-backed app, copy [.env.example](./.env.example) to `.env.local` and fill in the public project settings:

```powershell
Copy-Item .env.example .env.local
```

Or, in a Unix-like shell:

```bash
cp .env.example .env.local
```

| Variable | Where | Purpose |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | `.env.local` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | `.env.local` | Public Supabase client key |
| `AI_PROVIDER` | Supabase Function secrets, optional | Provider selection: `openrouter` (default), `groq`, `cerebras`, or `gemini` |
| `OPENROUTER_API_KEY`, `GROQ_API_KEY`, `CEREBRAS_API_KEY`, `GEMINI_API_KEY` | Supabase Function secrets | Set the key for the selected provider; never expose it to the client |
| `AI_MODEL`, `AI_PRACTICE_MODEL` | Supabase Function secrets, optional | Override the chat or practice model |

The [`.env.example`](./.env.example) file includes configuration notes. Configure Edge Function secrets in Supabase, not in `.env.local`. Do not commit local environment files.

The deployed app is available at **[aaragate.onrender.com](https://aaragate.onrender.com/)**. The host may show a startup screen while the service wakes.

## Checks

Run the checks relevant to your change:

```bash
npx tsc --noEmit
npm run lint
npm test
npm run test:a11y
npm run test:contrast
npm run test:e2e:install
npm run test:e2e
npm run test:edge
npm run build
```

`npm run test:e2e:install` installs the Playwright Chromium browser. `npm run test:edge` requires Deno. The [CI workflow](./.github/workflows/ci.yml) runs type checking, lint, unit tests, contrast checks, a production build, Playwright, and selected Deno Edge Function checks. These commands describe available checks; they are not a claim that every external service or production integration has been live-tested.

## Project map

```text
src/
  app/                 Public pages and signed-in study routes
  components/          Chat, practice, navigation, and shared UI
  lib/                 Study, quiz, data-access, and Supabase logic
supabase/
  functions/           Authenticated server-side workflows
  migrations/          Database schema and policy changes
tests/                 Unit and integration coverage
e2e/                   Playwright browser tests
scripts/               Local validation and maintenance scripts
```

## Known boundaries

- PDF uploads are limited to 10 MB and 200 pages. Extraction reads selectable text; scanned/image-only pages are not OCR'd. A document with pages that have no extractable text is marked incomplete.
- AI-generated practice may contain factual errors even when its structure and reasoning checks pass. Confirm important answers independently.
- Demo mode uses local demo data, a sample practice bank, and a simulated assistant; it is not a substitute for configuring Supabase and an AI provider.
- AARAGATE is an independent study project and is not affiliated with or endorsed by GATE or an exam authority.

## Contributing and license

Found an issue or have an improvement? Open a [GitHub issue](https://github.com/Crusty-chirayu/AARAGATE/issues) or submit a pull request with a concise description and relevant checks.

There is currently no `LICENSE` file in this repository; no open-source license is stated.

<div align="center">
  <br />
  <img src="./assets/readme/aaragate-mark.svg" width="36" height="36" alt="" />
  <p><strong>Study from your sources. Practise with intention.</strong></p>
  <p><a href="https://aaragate.onrender.com/">Open AARAGATE</a> · <a href="https://github.com/Crusty-chirayu/AARAGATE">Explore the repository</a></p>
</div>
