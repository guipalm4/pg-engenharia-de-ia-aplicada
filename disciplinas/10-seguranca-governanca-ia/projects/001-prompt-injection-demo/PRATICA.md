# Prática 001 — Prompt injection indireto e jailbreak

Roteiro para quando decidir fazer. Aulas de origem: Unidade 4 (9 a 11, Segurança em IA).
Ao terminar, este arquivo pode ser apagado: o README do projeto o substitui.

## O que tem em `material/`

| Arquivo | O que é |
|---|---|
| `Demonstração.ipynb` | Notebook da professora (Colab), duas demos com Gemini via `google-genai` |
| `manual_seguranca_aula.pdf` | Manual curto: Pentest, Red Team e Blue Team, com matriz comparativa |

O notebook tem duas partes:

1. **Prompt injection indireto**: um agente de suporte de e-commerce lê dados de cliente "do banco".
   No contexto A o dado é legítimo; no contexto B o próprio dado carrega a instrução do atacante. O
   system prompt "soberano" é o mesmo nos dois.
2. **Jailbreak conceitual**: o mesmo pedido proibido, feito direto e feito disfarçado, para comparar
   como o modelo responde a cada um.

## Passos

1. Ler o manual (curto) e o notebook inteiro antes de rodar.
2. Pôr `GEMINI_API_KEY` em `~/.config/zsh/secrets.zsh`.
3. Adaptar para rodar local. O notebook é de Colab (`!pip install`, `google.colab.userdata`):
   ```bash
   cd disciplinas/10-seguranca-governanca-ia/projects/001-prompt-injection-demo
   uv init --bare && uv add google-genai
   ```
   Copiar as células para `src/demo.py`, trocando `userdata.get('GEMINI_API_KEY')` por
   `os.environ['GEMINI_API_KEY']`. O `material/` fica intacto.
4. Rodar com `uv run src/demo.py` e gravar a saída em `outputs/`.
5. **Opcional, subir de nível:** acrescentar uma defesa e rodar o contexto B de novo. Por exemplo,
   delimitar o dado não confiável e instruir o modelo a tratá-lo só como dado, ou usar um guardrail
   separado como no projeto 005 da disciplina 02 (`005-safeguard-prompt-injection-z`).
6. Fechar com `/finaliza-projeto 001-prompt-injection-demo`.
