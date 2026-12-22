<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/masthead-m-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/masthead-m-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/masthead-dark.svg">
  <img alt="Krish Sharma. I build AI systems end to end: retrieval, memory, ML services, and the interfaces around them." src="assets/masthead-light.svg" width="100%">
</picture>

<sub>[LinkedIn](https://www.linkedin.com/in/krish-sharma-a4272b238/) &nbsp;·&nbsp; [Email](mailto:krishnasharmabcgp9@gmail.com) &nbsp;·&nbsp; Open to software engineering and AI/ML internships</sub>

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/01-verity-m-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/01-verity-m-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/01-verity-dark.svg">
  <img alt="Verity architecture. Knowledge is chunked, embedded into Chroma and indexed with BM25. A chat query runs dense and BM25 search, fuses the results with reciprocal rank fusion, and a Mistral model writes a grounded, cited answer or escalates to a human ticket." src="assets/01-verity-light.svg" width="100%">
</picture>

**[Verity](https://github.com/Krish00711/verity-knows-support)** answers customer questions from a company's own knowledge base. Dense and BM25 retrieval are fused with reciprocal rank fusion, retrieval is scoped per company, and answers that the knowledge can't support are escalated into a ticket. FastAPI, React, Supabase. Internship project.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/02-memage-m-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/02-memage-m-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/02-memage-dark.svg">
  <img alt="MemAge architecture. Extraction produces candidate facts. A selective memory controller scores each one on importance, temporal validity, contradiction and storage pressure, and an ordered policy returns ADD, UPDATE, DELETE or NOOP before the tiered store and two-stage retrieval." src="assets/02-memage-light.svg" width="100%">
</picture>

**[MemAge](https://github.com/Krish00711/MemAge)** is a team project for an AI course on long-term memory for LLM agents. I built the selective memory controller (four scoring signals and an ordered ADD / UPDATE / DELETE / NOOP policy) and the LLM client. [@AryanSanjai](https://github.com/AryanSanjai) built extraction and the tiered store, [@AdarshSharma06](https://github.com/AdarshSharma06) built retrieval and the evaluation harness.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/03-the-covers-m-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/03-the-covers-m-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/03-the-covers-dark.svg">
  <img alt="The Covers architecture. A React client calls an Express API backed by MongoDB. A Flask service serves an XGBoost match predictor, a gradient boosting score model, player similarity and a weighted XI optimizer. A Groq-hosted LLM analyst is given context from the database. CricAPI supplies live scores." src="assets/03-the-covers-light.svg" width="100%">
</picture>

**[The Covers](https://github.com/Krish00711/The-Covers)** is a Test cricket platform: seeded match history, predictions from a separate Flask ML service (two trained models, two algorithmic ones), and an LLM analyst whose answers are grounded in the database. [Live](https://the-covers.vercel.app).

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/04-edge-m-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/04-edge-m-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/04-edge-dark.svg">
  <img alt="E.D.G.E architecture. An Expo React Native app with student, mentor and admin screens calls an Express API with MongoDB. The API calls a Flask service that scores 24 signals with a RandomForest and XGBoost ensemble and returns a low, moderate or high burnout risk with probabilities." src="assets/04-edge-light.svg" width="100%">
</picture>

**[E.D.G.E](https://github.com/Krish00711/E.D.G.E---Native)** (Early Detection & Guidance Engine) is a mobile student-wellbeing app with student, mentor and admin roles, backed by an Express API and an ML service that predicts burnout risk from 24 signals. The model scores 89.2% on a held-out split of a public Kaggle dataset; about half of its input features are derived from other columns, so this is a system-design demonstration, not a validated clinical or institutional tool. A [web version](https://github.com/Krish00711/E.D.G.E) also exists.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/05-gestalt-m-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/05-gestalt-m-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/05-gestalt-dark.svg">
  <img alt="GestALT architecture. A learner edits a flawed interface. A deterministic perception engine scores contrast, touch-target size and hierarchy from 0 to 100 and returns issues and suggestions. A rule-based in-browser mentor, gamification and local storage respond." src="assets/05-gestalt-light.svg" width="100%">
</picture>

**[GestALT](https://github.com/Krish00711/Gestalt)** teaches UI/UX by letting you fix flawed interfaces. A deterministic engine computes WCAG contrast, Fitts-style target size and visual hierarchy, so feedback is a calculation, not an opinion. Runs entirely in the browser.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/footprint-m-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/footprint-m-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/footprint-dark.svg">
  <img alt="Bar chart of non-blank source lines by language for the five systems: Verity 6,788; MemAge 17,824; The Covers 12,543; E.D.G.E 20,176; GestALT 25,048." src="assets/footprint-light.svg" width="100%">
</picture>

<sub>The chart above is generated from the repositories by a [scheduled workflow](.github/workflows/footprint.yml), not edited by hand.</sub>

### Also built

| Project | What it is |
|---|---|
| [DomeLink](https://github.com/Krish00711/DomeLink) | Full-stack marketplace connecting homeowners with architects. React, TypeScript, Express, MongoDB, React Three Fiber. |
| [Aethra](https://github.com/Krish00711/Aethra) | Fitness platform monorepo: Expo React Native app, Express and MongoDB backend, FastAPI AI service (scaffold). |
| [BhoomiSense](https://github.com/Krish00711/BhoomiSense) | Hackathon agriculture dashboard: scroll-driven satellite map, advisories from NASA POWER and Sentinel-2 NDVI data. React, GSAP, Leaflet. |

<details>
<summary>Text version of the diagrams</summary>

- **Verity:** upload, chunk (Markdown headers, then 700 characters with 100 overlap), embed with `mistral-embed`, store in Chroma and a BM25 index. Query: dense top 12 and BM25 top 12, reciprocal rank fusion (k=60), top 5 chunks, `open-mistral-nemo`, then a cited answer or an escalation ticket.
- **MemAge:** extraction, controller, tiered store (STM 20, MTM 100, LTM unbounded), two-stage retrieval. The controller scores importance, temporal validity, contradiction and storage pressure, then applies ordered rules to return ADD, UPDATE, DELETE or NOOP.
- **The Covers:** React client, Express API (30 routes, JWT, rate limiting) over MongoDB, a Flask ML service (XGBoost match model, gradient boosting score model, cosine player similarity, weighted XI optimizer), CricAPI live scores, and a Groq `llama-3.3-70b` analyst.
- **E.D.G.E:** Expo React Native app (23 screens, 3 roles), Express API (202 handlers, JWT, roles, sockets), MongoDB (29 models), Flask `/predict` service running a RandomForest + XGBoost soft-voting ensemble over 24 features.
- **GestALT:** React and TypeScript app, 27 routes, deterministic perception engine, rule-based mentor, XP and badge system, progress in localStorage.

</details>
