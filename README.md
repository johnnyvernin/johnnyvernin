# Johnny Vernin

### I direct AI models and ship the result to production.

Vibe coding is my method: I set the product, dictate the architecture and direct the models — and what comes out runs every day, not demoed once in a slide. I work API-first, keep humans in the loop where the risk is real, and verify before calling anything done.

---

## Running in production

**AI agent fleet** — 14 agents and 30 scheduled routines doing real work daily: data capture, analysis, reporting, and tasks with human approval where it matters. Each agent has its own scope, tools and limits, and results are checked before being reported as finished.
`Python · Node · Docker · MCP · LLM APIs · Postgres`

**Automated legal operations** — Pipeline that reads official court publications (DJEN / Comunica PJe) and email in read-only mode, reconciles them against the case and deadline base, records only confirmed facts, and delivers a daily brief on WhatsApp separating court deadlines from internal tasks. Anything uncertain is flagged for human review instead of guessed.
`CNJ public APIs · Gmail API · Notion API · WhatsApp`

**WhatsApp support with AI** — Support agent wired into Chatwoot with two own numbers (WAHA), audio transcription, document reading, configurable persona and customer memory. Includes a provider migration with no downtime and runtime supervision for model failures.
`WAHA · Chatwoot · Docker · LLM`

**Content and SEO/GEO automation** — [lilianevernin.adv.br](https://lilianevernin.adv.br): legal blog with assisted topic generation, structured data, optimization for classic search and for AI answer engines, plus lead-capture routines. Publication is versioned, not manual.
`HTML · Schema.org · publishing automation`

**Sites and landing pages at scale** — [hotelpousadadopapa.com](https://hotelpousadadopapa.com) plus a batch generator that builds and validates dozens of landing pages from a template, with per-batch publishing control and an isolated staging environment.
`HTML/CSS · Docker · Cloudflare Workers · D1`

**crawl-stack** — Self-hosted MCP server that puts Crawl4AI and SearXNG behind a single interface, replacing a paid service with owned infrastructure. Used by every agent in the fleet.
`Python · MCP · Crawl4AI · SearXNG · Docker`

---

## Open experiments

Quick builds, mostly made in an afternoon, published open:

| Repo | What it is |
| --- | --- |
| [tempsecret](https://github.com/johnnyvernin/tempsecret) | Encrypted sharing of passwords, tokens and secrets |
| [botzap](https://github.com/johnnyvernin/botzap) | WhatsApp bot in Python |
| [locksmith-crm-py](https://github.com/johnnyvernin/locksmith-crm-py) | Finance and inventory management for small businesses |
| [One-Second-Daily](https://github.com/johnnyvernin/One-Second-Daily) | Minimalist Android app (Kotlin) for one-second-a-day videos |
| [alexa-chatgpt-skill](https://github.com/johnnyvernin/alexa-chatgpt-skill) | Alexa skill integrated with an LLM API |
| [AI-Image-Detector-MVP](https://github.com/johnnyvernin/AI-Image-Detector-MVP) | Experimental detector for AI-generated images |

---

## How I work

1. **I decide, the model types.** Scope, data and business rules are mine. AI speeds up execution, not the decision.
2. **Conversation speed.** From request to running system in hours or days, not quarters.
3. **Verified before shipped.** I test in the real path — if it did not pass the test, it is not done.

Most production work is internal automation and private code, available for review on request.
