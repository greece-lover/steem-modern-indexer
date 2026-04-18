# Steem Modern Indexer

> A concept paper for a modern developer backend for the Steem blockchain.

**Status:** Open for community discussion (April 2026)
**Author:** Holger Jacob ([@greece-lover](https://steemit.com/@greece-lover)) — Steem Witness, operator of [Welako](https://welako.app)
**License:** Concept paper under CC BY 4.0

---

## What is this?

This repository contains a concept paper for a modern, publicly accessible indexer service for the Steem blockchain. The proposal aims to close the gap between what modern blockchain developers expect (GraphQL APIs, real-time subscriptions, typed SDKs, AI-powered query interfaces) and what the Steem ecosystem currently offers.

The paper is explicitly **a proposal for discussion**, not a finished announcement. It is published here and shared in the relevant witness Discord channels to gather honest feedback before significant development effort is committed.

## Why this matters

Steem's developer infrastructure has stagnated for years. SteemSQL is gone, Hivemind is in maintenance mode, and the helper tools that remain are kept alive by individual witnesses and infrastructure operators who deserve recognition for their continued work.

Meanwhile, the rest of the blockchain world has moved forward: GraphQL, real-time subscriptions, AI integration, typed SDKs, and comprehensive developer toolkits are now standard. For Steem to remain viable as a developer platform, it needs to at least close this gap — and ideally, in one area, lead.

## The proposed solution

A modern indexer with these core features:

- **Multi-layered data architecture**: PostgreSQL + TimescaleDB for hot data, ClickHouse for analytics, Cloudflare R2 for cold storage, Meilisearch for full-text search
- **Multi-protocol API**: REST, GraphQL, WebSocket subscriptions, Webhooks
- **Native AI integration**: Natural language query interface, automatic content categorization, spam detection, recommendation system
- **Developer toolkit**: Typed SDKs for JS/TS, Python, Go, C#; starter templates for common app types; sandbox environment
- **Complete documentation**: Interactive API docs, tutorials, troubleshooting guides

## The approach

1. **Author-funded MVP first.** The initial version (Phase 1) and substantial parts of Phase 2 are funded from the author's own resources. Too many DAO proposals in the past promised everything and delivered nothing — this project does not want to join that list.

2. **DAO proposal only after delivery.** Once the MVP is running and the community can evaluate real functionality, a DAO proposal will be submitted to cover ongoing operational costs — particularly the AI API costs that scale with usage.

3. **Full transparency about self-interest.** The author operates [Welako](https://welako.app), a social media platform that will use Steem as a content permanence layer. The indexer benefits Welako directly — this is stated openly in the paper. The author's continuing need for the infrastructure is precisely what will keep the project alive long-term.

## Download the concept paper

- 📄 [**English Version (PDF)**](docs/Steem-Modern-Indexer-Concept-EN.pdf) — approx. 30 pages
- 📄 [**German Version (PDF)**](docs/Steem-Modern-Indexer-Konzept-DE.pdf) — ca. 30 Seiten
- 📄 [English (DOCX)](docs/Steem-Modern-Indexer-Concept-EN.docx)
- 📄 [German (DOCX)](docs/Steem-Modern-Indexer-Konzept-DE.docx)

## Table of contents (English version)

1. Executive Summary
2. Current State: The Steem Developer Infrastructure
3. The Problem in Detail
4. The Proposed Solution
5. Technical Architecture
6. Feature Specification
7. AI Integration as a Unique Selling Point
8. Developer Experience: SDKs, Templates, Documentation
9. Implementation Roadmap
10. Funding and Cost Structure
11. The App Development Contest (10,000 STEEM prize pool)
12. Comparison with Hive and Modern Blockchain Indexers
13. Transparency: Welako's Role in This Project
14. Risks and Open Questions
15. Call to the Steem Community
- Appendix A: Glossary
- Appendix B: Example Queries
- Appendix C: Contact and Next Steps

## How to provide feedback

Feedback is welcome through any of these channels:

- **GitHub Issues**: [Open an issue](../../issues/new) on this repository
- **Steemit**: Comment on the associated [blog post](#) *(link will be added once published)*
- **Witness Discord**: Direct message `@greece-lover`
- **Email**: info@welako.app

## Specifically wanted

The author is particularly interested in hearing from:

- **Infrastructure operators** currently providing Steem services (RPC nodes, helper APIs, block explorers, SQL services) who might be interested in coordinating or cooperating
- **Developers** who have abandoned Steem development in recent years and would consider returning if modern tooling existed
- **Top-tier stakeholders** willing to give a candid assessment of DAO funding prospects for this kind of infrastructure work
- **Community members** willing to serve on a contest jury when the time comes

## Timeline

| Phase | Period | Deliverable |
|-------|--------|-------------|
| 0 — Concept | April 2026 | This paper, community feedback |
| 1 — MVP | May – July 2026 | Base indexer, REST + GraphQL, documentation |
| 2 — V1.0 | August – October 2026 | WebSocket, Webhooks, AI, SDKs |
| 3 — Contest | November 2026 – January 2027 | App development contest, community expansion |

## About the author

Holger Jacob operates the Steem witness [@greece-lover](https://steemit.com/@greece-lover) (currently rank ~52) and is the founder of the social media platform [Welako](https://welako.app). He built Welako over the last six months as a non-programmer with AI assistance. The platform comprises nine modules and enters public beta in April 2026.

As a long-time Steem stakeholder and active witness, the author has a personal interest in the sustainable further development of the chain and its infrastructure.

## License

This concept paper is published under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You are free to share, adapt, and build upon this work, provided you give appropriate credit.

---

## Deutsche Kurzfassung

Dieses Repository enthält ein Konzeptpapier für einen modernen Indexer-Dienst für die Steem-Blockchain. Das Dokument liegt in deutscher und englischer Sprache vor.

**Das Konzept in Kürze:**
- Moderner Indexer mit GraphQL, WebSocket-Subscriptions, REST-API und Webhook-System
- Native KI-Integration (Natural Language Queries, Content-Analyse, Spam-Erkennung)
- Typisierte SDKs für JavaScript/TypeScript, Python, Go und C#
- Starter-Templates und umfassende Entwickler-Dokumentation
- Begleitender App-Entwicklungs-Wettbewerb mit 10.000 STEEM Preisgeld

**Das Vorgehen:**
Die MVP-Phase wird vom Autor selbst finanziert. Erst wenn eine funktionsfähige Version existiert, wird ein DAO-Antrag für den laufenden Betrieb gestellt — insbesondere für die mit wachsender Nutzung skalierenden KI-API-Kosten. Zu viele DAO-Proposals haben in der Vergangenheit vor der Lieferung finanziert und am Ende nichts geliefert. Diesem Muster folgt dieses Projekt bewusst nicht.

Feedback ist ausdrücklich erwünscht — über GitHub Issues, den Witness-Discord oder per E-Mail.
