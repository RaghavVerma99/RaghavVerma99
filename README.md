<h1 align="center">RAGHAV VERMA</h1>

<p align="center">
  <sub>BACKEND ENGINEER &nbsp;·&nbsp; AI SYSTEMS &nbsp;·&nbsp; RELIABILITY</sub>
</p>

<p align="center">
  <strong>The happy path is a demo. The failure path is the product.</strong>
</p>

<p align="center">
  <a href="https://raghav-verma.vercel.app">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/raghav-verma7/">LinkedIn</a> ·
  <a href="mailto:risshu.verma7@gmail.com">Email</a>
</p>

I build backend and AI systems that stay honest when things break: events that survive a crash, budgets that cannot overspend, and answers that say “I don’t know” before they invent a fact. The unglamorous parts are my favourite parts.

I’m a software engineer in Greater Noida, shipping Go and Node.js services over PostgreSQL and Redis at **Ambiguity Labs**. Final-year B.Tech Computer Science, 2027. Open to backend and AI engineering roles.

---

## 01 · Receipts, not adjectives

| **739** | **6 / 6** | **24** |
| :---: | :---: | :---: |
| automated tests across seven tested repos | flagship repos with latest `main` CI green | original public project repositories |

<sub>Checked 17 Dec 2026 against repo docs, GitHub Actions and local test runs. Test ledger: `143 + 12 + 80 + 40 + 200 + 8 + 65 + 41 + 150 = 739`. No invented benchmarks.</sub>

## 02 · Selected work

| Build | What it does | Measured outcome |
|---|---|---|
| **[RepoScribe](https://github.com/RaghavVerma99/reposcribe_An-open-source-evidence-first-documentation-reliability-agent.)**<br><sub>Python · FastAPI · React</sub> | Finds documentation drift and cites the exact file and line | **143 backend** + **12 browser** tests (51 checks) · 6 deterministic analyzers · unsupported claims return `insufficient_evidence` |
| **[SignalMesh](https://github.com/RaghavVerma99/Signalmesh_Reliable-event-delivery-infrastructure)**<br><sub>Node.js · self-hosted</sub> | Durable webhook delivery without a broker | **80 tests** passing · persists before `202` · HMAC-SHA256, jittered retries, dead-letter and replay |
| **[LLM-Gateway](https://github.com/RaghavVerma99/LLM-Gateway)**<br><sub>Rust · axum · Redis · PostgreSQL</sub> | One controlled API for model providers | **40 Rust tests** · reserve → settle budget ledger · ambiguous streams become `unconfirmed` |
| **[Voxen](https://github.com/RaghavVerma99/Voxen)**<br><sub>Next.js · TypeScript</sub> | Voice-first receptionist that can book appointments | **200 unit** + **8 browser** tests · eval gate · text commits before audio drains |
| **[PayFlow](https://github.com/RaghavVerma99/Payflow-Project)**<br><sub>TypeScript · Fastify · SQLite</sub> | Payment operations simulator with a real ledger | **65 tests** (60 API + 5 web) · double-entry ledger, idempotent APIs, transactional webhook outbox |
| **[FleetPulse](https://github.com/RaghavVerma99/FleetPulse)**<br><sub>Rust · axum · sqlx · PostgreSQL</sub> | Telemetry backend for connected devices | **41 Rust tests** · atomic batch ingest · alert rules run in the same transaction as readings |

**Also in the workshop:** [Nexus HTTP server](https://github.com/RaghavVerma99/Cpp-HTTP-1.1-server-from-scratch-on-Linux) is a dependency-free C++20 HTTP/1.1 server built on `epoll`, `eventfd` and non-blocking sockets. [EVE](https://github.com/RaghavVerma99/eve-healthcare-booking-api) is a FastAPI diagnostics booking backend with slot locking, idempotent payment webhooks and 150 tests.

## 03 · How I think

- **Failure gets a name.** `unconfirmed`, `dead_lettered`, `insufficient_evidence`: uncertain states are surfaced, never swallowed.
- **The model is a component, not the architect.** It can draft and explain. Deterministic checks, transactions and validation decide what becomes true.
- **Boring where it counts.** Idempotency keys, leases, outbox rows and signed payloads are unglamorous. That is the point.
- **Finish at the interface.** A feature is not done until the error is readable and the recovery step is obvious.

## 04 · Margin notes

- [How RepoScribe earns the right to make a claim](https://github.com/RaghavVerma99/reposcribe_An-open-source-evidence-first-documentation-reliability-agent./blob/main/docs/evaluation.md): separating deterministic checks from model assistance.
- [RepoScribe threat model](https://github.com/RaghavVerma99/reposcribe_An-open-source-evidence-first-documentation-reliability-agent./blob/main/docs/threat-model.md): untrusted uploads, model output and sandbox boundaries.

## 05 · The human bit

I care about type, diagrams and error messages for the same reason I care about transactions: a good interface tells you what just happened and what to do next.

Most of my favourite problems have a strict boundary and a messy middle. A payment that might have succeeded. A model that might be guessing. A webhook that might arrive twice. I like making those moments legible.

Away from the keyboard, I’m usually taking something apart to see where the state lives.

## 06 · Find me

<p align="center">
  <a href="https://raghav-verma.vercel.app"><strong>Portfolio</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/RaghavVerma99"><strong>GitHub</strong></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/raghav-verma7/"><strong>LinkedIn</strong></a> &nbsp;·&nbsp;
  <a href="https://leetcode.com/u/risshu_raghav/"><strong>LeetCode</strong></a> &nbsp;·&nbsp;
  <a href="mailto:risshu.verma7@gmail.com"><strong>Email</strong></a>
</p>

<p align="center"><sub>Open to backend and AI engineering roles. Email is the fastest way to reach me.</sub></p>

<p align="center"><sub><em>Made carefully. Broken deliberately.</em></sub></p>
