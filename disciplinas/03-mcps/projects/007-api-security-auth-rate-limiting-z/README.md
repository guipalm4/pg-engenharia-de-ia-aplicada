# Exemplo 07 — Segurança de API: Autenticação, RBAC e Rate Limiting para MCP

> Protege a API legada de clientes (Fastify + MongoDB) com JWT, *service tokens*, controle de acesso por papel e rate limiting, e adapta o servidor MCP para se autenticar como serviço e traduzir 401/403/429 em erros que o agente entende.

## Contexto
- Disciplina: Model Context Protocol (MCPs)
- Período: Pós-Graduação em Engenharia de IA Aplicada — UniPDS
- Autor: guipalm4

## Descrição
O exemplo anterior expôs a API legada de clientes como MCP sem nenhuma proteção: qualquer processo que alcançasse `localhost:9999` podia criar ou apagar clientes. Esta aula acrescenta a camada de segurança que um sistema real exige antes de ser entregue a um agente.

São duas peças, ambas na versão finalizada (`-z`); o ponto de partida da aula está na pasta irmã `007-api-security-auth-rate-limiting-template`:

1. **`nodejs-fastify-mongodb-crud-z`** — a API legada, agora com autenticação. Usuários humanos fazem login e recebem um **JWT**; processos automatizados pedem um **service token** (um UUID opaco), emitido só para quem apresenta credenciais válidas mais um segredo administrativo. Rotas de escrita exigem o papel `admin`, e toda requisição autenticada passa por um **rate limit** por token.
2. **`customers-mcp-z`** — o servidor MCP de clientes, que agora exige a variável `SERVICE_TOKEN` para subir, envia o token como `Authorization: Bearer` em cada chamada e converte as respostas 401, 403 e 429 em erros de domínio (`UnauthorizedError`, `ForbiddenError`, `RateLimitError`) devolvidos ao agente como `isError`.

## Tecnologias e Ferramentas
- [x] **MCP** — `@modelcontextprotocol/sdk` (`McpServer`, transporte Stdio)
- [x] **TypeScript** executado direto via Node.js (`--experimental-strip-types`)
- [x] **Fastify** — API REST legada
- [x] **@fastify/jwt** — emissão e verificação de JWT
- [x] **@fastify/rate-limit** — limite de requisições por janela, chaveado pelo token
- [x] **MongoDB** + **Docker Compose** — persistência e infraestrutura local
- [x] **node:test** — testes de integração da API e do servidor MCP
- [x] **Usuários e segredos fixos no código** (`authUsers`, `JWT_SECRET`, `ADMIN_SUPER_SECRET`) — didáticos; não há cadastro de usuários nem cofre de segredos

## Pré-requisitos
- **Node.js v24+** para o servidor MCP; **Node.js v20+** para a API
- **Docker** + **Docker Compose**
- **jq**, para o script `getServiceToken.sh`

## Como executar

### 1. Suba a API protegida
```bash
cd nodejs-fastify-mongodb-crud-z
npm install
npm run infra:up:db            # só o MongoDB
npm start                      # API em http://localhost:9999
npm test                       # login, service token, RBAC e rate limit
```

### 2. Emita um service token
```bash
cd customers-mcp-z
bash getServiceToken.sh        # imprime um token de admin e um de member
```

### 3. Rode o servidor MCP com o token
```bash
npm install
SERVICE_TOKEN=<token> npm start
npm test                       # emite o próprio token e testa as tools via Client MCP
```

Para usar no VS Code Copilot, cole o token em `env.SERVICE_TOKEN` de `.vscode/mcp.json` e recarregue a janela. O token vive só na memória da API: reiniciá-la invalida todos os tokens emitidos.

Sem `SERVICE_TOKEN`, o servidor MCP encerra na partida com `SERVICE_TOKEN env var is required`. Com um token de `member`, `list_customers` funciona e `create_customer` volta com erro de permissão.

## Estrutura do Projeto
```
007-api-security-auth-rate-limiting-z/
├── nodejs-fastify-mongodb-crud-z/
│   ├── src/
│   │   ├── auth.js              # usuários, JWT, service tokens, rate limit, requireRole
│   │   ├── index.js             # registra jwt + rate-limit; rotas de escrita com requireRole('admin')
│   │   ├── config.js            # REQUESTS_PER_MINUTE e conexão MongoDB
│   │   └── db.js
│   ├── test/api.test.js         # login, service token, RBAC member, rate limit, CRUD
│   └── docker-compose.yml
│
└── customers-mcp-z/
    ├── getServiceToken.sh       # emite tokens de admin e de member via curl
    ├── src/
    │   ├── index.ts             # exige SERVICE_TOKEN antes de conectar o transporte
    │   ├── domain/errors.ts     # UnauthorizedError, ForbiddenError, RateLimitError
    │   ├── infrastructure/customer-http-client.ts  # Bearer token + mapeamento de status
    │   └── mcp/                 # tools, resource e prompt (iguais ao exemplo 06)
    └── tests/                   # helper emite token real; testes de token inválido e rate limit
```

## Como funciona
```
Agente ──MCP/stdio──▶ customers-mcp-z ──HTTP + Bearer <service token>──▶ API Fastify
                          │                                                  │
                          │                                   onRequest: rota pública? ─sim─▶ segue
                          │                                              │não
                          │                          token no mapa de service tokens? ─sim─▶ request.user
                          │                                              │não
                          │                                   jwtVerify() ─falha─▶ 401
                          │                                              │
                          │                             rate limit por token ─excedeu─▶ 429
                          │                                              │
                          │                     preHandler requireRole('admin') ─não─▶ 403
                          │                                              │
                          ◀───── 401/403/429 → UnauthorizedError/ForbiddenError/RateLimitError → isError
```

1. **Login humano**: `POST /v1/auth/login` confere usuário e senha e devolve um JWT assinado com `{ username, role }`.
2. **Token de serviço**: `POST /v1/auth/service-token` exige usuário, senha e o `adminSuperSecret`; gera um UUID, guarda `{ username, role }` num `Map` em memória e o devolve.
3. **Hook `onRequest`**: libera `/v1/health` e as duas rotas de auth; para o resto, procura o token no mapa de service tokens e, se não achar, tenta validá-lo como JWT. Em ambos os casos o papel vai para `request.user`.
4. **Rate limit**: o `keyGenerator` usa o próprio token como chave (ou o IP, sem token), então cada cliente tem sua cota de `REQUESTS_PER_MINUTE` requisições por minuto.
5. **RBAC**: `POST`, `PUT` e `DELETE` em `/v1/customers` têm `preHandler: [requireRole('admin')]`; `member` só lê.
6. **Lado MCP**: o `CustomerHttpClient` injeta o header `Authorization` em todas as chamadas e, em `#assertOk`, traduz o status HTTP em erro de domínio; cada tool captura o erro e devolve `structuredContent: { isError: true, message }`.

## Conceitos trabalhados
- [x] **Autenticação por JWT** — `fastify.jwt.sign` no login e `request.jwtVerify()` no hook `onRequest`
- [x] **Service token** — credencial opaca para processos (o servidor MCP), separada do login humano e emitida mediante um segredo administrativo
- [x] **RBAC** — papel (`admin`/`member`) carregado no token e verificado por `requireRole` como `preHandler`
- [x] **Rate limiting por identidade** — `@fastify/rate-limit` com `keyGenerator` baseado no token, não no IP
- [x] **Rotas públicas explícitas** — lista de exceções no hook global de autenticação
- [x] **Erros de domínio no cliente HTTP** — 401/403/429 viram `UnauthorizedError`/`ForbiddenError`/`RateLimitError`
- [x] **Credencial via ambiente no MCP** — `SERVICE_TOKEN` lido de `process.env` e configurado em `.vscode/mcp.json`
- [x] **Testes de segurança** — token inválido, papel insuficiente e esgotamento do rate limit testados de ponta a ponta

## Aprendizados
- [x] Um servidor MCP herda as permissões da credencial que carrega: dar a ele um token de `member` é a forma mais simples de impedir que o agente apague dados.
- [x] Separar o token de serviço do JWT de login permite emitir, limitar e revogar o acesso do agente sem tocar nas credenciais das pessoas.
- [x] Chavear o rate limit pelo token, e não pelo IP, isola os clientes que saem da mesma máquina, como vários servidores MCP locais.
- [x] Traduzir 401, 403 e 429 em mensagens explícitas deixa o agente distinguir "credencial errada", "sem permissão" e "espere e tente de novo".

## Referências
- [Model Context Protocol](https://modelcontextprotocol.io)
- [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector)
- [@fastify/jwt](https://github.com/fastify/fastify-jwt)
- [@fastify/rate-limit](https://github.com/fastify/fastify-rate-limit)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
