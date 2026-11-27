# Prática 002 — Estudo de caso: o algoritmo de triagem de UTI

Roteiro para quando decidir fazer. Aulas de origem: Unidade 3 (5 a 8: vieses, responsabilidade,
aspectos humanos e éticos). Ao terminar, este arquivo pode ser apagado: o README do projeto o
substitui.

## O caso (em `material/Estudo_de_Caso_Responsabilidade_IA_Atualizado.pdf`)

Uma rede de hospitais públicos usa IA para ordenar a fila de UTI e exames, priorizando risco de
morte e chance de recuperação. Cor e renda foram removidas dos dados, mas o modelo aprendeu
**proxies** (CEP, hospital de origem) e passou a rebaixar pacientes pobres e de minorias com o
mesmo quadro clínico. Penalizar os proxies reduz a eficiência global (menos vidas salvas no ano);
manter o modelo aprofunda a desigualdade.

## Entrega: `ANALISE.md`, respondendo às três questões do PDF

- **A. Equidade:** eficiência fria ou acesso igualitário? Qual escolher e a que custo.
- **B. Accountability:** o modelo está errado se reflete dados reais? É papel de quem o
  desenvolve "corrigir a sociedade" mexendo nos pesos?
- **C. Explicabilidade:** você implantaria um sistema que não consegue explicar à família do
  paciente preterido? Como desenhar o termo de consentimento e a governança do hospital?

Sustente as respostas só com o material das aulas: as funções Govern, Map, Measure e Manage do
NIST AI RMF (Aula 7), viés por proxy (Aula 5) e as técnicas de explicabilidade (Aulas 3 e 4).

## Opcional, subir de nível

Simular o viés por proxy em código. Gerar um dataset sintético em que o CEP correlaciona com a
renda, treinar um classificador simples sem a coluna de renda e medir a disparidade entre grupos
com o [Fairlearn](https://fairlearn.org/), a ferramenta que a professora indica para vieses.
Python via `uv`, com o dataset gerado por script, nunca dado real.

Fechar com `/finaliza-projeto 002-estudo-de-caso-triagem`.
