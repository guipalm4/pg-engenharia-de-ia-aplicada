# Workflow — Disciplina 11 (Projeto Integrador: Capstone AI Researcher)

Guia de retomada. Se você voltou depois de um tempo, leia daqui.

## Estado atual

> **Início em 27/11/2026.** Opção B: construir o projeto aula a aula a partir do seed, com os
> prompts do professor. O código **não mora neste repositório**: está em
> [`guipalm4/ai-researcher`](https://github.com/guipalm4/ai-researcher), clonado em
> `~/Dev/Projects/Personal/unipds/ai-researcher`.
>
> **Ponto de partida:** o seed equivale à Unidade 1 pronta em código. Terreno montado em
> 27/11/2026 (seção abaixo): build, testes e stack local verdes. O GCP ainda não existe na sua conta.
>
> **Próximo passo:** os três logins e a aba Actions (seção *Terreno*), depois a aula 1.6
> (`git aula 1.6`).
> _Atualize esta seção e a tabela de aulas ao terminar cada aula._

## O repositório do projeto

| Remoto | Aponta para | Uso |
|---|---|---|
| `origin` | `guipalm4/ai-researcher` (público) | Seu código; o CI faz deploy a cada push na `main` |
| `capstone` | `unipds-engenharia-de-ia-aplicada/capstone-project-ai-researcher` | Projeto completo do professor. Tags `v1`…`v6`, uma por bloco. Push desativado |
| `upstream` | `unipds-engenharia-de-ia-aplicada/ai-researcher-seed` | Seed original. Push desativado |

O `ai-researcher` é um fork do seed no GitHub. O seed, por sua vez, não é fork do projeto completo:
é o histórico dele cortado no branch `starter`,
que é a `v1` mais duas correções (project id sem valor fixo e coleta tolerante da CVM).

Prompts de cada aula:
[`capstone-project-ai-researcher/prompts_aula`](https://github.com/unipds-engenharia-de-ia-aplicada/capstone-project-ai-researcher/tree/main/prompts_aula).
Rodam no Claude Code, na raiz do `ai-researcher`, exceto onde o arquivo indica outro destino
(Claude Design na 4.1; a tool MCP `perguntar` na 3.4).

## As três regras

1. **Rota de fuga por unidade.** Se ficar mais de uma unidade atrás, ou se o seu código se afastar
   do do professor a ponto de os prompts seguintes não encaixarem, alcance pela tag:
   `git fetch capstone --tags && git merge v<N>`. Os conflitos esperados são só as duas correções
   do `starter`. Siga dali sem refazer o que ficou para trás e registre a aula como "alcançada".
2. **Custo coberto pelo crédito.** US$ 100 de GCP do GitHub Student Pack. O Cloud SQL (~US$ 10–15
   por mês) é o único custo fixo; Vertex AI e Serper cobram por chamada. Ao terminar, ou se a
   disciplina parar, faça a 5.3 (desligar o ambiente) para não queimar o crédito.
3. **O WIF fica preso ao nome do repositório.** Ao seguir o `infra/README.md`, o
   `attribute.repository` é `guipalm4/ai-researcher`, não o do professor. Renomear o repo depois
   disso quebra o deploy.

Com os workflows habilitados (seção *Terreno*), o CI fica vermelho a cada push até a 1.6 e a 1.7 configurarem o GCP e as variáveis do GitHub
Actions. Não é bug.

## Terreno (máquina), montado em 27/11/2026

| O quê | Como ficou |
|---|---|
| `gcloud` 594, componente `cloud-sql-proxy`, `firebase` 15, `psql` (libpq) | Homebrew. `psql` e componentes do gcloud entraram no `path.zsh` dos dotfiles |
| Node | `24.22.3` fixo no `ai-researcher` por `.tool-versions` **local** (em `.git/info/exclude`): o Angular CLI exige ≥ 24.15 e o CI usa sempre o 24 mais novo |
| Linha de base | `pnpm install`, `pnpm build`, `pnpm test` e `pnpm lint` verdes; `docker compose up -d --build --wait` sobe Postgres+pgvector, API e web; `/api/health` → `database: ok` |
| Prompts | `git aula 2.1` (alias local do git) mostra os prompts da aula direto do remoto `capstone`; sem argumento válido, lista as aulas que têm prompts |
| `gh` | Padrão da pasta é `guipalm4/ai-researcher` (`gh repo set-default`). Antes era o seed do professor, e os `gh variable set` da 1.6 iriam para lá. Conferir com `gh repo set-default --view` |
| GitHub Actions | **Pendente.** O repositório é um fork, e o GitHub costuma deixar os workflows de forks desativados até a autorização do dono. Em 03/12/2026 havia 0 workflows registrados; enquanto for assim, o item 2 do `capstone:check` dá 404 |

**Falta só o que é interativo e seu** (no terminal, fora do Claude Code):

```bash
gcloud auth login
gcloud auth application-default login   # a que todo mundo esquece: "could not find default credentials"
firebase login
```

E, no navegador, antes do primeiro push: abrir a
[aba Actions](https://github.com/guipalm4/ai-researcher/actions) e habilitar os workflows, se o aviso
aparecer. Sem isso, o push da 1.7 pode não disparar o deploy.

`pnpm capstone:check --url http://localhost:3000` dá 1/3 localmente: o item 1 exige HTTPS público
e o 2 exige o workflow registrado. Contra a URL do Cloud Run, depois da 1.7, chega a 3/3.

### Hábito por aula

1. `git aula X.Y` e ler os prompts **antes** de colar no Claude Code, na raiz do `ai-researcher`.
2. Ao fim da aula, `pnpm test` e um commit seu (os prompts às vezes já commitam).
3. Ao fim de cada unidade: `git tag eu-v<N>` e `git diff v<N> eu-v<N> --stat` para ver o quanto se
   afastou do professor. Se o diff assustar, aplique a regra 1.
4. Marcar a aula na tabela abaixo e atualizar o *Estado atual*.

## Aulas

Status: `[ ]` a fazer · `[x]` feita · `[>]` alcançada pela tag.

| Unidade (tag no fim) | Aula | Prompts | Status |
|---|---|---|---|
| **1 Ideação, setup e deploy** (`v1`) | 1.1 Boas-vindas · 1.2 CLAUDE.md e AI Dev Skills · 1.3 Tour pelo GCP · 1.4 GitHub Actions | — | [ ] |
| | 1.5 Corpus CVM | 1 | [>] já no seed |
| | 1.6 Fundação GCP | 7 | [ ] **na sua conta** |
| | 1.7 Walking skeleton e deploy zero | 6 | [ ] código no seed; falta o deploy na sua conta |
| **2 Orquestração cognitiva e APIs** (`v2`) | 2.1 pgvector, HNSW e seed do corpus | 2 | [ ] |
| | 2.2 Nós retrieve e grade | 2 | [ ] |
| | 2.3 Serper | 1 | [ ] |
| | 2.4 Fallback para busca web e upsert retroativo | 1 | [ ] |
| | 2.5 Grafo real: aresta condicional e guard do loop | 1 | [ ] |
| | 2.6 Nó answer, citação obrigatória, guardrail e SSE | 2 | [ ] |
| **3 Qualidade, resiliência e MCP** (`v3`) | 3.1 Testando o grafo sem rede | 2 | [ ] |
| | 3.2 Circuit breaker, retry e degradação | 2 | [ ] |
| | 3.3 Erros em `application/problem+json` | 1 | [ ] |
| | 3.4 Servidor MCP | 4 | [ ] |
| **4 Frontend** (`v4`) | 4.1 Claude Design e skill frontend-design | 4 | [ ] |
| | 4.2 Chat com streaming e citações | 6 | [ ] |
| | 4.3 Painel do grafo em tempo real | 2 | [ ] |
| | 4.4 Disclaimer, guardrail visual e E2E no CI | 3 | [ ] |
| **5 Observabilidade e produção** (`v5`, `v6`) | 5.1 Langfuse | 1 | [ ] |
| | 5.2 `/metrics`, budget de tokens e rate limit | 3 | [ ] |
| | 5.3 README e desligar o ambiente | 1 | [ ] |

Progresso objetivo: `pnpm capstone:check` no `ai-researcher` (hoje 3/11; o professor fecha 11/11
na `v6`).

## Fechamento

O README do projeto é escrito no próprio `ai-researcher` (aula 5.3); aqui não há
`/finaliza-projeto`. Ao terminar: atualizar a linha da 11 no índice raiz e o `CLAUDE.md`.

## Onde mais olhar

- `CLAUDE.md` deste repositório — convenções gerais
- `ai-researcher/.claude/CLAUDE.md` — o CLAUDE.md do projeto, mantido pelos próprios prompts
- `ai-researcher/docs/hero-project-plano.md` e `hero-project-tarefas.md` — arquitetura e blocos A–H
- `ai-researcher/infra/README.md` — passo a passo do GCP
- `docs/` desta pasta (fora do git): material autoral e diagramas das aulas
