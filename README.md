# Johnny Vernin

**Vibecoding com controle** · [Portfólio](https://johnnyvernin.github.io/pt/) · [English](#english)

---

## Português

### Eu desenho o sistema, a IA escreve o código e eu confiro o que vai para produção.

Meu método é vibecoding com controle: decisão de produto e arquitetura são minhas, a IA escreve a maior parte do código, e nada vai para produção sem eu testar no caminho real. Hoje isso roda 14 agentes e cerca de 60 serviços em dois servidores.

**A frota: 14 agentes, cada um com um trabalho**

| Área | Agentes | O que fazem |
| --- | --- | --- |
| Conteúdo | Hermes, Lince | SEO e GEO dos sites; conteúdo e perfil no LinkedIn |
| Mercado | Vegeta, Piccolo | Mercados de previsão e setups simulados em conta demo; análise de carteira e planejamento |
| Entrega | Arquimedes, Dédalo, Argos, Cipher, Dr. Eggbot, DaVinci | Arquitetura, implementação com testes e pull request, QA independente, engenharia reversa, desenho de agentes, imagens |
| Infra | Atlas, Ultron | Saúde de servidores e containers; roteamento de WhatsApp |
| Pessoal | Desapega | Anúncios e conversa com compradores de usados, com aprovação |
| Coordenação | Jarvis | Divide o trabalho e responde pelos gates |

**Operação jurídica sem chute** — Lê o Diário de Justiça Eletrônico (DJEN) e uma caixa de e-mail em modo somente leitura, cruza cada publicação com a base de processos, registra só o fato confirmado e manda um briefing diário no WhatsApp separando prazo judicial de tarefa interna. O que está ambíguo vai marcado para o advogado, não é adivinhado.
`APIs públicas do CNJ · Gmail API · Notion API · WhatsApp`

**Atendimento no WhatsApp com IA** — Agente em dois números dedicados (WAHA) dentro do Chatwoot: transcrição de áudio, leitura de documentos, persona configurável e memória do cliente. Inclui migração de provedor sem downtime e um supervisor que reinicia o agente quando o modelo falha.
`WAHA · Chatwoot · Docker · LLM`

**Conteúdo e SEO/GEO** — Em [lilianevernin.adv.br](https://lilianevernin.adv.br), a pauta sai do Search Console e de perguntas reais de clientes, cada página vai com dados estruturados, e uma checagem automática roda na URL no ar antes de publicar. Feito para o Google e para motores de resposta por IA (GEO).
`HTML · Schema.org · automação de publicação`

**Sites e gerador de páginas** — [pousadasbr.com](https://pousadasbr.com), um diretório com 2.907 páginas, e [hotelpousadadopapa.com](https://hotelpousadadopapa.com), mais um gerador que monta, valida e publica landing pages em lote, com homologação separada.
`HTML/CSS · Docker · Cloudflare Workers · D1`

**crawl-stack** — Servidor MCP self-hosted que põe Crawl4AI e SearXNG atrás de uma interface só, trocando um serviço pago de coleta por infraestrutura própria. Todos os agentes da frota usam.
`Python · MCP · Crawl4AI · SearXNG · Docker`

**Operação: dois servidores, ~60 serviços em Docker** — Servidor principal: 29 serviços em 18 stacks Swarm e 18 contêineres avulsos. Laboratório (Oracle, ARM64): 13 contêineres. Atendimento e automação em Chatwoot, WAHA e n8n; PostgreSQL com pgvector, Redis, RabbitMQ e MinIO para dados, filas e arquivos; geração de documentos, anexos, relatórios e processamento de áudio e vídeo para transcrição. No laboratório: OCR de documentos digitalizados, coleta web exposta como MCP e relay de e-mail. Também desligo o que perdeu sentido: a API de imagens Pixifyer foi arquivada com código e stack, e o gateway antigo de WhatsApp sai depois da migração para o WAHA. Watchdog de filas e checagens pós-deploy olham tudo isso.
`Docker Swarm · Oracle ARM64 · PostgreSQL/pgvector · Redis · RabbitMQ · MinIO`

**Projetos paralelos** — [tempsecret](https://github.com/johnnyvernin/tempsecret) (segredos criptografados), [botzap](https://github.com/johnnyvernin/botzap) (bot de WhatsApp em Python), [locksmith-crm-py](https://github.com/johnnyvernin/locksmith-crm-py) (financeiro e estoque), [One-Second-Daily](https://github.com/johnnyvernin/One-Second-Daily) (app Android em Kotlin), [alexa-chatgpt-skill](https://github.com/johnnyvernin/alexa-chatgpt-skill) (skill de Alexa com API de LLM) e [AI-Image-Detector-MVP](https://github.com/johnnyvernin/AI-Image-Detector-MVP) (detector de imagens geradas por IA).

**Como eu trabalho**

1. **Eu decido, o modelo digita.** Escopo, dados e regra de negócio são meus. A IA acelera a execução, não a escolha.
2. **Verificado antes de entregar.** Testo no caminho real; se não passou, não está pronto.

A maior parte roda em código privado — mostro numa chamada.

Contato: [johnnyvernin@gmail.com](mailto:johnnyvernin@gmail.com) · [X](https://x.com/johnnyvernin) · [Instagram](https://www.instagram.com/johnnyvernin) · [LinkedIn](https://www.linkedin.com/in/johnnyvernin)

---

## English

### I design the system, AI writes the code, and I check what ships.

My method is vibe coding with guardrails: product and architecture decisions are mine, AI writes most of the code, and nothing ships until I have tested it on the real path. That setup runs 14 agents and about 60 services across two servers today.

**The fleet: 14 agents, one job each.**

| Area | Agents | What they do |
| --- | --- | --- |
| Content | Hermes, Lince | SEO and GEO for the sites; LinkedIn content and profile |
| Markets | Vegeta, Piccolo | Prediction markets and trade setups simulated on a demo account; portfolio analysis and planning |
| Delivery | Arquimedes, Dédalo, Argos, Cipher, Dr. Eggbot, DaVinci | Architecture, implementation with tests and PRs, independent QA, reverse engineering, new agent design, images |
| Infra | Atlas, Ultron | Server and container health; WhatsApp routing |
| Personal | Desapega | Used-item listings and buyer conversations, with approval |
| Coordination | Jarvis | Splits the work and owns the gates |

**Legal operations without guessing** — Reads Brazil's official electronic court gazette (DJEN) and a read-only mailbox, matches every notice against the case database, records only confirmed facts, and sends a daily WhatsApp brief that separates court deadlines from internal tasks. Anything ambiguous is flagged for a lawyer instead of guessed.
`Brazil CNJ public APIs · Gmail API · Notion API · WhatsApp`

**WhatsApp support with AI** — Support agent on two dedicated numbers (WAHA) inside Chatwoot: audio transcription, document reading, configurable persona and customer memory. Includes a zero-downtime provider migration and a supervisor that restarts the agent when the model fails.
`WAHA · Chatwoot · Docker · LLM`

**Content and SEO/GEO** — At [lilianevernin.adv.br](https://lilianevernin.adv.br), topics come from Search Console and real client questions, every page ships with structured data, and an automated check runs against the live URL before publishing. Built for Google and for AI answer engines (GEO).
`HTML · Schema.org · publishing automation`

**Sites and a page generator** — [pousadasbr.com](https://pousadasbr.com), a directory with 2,907 pages, and [hotelpousadadopapa.com](https://hotelpousadadopapa.com), plus a generator that builds, validates and publishes landing pages in batches, with isolated staging.
`HTML/CSS · Docker · Cloudflare Workers · D1`

**crawl-stack** — Self-hosted MCP server that puts Crawl4AI and SearXNG behind one interface, replacing a paid crawling service with owned infrastructure. Every agent in the fleet uses it.
`Python · MCP · Crawl4AI · SearXNG · Docker`

**Operations: two servers, ~60 Docker services** — Main server: 29 services across 18 Swarm stacks plus 18 standalone containers. Lab server (Oracle, ARM64): 13 containers. Support and automation on Chatwoot, WAHA and n8n; PostgreSQL with pgvector, Redis, RabbitMQ and MinIO for data, queues and files; document generation, attachments, reports and audio/video processing for transcription. On the lab: OCR for scanned documents, web collection exposed as MCP, and an email relay. I also retire what stops earning its keep: the Pixifyer image API was archived with its code and stack, and the old WhatsApp gateway is being decommissioned after the WAHA migration. A queue watchdog and post-deploy checks watch all of it.
`Docker Swarm · Oracle ARM64 · PostgreSQL/pgvector · Redis · RabbitMQ · MinIO`

**Side projects** — [tempsecret](https://github.com/johnnyvernin/tempsecret) (encrypted secrets), [botzap](https://github.com/johnnyvernin/botzap) (WhatsApp bot in Python), [locksmith-crm-py](https://github.com/johnnyvernin/locksmith-crm-py) (finance and inventory), [One-Second-Daily](https://github.com/johnnyvernin/One-Second-Daily) (Android app in Kotlin), [alexa-chatgpt-skill](https://github.com/johnnyvernin/alexa-chatgpt-skill) (Alexa skill with an LLM API) and [AI-Image-Detector-MVP](https://github.com/johnnyvernin/AI-Image-Detector-MVP) (AI-generated image detector).

**How I work**

1. **I decide, the model types.** Scope, data and business rules are mine. AI speeds up execution, not the decision.
2. **Verified before shipped.** I test on the real path; if it hasn't passed, it isn't done.

Most of this runs on private code — happy to walk through it on a call.

Contact: [johnnyvernin@gmail.com](mailto:johnnyvernin@gmail.com) · [X](https://x.com/johnnyvernin) · [Instagram](https://www.instagram.com/johnnyvernin) · [LinkedIn](https://www.linkedin.com/in/johnnyvernin)

_Updated December 2026._
