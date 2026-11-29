<div align="center">
  <img src="./assets/readme/aaragate-mark.svg" width="72" height="72" alt="AARAGATE arch-and-ascent mark" />
  <h1>AARAGATE</h1>
  <p><strong>From technical material to rigorous GATE mastery.</strong></p>
  <p>A focused study workspace for learning from your sources, practising with intent, and understanding every attempt.</p>
  <p>
    <a href="https://aaragate.onrender.com/"><strong>Open AARAGATE</strong></a>
    &nbsp;·&nbsp;
    <a href="#workflows-in-motion">Explore the workflows</a>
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

> **A note on AI:** generated questions and explanations can be wrong. Validation checks structure and selected-source evidence; they do not prove that an answer is factually correct. Use AARAGATE as a study aid and verify important material against trusted references.

## What AARAGATE is

AARAGATE brings study conversations, source material, practice attempts, and review into one workspace. Ask for help with a concept, work from a topic or selected PDF, answer MCQ/MSQ/NAT questions, then inspect the score and explanations.

This repository contains both a local demo path and Supabase-backed flows. Features that require authentication, storage, database functions, or an AI provider need those services configured; a demo preview is not a production session or a security boundary.

| Study mode | What it is for |
|---|---|
| **Private tutor** | Stream a study conversation, ask for a derivation, or attach study material. |
| **Shared study rooms** | Bring a batch together with member roles, presence, reactions, and room-level AI controls. |
| **Source-based study** | Upload a private PDF, inspect extracted pages, and use selected text as practice context. |
| **Practice and review** | Work MCQ/MSQ/NAT sets, submit an attempt, and inspect its marks and explanations. |

## The study loop

<p align="center">
  <img src="./assets/readme/animations/study-loop.gif" width="100%" alt="Animated four-step study loop: bring a source, extract context, build validated practice, then review the attempt." />
</p>

<p align="center"><sub>If animation is unavailable, <a href="./assets/readme/study-loop.svg">open the static workflow illustration</a>. The <a href="./assets/readme/animations.html">editable HTML animation source</a> is included with the README assets.</sub></p>

## Workflows in motion

Each loop below illustrates a real application flow. These are original workflow diagrams, not recordings of a user's account.

### 1 · Your document, your context

<p align="center">
  <img src="./assets/readme/animations/document-flow.gif" width="100%" alt="Animated document workflow: upload a private PDF, verify access and limits, extract selectable text, and read page-labelled context." />
</p>

<p align="center"><sub><a href="./assets/readme/pdf-ingestion.svg">Static PDF workflow SVG</a> · PDF size and page limits apply; scanned pages are not OCR'd.</sub></p>

PDFs use private storage and authenticated processing. Extracted text keeps page references so a document can be read in the app or selected as practice context. A page without selectable text is reported as incomplete rather than silently treated as understood.

### 2 · Validate before a question becomes practice

<p align="center">
  <img src="./assets/readme/animations/question-checks.gif" width="100%" alt="Animated question checks: treat model output as untrusted, validate its type and answer structure, check available source evidence, and keep only valid items." />
</p>

<p align="center"><sub><a href="./assets/readme/question-quality.svg">Static question-validation SVG</a></sub></p>

Question candidates are checked against the supported MCQ, MSQ, and NAT shapes, including options, answer keys, and numeric ranges. When a document is selected, quoted source evidence is checked against its text. Invalid output can receive one corrective retry; validation still cannot guarantee factual correctness.

### 3 · Study together, on your terms

<p align="center">
  <img src="./assets/readme/animations/study-room.gif" width="100%" alt="Animated collaborative study-room flow: join a shared room, discuss with peers, choose off, mention-only, or automatic AI assistance, then follow a streamed tutor explanation." />
</p>

<p align="center"><sub><a href="./assets/readme/study-room-flow.svg">Static study-room workflow SVG</a></sub></p>

Rooms support member roles, presence, reactions, a shared topic, and three AI postures: **off**, **mention-only**, and **automatic**. In mention-only mode, the tutor joins when someone calls it into the discussion.

### 4 · Attempt, submit, understand

<p align="center">
  <img src="./assets/readme/animations/scoring-review.gif" width="100%" alt="Animated assessment workflow: answer without seeing the key, submit responses for server-side scoring, then review the score and explanations." />
</p>

<p align="center"><sub><a href="./assets/readme/assessment-loop.svg">Static assessment workflow SVG</a></sub></p>

In Supabase-backed mode, the answer key stays server-side while a paper is in progress. Submitted responses are scored against the stored paper and the review shows per-question verdicts and explanations. The no-backend demo uses sample content and does not provide this server-side boundary.

| Question | Correct | Incorrect | Unanswered |
|---|---:|---:|---:|
| 1-mark MCQ | +1 mark | −1/3 mark | 0 |
| 2-mark MCQ | +2 marks | −2/3 mark | 0 |
| MSQ | Full marks for an exact match | 0; no partial credit | 0 |
| NAT | Full marks within the accepted range | 0 | 0 |

These are marking rules, not a rank or percentile prediction.

## Inside the product

<table>
  <tr>
    <td width="50%" align="center"><strong>Start with a clear study path</strong></td>
    <td width="50%" align="center"><strong>See the marking rules up front</strong></td>
  </tr>
  <tr>
    <td><img src="./assets/readme/screenshots/landing-hero.webp" width="100%" alt="Public AARAGATE landing page introduction, captured from the live site." /></td>
    <td><img src="./assets/readme/screenshots/scoring-rules.webp" width="100%" alt="Public AARAGATE scoring section showing MCQ, MSQ, and NAT marking examples." /></td>
  </tr>
</table>

<p align="center"><sub>These are captures of public pages, not fabricated product mockups. The app and its deployment may evolve independently.</sub></p>

## Architecture and data boundaries

<p align="center">
  <img src="./assets/readme/architecture.svg" width="100%" alt="Architecture diagram: the Next.js browser app connects to Supabase Auth, row-level secured Postgres, private storage, and authenticated Deno Edge Functions that call configured AI providers." />
</p>

The browser owns the interface, not provider credentials. Authenticated Edge Functions handle provider-backed work; Supabase Auth, database policies, private storage, and database functions enforce the backend data path.

<p align="center">
  <img src="./assets/readme/security-boundaries.svg" width="100%" alt="Three security boundaries: verify signed-in identity, scope rows and files to their owner or room, and keep provider credentials and quiz answer keys on the server." />
</p>

Security properties depend on using the configured Supabase-backed path. Do not put model-provider keys in `NEXT_PUBLIC_*` variables or commit them.

## Technology

| Area | Stack |
|---|---|
| Web app | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| Interface | Framer Motion, Lucide, React Markdown |
| Backend | Supabase Auth, PostgreSQL, Row Level Security, Storage, Realtime, Edge Functions |
| Edge runtime | Deno |
| AI providers | OpenRouter, Groq, Cerebras, and Gemini through a provider adapter |
| Quality checks | Vitest, Playwright, ESLint, TypeScript, Deno tests |

## Run it locally

### Requirements

- Node.js and npm
- Deno for Edge Function tests
- A Supabase project and a server-side model-provider key to exercise backend-backed AI flows

```bash
git clone https://github.com/Crusty-chirayu/AARAGATE.git
cd AARAGATE
npm ci
npm run dev
```

The app can run in local demo mode without Supabase credentials. Demo content and simulated AI are for exploring the UI only.

To configure Supabase, copy the example file and set the public client values:

```powershell
Copy-Item .env.example .env.local
```

Or, in a Unix-like shell:

```bash
cp .env.example .env.local
```

| Setting | Location | Purpose |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | `.env.local` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | `.env.local` | Public Supabase client key |
| `AI_PROVIDER` | Supabase Function secrets | `openrouter` (default), `groq`, `cerebras`, or `gemini` |
| `OPENROUTER_API_KEY`, `GROQ_API_KEY`, `CEREBRAS_API_KEY`, `GEMINI_API_KEY` | Supabase Function secrets | Credential for the selected provider |
| `AI_MODEL`, `AI_PRACTICE_MODEL` | Supabase Function secrets | Optional chat and practice model overrides |

Provider credentials belong in Supabase Function secrets, not `.env.local` or the browser bundle. See [`.env.example`](./.env.example) for setup notes.

## Checks

Run the checks relevant to your change:

```bash
npx tsc --noEmit
npm run lint
npm test
npm run test:a11y
npm run test:contrast
npm run test:e2e
npm run test:edge
npm run build
```

`npm run test:edge` requires Deno. Playwright may need its browser installed with `npm run test:e2e:install`. The [CI workflow](./.github/workflows/ci.yml) runs the repository's configured checks; listing a command here is not a claim that it has been run against every external service.

## Project map

```text
src/
  app/                 Landing pages, auth, and study workspace routes
  components/          Study UI, landing sections, and shared components
  lib/                 Practice validation, scoring, data access, and Supabase clients
supabase/
  functions/           Authenticated server-side workflows
  migrations/          Database schema, functions, and policies
tests/                 Unit, accessibility, and integration tests
e2e/                   Playwright browser tests
assets/readme/         Original README diagrams, screenshots, and animations
```

## Boundaries worth knowing

- PDF extraction reads selectable text; it does not OCR scans. Uploads are limited to 10 MB and 200 pages.
- AI output can be inaccurate even when it passes schema and source-evidence checks. Verify important material independently.
- Demo mode uses local sample content and simulated AI; it is not equivalent to a configured Supabase deployment.
- AARAGATE is an independent study project and is not affiliated with or endorsed by GATE or an exam authority.
- Deployment availability and feature rollout can differ from the code in this repository.

## Contributing and license

Found a problem or have an improvement? Open a [GitHub issue](https://github.com/Crusty-chirayu/AARAGATE/issues) or submit a pull request with a concise description and the checks you ran.

There is currently no `LICENSE` file in this repository, so no open-source license is stated.

<div align="center">
  <img src="./assets/readme/aaragate-mark.svg" width="40" height="40" alt="" />
  <p><strong>Study from your sources. Practise with intention.</strong></p>
  <p><a href="https://aaragate.onrender.com/">Open AARAGATE</a> · <a href="https://github.com/Crusty-chirayu/AARAGATE">Explore the repository</a></p>
</div>
