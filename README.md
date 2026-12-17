<h1 align="center">RAGHAV VERMA</h1>

<p align="center">
  <sub>COMPUTER SCIENCE ENGINEER &nbsp;·&nbsp; AI SYSTEMS &nbsp;·&nbsp; ARTIST</sub>
</p>

<p align="center">
  <strong>The happy path makes a demo. The failure path makes a system.</strong>
</p>

<p align="center">
  <a href="https://raghav-verma.vercel.app">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/raghav-verma7/">LinkedIn</a> ·
  <a href="mailto:risshu.verma7@gmail.com">Email</a>
</p>

I build backend and AI systems that stay legible under failure: writes that survive a crash before they are acknowledged, retries that cannot double-charge, and models that say “I don’t know” when the evidence is thin.

The interesting part of software, to me, is the second path: the timeout, the duplicate webhook, the ambiguous payment, the answer without a source. That is where architecture becomes visible and where design earns trust.

I am a final-year B.Tech Computer Science student and an artist, working as a software engineer in Greater Noida. I ship Go and Node.js services over PostgreSQL and Redis at **Ambiguity Labs**, and I am open to backend and AI engineering roles.

---

## 01 · Proof, in plain figures

| **739** | **6 / 6** | **24** |
| :---: | :---: | :---: |
| automated tests across the seven documented suites | flagship repos with latest `main` CI green | original public project repositories |


## 02 · Selected systems

| System | What it does | Measured outcome |
|---|---|---|
| **[RepoScribe](https://github.com/RaghavVerma99/reposcribe_An-open-source-evidence-first-documentation-reliability-agent.)**<br><sub>Python · FastAPI · React</sub> | Deterministic static analysis finds documentation drift and cites the exact file and line | **143 backend** + **12 browser** tests (51 checks) · 6 analyzers · unsupported claims return `insufficient_evidence` |
| **[SignalMesh](https://github.com/RaghavVerma99/Signalmesh_Reliable-event-delivery-infrastructure)**<br><sub>Node.js · self-hosted</sub> | Brokerless webhook delivery with a crash-safe write boundary | **80 tests** passing · fsync before `202` · HMAC-SHA256, jittered retries, dead-letter and replay |
| **[LLM-Gateway](https://github.com/RaghavVerma99/LLM-Gateway)**<br><sub>Rust · axum · Redis · PostgreSQL</sub> | One OpenAI-compatible API with budgets, fallback, caching and circuit breaking | **40 Rust tests** · reserve → settle budget ledger · ambiguous streams become `unconfirmed` |
| **[Voxen](https://github.com/RaghavVerma99/Voxen)**<br><sub>Next.js · TypeScript</sub> | Voice-first receptionist with streaming speech, tool calls and booking | **200 unit** + **8 browser** tests · eval gate · text commits before audio drains |
| **[PayFlow](https://github.com/RaghavVerma99/Payflow-Project)**<br><sub>TypeScript · Fastify · SQLite</sub> | Payment operations simulator with a double-entry ledger | **65 tests** (60 API + 5 web) · idempotent payment APIs · transactional webhook outbox |
| **[FleetPulse](https://github.com/RaghavVerma99/FleetPulse)**<br><sub>Rust · axum · sqlx · PostgreSQL</sub> | Rust telemetry backend for connected devices | **41 Rust tests** · atomic batch ingest · alert rules evaluated in the same transaction as readings |

**Closer reads:** [How RepoScribe earns the right to make a claim](https://github.com/RaghavVerma99/reposcribe_An-open-source-evidence-first-documentation-reliability-agent./blob/main/docs/evaluation.md) · [Threat model for untrusted uploads and model output](https://github.com/RaghavVerma99/reposcribe_An-open-source-evidence-first-documentation-reliability-agent./blob/main/docs/threat-model.md)

## 03 · From the quieter archive

- **[Nexus HTTP server](https://github.com/RaghavVerma99/Cpp-HTTP-1.1-server-from-scratch-on-Linux)** · `C++20`: HTTP/1.1 from scratch on `epoll`, `eventfd` and non-blocking sockets. A hand-written parser handles pipelining, keep-alive and malformed input, with no framework and no external libraries.
- **[PingPals](https://github.com/RaghavVerma99/PingPals-real-time-communication)** · `WebSockets`: raw RFC 6455 chat with no Socket.IO, including presence, SQLite-backed history, exponential-backoff reconnection, an offline send queue and a token bucket capped at 10 messages per 5 seconds per connection.
- **[Authentication Service](https://github.com/RaghavVerma99/Authentication-Service-from-Scratch-no-Firebase-Auth0-)** · `Node.js`: from-scratch auth with `scrypt` password hashing, short-lived JWTs and rotating refresh tokens in `HttpOnly` / `SameSite=Strict` cookies. Reusing an old refresh token revokes the session; login and register sit behind token-bucket limits.
- **[Event Ticket Booking System](https://github.com/RaghavVerma99/Event-Ticket-Booking-System)** · `TypeScript`: a tests-first ticketing build with transactional, concurrency-safe seat allocation, role-based access control, real-PostgreSQL integration tests and Playwright E2E. CI green.
- **[EVE](https://github.com/RaghavVerma99/eve-healthcare-booking-api)** · `FastAPI`: diagnostics booking backend with slot locking against double-booking, idempotent payment webhooks, explicit booking and payment state machines, and 150 tests spanning SQLite and PostgreSQL.

## 04 · How I think

- **Failure is a state, not an exception.** Name it (`unconfirmed`, `dead_lettered`, `insufficient_evidence`), surface it plainly and give it a safe exit.
- **Verification comes before generation.** Constraints, transactions and static checks decide what is true; the model may explain, draft and suggest, but it does not get the final word.
- **Durability before acknowledgement.** Persist before the `202`. Commit outbox rows in the same transaction as the state change. Make every retry safe to repeat.
- **Design the error path.** A system is not finished until its failures are readable, recoverable and honest about what they do not know.

## 05 · The artist in the engineer

I care about typography, diagrams and error messages for the same reason I care about transactions: a good interface tells you what just happened and what to do next. One is read by a person under pressure; the other by a system under load.

That is the artist’s part of my work: making complex state feel legible, deliberate and worth trusting. The engineer draws the boundary; the artist makes it humane.

Most of my favourite problems have both a strict boundary and a messy middle: a payment that may have succeeded, a model that may be guessing, a webhook that may arrive twice. I like making those moments legible, then making them safe.

Away from the keyboard, I am usually taking something apart to see where the state lives.

## 06 · The working stack

<p align="center">
  <img src="https://img.shields.io/badge/Go-1F2937?style=flat-square&logo=go&logoColor=white" alt="Go" height="24">
  <img src="https://img.shields.io/badge/Node.js-1F2937?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" height="24">
  <img src="https://img.shields.io/badge/TypeScript-1F2937?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" height="24">
  <img src="https://img.shields.io/badge/Python-1F2937?style=flat-square&logo=python&logoColor=white" alt="Python" height="24">
  <img src="https://img.shields.io/badge/Rust-1F2937?style=flat-square&logo=rust&logoColor=white" alt="Rust" height="24">
  <img src="https://img.shields.io/badge/C%2B%2B-1F2937?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" height="24">
  <img src="https://img.shields.io/badge/PostgreSQL-1F2937?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" height="24">
  <img src="https://img.shields.io/badge/Redis-1F2937?style=flat-square&logo=redis&logoColor=white" alt="Redis" height="24">
  <img src="https://img.shields.io/badge/Docker-1F2937?style=flat-square&logo=docker&logoColor=white" alt="Docker" height="24">
  <img src="https://img.shields.io/badge/FastAPI-1F2937?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" height="24">
</p>

## 07 · Find me

<p align="center">
  <a href="https://raghav-verma.vercel.app"><img src="https://img.shields.io/badge/Portfolio-111827?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"></a>
  <a href="https://github.com/RaghavVerma99"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="https://www.linkedin.com/in/raghav-verma7/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTIwLjQ0NyAyMC40NTJoLTMuNTU0di01LjU2OWMwLTEuMzI4LS4wMjctMy4wMzctMS44NTItMy4wMzctMS44NTMgMC0yLjEzNiAxLjQ0NS0yLjEzNiAyLjkzOXY1LjY2N0g5LjM1MVY5aDMuNDE0djEuNTYxaC4wNDZjLjQ3Ny0uOSAxLjYzNy0xLjg1IDMuMzctMS44NSAzLjYwMSAwIDQuMjY3IDIuMzcgNC4yNjcgNS40NTV2Ni4yODZ6TTUuMzM3IDcuNDMzYy0xLjE0NCAwLTIuMDYzLS45MjYtMi4wNjMtMi4wNjUgMC0xLjEzOC45Mi0yLjA2MyAyLjA2My0yLjA2MyAxLjE0IDAgMi4wNjQuOTI1IDIuMDY0IDIuMDYzIDAgMS4xMzktLjkyNSAyLjA2NS0yLjA2NCAyLjA2NXptMS43ODIgMTMuMDE5SDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyMiAwaC4wMDN6Ii8%2BPC9zdmc%2B&logoColor=white" alt="LinkedIn"></a>
  <a href="https://leetcode.com/u/risshu_raghav/"><img src="https://img.shields.io/badge/LeetCode-111827?style=for-the-badge&logo=leetcode&logoColor=FFA116" alt="LeetCode"></a>
  <a href="mailto:risshu.verma7@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

<p align="center"><sub>Open to backend and AI engineering roles. Email is the fastest way to reach me.</sub></p>

<p align="center"><sub><em>Made carefully. Broken deliberately.</em></sub></p>
