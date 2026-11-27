# Engenharia de IA Aplicada — Pós-Graduação UniPDS

> Repositório de projetos práticos desenvolvidos ao longo da pós-graduação em Engenharia de IA Aplicada.
> Cada exemplo é autocontido, documentado e executável localmente.

**Autor:** guipalm4 · **Instituição:** UniPDS · **Início:** 2026

---

## Disciplinas

| # | Disciplina | Projetos |
|---|-----------|---------|
| 01 | [Fundamentos de IA e LLMs](#01--fundamentos-de-ia-e-llms) | 14 exemplos |
| 02 | [APIs de IA Generativa e Prompt Engineering](#02--apis-de-ia-generativa-e-prompt-engineering) | 7 projetos |
| 03 | [Model Context Protocol (MCPs)](#03--model-context-protocol-mcps) | 7 projetos + 2 em TO-DO |
| 04 | [Criação de Agentes](#04--criação-de-agentes) | 7 projetos |
| 05 | [Ferramentas de IA para UX & UI](#05--ferramentas-de-ia-para-ux--ui) | 5 projetos |
| 06 | [AI-Ops e Engenharia Agêntica](#06--ai-ops-e-engenharia-agêntica) | 13 projetos |
| 07 | [Ferramentas de IA para Gestão de Projetos](#07--ferramentas-de-ia-para-gestão-de-projetos) | 4 projetos |
| 11 | [Projeto Integrador: Capstone AI Researcher](#11--projeto-integrador-capstone-ai-researcher) | 1 projeto, em andamento (repositório próprio) |

---

## 01 · Fundamentos de IA e LLMs

Explora os fundamentos práticos de modelos de linguagem, machine learning no browser e Node.js, IA agentiva e uso de MCP como infraestrutura de desenvolvimento assistido por IA.

### Machine Learning com TensorFlow.js

| # | Projeto | O que demonstra |
|---|---------|----------------|
| 000 | [Classificação de Perfil com Rede Neural](disciplinas/01-fundamentos-IA-LLM/projects/exemplo-000/README.md) | Rede neural densa em Node.js classifica perfis em `premium`, `medium` ou `basic` usando `@tensorflow/tfjs-node` |
| 001 | [Recomendações em Mini E-commerce](disciplinas/01-fundamentos-IA-LLM/projects/exemplo-001/README.md) | Modelo TensorFlow.js no browser prevê probabilidade de compra e gera lista de recomendações por usuário |

### IA em Jogos

| # | Projeto | O que demonstra |
|---|---------|----------------|
| 002 | [Duck Hunt JS — Vencendo Qualquer Jogo](disciplinas/01-fundamentos-IA-LLM/projects/exemplo-002-vencendo-qualquer-jogo/README.md) | Reimplementação do Duck Hunt como base para explorar como IAs aprendem a jogar e vencer jogos digitais |

### LLM Local no Navegador — Chrome Built-in AI

Série de três demos progressivos usando o **Gemini Nano on-device** via Chrome AI API — sem servidor, sem API key, inferência 100% local.

| # | Projeto | O que demonstra |
|---|---------|----------------|
| 003 | [Web AI 01 — LLM Local no Navegador](disciplinas/01-fundamentos-IA-LLM/projects/exemplo-003-webai01/README.md) | Inferência com `LanguageModel` API nativa do Chrome, sem dependências externas |
| 004 | [Web AI 02 — Temperature e Top-K](disciplinas/01-fundamentos-IA-LLM/projects/exemplo-004-webai02-temperature-and-topK/README.md) | Controle em tempo real dos parâmetros de amostragem e cancelamento de geração via `AbortController` |
| 005 | [Web AI 03 — Entrada Multimodal](disciplinas/01-fundamentos-IA-LLM/projects/exemplo-005-webai03-multimodal/README.md) | Texto, imagem e áudio como entrada; resposta traduzida automaticamente com Chrome Translation API |

### IA Agentiva com Playwright MCP

Série sobre agentes que controlam um browser real via **Playwright MCP** — navegação, extração de dados e geração de testes sem intervenção humana.

| # | Projeto | O que demonstra |
|---|---------|----------------|
| 006 | [Playwright MCP — Geração de Testes](disciplinas/01-fundamentos-IA-LLM/projects/exemplo-006-playwright-testes/README.md) | Agente observa uma aplicação real e gera testes Playwright TypeScript que passam no CI |
| 007 | [Playwright MCP — Navegação Agentiva](disciplinas/01-fundamentos-IA-LLM/projects/exemplo-007-playwright-navegacao/README.md) | Agente navega em múltiplas páginas, extrai dados de um perfil público e preenche um formulário real |

### MCP como Ferramenta de Desenvolvimento

| # | Projeto | O que demonstra |
|---|---------|----------------|
| 008 | [Context7 MCP + Better Auth + Next.js](disciplinas/01-fundamentos-IA-LLM/projects/exemplo-008-context7/README.md) | Uso do Context7 MCP para consultar documentação atualizada durante a geração de código — aplicado a um demo de autenticação OAuth com Next.js e SQLite |
| 009 | [Grafana MCP + Observabilidade + Diagnóstico de Bugs](disciplinas/01-fundamentos-IA-LLM/projects/exemplo-009-grafana-mcp/README.md) | Uso do Grafana MCP para investigar bugs de produção via linguagem natural no IDE — consultando métricas, logs e traces de uma app Node.js com OpenTelemetry |

### Modelos Locais com Ollama

| # | Projeto | O que demonstra |
|---|---------|----------------|
| 010 | [Modelos Locais com Ollama: Censura, Alinhamento e Chain-of-Thought](disciplinas/01-fundamentos-IA-LLM/projects/exemplo-010-ollama/README.md) | Comparação entre modelo sem guardrails (`llama2-uncensored:7b`) e modelo alinhado (`gpt-oss:20b`) com raciocínio interno visível via campo `thinking` — tudo rodando localmente via Ollama |

### LLMs via API Gateway

| # | Projeto | O que demonstra |
|---|---------|----------------|
| 011 | [Acesso Unificado a LLMs com OpenRouter](disciplinas/01-fundamentos-IA-LLM/projects/exemplo-011-openrouter/README.md) | Uso do OpenRouter como gateway OpenAI-compatível para acessar o Gemma 3 27B (Google AI Studio) via tier gratuito — com roteamento transparente e rastreamento de custo por token |

### Embeddings e Busca Semântica

| # | Projeto | O que demonstra |
|---|---------|----------------|
| 012 | [Busca Semântica em PDF com Embeddings e Neo4j](disciplinas/01-fundamentos-IA-LLM/projects/exemplo-012-embeddings-neo4j/README.md) | Pipeline completo de indexação vetorial: PDF → chunks → embeddings locais (HuggingFace Transformers) → Neo4j Vector Store → busca por similaridade semântica em linguagem natural |
| 013 | [RAG Completo com Embeddings, Neo4j e OpenRouter](disciplinas/01-fundamentos-IA-LLM/projects/exemplo-013-embeddings-neo4j-rag/README.md) | Pipeline RAG end-to-end: indexação de PDF com embeddings locais no Neo4j Vector Store e geração de respostas via LLM (OpenRouter) orquestrado pelo LangChain com `RunnableSequence` |

---

## 02 · APIs de IA Generativa e Prompt Engineering

Explora o consumo de APIs de IA generativa em produção: autenticação, roteamento inteligente entre modelos, prompt engineering e testabilidade de integrações com LLMs.

### Roteamento e Gateway de LLMs

| # | Projeto | O que demonstra |
|---|---------|----------------|
| 001 | [Smart Model Router Gateway](disciplinas/02-APIs-IA-generativa-prompt-engineering/projects/001-smart-model-router-gateway/README.md) | Gateway HTTP (Fastify) que roteia requisições para o melhor LLM de um pool via OpenRouter, selecionando por estratégia configurável de preço, latência ou throughput |

### Grafos de Agentes com LangGraph

| # | Projeto | O que demonstra |
|---|---------|----------------|
| 002 | [Roteador de Intenções com LangGraph](disciplinas/02-APIs-IA-generativa-prompt-engineering/projects/002-langchain-intro/README.md) | Grafo de estado (LangGraph) com roteamento condicional que detecta intenção em mensagens de texto (uppercase / lowercase / fallback) e expõe o grafo via API Fastify e LangGraph Studio |
| 003 | [Agendamento Médico Conversacional](disciplinas/02-APIs-IA-generativa-prompt-engineering/projects/003-medical-appointment-z/README.md) | Sistema de agendamento e cancelamento de consultas por linguagem natural: LangGraph com roteamento condicional real, extração de entidades via structured output Zod, serviço in-memory com verificação de conflito e LangSmith tracing |
| 004 | [Recomendador de Músicas com Memória Persistente](disciplinas/02-APIs-IA-generativa-prompt-engineering/projects/004-song-highlights-z/README.md) | Chatbot conversacional de recomendação musical com grafo LangGraph multi-nó (chat, savePreferences, summarize), memória de longo prazo em PostgreSQL via checkpointer/store, preferências por usuário em SQLite e sumarização automática de histórico com Zod structured output |
| 005 | [Defesa contra Prompt Injection com LangGraph e Guardrails LLM](disciplinas/02-APIs-IA-generativa-prompt-engineering/projects/005-safeguard-prompt-injection-z/README.md) | Demo educacional de ataque e defesa: grafo LangGraph com nó guardrail dedicado (`gpt-oss-safeguard-20b`) que intercepta prompts maliciosos antes do agente principal, demonstrando por que regras em system prompt são insuficientes sem um modelo de segurança separado |
| 006 | [RAG com NL2Cypher: Análise de Vendas em Neo4j](disciplinas/02-APIs-IA-generativa-prompt-engineering/projects/006-rag-neo4j-students-z/README.md) | Pipeline RAG que converte perguntas em linguagem natural para Cypher via LangGraph multi-nó (planejamento, geração, execução, autocorreção e síntese analítica), consultando grafo Neo4j de estudantes/vendas/progresso e exposto via API Fastify |
| 007 | [Análise de Documentos com LLM Multimodal e LangGraph](disciplinas/02-APIs-IA-generativa-prompt-engineering/projects/007-doc-analysis/README.md) | Pipeline Q&A sobre PDFs: LangGraph com `StateGraph` Zod, PDF enviado como `image_url` base64 para modelo de visão (Gemini 2.5 Flash via OpenRouter) e exposto via Fastify com upload multipart |

---

## 03 · Model Context Protocol (MCPs)

Explora a criação e composição de servidores MCP para conectar agentes LLM a fontes de dados externas, sistemas de arquivos e bancos de dados — transformando ferramentas arbitrárias em primitivas nativas de agente.

### Agentes com Múltiplos MCP Tools

| # | Projeto | O que demonstra |
|---|---------|----------------|
| 001 | [Agente com Múltiplos MCP Tools](disciplinas/03-mcps/projects/001-multiple-mcp-tools-z/README.md) | Agente LangGraph que coordena três MCP tools (MongoDB, Filesystem e CSV-to-JSON) para executar um pipeline de dados completo via linguagem natural: CSV → JSON → MongoDB → query analítica → relatório em disco |
| 002 | [Agente Google Trends: Transformando Serviços em Ferramentas](disciplinas/03-mcps/projects/002-google-trends-agent/README.md) | Agente LangGraph que encapsula a API SerpAPI/Google Trends como `tool()` LangChain para recomendar títulos de vídeo com dados reais de tendência via grafo researcher → responder exposto por API Fastify |
| 003 | [Agentes de Desenvolvimento com GitHub Copilot Custom Agents](disciplinas/03-mcps/projects/003-dev-instructions-agents/README.md) | Quatro agentes especializados definidos em `.github/agents/*.agent.md` cobrindo o pipeline completo de qualidade: developer TDD, playwright planner, test generator e test healer autônomo — com servidor MCP Playwright declarado inline nas definições |
| 004 | [Skills: Conhecimento Modular para Agentes de IA](disciplinas/03-mcps/projects/004-skills/README.md) | Instalação e uso de skills via `npx skills` — pacotes de conhecimento (`ffmpeg`, `find-skills`, `neo4j-cypher-guide`) que complementam MCPs estendendo agentes com guias especializados rastreados por `skills-lock.json` |

### Criação de Servidores MCP

| # | Projeto | O que demonstra |
|---|---------|----------------|
| 005 | [MCP do Zero: Servidor de Criptografia](disciplinas/03-mcps/projects/005-mcps-do-zero-z/README.md) | Servidor MCP construído do zero com o `@modelcontextprotocol/sdk` que expõe criptografia AES-256-CBC (chave derivada por scrypt) como Tools (`encrypt_message`/`decrypt_message`), Resource (`encryption://info`) e Prompt — schemas Zod tipados, transporte Stdio e testes de integração com `Client` MCP real |
| 006 | [Sua API Legada como MCP](disciplinas/03-mcps/projects/006-your-legacy-api-as-mcp/README.md) | Padrão *legacy API as MCP*: uma camada MCP fina envolve uma API REST legada (Fastify + MongoDB) e expõe o CRUD de clientes como Tools (list/get/create/update/delete), Resource (`customers://api-info`) e Prompt — separação em camadas DDD, `CustomerHttpClient` falando HTTP com a API e testes de integração via `Client` MCP real |

### Segurança e Distribuição de Servidores MCP

| # | Projeto | O que demonstra |
|---|---------|----------------|
| 007 | [Segurança de API: Autenticação, RBAC e Rate Limiting para MCP](disciplinas/03-mcps/projects/007-api-security-auth-rate-limiting-z/README.md) | A API legada de clientes ganha JWT para pessoas, *service token* para processos, RBAC `admin`/`member` e rate limit por token; o servidor MCP passa a se autenticar via `SERVICE_TOKEN` e traduz 401/403/429 em erros de domínio que o agente recebe como `isError` |
| 008 | ⏳ TO-DO — [Publicando MCPs em npm privado](disciplinas/03-mcps/projects/008-publishing-mcps-private-npm/TODO.md) | Aula ainda não assistida; código do gabarito versionado |
| 009 | ⏳ TO-DO — [Usando MCP com LangChain](disciplinas/03-mcps/projects/009-using-mcp-with-langchain/TODO.md) | Aula ainda não assistida; código do gabarito versionado |

---

## 04 · Criação de Agentes

Explora a construção de agentes autônomos do zero: o ciclo perceber→planejar→agir→avaliar, guardrails de segurança, observabilidade e a separação entre a definição declarativa do agente e o runtime que o executa.

### Agentes Orientados a Contratos

| # | Projeto | O que demonstra |
|---|---------|----------------|
| 001 | [Agentes Orientados a Contratos](disciplinas/04-criacao-de-agentes/projects/001-contratos/README.md) | Runtime Python genérico que executa agentes definidos 100% por contratos Markdown/YAML (nove arquivos: identidade, ciclo, decisão, skills, limites, ganchos, memória) — loop perceber→planejar→agir→avaliar com structured output forçado, circuit breaker com autocorreção, guardrails (ferramentas obrigatórias, confirmação humana, limites de tempo/tokens/estagnação), telemetria estruturada em `trace.json` e quatro modos de operação |
| 002 | [Por Dentro do Runtime](disciplinas/04-criacao-de-agentes/projects/002-runtime/README.md) | Mergulho nos internos do runtime de 001: mesmo código, perspectiva invertida — mapeia cada chave YAML do contrato ao módulo Python que a lê (`contratos.py`, `ciclo.py`, `planejador.py`, `ferramentas.py`, `executor.py`, `telemetria.py`), detalhando o circuit breaker e o debug de agentes via `trace.json` (relacionar cada etapa do trace ao código que a gerou) |
| 003 | [Observabilidade: um Agente que Analisa Outro](disciplinas/04-criacao-de-agentes/projects/003-observabilidade/README.md) | Introduz o `trace-analyzer`, um segundo agente declarativo (sem código próprio) que roda no mesmo runtime e consome o `trace.json` do `monitor-agent` para diagnosticar a execução via pipeline obrigatório de 5 análises (saúde → performance → conformidade → anomalias → veredito), emitindo `analise.json` e um relatório `analise-agente.md` — prova de que o runtime é agnóstico ao domínio |
| 004 | [Tipos de Agente: o Goal-Oriented `backlog-decomposer`](disciplinas/04-criacao-de-agentes/projects/004-tipos-agentes-e-projetos/README.md) | Introduz o `backlog-decomposer`, agente do tipo `goal_oriented` que decompõe um objetivo de produto em backlog estruturado (épicos → stories → critérios → riscos → perguntas → backlog) — demonstrando que trocar o campo `tipo` no contrato muda as instruções injetadas no prompt e todo o comportamento, com três agentes de tipos/domínios distintos no mesmo runtime |
| 005 | [Arquiteturas Cognitivas: ReAct Plugável sobre o Mesmo Runtime](disciplinas/04-criacao-de-agentes/projects/005-arquiteturas-cognitivas/README.md) | Generaliza o `formato_saida` do planejador para ser lido do contrato (em vez de fixo no código) e introduz a arquitetura ReAct via flag `--arquitetura`, que sobrescreve `planner.md`/`executor.md` do agente em `architectures/react/` sem alterar o runtime — campo `raciocinio` obrigatório força a LLM a explicitar o que sabe, o que falta e por que escolheu a próxima ação, visível como `[raciocinio]` no console e persistido no `trace.json` |
| 006 | [Evals e Frameworks de Mercado: Comparando Arquiteturas Cognitivas](disciplinas/04-criacao-de-agentes/projects/006-evals-e-frameworks-mercado/README.md) | Adiciona as arquiteturas Plan-and-Execute (plano gerado 1x, executado sem nova chamada à LLM) e Reflection (autocrítica com limiar de aprovação e teto de reflexões), e um eval harness (`benchmark`/`comparar`) que roda um dataset de 5 incidentes contra as 4 arquiteturas (padrão, ReAct, Plan-and-Execute, Reflection), medindo taxa de conclusão, tokens, cobertura de ferramentas e tempo — mais `equivalencias/`, mapeando linha a linha os mesmos contratos para `AgentExecutor`/`create_react_agent` (LangChain) e `StateGraph` (LangGraph) |
| 007 | [De Mock para Real: Padrão Adapter e Tools REST](disciplinas/04-criacao-de-agentes/projects/007-de-mock-para-real/README.md) | Introduz o padrão Adapter no runtime: skills do `monitor-agent` declaram `tipo_implementacao: rest` + blocos `conexao`/`limites` no contrato, `_resolver_adapter` (`ferramentas.py`) despacha dinamicamente para `adapters/rest_adapter.py` (HTTP com retries, timeout e auth `X-API-Key` lida do `.env`) contra uma API FastAPI local (`api_local/server.py`, 3 endpoints com dados consistentes) — mock continua sendo o default (backward compatible, fallback em `ImportError`), mock e real convivem no mesmo agente, e cada resultado REST carrega marcas de proveniência (`_adapter`, `_latencia_ms`) no `trace.json` |

---

## 05 · Ferramentas de IA para UX & UI

Explora a IA como camada de Engenharia de Software aplicada ao ciclo de produto digital: discovery e refinamento de requisitos, prototipação, agentes de CLI, automação/MCP e integração de IA em aplicações reais.

### Discovery e Refinamento de Requisitos

| # | Projeto | O que demonstra |
|---|---------|----------------|
| 001 | [Discovery & Refinement: Requisitos, Dados e UX Writing com IA](disciplinas/05-ferramentas-de-IA-para-UI-UX/projects/001-discovery-refinement/README.md) | Pipeline de três estágios via System Instructions do Google AI Studio: refina um requisito ambíguo de Pix Agendado em análise de risco e fluxo Mermaid, sanitiza/prioriza feedbacks brutos de usuários em backlog, e gera mensagens de UX writing padronizadas em JSON |

### Figma/Stitch to Code com Design Tokens

| # | Projeto | O que demonstra |
|---|---------|----------------|
| 002 | [PixApp: Figma/Stitch to Code com Design Tokens em Angular 21](disciplinas/05-ferramentas-de-IA-para-UI-UX/projects/002-pix-app/README.md) | App Angular 21 (Standalone Components) de transferência Pix onde cada tela nasce de um prompt que converte briefing de branding, spec do Figma Dev Mode ou HTML bruto do Google Stitch em componentes que consomem exclusivamente CSS Custom Properties como Design Tokens, com acessibilidade (WAI-ARIA) especificada via prompt dedicado |

### Workflow Spec-Driven com Agentes de IA

| # | Projeto | O que demonstra |
|---|---------|----------------|
| 003 | [CFP Platform: Nx Monorepo com NestJS + Angular 21](disciplinas/05-ferramentas-de-IA-para-UI-UX/projects/003-cfp-platform/README.md) | Plataforma de Call for Papers construída em monorepo Nx (API NestJS + frontend Angular 21 com Signals) seguindo workflow spec-driven via OpenSpec — cada feature nasce de proposal/design/spec versionados (`openspec/`) antes da implementação, com DTOs compartilhados entre backend e frontend |
| 004 | [CFP Platform v1: E2E com Cypress Tradicional e Cypress AI](disciplinas/05-ferramentas-de-IA-para-UI-UX/projects/004-cfp-platform-v1/README.md) | Evolução do CFP Platform com suíte de testes E2E em Cypress para o fluxo de cadastro de evento, comparando testes tradicionais por seletor com testes semânticos via `cy.prompt` (Cypress AI) — precedidos por reconhecimento da UI real via Playwright MCP, tudo formalizado como uma nova mudança OpenSpec (`create-event-tests`) |

### IA Generativa Integrada em Aplicação Real

| # | Projeto | O que demonstra |
|---|---------|----------------|
| 005 | [Brag-Bot: Gerador de Brag Documents com Genkit + Gemini](disciplinas/05-ferramentas-de-IA-para-UI-UX/projects/005-brag-bot/README.md) | App Angular 21 SSR (Express) que transforma um relato informal de conquista profissional em um Brag Document estruturado (contexto, impacto, métricas) via flow Genkit com output JSON forçado por schema Zod, rodando sobre o Gemini 2.5 Flash |

---

## 06 · AI-Ops e Engenharia Agêntica

Trilha de laboratórios incrementais de AI-Ops e Engenharia de Plataforma: cada projeto `NNN` reaproveita o código do `NNN-1` anterior e evolui um recorte pontual, do conceito de IA consultiva até um ecossistema de agentes autônomos que operam infraestrutura real.

| # | Projeto | O que demonstra |
|---|---------|----------------|
| 001 | [Da Automação à Inteligência Agêntica](disciplinas/06-aiops-engenharia-agentica/projects/001-da-automacao-a-inteligencia-agentica/README.md) | Primeiro agente CrewAI da trilha: um Arquiteto de Cloud que consulta uma tool de políticas de compliance antes de desenhar um bucket S3, em vez de responder de memória — a passagem de IA generativa solta para IA consultiva |
| 002 | [Geração, Auditoria e Self-Healing com IA](disciplinas/06-aiops-engenharia-agentica/projects/002-geracao-auditoria-e-self-healing-com-IA/README.md) | Pipeline sequencial de dois agentes: o arquiteto grava um `main.tf` real em disco e um Engenheiro de DevSecOps o audita em duas camadas — Checkov (CLI real, via `subprocess`) para segurança genérica e OPA simulado para governança corporativa — realimentando as falhas ao gerador |
| 003 | [Orquestração SRE Assistida por IA](disciplinas/06-aiops-engenharia-agentica/projects/003-orquestracao-sre-assistida-por-ia/README.md) | Entra o terceiro papel, o Engenheiro de SRE: uma Crew de três tasks desenha o manifesto Kubernetes por template, faz o *sync* GitOps chamando `kubectl apply` de verdade — restrito por allowlist de contextos descartáveis e com validação server-side antes de mutar — e decide o rollout analisando métricas de canário contra limiares determinísticos, falhando fechado |
| 004 | [Reduzindo o MTTR com Inteligência Agêntica](disciplinas/06-aiops-engenharia-agentica/projects/004-reduzindo-mttr-com-inteligencia-agentica/README.md) | Inverte o sentido do pipeline: em vez de construir, investiga o que quebrou. Um SRE de plantão com `allow_delegation` correlaciona métrica (Prometheus), trace (Jaeger) e evento de pod pelo framework ReAct até a causa raiz, e o Arquiteto grava o hotfix em YAML — fechando o loop de self-healing que a aula 002 só insinuou |
| 005 | [Observabilidade Preditiva](disciplinas/06-aiops-engenharia-agentica/projects/005-observabilidade-preditiva/README.md) | Desloca o pipeline no tempo: em vez de diagnosticar o incidente em curso, antecipa-o. Um agente de AIOps encadeia as três camadas de uma plataforma de observabilidade — traduz linguagem natural para PromQL, projeta a série temporal para prever a saturação do volume em 4 horas e materializa o dashboard do incidente em JSON pronto para o Grafana |
| 006 | [ChatOps e Human-in-the-Loop](disciplinas/06-aiops-engenharia-agentica/projects/006-chatops-e-human-in-the-loop/README.md) | Primeira aula com interface: um simulador de Slack em Streamlit onde o agente recebe pedidos de infraestrutura em linguagem natural e precisa exigir aprovação humana antes de executar o que é destrutivo — o padrão *human-in-the-loop* e a assimetria entre um portão determinístico na tool e o julgamento de risco que o modelo faz antes de chamá-la |
| 007 | [DevSecOps com Agentes de IA](disciplinas/06-aiops-engenharia-agentica/projects/007-devsecops-com-agentes-de-IA/README.md) | Primeira aula em que o agente **consome** um artefato de outra ferramenta em vez de gerar o seu: um Analista de DevSecOps lê um relatório de scan de container, separa o backdoor da `xz` (CVE-2024-3094) do ruído e escreve o parecer executivo — triagem de vulnerabilidade como o trabalho que se automatiza, e o julgamento em prosa como o entregável que nenhum validador aceita ou rejeita |
| 008 | [Otimização Inteligente de CI/CD](disciplinas/06-aiops-engenharia-agentica/projects/008-otimizacao-inteligente-de-cicd/README.md) | Um Engenheiro de Platform lê um workflow de GitHub Actions que roda `npm install` do zero a cada push, reescreve o YAML com cache e estima o tempo economizado — com o **enunciado** como objeto de estudo: a dica que entrega o diagnóstico entre parênteses estreita o espaço de solução que o agente explora |
| 009 | [FinOps com Agentes de IA](disciplinas/06-aiops-engenharia-agentica/projects/009-finops-com-agentes-de-IA/README.md) | Primeira aula cujo entregável é um **número**, e não um artefato que um validador aceita ou rejeita: um Consultor de FinOps lê um inventário com um volume EBS órfão, um Elastic IP solto e uma `m5.4xlarge` a 2,5% de CPU, e calcula a economia mensal — zumbi e rightsizing são duas aritméticas distintas, e só uma delas fecha com o que está no arquivo |
| 010 | [RAG e Auto-Remediação](disciplinas/06-aiops-engenharia-agentica/projects/010-rag-e-auto-remediacao/README.md) | Traz o padrão RAG: um SRE de Resposta a Incidentes recebe o alerta de saturação de conexões no PostgreSQL, consulta o runbook oficial do serviço por uma tool de recuperação e devolve o plano de remediação com o rascunho do post-mortem — a resposta deixa de vir da memória do modelo |
| 011 | [Guardrails e Governança](disciplinas/06-aiops-engenharia-agentica/projects/011-guardrails-e-governanca/README.md) | Depois de dez aulas ampliando o que os agentes fazem sozinhos, esta marca onde a autonomia para: um `Safety_SRE` propõe o `kubectl set image` para a tag estável acompanhado de `--dry-run=client`, e a execução fica atrás de um portão de aprovação no terminal — o *human-in-the-loop* da aula 006 sem tool e sem interface, com o guardrail escrito na estrutura do orquestrador em vez de pedido no prompt |
| 012 | [Projeto Final: Orquestração Hierárquica](disciplinas/06-aiops-engenharia-agentica/projects/012-projeto-final-orquestracao-hierarquica/README.md) | Fecha a trilha invertendo o desenho de todas as aulas anteriores: em vez de uma `Task` por agente executada na ordem declarada, uma única missão multidomínio — `checkout-api` fora do ar, backdoor na `xz` e custo 40% acima — entregue a um `Nexus Manager` que decide em runtime a quem perguntar o quê, delegando ao SRE, ao DevSecOps e ao FinOps por chamadas de tool e consolidando as respostas num relatório executivo |
| 013 | [Projeto Final Dockerizado: o Nexus-Bot no Kubernetes](disciplinas/06-aiops-engenharia-agentica/projects/013-projeto-final-orquestracao-hierarquica-dockerizado/README.md) | Tira a crew hierárquica do `uv run` e a trata como carga de plataforma: a mesma imagem Docker serve o `Job` que executa a missão e o `Deployment` do painel Streamlit, com a chave da Groq vindo de um `Secret`, uma nuvem simulada em LocalStack alcançada por Service Discovery (`http://localstack:4566`) e o manifesto comentado de um Ollama no cluster como alternativa de LLM local |

---

## 07 · Ferramentas de IA para Gestão de Projetos

Trilha de *system prompts* para gestão de projetos, percorrendo um caso único — o **RouteWise**, sistema de gestão de frota com 140 veículos — da transcrição de uma reunião de discovery até o portfólio com OKRs. A herança entre os módulos é documental: o artefato produzido em cada um é o insumo do seguinte, e o que se documenta é a iteração sobre o prompt.

| # | Projeto | O que demonstra |
|---|---------|----------------|
| 001 | [Planejamento e Escopo com IA](disciplinas/07-ferramentas-de-IA-para-gestao-de-projetos/projects/001-planejamento-e-escopo/README.md) | Abre a trilha do RouteWise: um Requirements Copilot converte a transcrição bruta de uma reunião de discovery em backlog estruturado — mapa de domínios e stakeholders, épicos, User Stories validadas por INVEST critério a critério, critérios de aceite em Gherkin e cards de Jira — sob um protocolo que proíbe inventar valores numéricos e transforma cada lacuna em `[A CONFIRMAR COM STAKEHOLDER]` mais uma pergunta endereçada ao stakeholder |
| 002 | [Priorização de Backlog com IA](disciplinas/07-ferramentas-de-IA-para-gestao-de-projetos/projects/002-priorizacao-de-backlog/README.md) | Pontua o backlog do RouteWise em RICE e WSJF na mesma passada — alcance e evidência de um lado, custo de adiar dividido pelo tamanho do trabalho do outro — reconcilia os dois num ranking com desempate por Cost of Delay, e fecha com Flags que apontam onde a ordem não é acionável: Confidence abaixo de 70%, dependência técnica não resolvida e item que depende de trabalho ausente do backlog |
| 003 | [Cronograma e Capacidade com IA](disciplinas/07-ferramentas-de-IA-para-gestao-de-projetos/projects/003-cronograma-e-capacidade/README.md) | Converte o backlog priorizado do RouteWise em cronograma de 6 sprints sob capacidade real a 65% — 22 SP por sprint, 18 na que absorve os feriados — inferindo dependências implícitas a partir de componente técnico compartilhado (gateway, pipeline, fornecedor, pessoa-chave), separando a cadeia que define a data final da que sustenta o OKR, e respondendo a três simulações what-if sobre o plano gerado com opções e trade-offs explícitos em vez de um único plano revisado |
| 004 | [Estimativas e Previsões Probabilísticas com IA](disciplinas/07-ferramentas-de-IA-para-gestao-de-projetos/projects/004-estimativas-e-previsoes/README.md) | Troca a data única do MVP do RouteWise por um intervalo de confiança: estimativas de três pontos com o Pessimista ancorado em risco técnico, PERT e variância por história com as de maior incerteza ligadas a uma ação de redução, e um script Monte Carlo que modela a espera pelo hardware como segunda trilha e gera P50/P85/P95 para comparar com o cronograma do módulo 003 |

---

## 11 · Projeto Integrador: Capstone AI Researcher

Projeto integrador que junta os conceitos da pós num único sistema em produção: um pesquisador de IA que responde perguntas sobre demonstrações financeiras da CVM com RAG corretivo em LangGraph (pgvector, fallback para busca web, citação obrigatória e guardrail), servidor MCP, frontend com streaming, observabilidade com Langfuse e deploy no GCP. Por depender de CI/CD e infraestrutura presos ao repositório, o código vive num repositório próprio; o andamento aula a aula está no [`WORKFLOW.md`](disciplinas/11-projeto-integrador-capstone/WORKFLOW.md) da disciplina.

| # | Projeto | O que demonstra |
|---|---------|----------------|
| — | ⏳ [AI Researcher](https://github.com/guipalm4/ai-researcher) (em andamento) | Monorepo pnpm/Turborepo com API Fastify, web Angular e corpus CVM, construído aula a aula a partir do seed do professor |

---

## Estrutura do Repositório

```
disciplinas/
└── 01-fundamentos-IA-LLM/
    ├── docs/          # Ementa, material de apoio e indicações de leitura
    └── projects/      # Um diretório por exemplo, com README próprio
shared/
└── templates/         # Templates reutilizáveis (README, commits)
.claude/
└── commands/          # Skills do Claude Code usadas no repositório
```

---

## Como usar este repositório

Cada projeto é independente. Para executar qualquer exemplo:

1. Acesse o diretório do projeto
2. Leia o `README.md` local — ele contém pré-requisitos, setup e comandos
3. Siga a seção **Como executar**

Nenhum projeto exige que outro esteja rodando em paralelo.
