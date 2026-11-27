# Workflow — Disciplina 10 (Segurança e Governança em IA)

Guia de retomada. Se você voltou depois de um tempo, leia daqui.

## Estado atual

> ✅ **Aulas concluídas (as 20, registrado em 27/11/2026); práticas não feitas.** A 10 não tem
> Missão nem entrega obrigatória. As duas práticas que o material sustenta estão com a pasta pronta,
> cada uma com material copiado e um `PRATICA.md` de roteiro.
>
> **Para fazer uma prática:** abrir o `PRATICA.md` da pasta e seguir. Nenhuma depende da outra.
> Branch: `main`. _Atualize esta seção ao fechar cada prática._

## Práticas prontas

| Pasta | Aulas | O que é | Esforço |
|---|---|---|---|
| [`001-prompt-injection-demo`](./projects/001-prompt-injection-demo/PRATICA.md) | Unidade 4 (9–11) | Notebook da professora: prompt injection indireto e jailbreak com Gemini, adaptado para rodar local com `uv` | Baixo; precisa de `GEMINI_API_KEY` |
| [`002-estudo-de-caso-triagem`](./projects/002-estudo-de-caso-triagem/PRATICA.md) | Unidade 3 (5–8) | Estudo de caso do algoritmo de triagem de UTI com viés por proxy (CEP): análise escrita das três questões | Baixo, sem código; opcional subir com Fairlearn |

A pasta já existe, mas o projeto só entra no índice raiz quando for fechado com
`/finaliza-projeto NNN-slug`, que escreve o README.

## Por que não há mais práticas

O material da professora (`docs/material-autoral.pdf`) é um curso de 20 aulas conceituais. Cada
aula fecha com a mesma "prática recomendada": escolher um conceito e registrar com as próprias
palavras como ele se aplica a uma decisão de projeto. Isso é reflexão, não projeto; se quiser
fazê-la, cabe no README de uma das duas práticas acima ou numa nota fora do repositório. Os únicos
artefatos práticos do gabarito são o notebook e o estudo de caso.

## Aulas

| Unidade | Aulas | Feita |
|---|---|---|
| 1 Fundamentos de governança e fontes | 1 Governança de IA · 2 Fontes de materiais | [x] |
| 2 Interpretabilidade e explicabilidade | 3 e 4 Interpretabilidade e explicabilidade (SHAP, LIME, IG) | [x] |
| 3 Vieses, responsabilidade e ética | 5 Vieses · 6 Responsabilidade · 7 Aspectos humanos e éticos · 8 Desafios éticos | [x] |
| 4 Segurança em IA | 9 Introdução a segurança e dados · 10 Casos · 11 Segurança em IA | [x] |
| 5 Regulação e geopolítica | 12 e 13 Aspectos regulatórios · 14 Aspectos geopolíticos | [x] |
| 6 Custos financeiros e arquitetura | 15 e 16 Custos financeiros com IA | [x] |
| 7 Infraestrutura e sustentabilidade | 17 Custo ambiental · 18 Custos de um data center · 19 Água ou energia? | [x] |
| 8 Revisão integrada | 20 Revisão | [x] |

## Onde mais olhar

- `CLAUDE.md` — convenções do repositório inteiro
- `docs/material-autoral.pdf` — o curso inteiro em texto, com links por aula (fora do git)
- Gabarito: `~/Dev/Projects/Personal/unipds/unipds-gabarito/modulo10-seguranca-governanca-ia/`
  (o `README.md` dele lista ferramentas sugeridas: Fairlearn e mapas de data centers e energia)
