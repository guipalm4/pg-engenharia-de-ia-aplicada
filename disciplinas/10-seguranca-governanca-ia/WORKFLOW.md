# Workflow — Disciplina 10 (Segurança e Governança em IA)

Guia de retomada. Se você voltou depois de um tempo, leia daqui.

## Estado atual

> **Disciplina ativa desde novembro de 2026.** Só aulas: a 10 não tem Missão nem entrega. Nenhuma
> pasta de projeto existe, e nenhuma é obrigatória.
>
> **Próximo passo:** marcar abaixo as aulas já assistidas e seguir pela próxima. Branch: `main`.
> _Atualize esta lista ao terminar cada aula._

## Por que não há projeto por aula

O material da professora (`docs/material-autoral.pdf`) é um curso de 20 aulas de caráter
conceitual: governança, explicabilidade, vieses, segurança, regulação e custos. Cada aula fecha com a
mesma "prática recomendada": escolher um conceito e registrar com as próprias palavras como ele se
aplica a uma decisão de projeto. Não há enunciado, rubrica nem código a adaptar. Montar estrutura
de entrega aqui repetiria o erro da 08 (infraestrutura antes da prática).

## Aulas

| Unidade | Aula | Feita |
|---|---|---|
| 1 Fundamentos de governança e fontes | 1 Governança de IA | [ ] |
| | 2 Fontes de materiais | [ ] |
| 2 Interpretabilidade e explicabilidade | 3 Interpretabilidade e explicabilidade, parte 1 | [ ] |
| | 4 Interpretabilidade e explicabilidade, parte 2 (SHAP, LIME, IG) | [ ] |
| 3 Vieses, responsabilidade e ética | 5 Vieses em IA | [ ] |
| | 6 Responsabilidade em IA | [ ] |
| | 7 Aspectos humanos e éticos | [ ] |
| | 8 Desafios éticos | [ ] |
| 4 Segurança em IA | 9 Introdução a segurança e dados | [ ] |
| | 10 Casos de segurança em IA | [ ] |
| | 11 Segurança em IA | [ ] |
| 5 Regulação e geopolítica | 12 Aspectos regulatórios, parte 1 | [ ] |
| | 13 Aspectos regulatórios, parte 2 | [ ] |
| | 14 Aspectos geopolíticos | [ ] |
| 6 Custos financeiros e arquitetura | 15 Custos financeiros com IA | [ ] |
| | 16 Custos financeiros com IA, parte 2 | [ ] |
| 7 Infraestrutura e sustentabilidade | 17 Custo ambiental: analisando dados | [ ] |
| | 18 Custos de um data center | [ ] |
| | 19 Gastar água ou energia? | [ ] |
| 8 Revisão integrada | 20 Revisão | [ ] |

## O único projeto que vale a pena (opcional)

O gabarito traz um notebook curto, `modulo5-seguranca-dados/Demonstração.ipynb`, com duas demos:
**prompt injection indireto** (dado do "banco" carrega a instrução do atacante) e **jailbreak
conceitual** (pedido direto × pedido disfarçado). Usa o SDK `google-genai` com `GEMINI_API_KEY`.

Se der tempo depois da Unidade 4: copiá-lo para `projects/001-prompt-injection-demo/`, rodar e
fechar com `/finaliza-projeto 001-prompt-injection-demo`. Python via `uv` (ver regras do ambiente).
Não criar a pasta antes de decidir fazer.

## Onde mais olhar

- `CLAUDE.md` — convenções do repositório inteiro
- `docs/material-autoral.pdf` — o curso inteiro em texto, com links por aula (fora do git)
- Gabarito: `~/Dev/Projects/Personal/unipds/unipds-gabarito/modulo10-seguranca-governanca-ia/`
  (notebook de prompt injection e PDF do estudo de caso da Aula 7)
