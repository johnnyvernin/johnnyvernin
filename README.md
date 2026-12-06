# Johnny Vernin

**Vibecoding · Agentes de IA · Automação em produção** — [Portfólio](https://johnnyvernin.github.io)

---

## 🇧🇷 Português

### Eu dirijo os modelos de IA e entrego o resultado em produção.

Vibecoding é o meu método: eu defino o produto, dito a arquitetura e dirijo os modelos — e o que sai é sistema rodando todos os dias, não protótipo de slide. Trabalho API-first, mantenho humano no circuito onde o risco é real e verifico antes de dizer que está pronto.

**Frota de agentes de IA** — 14 agentes e 30 rotinas agendadas executando trabalho todo dia: captura de dados, análise, relatórios e tarefas com aprovação humana onde há risco. Cada agente tem escopo, ferramentas e limites próprios, e o resultado é conferido antes de ser declarado concluído.
`Python · Node · Docker · MCP · APIs de LLM · Postgres`

**Operação jurídica automatizada** — Pipeline que lê publicações oficiais (DJEN / Comunica PJe) e e-mail em modo somente leitura, cruza com a base de processos e prazos, cadastra só o fato confirmado e entrega briefing diário no WhatsApp separando prazo judicial de tarefa interna. O que ficou em dúvida vai marcado para revisão humana, não é chutado.
`APIs públicas do CNJ · Gmail API · Notion API · WhatsApp`

**Atendimento no WhatsApp com IA** — Agente conectado ao Chatwoot com duas linhas próprias (WAHA), transcrição de áudio, leitura de documentos, persona configurável e memória do cliente. Inclui migração de provedor sem downtime e supervisão de runtime para falha de modelo.
`WAHA · Chatwoot · Docker · LLM`

**Conteúdo e SEO/GEO automatizados** — [lilianevernin.adv.br](https://lilianevernin.adv.br): blog jurídico com geração assistida de pauta, dados estruturados, otimização para busca tradicional e para motores de resposta por IA, e rotinas de captação. Publicação versionada, não manual.
`HTML · Schema.org · automação de publicação`

**Sites e landing pages em escala** — [hotelpousadadopapa.com](https://hotelpousadadopapa.com) e um gerador de landing pages em lote que produz e valida dezenas de páginas a partir de template, com controle de publicação por lote e homologação isolada.
`HTML/CSS · Docker · Cloudflare Workers · D1`

**crawl-stack** — Servidor MCP self-hosted unindo Crawl4AI e SearXNG numa única interface, substituindo um serviço pago por infraestrutura própria. Usado por todos os agentes da frota.
`Python · MCP · Crawl4AI · SearXNG · Docker`

**Experimentos abertos** — [tempsecret](https://github.com/johnnyvernin/tempsecret) (senhas e tokens criptografados), [botzap](https://github.com/johnnyvernin/botzap) (bot de WhatsApp em Python), [locksmith-crm-py](https://github.com/johnnyvernin/locksmith-crm-py) (financeiro e estoque para pequenos negócios), [One-Second-Daily](https://github.com/johnnyvernin/One-Second-Daily) (app Android em Kotlin), [alexa-chatgpt-skill](https://github.com/johnnyvernin/alexa-chatgpt-skill) (skill de Alexa com API de LLM) e [AI-Image-Detector-MVP](https://github.com/johnnyvernin/AI-Image-Detector-MVP) (detector de imagens geradas por IA).

**Operação: dois servidores, ~60 serviços em Docker** — Os três sites em produção ([pousadasbr.com](https://pousadasbr.com), com cerca de 2.900 páginas; [hotelpousadadopapa.com](https://hotelpousadadopapa.com); [lilianevernin.adv.br](https://lilianevernin.adv.br)) rodam sobre 29 serviços em 18 stacks Docker Swarm mais 18 contêineres avulsos no servidor principal, e 13 contêineres no laboratório (Oracle, ARM64).
Atendimento e automação: Chatwoot, WAHA e n8n; PostgreSQL com pgvector, Redis, RabbitMQ e MinIO; geração de documentos, anexos, relatórios e processamento de áudio e vídeo para transcrição das conversas. No laboratório: OCR de documentos digitalizados, coleta web (Crawl4AI + SearXNG) exposta como servidor MCP e relay de e-mail.
Solução que deixa de fazer sentido é desligada, não esquecida: a API de otimização de imagens Pixifyer foi desativada com código e stack arquivados, e o gateway de WhatsApp anterior está em aposentadoria após a migração para o WAHA. Watchdog de filas e verificação pós-deploy rodam em cima de tudo.
`Docker Swarm · Oracle ARM64 · Cloudflare Workers + D1 · PostgreSQL/pgvector · Redis · RabbitMQ · MinIO`

**A frotaho** — Não é um chatbot único: é um time de agentes com escopo separado, ferramentas próprias e aprovação humana onde há risco. **Hermes** (conteúdo, SEO e GEO dos sites), **Lince** (curadoria de conteúdo e perfil no LinkedIn), **Vegeta** (análise de mercados de previsão e simulação de estratégias de trade em conta demo), **Piccolo** (análise de carteira e planejamento de investimentos), **Desapega** (anúncios e negociação de itens usados, com aprovação), **Atlas** (saúde da infraestrutura: servidores, containers e serviços), **Arquimedes** (arquitetura e planejamento de sistemas), **Dédalo** (desenvolvimento com testes e pull request), **Argos** (QA independente das entregas), **Cipher** (engenharia reversa de apps e protocolos), **DaVinci** (geração de imagens sob demanda), **Ultron** (orquestração de WhatsApp), **Dr. Eggbot** (desenho de novos agentes e rotinas), **Jarvis** (coordenação geral). Cada um roda em ciclo próprio e devolve resultado verificado.

**Como eu trabalho**

1. **Eu decido, o modelo digita.** Escopo, dados e regra de negócio são meus. A IA acelera a execução, não a escolha.
2. **Velocidade de conversa.** Do pedido ao sistema no ar em horas ou dias, não em trimestres.
3. **Verificado antes de entregar.** Testo no caminho real: se não passou pelo teste, não está pronto.

O trabalho de produção é automação interna e código privado, disponível para revisão sob demanda.

---

## 🇺🇸 English

### I direct AI models and ship the result to production.

Vibe coding is my method: I set the product, dictate the architecture and direct the models — and what comes out runs every day, not demoed once in a slide. I work API-first, keep humans in the loop where the risk is real, and verify before calling anything done.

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

**Open experiments** — [tempsecret](https://github.com/johnnyvernin/tempsecret) (encrypted secrets), [botzap](https://github.com/johnnyvernin/botzap) (WhatsApp bot in Python), [locksmith-crm-py](https://github.com/johnnyvernin/locksmith-crm-py) (finance and inventory for small business), [One-Second-Daily](https://github.com/johnnyvernin/One-Second-Daily) (Android app in Kotlin), [alexa-chatgpt-skill](https://github.com/johnnyvernin/alexa-chatgpt-skill) (Alexa skill with an LLM API) and [AI-Image-Detector-MVP](https://github.com/johnnyvernin/AI-Image-Detector-MVP) (AI-generated image detector).

**Operations: two servers, ~60 Docker services** — The three production sites ([pousadasbr.com](https://pousadasbr.com), a directory with roughly 2,900 pages; [hotelpousadadopapa.com](https://hotelpousadadopapa.com); [lilianevernin.adv.br](https://lilianevernin.adv.br)) run on 29 services across 18 Docker Swarm stacks plus 18 standalone containers on the main server, and 13 containers on the lab server (Oracle, ARM64).
Support and automation: Chatwoot, WAHA and n8n; PostgreSQL with pgvector, Redis, RabbitMQ and MinIO; document generation, attachments, reports, and audio/video processing for conversation transcription. On the lab server: OCR for scanned documents, web collection (Crawl4AI + SearXNG) exposed as an MCP server, and an email relay.
A solution that stops making sense is shut down, not forgotten: the Pixifyer image-optimization API was decommissioned with its code and stack archived, and the previous WhatsApp gateway is retiring after the WAHA migration. Queue watchdog and post-deploy verification run on top of all of it.
`Docker Swarm · Oracle ARM64 · Cloudflare Workers + D1 · PostgreSQL/pgvector · Redis · RabbitMQ · MinIO`

**The fleet— Not a single chatbot: a team of agents with separate scopes, their own tools and human approval where risk is real. **Hermes** (content, SEO and GEO for the sites), **Lince** (LinkedIn content curation and profile), **Vegeta** (prediction-market analysis and trade strategy simulation on a demo account), **Piccolo** (portfolio analysis and investment planning), **Desapega** (used-item listings and negotiation, with approval), **Atlas** (infrastructure health: servers, containers and services), **Arquimedes** (architecture and system planning), **Dédalo** (development with tests and pull requests), **Argos** (independent QA of deliverables), **Cipher** (reverse engineering of apps and protocols), **DaVinci** (on-demand image generation), **Ultron** (WhatsApp orchestration), **Dr. Eggbot** (design of new agents and routines), **Jarvis** (overall coordination). Each runs on its own cycle and returns a verified result.

**How I work**

1. **I decide, the model types.** Scope, data and business rules are mine. AI speeds up execution, not the decision.
2. **Conversation speed.** From request to running system in hours or days, not quarters.
3. **Verified before shipped.** I test in the real path — if it did not pass the test, it is not done.

Production work is internal automation and private code, available for review on request.
