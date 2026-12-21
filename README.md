<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="Arun Kumar — AI Systems Engineer. Model confidence is not evidence." src="./assets/hero-light.svg" width="100%" />
</picture>

<br />

I build AI systems that stay inspectable in production — persistent memory, grounded retrieval, and deterministic verification around autonomous agents. My work starts from one constraint: *model confidence is not evidence*.

Integrated BSc + MSc in Software Engineering, Annamalai University.

---

## 01 · Selected Systems

### 01 · [ContextOS](https://github.com/arubara2021/contextos)

*Persistent, decaying memory for AI assistants.* Documents and conversations are distilled once into a single CockroachDB core — relational state, `VECTOR(1024)` embeddings, and graph edges — then retrieved through **vector, lexical, and single-hop graph** signals under a **20-memory forgetting budget**. An injection gate screens untrusted text before storage, and multi-provider routing falls back across Google, Groq, SambaNova, Mistral, NVIDIA, Bedrock, and Ollama.

`TypeScript` `React 18` `Express` `CockroachDB` `AWS Bedrock` `Vercel` `GitHub Actions` · **[Live](https://contextos-frontend.vercel.app/)** · **[Source](https://github.com/arubara2021/contextos)**

### 02 · [CodeGuardian](https://github.com/arubara2021/CodeGuardian)

*Autonomous refactoring that refuses to certify itself.* Every change runs an **eleven-slot pipeline**: a native Rust code property graph computes the blast radius, characterization tests lock behavior, a Bubblewrap sandbox verifies the candidate with `pytest` and `mypy`, and three independent cross-family verifiers review the diff. Each decision is sealed into a **SHA-256 hash-chained audit log**. When a model's verdict disagrees with a deterministic tool, the tool wins. The current run reports **2,081+ passing tests** and **6/6 audit defects closed**.

`Python 3.12` `Rust` `LangGraph` `MCP` `Bubblewrap` `pytest` `mypy` `SHA-256` · **[Source](https://github.com/arubara2021/CodeGuardian)**

### 03 · [Athena](https://github.com/arubara2021/Athena)

*Autonomous research agent that turns a learning goal into a sourced curriculum.* A TAOR controller (Think-Act-Observe-Reflect) plans over a deterministic lower pipeline: parallel search across open platforms, an **eight-signal heuristic floor** before any model ranks a source, local **SQLite FTS5 + vector** hybrid retrieval, and concurrent multi-model consensus ranking with a judge fallback. When the corpus cannot support the goal, it refuses rather than fabricating an answer.

`Python` `SQLite FTS5 + vector` `Pydantic` `Typer` `httpx` `Rich` `Textual` · **[Source](https://github.com/arubara2021/Athena)**

### 04 · [RAG Engineering Playbook](https://github.com/arubara2021/rag-engineering-playbook)

*A nine-stage reference architecture for production RAG.* It separates ingestion, serving, and control: modality-aware parsing, reversible cleaning and injection stripping, parent-child and late chunking, hybrid dense + sparse retrieval with RRF, cross-encoder reranking, claim-level NLI verification, semantic caching, and signed rollouts with canary rollback. Published target guardrails: **<5 ms P50** cache lookup, **>98%** NLI claim faithfulness, **<60 s** automated rollback.

`Hybrid dense + sparse` `BM25 / SPLADE` `RRF` `Cross-encoder reranking` `NLI verification` `Semantic cache` `Canary rollouts` · **[Source](https://github.com/arubara2021/rag-engineering-playbook)**

### 05 · [CivicResolve](https://github.com/arubara2021/civicresolve)

*Evidence-verified civic grievance platform.* Google Gemini triages incoming reports; a ticket can only display `Resolved` after a **six-link forensic closure chain** passes deterministic checks, and every attempt is recorded in an append-only, hash-chained **Civic Asset Passport**. Honest field closures end up with a permanent, contestable record; fabricated ones fail the chain.

`Python` `FastAPI` `Google Gemini` `SQLAlchemy` `SQLite` `Next.js 16` `React` `Tailwind` `Docker` · **[Source](https://github.com/arubara2021/civicresolve)**

---

## 02 · Capabilities

- **RAG, Retrieval & Memory** — Hybrid dense + sparse retrieval (BM25 / SPLADE / FTS5), parent-child and late chunking, reciprocal rank fusion, cross-encoder reranking, claim-level NLI verification, knowledge graphs, semantic caching, Matryoshka truncation and 1-bit quantization, decaying bounded memory with provenance.
- **Agents & Orchestration** — Multi-agent orchestration, TAOR control loops, tool calling, structured outputs, multi-model consensus with judge fallback, independent cross-family verification. `LangGraph` `MCP` `Pydantic` `OpenAI SDK` `Anthropic SDK`.
- **AI Application Integration** — `FastAPI` `Next.js 16` `React 18 / 19` `Express` `Vercel AI SDK` `SSE streaming` `Tailwind` `React Flow` `Dagre` `SQLAlchemy` `Dexie / IndexedDB` `Zod`.
- **Workflow Automation** — GitHub Actions cron and upload-triggered workers, queue-driven ingestion, scheduled decay passes, APScheduler jobs, human-in-the-loop interrupts and clarification gates.
- **Verification & Evals** — Evaluation harnesses, golden-set recall gates, `pytest` / `Jest` suites, characterization tests, deterministic veto gates, Bubblewrap sandboxing, native Rust code property graph (tree-sitter), SHA-256 hash-chained audit logs, canary rollback, `LangSmith` tracing.
- **Model Layer** — `Google Gemini` `AWS Bedrock` `OpenAI` `Anthropic` `Groq` `Mistral` `SambaNova` `NVIDIA` `Ollama` — multi-provider routing with cooldown fallback, structured outputs, cross-family consensus ranking.
- **Cloud, DevOps & Data** — `Python 3.12` `TypeScript` `Rust` `Docker` `Vercel` `GitHub Actions` `CockroachDB` (relational + vector + graph), `Aurora PostgreSQL Serverless` (RDS Proxy), `SQLite` (WAL / FTS5 / sqlite-vec), `AWS S3`, `Linux`.

---

## 03 · Operating Model

Every system above follows the same split: autonomy on top, evidence underneath. A candidate can be vetoed by deterministic gates before any model ever reviews it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.svg" />
  <img alt="Operating model: Layer 1 agent runtime (Planner/ReAct, MCP tools, bounded memory) feeds Layer 2 proof (isolated sandbox, deterministic gates, SHA-256 audit seal)" src="./assets/architecture-light.svg" width="100%" />
</picture>

---

## 04 · Signal

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=arubara2021&show_icons=true&hide=issues,contribs&hide_rank=true&disable_animations=true&custom_title=Activity&bg_color=11100E&title_color=EEE8DB&text_color=989080&icon_color=D9784F&border_color=2C2822&border_radius=10" />
    <img alt="GitHub activity" height="170" src="https://github-readme-stats.vercel.app/api?username=arubara2021&show_icons=true&hide=issues,contribs&hide_rank=true&disable_animations=true&custom_title=Activity&bg_color=F4F0E6&title_color=171614&text_color=4B463E&icon_color=9C3D1E&border_color=D7CFBF&border_radius=10" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=arubara2021&layout=compact&langs_count=6&disable_animations=true&bg_color=11100E&title_color=EEE8DB&text_color=989080&border_color=2C2822&border_radius=10" />
    <img alt="Most used languages" height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=arubara2021&layout=compact&langs_count=6&disable_animations=true&bg_color=F4F0E6&title_color=171614&text_color=4B463E&border_color=D7CFBF&border_radius=10" />
  </picture>
</p>

<p>
  <img alt="Python 3.12" src="https://img.shields.io/badge/Python%203.12-2A2622?style=flat-square&labelColor=2A2622&logo=python&logoColor=E39A72" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-2A2622?style=flat-square&labelColor=2A2622&logo=typescript&logoColor=E39A72" />
  <img alt="Rust" src="https://img.shields.io/badge/Rust-2A2622?style=flat-square&labelColor=2A2622&logo=rust&logoColor=E39A72" />
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-2A2622?style=flat-square&labelColor=2A2622&logo=fastapi&logoColor=E39A72" />
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-2A2622?style=flat-square&labelColor=2A2622&logo=nextdotjs&logoColor=E39A72" />
  <img alt="React" src="https://img.shields.io/badge/React-2A2622?style=flat-square&labelColor=2A2622&logo=react&logoColor=E39A72" />
  <img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-2A2622?style=flat-square&labelColor=2A2622&logo=langgraph&logoColor=E39A72" />
  <img alt="CockroachDB" src="https://img.shields.io/badge/CockroachDB-2A2622?style=flat-square&labelColor=2A2622&logo=cockroachlabs&logoColor=E39A72" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-2A2622?style=flat-square&labelColor=2A2622&logo=postgresql&logoColor=E39A72" />
</p>

---

<p align="center">
  <a href="https://www.arunbara.me"><strong>arunbara.me</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/arubara2021">GitHub</a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/arun-kumar-4693a6270">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="https://x.com/AruBaraa">X</a>
  &nbsp;·&nbsp;
  <a href="mailto:arun0xyz@gmail.com">arun0xyz@gmail.com</a>
</p>
