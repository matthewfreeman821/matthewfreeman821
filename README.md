![Matthew Freeman — Senior Software Engineer](./github-banner.png)

# Matthew Freeman

**Senior Software Engineer**
React & TypeScript · Java & Spring Boot · AI-assisted development

[Explore my engineering portfolio](https://matthewfreeman821.github.io/) · [Try DispatchRoom](https://matthewfreeman821.github.io/dispatch-room/) · [BenchFlow](https://github.com/matthewfreeman821/benchflow) · [Shelf Sense](https://github.com/matthewfreeman821/shelf-sense)

I build interfaces and services with explicit boundaries, practical tradeoffs, and behavior-based verification. My public projects make the implementation and its limitations inspectable.

## Featured build: [DispatchRoom](https://github.com/matthewfreeman821/dispatch-room)

**Close a road. Replan the fleet.** A logistics planner built with **React/TypeScript, Java/Spring Boot, and PostgreSQL**. Four vehicles and 30 time-windowed deliveries are planned against capacity, service windows, and a return deadline. Close a bridge or add an urgent stop and the fleet is replanned; unreachable deliveries are explained rather than hidden. A browser-worker engine and an independent Java implementation return identical plans on four shared scenarios. Revision-checked writes reject stale updates, and interrupted background jobs recompute after a restart. The network and deliveries are fictional, and the routing heuristic is not guaranteed optimal.

[Close a road in the free demo](https://matthewfreeman821.github.io/dispatch-room/) · [PostgreSQL integration tests](https://github.com/matthewfreeman821/dispatch-room/blob/main/server/src/test/java/dev/dispatchroom/ApiTest.java) · [Cross-language parity test](https://github.com/matthewfreeman821/dispatch-room/blob/main/server/src/test/java/dev/dispatchroom/EngineTest.java)

## How I work with AI

My workflow combines explicit acceptance criteria, bounded agent tasks, engineering review, and behavior-based verification. I investigate disagreements and reject unsupported findings; I own the final decision.

The portfolio’s [Review Ops](https://matthewfreeman821.github.io/#review-ops) explores that engineering process. See the portfolio repository for its implementation and current development status.

## Selected projects

### [BenchFlow](https://github.com/matthewfreeman821/benchflow)

A local repair-operations application built with **Python, FastAPI, SQLite, and JavaScript**. Typed commands, exact-version approvals, transaction-backed inventory reservations, revision checks, and idempotency make business rules explicit. Single-host Windows operation is an intentional limit; the app records payments and handovers without processing money.

[Architecture and tradeoffs](https://github.com/matthewfreeman821/benchflow/blob/main/ARCHITECTURE.md) · [Concurrency and rollback tests](https://github.com/matthewfreeman821/benchflow/blob/main/backend/tests/test_domains.py)

### [Shelf Sense](https://github.com/matthewfreeman821/shelf-sense)

A local-first book catalog built with **Python, FastAPI, SQLite, JavaScript, and optional Tesseract OCR**. Barcode and OCR results are suggestions for human review. CSV preview, backups, and explicit restore support data ownership. The app has no multi-user identity model and stays on loopback.

[Architecture and boundaries](https://github.com/matthewfreeman821/shelf-sense/blob/main/ARCHITECTURE.md) · [Acceptance tests](https://github.com/matthewfreeman821/shelf-sense/blob/main/tests/test_qa_acceptance.py) · [Limitations](https://github.com/matthewfreeman821/shelf-sense/blob/main/LIMITATIONS.md)

### [Author’s Board](https://github.com/matthewfreeman821/authors-board) — in development

A visual story-planning workspace for characters, places, events, and relationships. Public overview available; source and product previews are being prepared. It is not presented as a finished release.

### [Grainfall](https://github.com/matthewfreeman821/grainfall)

A deterministic falling-sand sandbox built with **TypeScript, React, WebGPU, and a WebSocket relay**. CPU/GPU simulation and hash-checked lockstep rooms make state agreement inspectable. The hosted demo runs solo; multiplayer requires a locally run relay.

[Play the free demo](https://matthewfreeman821.github.io/grainfall/) · [Architecture and setup](https://github.com/matthewfreeman821/grainfall/blob/main/README.md)

### [Quorum Lab](https://github.com/matthewfreeman821/quorum-lab)

An interactive **Raft simulator** for elections, replication, crashes, partitions, and recovery. A seeded model, log inspector, and guided scenarios explain majority commit and the replacement of uncommitted minority entries. It is an educational model, not a production consensus library.

[Explore the free lab](https://matthewfreeman821.github.io/quorum-lab/) · [Model and limitations](https://github.com/matthewfreeman821/quorum-lab/blob/main/README.md)

### [Agent Flight Recorder](https://github.com/matthewfreeman821/agent-flight-recorder)

A **React dashboard, local SQLite collector, and TypeScript SDK** for explicit agent-operation traces. Nested spans, ordered snapshots, error inspection, and visual replay help explain execution. Replay never reruns tools; payload capture is opt-in and redaction is best-effort.

[Explore the free demo](https://matthewfreeman821.github.io/agent-flight-recorder/) · [Collector and SDK tests](https://github.com/matthewfreeman821/agent-flight-recorder/blob/main/test/collector.test.ts)

### [DurableLab](https://github.com/matthewfreeman821/durable-lab)

A **Node.js/SQLite workflow engine** with fenced worker leases, idempotent acknowledgments, durable timers, and bounded retries. A browser simulator shares its transition logic; real workers run as local processes. At-least-once attempts are explicit, without claiming exactly-once external side effects.

[Explore the free lab](https://matthewfreeman821.github.io/durable-lab/) · [Persistence and recovery tests](https://github.com/matthewfreeman821/durable-lab/blob/main/test/store.test.ts)

### [QuietIndex](https://github.com/matthewfreeman821/quiet-index)

A **React/Node.js private document search app** with SQLite FTS5/BM25, optional local MiniLM embeddings, hybrid rank fusion, and source-line citations. Model downloads require consent; queries and document processing stay local. The hosted demo uses fictional samples. The local database is unencrypted and intended for a trusted single machine.

[Try the free sample library](https://matthewfreeman821.github.io/quiet-index/) · [Search and persistence tests](https://github.com/matthewfreeman821/quiet-index/blob/main/test/store.test.ts) · [Actual offline model check](https://github.com/matthewfreeman821/quiet-index/blob/main/test/model-smoke.ts)

DispatchRoom and these five demos use free static hosting. Their optional servers run locally; no paid AI API or hosted database is required.

## Technical foundation

**Interfaces:** React, TypeScript, JavaScript, frontend architecture
**Services and data:** Java, Spring Boot, REST APIs, SQL, PostgreSQL, Redis
**Delivery and systems:** Microservices, Docker, CI/CD, authentication and authorization
**AI engineering:** Copilot Enterprise, agent coordination, solution evaluation, review workflows

## Background

- B.S. in Mathematics & Quantitative Sciences, **4.0 GPA**.
- **Nine years of military service**, including deployment to Iraq.

[Explore the code, decisions, and evidence](https://matthewfreeman821.github.io/)
